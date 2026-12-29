---
name: setup
description: Prepare a Perl project for agentic development. Covers toolchain selection, version setup, the dependency file, CLAUDE.md injection, and legacy skill migration. Use when the user says "set up Perl" or "initialize this Perl project", or when any skill fails because no toolchain is configured
---

# perl-development:setup

Configure a Perl project for agentic development with the perl-development
plugin.

## Phase 1: Toolchain Selection

Look for signs of an existing toolchain:

- Is `pvm` on `$PATH`?
- Is `plenv` on `$PATH`?
- Is `perlbrew` on `$PATH`?
- Is there a `.perl-version` file?

If it is clear that a backend is in use, ask the user to confirm:

> "I can see PVM is installed. Should I configure this project to use PVM?
> (Other options: plenv, perlbrew, custom)"

If you find no backend, or the signs are not clear, ask:

> "Which Perl toolchain would you like to use?
>
> 1. PVM (default, recommended)
> 2. plenv
> 3. perlbrew
> 4. Other (configure manually)"

## Phase 2: Backend Setup

Give all of this phase to the skill for the selected backend:

- **PVM selected:** Invoke `perl-development:using-pvm`. It installs PVM if necessary,
  checks the PATH, creates the symlinks, and verifies the result.
- **plenv selected:** The skill `perl-development:using-plenv` is not in v0.1, so do not
  invoke it. Explain this to the user, and offer PVM or custom instead.
- **perlbrew selected:** The skill `perl-development:using-perlbrew` is not in v0.1, so do
  not invoke it. Explain this to the user, and offer PVM or custom instead.
- **Other:** Invoke `perl-development:using-custom`. Ask the user to fill in the capability
  table.

## Phase 3: Perl Version Setup

Look for `.perl-version`. If it is absent:

1. Search for `use VERSION` in the existing `.pm` or `.pl` files.
2. If you find none, ask the user which Perl version to target.
3. Install that version if necessary. `perl-development:using-pvm` does this with `pvm install`.
4. Write `.perl-version`.

## Phase 4: Dependency File Setup

If there is no `cpanfile`, create one:

```perl
# cpanfile
requires 'perl', '5.036';

on test => sub {
    requires 'Test2::V0';
};
```

Change the `perl` version to agree with `.perl-version`.

## Phase 5: CLAUDE.md Injection

If CLAUDE.md does not contain the Perl development block, append it:

```markdown
## Perl Development

<!-- Backend: pvm -->
<!-- Include the perl-development:using-pvm skill for toolchain commands -->

### Version Detection

Before writing Perl code, detect the active version:

1. Read `.perl-version` if present
2. Run `pvm current` (or backend equivalent) if absent
3. Check for `use VERSION` in existing source files

Select the appropriate writing skill:
- Perl 5.44.x -> `perl-development:writing-perl-5-44`
- Perl 5.42.x -> `perl-development:writing-perl-5-42`
- Perl 5.40.x -> `perl-development:writing-perl-5-40`
- Perl 5.38.x -> `perl-development:writing-perl-5-38`
- Perl 5.36.x -> `perl-development:writing-perl-5-36`
- Perl 5.20-5.34 or CPAN dist -> `perl-development:writing-perl-toolchain`
```

A machine can read the `<!-- Backend: pvm -->` comment.
`perl-development:require-toolchain` reads it to find which capability map to include.

## Phase 6: Migrate from Superpowers Writing Skills

Look for legacy `writing-perl-*` skills:

```bash
ls ~/.claude/skills/writing-perl-* 2>/dev/null
```

If you find them, offer to remove them:

> "I found legacy Perl writing skills in ~/.claude/skills/:
>   writing-perl-5.42.0, writing-perl-5.38.0, writing-perl-toolchain
>
> The perl-development plugin supersedes these with corrected versions.
> Remove the old skills? (They can be reinstalled from superpowers if needed.)"

If the user confirms, remove the old skill directories.
