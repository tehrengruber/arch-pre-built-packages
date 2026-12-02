# arch-pre-built-packages

Pre-built Arch Linux packages from the AUR, published as a signed pacman
repository on GitHub Releases. Rebuilt weekly (and on every push to `main`)
by GitHub Actions.

## Currently built

x86_64 and aarch64:

- `claude-code`

x86_64 only:

- `python312`, `python313`
- `yay`
- `mutagen.io-bin`
- `codebase-memory-mcp`
- `pingvin-share-x`
- `victoriametrics`, `vmutils`
- `dex-idp`

Architecture-independent (in both databases):

- `python-synapse-auto-dm`

The architectures are configured per package via the `arch` field in
[`.github/packages.yml`](.github/packages.yml). aarch64 packages are built on
native GitHub ARM runners inside an Arch Linux ARM container.

## Using the repository

Import the signing key:

```sh
sudo curl -L -o /etc/pacman.d/arch-pre-built.gpg \
    https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest/arch-pre-built.gpg
sudo pacman-key --add /etc/pacman.d/arch-pre-built.gpg
sudo pacman-key --lsign-key till@ehrengruber.ch
```

Add to `/etc/pacman.conf`:

```ini
[arch-pre-built]
Server = https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest
```

On aarch64 (Arch Linux ARM) use the `arch-pre-built-aarch64` database instead:

```ini
[arch-pre-built-aarch64]
Server = https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest
```

Then:

```sh
sudo pacman -Sy
sudo pacman -S python312
```

## Releases

- `latest` — always points at the most recent successful build.
- `build-YYYY-MM-DD` — the previous `latest` release is archived under this
  tag (using its original creation date) before a new `latest` is published.

## PKGBUILD repos that update themselves

For a package maintained in its own repository (PKGBUILD at the root), two
reusable workflows keep it current without manual work:

- [`pkg-repo-update.yml`](.github/workflows/pkg-repo-update.yml) runs the
  repo's `update.sh` daily and opens a pull request when it bumps `pkgver`,
  with auto-merge queued behind the build check.
- [`pkg-repo-build.yml`](.github/workflows/pkg-repo-build.yml) builds the
  package on pull requests and pushes, natively for every architecture in the
  PKGBUILD's `arch=()` (x86_64, aarch64 or any; override with the `archs`
  input), optionally checking that it contains the expected files.

To set up a new package repo:

1. Copy [`templates/pkg-repo/`](templates/pkg-repo) into it, then adapt
   `update.sh` and the `with:` inputs of both workflows.
2. Add an `UPDATE_PAT` secret: a fine-grained token for that repo with
   *Contents* and *Pull requests* read/write. A pull request opened with
   `GITHUB_TOKEN` would not trigger the build check.
3. Enable *Allow auto-merge* and protect `main`, requiring the
   `build / build` status check.
4. Add the repo to [`.github/packages.yml`](.github/packages.yml) so it is
   published here.

## Depending on packages from other repos

`build-all.yml` and `pkg-repo-build.yml` take `extra_repos` and
`extra_repo_keys` inputs, so a package can depend on one built here (or in any
other pacman repo):

```yaml
    with:
      extra_repos: |
        arch-pre-built https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest x86_64
        arch-pre-built-aarch64 https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest aarch64
      extra_repo_keys: |
        84DCBB2357F14BD310690187495F0191F75754E4 https://github.com/tehrengruber/arch-pre-built-packages/releases/download/latest/arch-pre-built.gpg
```

Each `extra_repos` line is `<database name> <server> [<arch>...]`; the
architectures restrict it to builds for those, here because the aarch64
database has a different name. The repos come after `[core]` and `[extra]`,
so official packages win on equal names, and the check for packages the
official repos have caught up with ignores them.

Each `extra_repo_keys` line is `<fingerprint> [<url>]`. Only the key with
that full fingerprint is trusted, so a tampered key file cannot slip in a
different key; without a URL the key comes from the keyserver.

## Packages depending on each other

When a package in `.github/packages.yml` needs another one from the same file,
name it in `depends_on`:

```yaml
- package_repo: https://aur.archlinux.org/foo.git
  package_name: foo
- package_repo: https://aur.archlinux.org/bar.git
  package_name: bar
  depends_on: [foo]
```

`bar` then builds after `foo` in the same run, against that fresh `foo` build.
It doesn't wait for the release, whose database is only written at the end.
Packages are built in up to three stages; a failed dependency fails only the
packages that need it.

A dependency built elsewhere, e.g. by a GitLab pipeline whose repository
database isn't updated yet, is given by its base URL instead:

```yaml
  depends_on:
    - foo
    - name: baz
      url: https://gitlab.com/api/v4/projects/1234/packages/generic/baz/1.2.0
      # arch: x86_64   # only when it was built for another arch, e.g. arch=any
```

The URL must serve the layout this repo's releases use: `baz.<arch>.aur-hash`
(line 1 the source hash, then the package file names) next to those files and
their `.sig`. The signatures are required: pin the signing key in the
`extra_repo_keys` input of `build-all.yml`. URL dependencies don't wait for
anything, so they must exist when the run starts.


## Publishing to GitLab

`build-all.yml` can publish the repo to the generic package registry of a
GitLab project instead of to GitHub releases:

```yaml
jobs:
  build:
    uses: tehrengruber/arch-pre-built-packages/.github/workflows/build-all.yml@v0.8
    with:
      repo_db_name: my-repo
      gitlab_project: https://gitlab.example.com/api/v4/projects/group%2Fproject
    secrets:
      GPG_PRIVATE_KEY: ${{ secrets.GPG_PRIVATE_KEY }}
      GITLAB_TOKEN: ${{ secrets.GITLAB_TOKEN }}   # project access token, Maintainer, scope api
```

The repo is then the package version `latest`, and pull requests are
published as `pr<N>`, as the releases are. pacman points at a version
directly:

```ini
[my-repo]
Server = https://gitlab.example.com/api/v4/projects/group%2Fproject/packages/generic/my-repo/latest
```

For a private project, put a deploy token with `read_package_registry` in the
URL: `https://<user>:<token>@gitlab.example.com/...`.

There is no pending release and nothing to promote: the last job uploads the
packages, then the databases, and then deletes the files the new databases no
longer list. Files whose content is already published are not uploaded again,
and unchanged packages are reused from there just as from a release.

## Packages that build container images

A package whose `build()` runs `podman build` sets two fields in
`.github/packages.yml`:

```yaml
- package_dir: image
  package_name: my-image
  container_build: true   # podman as the build container's root; build() uses --isolation=chroot
  reuse_on_source: true   # rebuild only when the package's own source changes
```

Every build runs in a rootless podman container, whose root is the runner's
user. `container_build` runs makepkg as that root rather than as the build
user, with `CAP_SYS_ADMIN` -- inside the runner user's namespace only. The
package's `build()` has to use `podman build --isolation=chroot`: podman then
uses the container's ids directly and runs `RUN` steps without a namespace of
its own, so an image build needs no privilege and no subordinate ids beyond
the runner user's. Its storage is on
the runner's disk, and a hosted runner's preinstalled toolchains are deleted
for the space. `reuse_on_source` drops the usual check that every package of
the build environment still has the version the previous build had, which
would otherwise rebuild an image nearly every run.

## Self-hosted runners

`runner_x86_64` and `runner_aarch64` take any `runs-on` label, a self-hosted
runner's included (`self-hosted`, or a label of its own; its name is not a
label). The image, the builds and the publish run there; the two
bookkeeping jobs, which parse the package list and choose where to publish,
stay on `ubuntu-latest`.

The runner needs rootless podman for its user, and nothing else of the host:

- `podman` installed (no slirp4netns or pasta: the containers use the
  runner's network);
- a subordinate id range for the runner's user in `/etc/subuid` and
  `/etc/subgid`, large enough for every id that owns a file in an image built
  there (the build user's included);
- `XDG_RUNTIME_DIR` set for the runner service (`loginctl enable-linger`);
- room in the runner's work directory for an image build: jobs keep their
  temporary files, podman's included, in `$RUNNER_TEMP` there, never in
  `/tmp` or `/var/tmp`;
- if the runner is itself a container, nesting allowed (on Proxmox,
  `features: nesting=1,keyctl=1`).

A job never changes the host: the toolchain cleanup, and the AppArmor switch a
hosted Ubuntu runner may need for rootless podman, happen on hosted runners
only. What a container writes to the workspace belongs to the runner's user,
an image build's storage is removed after the job, and the Arch image stays in
the runner's podman store, tagged by its cache key, between jobs.
