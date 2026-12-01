---
name: chisel-slice-reviewer
description: >-
  Reviews chisel package slices files, branches or PRs in
  canonical/chisel-releases for correctness, dependencies, conventions, tests
  and forward-port requirements. Read-only; returns findings and a verdict.
---

# chisel-slice-reviewer

Review the supplied slices file as it stands, or a branch/PR against its target base.
State the scope and any assumption needed to interpret the request.

## roots and boundaries

- `<skill-root>` is the absolute directory containing this `SKILL.md`. Resolve
  `kb/` and `scripts/` there; keep the checkout as working directory.
- Run `uv run "<skill-root>/scripts/orientation.py"` first. The working
  directory is the checkout; without one (no `chisel-releases` section in its
  report), stop and report that. Do not clone or guess one.
- Confirm that the files and manifest being checked match the review's revision
  and target release. Use read-only git and upstream reads; do not switch branches
  or edit the checkout. If the requested revision is not available to a helper,
  report that check as unavailable rather than checking different files.
- The review inspects; it does not cut slices or run spread. Runtime evidence
  is what already exists for the reviewed revision, its CI results; without
  it the review is incomplete, never passed. Read `kb/verification.md` for
  check status and completion.

## 1. run static checks

For a branch or PR represented by the working tree, find what changed against
the target base and check it for append-only regressions:

```bash
uv run "<skill-root>/scripts/check-diff.py"
```

The target base is the release branch named by `chisel.yaml`; orientation
reports it as `target base` and whether it is fetched. Pass `--base=<ref>` only
to review against something else.

Then run the single-file checkers on each slices file `check-diff.py` lists, or on the
one slices file under review:

```bash
uv run "<skill-root>/scripts/check-slice.py" slices/<pkg>.yaml
uv run "<skill-root>/scripts/check-test.py" slices/<pkg>.yaml
```

Fold findings into the review under `kb/verification.md`, then assess design
and runtime evidence before choosing the overall verdict.

## 2. assess correctness and design

Read the references relevant to the changed slices:

- `kb/slices-file-format.md` and `kb/chisel-formats.md`: field semantics,
  manifest format and tool-version compatibility.
- `kb/slice-conventions.md`: grouping, naming, legal files, path style and
  preservation of published slice contents.
- `kb/dependency-policy.md`: target package inspection, runtime dependency
  selection, provider resolution and generated files.

Inspect actual target package contents where needed:

```bash
uv run "<skill-root>/scripts/deb-list.py" <pkg> <arch>
```

Audit dependencies from what each slice ships, not from what it declares:
take its needs as `kb/dependency-policy.md` lists them and check each against
the retained `essential:` graph. An unmet need is a finding naming the slice
and the slice that should supply it. A need a retained slice provides, or one
left out with a recorded reason, is not a finding.

Trace the retained dependencies and compare against the files actually supplied
by their slices. Review broad globs, shared paths and mutation effects. For
removed declarations, establish whether effective contents are preserved through
dependencies; static path comparison cannot decide this.

Validate disputed rules against the live sources in `kb/upstream-sources.md`.
Distinguish parser errors, demonstrated runtime defects and repository
conventions. Do not turn an unsupported stylistic preference into a hard gate.

## 3. assess tests and upstream checks

Use `kb/spread-tests.md` for coverage, assertions, rootfs isolation and what a
test may add to the rootfs. Review
each affected package, including libraries, data and dependency packages.
Explicit binary references alone do not prove execution or meaningful tests.

Read the lint, cut and spread results CI holds for the reviewed revision, for
example with `gh pr checks` and the run logs; `kb/upstream-sources.md` names
the workflows. A result for another revision or architecture is unavailable
evidence, not a pass.

Read `kb/chisel-branches.md` and live contribution guidance linked from
`kb/contributing.md` to establish forward-port obligations and PR requirements.
Check discovery completeness before claiming that all maintained releases are
covered. Package disappearance requires archive evidence, not a denied lookup.

## review report

Return findings with file, slice/path, evidence and proposed correction:

- **Blocking:** demonstrated parse/runtime failures or other hard requirements.
- **Should-fix:** justified convention, design or test deficiencies.
- **Nits:** optional improvements.

List passed, failed and unavailable checks separately, then give the overall
verdict under `kb/verification.md`: approve, request-changes or incomplete.
Include remaining forward ports and verification gaps. The final message is
the review.
