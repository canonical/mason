# Chisel: the Tool and its CLI

[Chisel](https://github.com/canonical/chisel) builds minimal Ubuntu root filesystems by extracting named _slices_ of `.deb` packages instead of whole packages. It is a Go tool that consumes a _chisel release_ (a branch of [chisel-releases](https://github.com/canonical/chisel-releases)) as its source of truth.

Docs: <https://ubuntu.com/chisel/docs/latest/>

## Commands

```bash
mkdir -p <dir>                                                            # cut needs an existing root
chisel cut --release <ref> --root <dir> [--arch <a>] <pkg>_<slice> ...   # materialize rootfs
chisel find <pattern>                                                     # search slices
chisel info <pkg>_<slice>                                                 # inspect slice
chisel debug check-release-archives --release <ref>                       # download all pkgs, report cross-package path conflicts
```

Slices are addressed as `<package_name>_<slice_name>` -- the underscore separates package from slice (underscores are not allowed in Debian package names).

## `--release`

Accepts:

- `ubuntu-XX.XX` -- an online release branch.
- a directory path -- anything containing a `/`, e.g. `./` for the current checkout. A bare `.` has no `/`, so chisel reads it as a release name and stops with `invalid release reference`.
- omitted -- inferred from the host's `/etc/lsb-release` (`DISTRIB_ID` / `DISTRIB_RELEASE`), not `/etc/os-release`, and fetched from the chisel-releases repository, so the checkout's own package slices files are not used.

On a devel (unstable) or EOL (unmaintained) branch, add `--ignore=unstable` / `--ignore=unmaintained` or `cut` errors out.

## Cutting from a checkout

```bash
mkdir -p rootfs
chisel cut --release ./ --root rootfs/ <pkg>_<slice> ...
```

`--root` must be an existing directory: chisel stops with `target directory does not exist` instead of creating it.

## Inspecting the Repo Without a Full Checkout

In a chisel-releases checkout, read another release branch through it first: `git fetch <remote> <branch>` from the remote that is chisel-releases, then `git show FETCH_HEAD:slices/<pkg>.yaml`. Use the reads below when there is no such checkout. A read that is refused or unreachable leaves that check unavailable; it is not evidence that the slice is absent.

```bash
# List live release branches
git ls-remote --heads https://github.com/canonical/chisel-releases.git 'ubuntu-*' \
  | awk '{print $2}' | sed 's|refs/heads/||'

# Read release manifest
curl -fsSL https://raw.githubusercontent.com/canonical/chisel-releases/ubuntu-24.04/chisel.yaml

# Read a slices file
curl -fsSL https://raw.githubusercontent.com/canonical/chisel-releases/ubuntu-24.04/slices/bash.yaml

# Sparse clone (slices + chisel.yaml only)
git clone --filter=blob:none --no-checkout --depth 1 \
  -b ubuntu-24.04 https://github.com/canonical/chisel-releases.git /tmp/cr
git -C /tmp/cr sparse-checkout set slices chisel.yaml
git -C /tmp/cr checkout
```
