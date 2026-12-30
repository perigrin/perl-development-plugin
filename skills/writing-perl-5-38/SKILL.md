---
name: writing-perl-5-38
description: Write Perl 5.38 code with Feature::Compat::Class (not native class), explicit builtin imports, and signatures. Use when perl-development:detect-version identifies Perl 5.38.x as the target version
---

I'm using the perl-development:writing-perl-5-38 skill to write Perl 5.38 code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

## Standard Boilerplate

```perl
use 5.038;
use builtin qw(true false blessed refaddr trim);
no warnings 'experimental::builtin';
```

## Key Differences from 5.40

- **No auto-exported builtins.** An explicit `use builtin qw(...)` is required.
- **`feature 'class'` has known segfault bugs.** A parent and subclass in the
  same file can cause a segfault on 5.38. Refaliasing of field variables can
  also cause one. Use `Feature::Compat::Class`, not native `feature 'class'`.
- 5.40 is the minimum reliable version for native class support.

## Class Syntax: Use Feature::Compat::Class

**Warning:** Do NOT use native `feature 'class'` on 5.38. It has segfault bugs.

Use `Feature::Compat::Class`:

```perl
use 5.038;
use Feature::Compat::Class 0.07;  # 0.07 for :reader
use builtin qw(true false blessed);
no warnings 'experimental::builtin';

class Point {
    field $x :param :reader;
    field $y :param :reader;

    method magnitude () {
        return sqrt($x**2 + $y**2);
    }
}
```

`Feature::Compat::Class` provides the core-syntax subset of the class feature. It
uses `Object::Pad` as a polyfill. It is forward-compatible: code that uses it
works without changes on 5.40+ with native class.

### Feature::Compat::Class versions

- `0.07` adds `:reader` support
- `0.08` adds `:writer` support

## Builtins Require Explicit Import

```perl
use builtin qw(true false blessed refaddr ceil floor trim indexed);
no warnings 'experimental::builtin';
```

These builtins are available: `true`, `false`, `blessed`, `refaddr`, `ceil`, `floor`,
`trim`, `indexed`, `is_bool`, `is_weak`, `weaken`, `unweaken`.

## Signatures

Signatures are stable on 5.38, and are not experimental. Use them for all subs
and methods.

## Postfix Dereferencing

Postfix dereference is stable. Use `$ref->@*` consistently.

## What NOT to Do

- Do NOT use native `feature 'class'`. Use `Feature::Compat::Class`.
- Do not think that perl exports builtins automatically. Import them explicitly.
- Do not use `@_` extraction. Use signatures.
