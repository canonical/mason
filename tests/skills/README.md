skill behavior tests using [`pats`](https://github.com/lczyk/pats) 1.3

```
go install github.com/lczyk/pats/cmd/pats@v1.3.1
pats init     # builds and pins the sandbox image
pats run
pats score
```

- `pats.yaml` -- sandboxes, agents, scorers, suites
- `tasks/<vector>/<task>/` -- one task each: `task.yaml` (the prompt inline), any ground truth
- `tasks/easy/<vector>/` -- parked tasks every model passes, or that score about the same without the skills. only `pats run -S easy` runs them
- `bin/` -- the steps tasks share (`stage`, `collect`) and the sandbox's `provision`
- `scorers/` -- one uv script per scorer, helpers in `_lib.py`

the rock suites (`rockcrafter-create`, `rockcrafter-debug`) run in the `rock-lxd`
sandbox: an lxd system container with nesting, provisioned with real rockcraft,
since packing starts lxd instances and the tests run docker. locally they need
an lxd server (`lxc` remote); in ci the pats action sets lxd up on the runner
and the `ci-rockcrafter` suite runs a subset of both, as each pair takes
minutes. their steps run with `--rock` (`stage`, `collect`, `provision`); a
debug task's project lives in its `project/`, with spread tasks stored as
`task.spread.yaml` (pats reads any `task.yaml` as a task).

## the rock sandbox's workarounds

rockcraft's build instances are lxd containers inside the sandbox, which is
itself an lxd container. out of the box no rock packs there and no test runs.
four workarounds are in place, each for an upstream or container limitation:
the first three in `provision --rock`, the fourth in `pats.yaml`. drop each
one once its underlying issue is fixed.

- **build instances see no apparmor** (two `lxc.mount.entry` lines on the inner
  lxd's default profile, covering `/sys/kernel/security` and
  `/sys/module/apparmor` -- both paths are needed because `snap-confine`
  queries the module). a second-level container gets no apparmor namespace of
  its own, and snapd inside it fails loading the `snap-confine` profile with
  `You need policy admin privileges to manage profiles`, causing `rockcraft
  pack` to fail with `Failed to enable snapd service`
  ([canonical/lxd#14770](https://github.com/canonical/lxd/issues/14770)). with
  no apparmor visible, snapd runs without it.
- **build instances are privileged** (`security.privileged=true` on the same
  profile). rockcraft maps the project directory's owner to the instance's root
  and creates each build instance by copying a base one. when nested, lxd
  shifts the copy's files a second time and `rockcraft pack` fails with
  `cannot create user data directory: /root/snap/rockcraft/<rev>: Permission
  denied` ([canonical/lxd#19608](https://github.com/canonical/lxd/issues/19608)).
  a privileged instance has no id map to shift, and is still confined to the
  sandbox's own user namespace.
- **a snap's output goes through pipes** (wrappers at `/usr/local/bin/rockcraft`
  and `/usr/local/bin/lxc`, ahead of `/snap/bin` on `PATH`). in this container
  a snap cannot write to a regular file it inherits as stdout or stderr, which
  is what an agent's shell hands every command: without the wrapper, output is
  lost and rockcraft exits 120 while printing nothing.
- **`rockcraft test` runs with `CI` set** (`env` on `rock-lxd`). its default
  spread backend boots an lxd virtual machine, which fails in a container with
  no `/dev/kvm` (`Instance type "virtual-machine" is not supported on this
  server`, and spread aborts every task with `allocate must print
  ADDRESS=<SSH address>`). with `CI` set, rockcraft uses its `ci` backend (as
  on a github runner) and runs tests on the sandbox itself over root's ssh
  login to `localhost`. so the sandbox enables `sudo: true` and sshd, and tests
  use the sandbox's docker.

the `ci` backend only runs tests for projects that list the machine's own
system (`ubuntu-24.04` under `systems:`), which is why `rock-lxd` pins a
`base`. `provision --rock` checks that `rockcraft init` writes that system and
fails the image build if it does not -- update `base` to match. a project
listing only other systems fails its tests here with `nothing matches provider
filter`, even though a machine with kvm would run them.
