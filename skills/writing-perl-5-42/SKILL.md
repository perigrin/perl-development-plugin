---
name: writing-perl-5-42
description: Write modern Perl 5.42 code with native feature class, :writer/:reader field attributes, lexical methods, and auto-exported builtins. Use when perl-development:detect-version identifies Perl 5.42.x as the target version
---

I'm using the perl-development:writing-perl-5-42 skill to write modern Perl code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

## Standard Boilerplate

```perl
use 5.42.0;
use utf8;
```

`use utf8` is required, because the default source encoding of Perl 5.42 is
ASCII. Without it, non-ASCII characters in source code cause errors.

## Key Features (5.42)

### Native `feature 'class'`

```perl
use 5.42.0;
use utf8;
use experimental 'class';

class Point {
    field $x :param :reader :writer;
    field $y :param :reader :writer;

    method magnitude () {
        return sqrt($x**2 + $y**2);
    }
}
```

- `:reader` generates a read accessor. It has the name of the field without the `$`.
- `:writer` generates a write accessor, `set_<field>`, which returns the object (new in 5.42).
- `ADJUST { ... }` runs during construction, after perl initializes the fields. Validate them there.
- `class Point3D :isa(Point)` inherits. Call the method of the parent with `$self->SUPER::magnitude`.
- `:param` lets the constructor set the field.
- `use experimental 'class'` is required until the feature is stable. It enables the feature and suppresses the warning. `no warnings 'experimental::class'` does not enable it.
- Do NOT use `Feature::Compat::Class`. Native class syntax is correct on 5.42.

### Lexical Methods (new in 5.42)

```perl
class Parser {
    my method _tokenize ($input) {
        # Private to this class — not visible to subclasses or external code
        ...
    }

    method parse ($input) {
        my @tokens = $self->&_tokenize($input);
        ...
    }
}
```

`my method` declares a method with lexical scope. Use it for implementation
details that should not be part of the public or inherited API.

Call it with `->&`. `$self->_tokenize` does a usual method lookup and does not
find it.

### Auto-exported Builtins

The `:5.42` bundle exports builtins automatically. An explicit import is not
necessary:

```perl
my $val = true;
my $name = blessed($obj);
my $addr = refaddr($ref);
my $trimmed = trim($input);
```

These are available: `true`, `false`, `blessed`, `refaddr`, `reftype`, `ceil`,
`floor`, `trim`, `indexed`, `is_tainted`, `is_weak`, `weaken`, `unweaken`.

`is_bool` is still experimental, and needs `use builtin qw(is_bool)`.

### Signatures

```perl
method process ($input, $options //= {}) {
    ...
}

sub transform ($data, @rest) {
    ...
}
```

Signatures are stable in 5.42, and are not experimental. Use them for all subs
and methods.

### Postfix Dereferencing

```perl
my @items = $arrayref->@*;
my %lookup = $hashref->%*;
my @slice = $hashref->@{qw(foo bar)};
```

Use postfix dereference consistently. Do not mix `@$ref` and `$ref->@*`
in the same codebase.

## What NOT to Do

- Do not use `Feature::Compat::Class`. Native class is correct on 5.42.
- Do not use `@_` extraction. Use signatures.
- Do not use `1`/`0` for booleans. Use `true`/`false`.
- Do not use `print`. Use `say`.
- Do not use `@$ref`. Use `$ref->@*`.
- Avoid operator overloading in performance-sensitive code, because it has a
  real runtime cost. Prefer explicit methods.

## Corrections from superpowers `writing-perl-5.42.0`

This skill replaces the superpowers `writing-perl-5.42.0` skill. It has these
corrections:

- It does not use `Feature::Compat::Class` on 5.42, because native class is correct.
- It gives the runtime cost of operator overloading.
- It says explicitly that `use experimental 'class'` is required.
- It emphasizes that `use utf8` is required (5.42 ASCII source default).
- It describes the `:writer` field attribute (new in 5.42).
- It describes lexical methods, `my method` (new in 5.42).
