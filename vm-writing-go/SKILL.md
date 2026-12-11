---
name: vm-writing-go
description: >-
  Write or review Go code following VictoriaMetrics code style conventions.
  Use when the user asks to write, refactor, or review code in a
  VictoriaMetrics repository, check code against the style guide, or asks
  how something should be written in VictoriaMetrics code.
allowed-tools: Bash(bash *git-base.sh), Bash(git diff:*), Bash(git status:*), Bash(go build:*)
---

# Writing Go Code

Write Go code that is simple, explicit and easy to grep.
When in doubt, look at nearby code and follow its patterns.

## Principles

From [VictoriaMetrics goals](https://docs.victoriametrics.com/victoriametrics/goals/):

- A simple solution beats a smart one. Simple code is easier to operate,
  debug and troubleshoot.
- Small usability improvements beat major new features. Prefer the
  smallest change that solves the problem; avoid changes that need
  significant code or architecture rework.
- Never break backwards compatibility: users must be able to upgrade to
  the latest release without changing anything.
- Removing an unnecessary abstraction is an improvement; adding one is a
  regression.

## Rules

### Control flow

- Keep control flow simple: plain loops, `if`, `switch`, early returns.
- Avoid generics, interfaces, iterators, reflection and recursion at all
  costs. Use goroutines and channels only when the task really needs them.
- Code should be grep-friendly: a reader should find every caller and
  every use of a name with a plain text search.

### Structure

- Avoid unnecessary abstraction layers.
- Start with package-level vars, flags and state. Move them into a struct
  only when the code needs several independent instances at runtime, or
  must be stopped and restarted at runtime.
- Keep functions short and focused on one thing. A function should fit
  on one or two screens.
- Keep visibility as small as possible. Prefer unexported vars, funcs,
  consts and types; export only what other packages actually use.

### Naming

- Exported names should be descriptive and spelled out, with no
  abbreviations. Local and unexported names can be short, even a few
  characters, when the scope is small.
- Be consistent: use the same name for the same thing everywhere, so it
  can be grepped. Reuse the names that existing code already uses.

### Compatibility

- Don't rename or remove command-line flags, HTTP API paths, query
  parameters, metric names, metric labels or config fields. Deprecate
  instead of deleting, and keep the old behavior working.
- If a removal or rename can't be avoided, e.g. the data for a metric no
  longer exists, name the replacement if there is one and add an update
  note to the changelog.
- On-disk data written by older releases must stay readable.

### Assertions

- Use `panic` to assert impossible states: invalid function arguments,
  broken invariants, unreachable branches.
- Prefix the message with `BUG: ` when the state means a bug in the code,
  e.g. `panic(fmt.Errorf("BUG: unexpected type %T", v))`. Use `FATAL: `
  when the process can't continue for a runtime reason.
- Don't be over-defensive. Assert what would mean a bug in the code,
  not every value that could in theory be wrong.

### Comments

- Comments explain WHAT the code does and WHY, not HOW. The code shows
  how.
- Be conservative: don't comment the obvious or restate the code.
- Do explain context the code can't show: why a workaround exists, why
  an obvious approach doesn't work, what an edge case protects against.
  Link the related GitHub issue or PR with an absolute URL, e.g.
  `// See https://github.com/VictoriaMetrics/VictoriaMetrics/issues/1234`.
- Doc comments on exported names start with the name, e.g.
  `// MustOpen opens the storage at the given path.`

### Performance

- Don't optimize unless the code is on a hot path (millions of calls
  per second). Otherwise prefer the simplest code.
- Pooled or reused objects must be fully reset before they are returned
  to the pool.

### Dependencies

- When `go.mod` or `vendor/` changes, check the size of the affected
  binaries. A binary should stay within a few tens of MB; flag any
  dependency change that grows it noticeably.

### Testing

- Follow the style of existing tests in the same package.
- A test must be simple and easy to read. If testing the logic takes a
  lot of setup code or hacks around the implementation, don't
  write the test; mention it to the user instead.
- Be conservative with e2e tests in `apptest/`: they are expensive to
  maintain and fix. Cover only the usual user paths there (ingestion,
  querying, clustering, multi-tenancy), not every feature or edge case.
  When you write one, keep it as close to the real user flow as
  possible.
- Assert with plain `if` checks; `reflect.DeepEqual` is fine.
- Write plain tests or use the
  [f-tests](https://itnext.io/f-tests-as-a-replacement-for-table-driven-tests-in-go-8814a8b19e9e)
  pattern below. Avoid table tests.

```go
func TestFoo(t *testing.T) {
	f := func(s string, resultExpected int) {
		t.Helper()

		result := foo(s)
		if result != resultExpected {
			t.Fatalf("unexpected result for foo(%q); got %d; want %d", s, result, resultExpected)
		}
	}

	f("", 0)
	f("abc", 3)
}
```

- Full test run: `make test && make apptest && make check-all`.

## Git archaeology

Before changing or reviewing existing code, find out why it is written
the way it is. Use `git blame` to find the commits behind the lines
involved, and `git log -L` to see the history of a line range or
function: why each change was made and what problem it solved. Don't
undo an earlier fix by accident.

```sh
# Last commit for each line in the range
git blame -L 120,160 lib/storage/storage.go

# History of a line range, with commit messages and diffs
git log -L 120,160:lib/storage/storage.go

# History of a function
git log -L :MustOpenStorage:lib/storage/storage.go
```

## Writing workflow

- Read the surrounding code first and follow its patterns and names.
- Make the smallest change that solves the problem.
- Add or update tests following the rules above, or tell the user why
  a test was skipped.
- Run the tests for the changed packages, then suggest the full test run
  to the user. Tests in `apptest/` run the `-race` binaries from `bin/`,
  so build the ones the test needs first, then run only that test:

  ```sh
  make vminsert-race vmselect-race vmstorage-race
  go test ./apptest/tests -run TestClusterFoo
  ```

## Review workflow

- Find the base: run `bash ${CLAUDE_SKILL_DIR}/git-base.sh`; the first line is the base.
  If there is no output, ask the user to type `<remote>/<branch>`.
- Read the changes: `git diff <base>...HEAD` plus uncommitted changes.
- Check the changed Go code against the rules above. Look at the changed
  lines and the functions that contain them.
- If `go.mod` or `vendor/` changed, build the affected binaries with
  `go build` and report their sizes.
- Report each finding as `file:line`, the rule it breaks, and a
  suggested fix. Don't edit the code unless the user asks.
