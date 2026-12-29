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
"$PERL" -S prove -lr t/                    # Run all tests
"$PERL" -S prove -lv t/unit/specific.t     # Run one test verbose
```

Read the number of tests in the output. A run that finds no tests is not a pass.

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
| `is_deeply($a, $b)` | `is($a, $b)` |
| `isa_ok($obj, 'Class')` | `isa_ok($obj, ['Class'], 'message')` |
| `plan tests => N` | Remove; keep `done_testing` |
| `use Test::Exception` | Built-in: `dies`, `lives` |
| `use Test::Warn` | Built-in: `warning`, `warnings` |
