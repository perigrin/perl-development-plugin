---
name: writing-perl-toolchain
description: Write broadly compatible Perl for CPAN distributions and toolchain modules targeting Perl 5.20+ — conservative features, maximum portability. Use when perl-development:detect-version identifies < 5.36, or the project is a CPAN distribution
---

I'm using the perl-development:writing-perl-toolchain skill to write broadly compatible Perl code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

## Standard Boilerplate

```perl
use strict;
use warnings;
```

You can also give a minimum version:

```perl
use 5.020;
use warnings;
```

`use 5.020` enables `strict`. It does not enable signatures. If you use
signatures on < 5.36, add `use feature 'signatures'` and
`no warnings 'experimental::signatures'`.

## Design Principles

- **Use as few non-core dependencies as possible.** Before you add one, run
  `corelist <Module>`.
- **Test2::V0 is acceptable.** It is a core module from 5.40, and it supports Perl
  5.8.1+.
- **Feature::Compat::Class is the option for class syntax.** It works on 5.14+ with the
  Object::Pad polyfill. Use it only for < 5.40 targets. 5.40+ should use native
  class.
- **Prefer core modules**, for example `Scalar::Util`, `List::Util`, `File::Spec`,
  `File::Path`, `JSON::PP`, `HTTP::Tiny`, `Getopt::Long`

## Signatures

On 5.20–5.34, signatures are experimental:

```perl
use feature 'signatures';
no warnings 'experimental::signatures';

sub process ($input, $options = undef) {
    $options //= {};    # `//=` in a signature needs 5.38
    ...
}
```

On 5.36+, signatures are stable, and cause no experimental warning.

For maximum compatibility (targets < 5.20), use `@_`:

```perl
sub process {
    my ($input, $options) = @_;
    $options //= {};
    ...
}
```

## OO Options

### For 5.14+ targets: Feature::Compat::Class

```perl
use Feature::Compat::Class 0.07;

class MyModule {
    field $name :param :reader;
    method greet () { say "Hello, $name" }
}
```

### For broad targets: blessed hash refs

```perl
sub new {
    my ($class, %args) = @_;
    return bless \%args, $class;
}
```

## Testing

Use `Test2::V0` for toolchain code also:

```perl
use Test2::V0;

is($result, $expected, 'description');
done_testing;
```

`Test2::V0` supports Perl 5.8.1+ and is the modern standard for tests. Use
`Test::More` only if the project explicitly requires no non-core test
dependencies.

## Errors

`try`/`catch` is not available before 5.34. For older targets, end an `eval` block
with a true value and test that. Do not test `$@`. This needs no dependency:

```perl
eval { load($path); 1 } or do {
    my $error = $@ || 'unknown error';
    die "Cannot load $path: $error";
};
```

If the project already depends on `Try::Tiny`, that is also acceptable. When the
oldest target is 5.34 or later, use `try`/`catch`.

## Module Layout

A module for CPAN needs a version, documentation, and a true value at its end:

```perl
package My::Module;

use 5.020;
use strict;
use warnings;

our $VERSION = '0.001';

...

1;

__END__

=head1 NAME

My::Module - One line that says what it does

=head1 SYNOPSIS

=head1 DESCRIPTION

=head1 METHODS

=cut
```

## Distribution Build Systems

- **Dist::Zilla** has many features and many plugins. Its configuration is in `dist.ini`.
- **Minilla** is minimal and prefers convention to configuration. Its configuration is in `minil.toml`.
- **ExtUtils::MakeMaker** is a core module and has maximum compatibility.
- **Module::Build** is not a core module after 5.20. Do not select it for a new distribution.

## cpanfile

A cpanfile is also useful in a Dist::Zilla project. It can coexist with
`dist.ini` if you use `[Prereqs::FromCPANfile]`:

```
requires 'perl', '5.020';

on test => sub {
    requires 'Test2::V0';
};
```

## What NOT to Do

- Do not use signatures before you make sure that the target version has them
- Do not use the `true`/`false` builtins. They are not available before 5.36.
- Do not use postfix dereference, `$ref->@*`, on targets < 5.20
- Do not use `Feature::Compat::Class` on 5.40+. Use native class.
- Do not add a non-core dependency before you check it with `corelist`
