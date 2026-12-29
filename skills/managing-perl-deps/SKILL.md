---
name: managing-perl-deps
description: Install and manage CPAN dependencies via cpanfile and PVM module commands. Use when installing, updating, or managing Perl module dependencies
---

I'm using the perl-development:managing-perl-deps skill to manage Perl dependencies.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

## PVM Module Commands

```bash
pvm module install Mojolicious      # Install a specific module
pvm module install                  # Install all from cpanfile
pvm module list | grep Module       # Check if installed
```

## cpanfile Format

```perl
requires 'perl', '5.036';
requires 'Mojolicious', '9.0';
recommends 'Cpanel::JSON::XS';

on test => sub {
    requires 'Test2::V0';
    requires 'Test2::Suite';
};

on develop => sub {
    requires 'Perl::Critic';
    requires 'Perl::Tidy';
    requires 'Devel::Cover';
};
```

## Feature::Compat::Class Versions

Use these only for projects that target < 5.40:

- `requires 'Feature::Compat::Class', '0.07'` gives `:reader` support
- `requires 'Feature::Compat::Class', '0.08'` gives `:writer` support

Do not add `Feature::Compat::Class` to projects that target 5.40+. Native
`feature 'class'` is reliable on those versions.

## Dist::Zilla Coexistence

A project that uses `dist.ini` (Dist::Zilla) can also have a cpanfile.
Dist::Zilla reads cpanfile with the `[Prereqs::FromCPANfile]` plugin.

If the project has `dist.ini` and no cpanfile:

1. Offer to create a cpanfile in addition to dist.ini.
2. Explain: "cpanfile and dist.ini coexist — add `[Prereqs::FromCPANfile]`
   to dist.ini and Dist::Zilla will read dependencies from cpanfile."
3. If the user refuses, tell the user about the limit. Dependency management
   will include only what `[AutoPrereqs]` detects in the source.

## Checking Core Modules

Before you add a dependency, find out if it is in core:

```bash
corelist Module::Name
```

It is not necessary to put core modules in cpanfile `requires`. For clarity,
you can list them with a minimum version.
