---
name: writing-perl-5-40
description: Write Perl 5.40 code with experimental feature class, auto-exported builtins, and signatures — minimum reliable version for native class syntax. Use when perl-development:detect-version identifies Perl 5.40.x as the target version
---

I'm using the perl-development:writing-perl-5-40 skill to write Perl 5.40 code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

## Standard Boilerplate

```perl
use 5.040;
use experimental 'class';
```

`use experimental 'class'` enables the feature and suppresses the warning.
`no warnings 'experimental::class'` only suppresses the warning. If you use it, also
add `use feature 'class'`. Use the same form throughout a project.

## Key Differences from 5.42

- There is no `:writer` field attribute (added in 5.42). Write setters manually.
- There are no lexical methods, `my method` (added in 5.42). Use a naming
  convention for private methods, for example `_internal_method`.
- `source::encoding 'ascii'` is not a default. `use utf8` is required only if
  the source contains non-ASCII characters.
- The `:5.40` builtin bundle exports builtins automatically, as in 5.42.

## Native `feature 'class'`

5.40 is the minimum reliable version for native class syntax. 5.38 had two
segfault bugs. One was with a parent and subclass in the same file. The other
was with refaliasing of field variables. 5.40 corrected the two bugs.

```perl
use 5.040;
use experimental 'class';

class Point {
    field $x :param :reader;
    field $y :param :reader;

    method set_x ($new_x) { $x = $new_x }
    method set_y ($new_y) { $y = $new_y }

    method magnitude () {
        return sqrt($x**2 + $y**2);
    }
}
```

- `:reader` works (generates accessor)
- `:param` works (constructor parameter)
- There is no `:writer`. Write explicit setter methods.
- Do NOT use `Feature::Compat::Class` on 5.40. Native class is reliable.

## Auto-exported Builtins

This is the same as 5.42. The `:5.40` bundle exports `true`, `false`, `blessed`,
`refaddr`, `trim`, and others automatically. An explicit import is not necessary.

## Signatures

Signatures are stable, and are not experimental. Use them for all subs and
methods.

## Postfix Dereferencing

Postfix dereference is stable. Use `$ref->@*` consistently.

## What NOT to Do

- Do not use the `:writer` field attribute. It is not available before 5.42.
- Do not use `my method`. It is not available before 5.42.
- Do not use `Feature::Compat::Class`. Native class is reliable on 5.40.
- Do not use `@_` extraction. Use signatures.
- Do not use `1`/`0` for booleans. Use `true`/`false`.
