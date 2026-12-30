---
name: writing-perl-5-36
description: Write Perl 5.36 code with stable signatures, no native class — use Moo/Moose/Object::Pad or Feature::Compat::Class for OO. Use when perl-development:detect-version identifies Perl 5.36.x as the target version
---

I'm using the perl-development:writing-perl-5-36 skill to write Perl 5.36 code.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

Include `perl-development:writing-perl-traps`, and read its full list before you write
code. The traps are the same on every version.

## Standard Boilerplate

```perl
use 5.036;
```

`use 5.036` enables: `strict`, `warnings`, `signatures`, `say`,
`state`, `current_sub`, `unicode_strings`, `unicode_eval`,
`evalbytes`, `fc`, `postderef_qq`.

## Key Differences from 5.38

- **No `feature 'class'`.** It is not available in 5.36.
- **No auto-exported builtins.** `builtin` is available, but it is experimental.
  Import each function with `use builtin qw(...)`, and add
  `no warnings 'experimental::builtin'`.
- `use 5.036` enables `use warnings` automatically.
- Signatures are stable. Use them.

## OO Options

5.36 has no native class syntax. Select the option that is best for the project:

### Option 1: Feature::Compat::Class (recommended for forward compatibility)

```perl
use 5.036;
use Feature::Compat::Class 0.07;  # 0.07 for :reader; 0.08 for :writer

class Point {
    field $x :param :reader;
    field $y :param :reader;

    method magnitude () {
        return sqrt($x**2 + $y**2);
    }
}
```

`Feature::Compat::Class` works on 5.14+ with the `Object::Pad` polyfill. Code that
uses it can move to native class on 5.40+ without changes.

### Option 2: Moo (lightweight)

```perl
use 5.036;
use Moo;

has x => (is => 'ro', required => 1);
has y => (is => 'ro', required => 1);

sub magnitude ($self) {
    return sqrt($self->x**2 + $self->y**2);
}
```

### Option 3: Moose (full-featured)

```perl
use 5.036;
use Moose;

has x => (is => 'ro', isa => 'Num', required => 1);
has y => (is => 'ro', isa => 'Num', required => 1);

sub magnitude ($self) {
    return sqrt($self->x**2 + $self->y**2);
}

__PACKAGE__->meta->make_immutable;
```

### Option 4: Blessed hash refs (no dependencies)

```perl
use 5.036;

sub new ($class, %args) {
    return bless { x => $args{x}, y => $args{y} }, $class;
}

sub x ($self) { $self->{x} }
sub y ($self) { $self->{y} }

sub magnitude ($self) {
    return sqrt($self->x**2 + $self->y**2);
}
```

## Signatures

Signatures are stable, and are not experimental. Use them for all subs.

```perl
sub process ($input, $options = undef) {
    $options //= {};    # `//=` in a signature needs 5.38
    ...
}
```

## What NOT to Do

- Do not use `feature 'class'`. It is not available on 5.36.
- Do not use `true`/`false` before you import them:
  `use builtin qw(true false)`. You can also use `1`/`0`.
- Do not use `@_` extraction. Use signatures.
