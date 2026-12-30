---
name: reviewing-perl
description: Static analysis and code review with perltidy, perlcritic, and version-aware idiom checking. Use when reviewing Perl code for quality, style, or correctness
---

I'm using the perl-development:reviewing-perl skill for Perl static analysis.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

## Commands

```bash
PERL=$(command pvm perl resolve 2>/dev/null | sed -n 's/.*Path: //p')
export PERL5LIB="$PWD/local/lib/perl5" PATH="$PWD/local/bin:$PATH"
psc check -I lib -I local/lib/perl5 lib/        # Type check
find lib t -name "*.pm" -o -name "*.t" | xargs "$PERL" -S perltidy -b   # Format in-place
"$PERL" -S perlcritic --severity 3 lib/         # Standard review
"$PERL" -S perlcritic --severity 1 lib/         # Pre-release deep review
```

`psc check` reports operands and arguments of the wrong type. It exits with 1 if it
reports an error or a warning. If it reports nothing, that does not prove that the
code is correct: it does not find undeclared variables or missing modules. Run
`"$PERL" -Ilib -wc <file>` for those.

If `perltidy` or `perlcritic` is not there, ask the user before you install it:
`command pvm module install --notest Perl::Tidy Perl::Critic`.

## Standard .perlcriticrc

```ini
severity = 3
theme = core

[-Perl::Critic::Policy::Documentation::RequirePodAtEnd]
[-Perl::Critic::Policy::Documentation::RequirePodSections]
[-Perl::Critic::Policy::Modules::RequireVersionVar]
[-Perl::Critic::Policy::ClassHierarchies::ProhibitExplicitISA]
```

## What to Flag

Include `perl-development:writing-perl-traps`, and flag each trap that it lists.

The idioms to flag depend on the Perl version that the project targets. Flag
these patterns:

| Pattern | Flag when | Replacement |
|---|---|---|
| `@_` extraction in subs | `method` keyword available (5.38+) | Use signatures |
| `Test::More` in tests | Any version | Migrate to `Test2::V0` |
| `print` instead of `say` | 5.10+ | Use `say` |
| `1`/`0` for booleans | 5.40+ (`true`/`false` available) | Use `true`/`false` |
| Missing `use utf8` | 5.42 files with non-ASCII | Add `use utf8` |
| `Feature::Compat::Class` | 5.40+ code | Use native `feature 'class'` |
| Operator overloading | Performance-sensitive paths | Prefer explicit methods |
| `@$ref` dereferencing | 5.20+ | Use `$ref->@*` |
| `$a` or `$b` outside a `sort` block | Any version | Use other names |
| `return undef` | Any version | Use a bare `return` |
| `eval { }` with `$@` | 5.36+ | Use `try`/`catch` |
