# Code and architecture review (`git-pull/gp-libs`)

Posture: `experimental` (pre-1.0 doctest parsing, pytest collection, and Sphinx
issue-linkifying infrastructure shared across `git-pull`, `cihai`, `libtmux`,
and `vcs-python` repositories).

[Posture](https://github.com/git-pull/.github/blob/HEAD/CONTRIBUTING.md#posture)
defines `experimental`, `stable` and `private`.

Review the complete change against `<base>`, including untracked files. Report
all findings in one pass without editing files. Follow
[.github/WRITING.md](.github/WRITING.md) and
[git-pull/.github/WRITING.md](https://github.com/git-pull/.github/blob/HEAD/WRITING.md).

## Module ownership

| Module | Owns | Must not own |
| --- | --- | --- |
| `src/doctest_docutils.py` | Docutils and MyST AST doctest extraction (`DocutilsDocTestFinder`), `{doctest}` / `{testsetup}` / `{testcleanup}` / `{testcode}` / `{testoutput}` directives (`TestDirective`), PEP 440 `:pyversion:` filtering (`is_allowed_version`) | `pytest` item/collector internals or test-runner CLI options |
| `src/pytest_doctest_docutils.py` | `pytest11` (`sphinx`) collector plugin, `.py` delegation to `DoctestModule`, `.rst` / `.md` collection via `DocutilsDocTestFinder`, `HIDE` / `ALLOW_UNICODE` / `ALLOW_BYTES` / `NUMBER` optionflag registration, duplicate-collection guard against built-in `doctest` | Re-parsing reStructuredText or Markdown syntax owned by `doctest_docutils` |
| `src/linkify_issues.py` | `LinkifyIssues` Sphinx transform turning `#<id>` plain-text tokens into issue references while skipping literal, fixed-text, and reference nodes | Executing doctests or mutating inline code/reference nodes |
| `src/docutils_compat.py` | Cross-version docutils node traversal compatibility (`findall` across docutils 0.20 through 0.22+) | Sphinx- or pytest-specific coupling |
| `src/gp_libs.py` | Pure package metadata constants (`__version__`, URLs) read without heavy imports | Runtime imports of `pytest`, `sphinx`, or `docutils` |

### Adapter versus duplicated rule

`pytest_doctest_docutils` adapts `DocutilsDocTestFinder` to `pytest`'s
collection tree and optionflag registry while delegating `.py` module doctests
to `pytest`'s `DoctestModule`; `linkify_issues` adapts Sphinx's transform
pipeline over docutils nodes. Block when the `pytest` plugin duplicates AST
extraction or directive parsing owned by `doctest_docutils`, or when
`doctest_docutils` branches on `pytest` session state.

### Changing the map

Do not `BLOCK` against `<base>:REVIEW.md`'s prior owner row when a pull request
migrates an invariant cleanly to a single owner, updates callers, tests, and
`REVIEW.md` in the same diff, and states the old and new owner in the pull
request description. Before blocking on placement, state the strongest case
that the change is a valid boundary adapter or ownership transfer and explain
why that case fails.

### Rejected here

- **Silently dropping collected doctests across `.py`, `.rst`, or `.md`
  files**: Changes to `DocutilsDocTestFinder`, directive registration, or
  `pytest_configure` (`set_blocked("doctest")` / `_unblock_doctest`) that return
  zero items instead of executing `>>> ` blocks make downstream CI green on
  broken docs. Assert positive item collection counts alongside pass/fail
  outcomes via `pytester` fixtures.
- **Breaking supported docutils or pytest version spans**: `gp-libs` supports
  docutils 0.20+ and pytest 8–9 across fleet consumers. Route docutils API
  differences through `docutils_compat.py` rather than scattering version
  branches or importing removed `Node.traverse()` methods.
- **Mutating code or reference nodes in `LinkifyIssues`**
  (`src/linkify_issues.py`): `#123` tokens inside `nodes.literal`,
  `nodes.FixedTextElement`, or `nodes.reference` must stay untouched.
- **Unverified type suppressions or import-time side effects**: Keep
  `mypy --strict` green without bare `# type: ignore` or `# noqa` (any narrowly
  scoped `# type: ignore[code]` against untyped docutils/pytest internals must
  name the exact error code and reason), never write `TypeGuard` / `TypeIs`
  helpers that return `True` without runtime checks, and keep module imports
  free of global logging or filesystem side effects.

## Regression baseline and decision

1. For bug fixes and behavioral changes, prove the regression test fails on
   `<base>` (or on `<pre_fix_head>` when fixing a defect introduced earlier in
   the same open pull request) through `pytester` or Sphinx `make_app` fixtures
   under `tests/` without mocking `doctest_docutils` or
   `pytest_doctest_docutils`.
2. Run the production-only revert check (for behavioral changes),
   `uv run ruff check .`, `uv run ruff format . --check`, `uv run mypy .`,
   `uv run pytest`, and the shared `check-workarounds` action in CI.
3. Require temporary upstream workarounds to be declared in
   `.github/workarounds.toml` with a pinned issue URL, a
   `pypi:<pkg>>=<version>` removal predicate (or `issue_only = true` with
   `reason_no_lock`), and the workaround `id` cited in source, verified by the
   shared `check-workarounds` action in CI.
4. Emit `BLOCK` or `NO FINDINGS` (plus optional non-blocking `NOTE` items).
   Every `BLOCK` must cite the file and rule or failing input and state a
   concrete test, command, or code observation that would prove the finding
   wrong.

## Verdict

These rules decide which findings block.

- **Base run**: A finding that code misbehaves shows its check run on `<base>`
  and on the change, with one line of output from each.
- **Existing and separate**: Behavior `<base>` already has does not block.
  Report it as a `NOTE`, unless the change adds a promise the behavior breaks;
  then the broken promise is the finding.
- **Unverified**: A gate nobody ran is unverified. Name the command that would
  run it. It holds the merge until someone runs it, and it does not make the
  verdict `BLOCK`.
- **Behavior defects**: A behavior defect blocks when a caller can reach it in
  a supported environment, or when it breaks a promise in the pull request
  description, a docstring, help text or the changelog. Otherwise it is a
  `NOTE`.
- **Checks and claims**: A weakened check, a rule written in a second place and
  a behavior claimed as tested with no test that bites block whether or not a
  caller reaches them.
