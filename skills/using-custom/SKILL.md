---
name: using-custom
description: Manual capability table for bespoke or corporate Perl setups. Asks the user for the commands and writes the result to CLAUDE.md
---

# perl-development:using-custom

This skill is for bespoke or corporate Perl setups that do not use PVM, plenv,
or perlbrew. `perl-development:setup` uses it when the user selects "Other". The skill asks
the user to fill in the capability table manually. It writes the result to the
project's CLAUDE.md.

## Process

Show this table to the user. Ask the user to fill in each capability with the
exact command that their setup uses:

```markdown
## Toolchain: Custom

Fill in commands for your Perl setup:

| Capability | Command |
|---|---|
| Install Perl version | ___________________ |
| Switch Perl version | ___________________ |
| Current version | ___________________ |
| Install CPAN module | ___________________ |
| Run script | ___________________ |
| Run tests | ___________________ |
| Parse source | ___________________ |
```

If the user leaves a capability blank, record it as "N/A". Some setups do not
support all capabilities. For example, a corporate setup may not let the user
install new Perl versions.

## CLAUDE.md Injection

When the table is complete, append this block to the project's CLAUDE.md:

```markdown
## Perl Development

<!-- Backend: custom -->

### Toolchain Commands

| Capability | Command |
|---|---|
| Install Perl version | {user-provided} |
| Switch Perl version | {user-provided} |
| Current version | {user-provided} |
| Install CPAN module | {user-provided} |
| Run script | {user-provided} |
| Run tests | {user-provided} |
| Parse source | {user-provided} |
```

A machine can read the `<!-- Backend: custom -->` comment.
`perl-development:require-toolchain` reads it to find which capability map to use.
