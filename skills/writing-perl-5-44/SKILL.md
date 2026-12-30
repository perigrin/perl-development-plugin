---
name: writing-perl-5-44
description: Write modern Perl 5.44 code with native feature class, named signature parameters, lexical methods, and auto-exported builtins. Use when perl-development:detect-version identifies Perl 5.44.x as the target version
---

I'm using the perl-development:writing-perl-5-44 skill to write modern Perl code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

If 5.44 is not installed, ask the user before you install it. Use the "Install
latest stable" capability of the backend. That capability can build Perl from
source when there is no binary.

## Standard Boilerplate

```perl
use v5.44;
use utf8;
```

`use v5.44` enables strict, warnings, the feature bundle,
`source::encoding 'ascii'`, and the `:5.40` builtin bundle.

Always add `use utf8`. Without it, a non-ASCII character in a source file causes
a compile error. Perl does not check `perl -e` one-liners for this. To test for
this error, put the code in a file.

The `:5.44` feature bundle is identical to `:5.42`. Everything below
works on 5.42, except the sections marked **(5.44)**.

## Key Features

### Native `feature 'class'`

`class` is experimental and **not** in the version bundle. Enable it:

```perl
use v5.44;
use utf8;
use experimental 'class';

class Point {
    field $x :param :reader :writer;
    field $y :param :reader = 0;

    ADJUST {
        die "x must be non-negative" if $x < 0;
    }

    method magnitude () {
        return sqrt($x**2 + $y**2);
    }
}

class Point3D :isa(Point) {
    field $z :param :reader;
}
```

- `:param` gets the value of the field from the constructor. The parameter is required if the field has no default.
- `:param(name)`, `:reader(name)`, `:writer(name)` change the name of the parameter or accessor.
- `:writer` generates `set_<field>`, which returns the object.
- `ADJUST` runs during construction, after perl initializes the fields. If there is more than one block, they run in sequence.
- These are not available: roles (`:does`), `:common`, multiple inheritance, method modifiers, `BUILD`.
- Do NOT use `Feature::Compat::Class`. Native class is correct on 5.44.

### Lexical Methods

```perl
class Parser {
    my method _tokenize ($input) { ... }

    method parse ($input) {
        my @tokens = $self->&_tokenize($input);
        ...
    }
}
```

`my method` is private to the class. Call it with `->&`. `$self->_tokenize` does
a usual method lookup and does not find it.

### Class-Level Data

There is no `:common`. Use a lexical variable at class scope and a `sub`:

```perl
class Counter {
    my $count = 0;
    ADJUST { $count++ }
    sub count { $count }
}
```

### Named Parameters in Signatures (5.44)

```perl
use experimental 'signature_named_parameters';

sub open_db ($host, :$port //= 5432, :$timeout //= 30) { ... }

open_db('db.local', timeout => 5);
```

A named parameter that has no default is required. An unknown name is an error.
When the option names are fixed, prefer this to `sub f ($x, %opts)`.

### Multi-variable `foreach` with Ref Aliases (5.44)

```perl
use experimental qw(refaliasing declared_refs);

for my ($name, \@items) (%groups) {
    say "$name: @items";
}
```

### Auto-exported Builtins

`true`, `false`, `blessed`, `refaddr`, `reftype`, `ceil`, `floor`, `trim`,
`indexed`, `is_tainted`, `is_weak`, `weaken`, `unweaken`.

These are still experimental, and need `use builtin qw(...)`: `is_bool`, `inf`, `nan`,
`load_module`, `export_lexically`, `created_as_string`, `created_as_number`,
`stringify`.

`any` and `all` are keywords. Enable them with `use experimental qw(keyword_any keyword_all);`

### Signatures, try/catch, Postfix Dereferencing

```perl
method process ($input, $options //= {}) {
    try { ... }
    catch ($e) { ... }
}

my @items = $arrayref->@*;
my @slice = $hashref->@{qw(foo bar)};
```

Signatures are stable. `try`/`catch` is stable, but `finally` is still
experimental. Use postfix dereference consistently.

## Disabled by the Bundle

These features still exist, but `use v5.44` turns them off. Do not enable them
again: `smartmatch` (`~~` is a syntax error),
`apostrophe_as_package_separator`, `indirect`, `multidimensional`,
`bareword_filehandles`, `switch` (`given`/`when`).

## Changes in 5.44 That Can Break Code

These changes apply to all code that runs on 5.44. The `use VERSION` that the code
declares has no effect on them:

- A `goto` from outside into a loop or block is fatal.
- Under `/xx`, an unescaped `#` or a literal vertical space inside `[...]` is deprecated. Write `\#` and `\n`.
- Unicode excludes about 160 `\w` characters from identifiers, such as circled letters and some Arabic ligatures. With `use utf8`, perl rejects them after the first character of an identifier or regex group name.

## What NOT to Do

- Do not write `class` without `use experimental 'class'`
- Do not use `Feature::Compat::Class`
- Do not use `@_` extraction. Use signatures.
- Do not use `1`/`0` for booleans. Use `true`/`false`.
- Do not use `print`. Use `say`.
- Do not use `@$ref`. Use `$ref->@*`.
- Do not use named parameters or ref-alias `foreach` if the project targets 5.42
- Avoid operator overloading in performance-sensitive code, because it has a
  real runtime cost. Prefer explicit methods.
