---
name: testing-perl
description: Write and run Perl tests using Test2::V0 — TDD workflow, real-data testing, Test::More migration. Use when writing or running Perl tests
---

I'm using the perl-development:testing-perl skill to write Perl tests.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

## Standard Boilerplate

```perl
use Test2::V0;

# ... tests

done_testing;
```

## Key Test2::V0 Patterns

| Pattern | Purpose |
|---|---|
| `is($got, $expected)` | Deep comparison. Replaces `is` and `is_deeply` |
| `like($got, qr/pattern/)` | Regex or structural matching |
| `ok($condition)` | Boolean assertion |
| `like(dies { ... }, qr/pattern/)` | Expect code to die. `dies` returns the exception (replaces Test::Exception) |
| `ok(lives { ... })` | Expect code to survive |
| `like(warning { ... }, qr/pattern/)` | Check one warning (replaces Test::Warn) |
| `like(warnings { ... }, [qr/a/, qr/b/])` | Check more than one warning. `warnings` returns an array reference |
| `mock()` | Scoped auto-cleaning mocking |
| `subtest 'name' => sub { ... }` | Grouped tests |
| `done_testing` | No plan required |

## Running Tests (PVM backend)

```bash
PERL=$(command pvm perl resolve 2>/dev/null | sed -n 's/.*Path: //p')
export PERL5LIB="$PWD/local/lib/perl5"
export AUTHOR_TESTING=1
"$PERL" -S prove --timer -j8 -lr t/        # Run all tests
"$PERL" -S prove -lv t/unit/specific.t     # Run one test verbose
```

- **Set `AUTHOR_TESTING=1`.** Without it, the author tests are skipped, and the run
  still exits with 0.
- **Read the number of tests in the output.** A run that finds no tests is not a pass.
  `Result: NOTESTS` also exits with 0.
- **Use `--timer`.** It shows the time of each file, so a slow test is visible.
- **Use `-l`, so that the tests load the `lib/` of the project** and not an installed copy.

### Give each run a time limit

A run that goes past its limit is a failure. The usual cause is a test that hangs,
or a child process that did not end. Do not wait for it, and do not raise the limit
first.

On Linux, use `timeout 300 <command>`. macOS has no `timeout`, so use the limit of
the tool that runs the command. After you stop a run, look for test processes that
are still there, and stop them.

### Test the build before you release

`prove -l` loads `lib/`. `make test` loads `blib/lib`, as CPAN clients and CPAN
Testers do. A test that expects the path `lib/` passes the first and fails the
second. For a CPAN distribution, or a change to how modules are loaded, also run:

```bash
"$PERL" Makefile.PL && make && make test
```

### Read the CPAN Testers reports

For a distribution on CPAN, CPAN Testers has results from other systems and perls.
It has a public MCP server, `https://mcp.cpantesters.org`, with
`list_reports_by_dist`, `list_dists_by_author` and `read_report`. Put the failures
in groups by perl, by system and by message before you read one in full.

## TDD Workflow

1. Write a test that fails.
2. Write the minimum implementation that makes the test pass.
3. Run the test, and expect it to pass.
4. Refactor.
5. Run the full suite.

## Test Theater Warning

Tests must use **real inputs**, not toy examples. A parser should parse actual
files. A serializer should round-trip real data. 100% coverage with synthetic
inputs gives false confidence, because real inputs find bugs that synthetic
inputs do not. A test suite is not complete until you validate it against data
that represents production.

## Types of testing, and when it is acceptable to run what

Unit/structural tests exercise the function of particular subs in particular Perl modules.
Integration/acceptance tests do the same, but they do not mock anything external to the sub that they test.

If a test is not a unit/structural test, put it behind a check of the AUTHOR\_TESTING or RELEASE\_TESTING environment variable.
Then set that variable in your own runs, or the test never runs.

## Mocking, Faking and Scoping

In unit/structural tests, you can mock the subs that the tested sub calls.
In unit/structural tests, you can also fake the external programs that the tested sub calls.
Do not do either in integration/acceptance tests.

Never mock the sub that you test. This makes the test case invalid.
Do not read the file that contains the tested code to assert that it has specific content.
The purpose of a test is to test behavior, not to describe code.

When you make a mock of a sub, or a fake of an external program, prefer to keep it in the scope of a closure or subtest.
This prevents an effect on the results of subsequent tests.

### Preferred means of making mocks/fakes

1. Test::MockModule: Use it in 'strict' mode, to make sure that the mocked subs are defined.
2. Test::MockFile: Use it when the code uses files that are not temporary. It prevents destructive edits.
3. DBIx::QuickDB: Use it when you must test the interaction with a real database. It supplies a temporary one.

## Parallel Review Pattern

After each significant implementation phase, run three review agents in parallel:

1. **Correctness reviewer:** Does the code agree with the requirements?
2. **Test coverage reviewer:** Are the tests comprehensive, and do they use real data?
3. **Performance reviewer:** Are there scaling problems or unnecessary allocations?

## Migration from Test::More

| Test::More | Test2::V0 |
|---|---|
| `is_deeply($got, $expected)` | `is($got, $expected)` |
| `isa_ok($obj, 'Class')` | `isa_ok($obj, ['Class'], 'message')` |
| `plan tests => N` | Remove; keep `done_testing` |
| `use Test::Exception` | Built-in: `dies`, `lives` |
| `use Test::Warn` | Built-in: `warning`, `warnings` |
