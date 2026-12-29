---
name: detect-version
description: Detect the active Perl version from more than one source and return the recommended writing skill. Users do not invoke it directly.
---

# perl-development:detect-version

Detect the active Perl version for the current project. Users do not invoke
this skill directly. `write-perl.md` and other skills that need version-aware
behavior call it.

## Detection Cascade

Try each source in sequence. Stop at the first match.

### 1. Read `.perl-version`

Look for a `.perl-version` file in the current directory and in its ancestor
directories. This file is the primary signal, because it is explicit and
intentional.

### 2. Run the backend's "current version" command

If `perl-development:require-toolchain` identified a backend, use its command:

| Backend | Command |
|---|---|
| PVM | `command pvm current` |
| custom | Use the "Current version" entry from the capability table in CLAUDE.md |

### 3. Scan `use VERSION` in source files

Search `lib/**/*.pm` and `*.pl` for `use VERSION` statements:

```
use 5.042;
use 5.040;
use v5.38.0;
```

Use the highest version that you find. If the files have different versions,
report the range and ask the user.

### 4. Unknown — ask the user

> "I couldn't detect a Perl version for this project. Which version
> should I target? (Default: highest installed version)"

## Version Conflict Resolution

`.perl-version` and the `perl` requirement in cpanfile can disagree. For
example, `.perl-version` is 5.42.0, but cpanfile says
`requires 'perl', 'v5.40.2'`. If they disagree, warn the user:

> "Version conflict detected:
>   .perl-version:  5.42.0 (your development runtime)
>   cpanfile:        v5.40.2 (project compatibility target)
>
> Which should I target for code generation?
> 1. 5.40.2 (compatibility target — recommended)
> 2. 5.42.0 (development runtime)"

If the user does not reply, use the cpanfile requirement, which is the
compatibility target. Code that is specific to 5.42 (`:writer`, lexical
methods) breaks compatibility when the project targets 5.40.

## Version to Skill Mapping

| Version range | Skill | Notes |
|---|---|---|
| 5.44.x | `perl-development:writing-perl-5-44` | Named signature parameters, ref-alias `foreach` |
| 5.42.x | `perl-development:writing-perl-5-42` | `:writer`, lexical methods, `use utf8` required |
| 5.40.x | `perl-development:writing-perl-5-40` | Minimum reliable `feature 'class'` |
| 5.38.x | `perl-development:writing-perl-5-38` | `Feature::Compat::Class`, explicit builtins |
| 5.36.x | `perl-development:writing-perl-5-36` | Signatures stable, no native class |
| < 5.36 or CPAN dist | `perl-development:writing-perl-toolchain` | Broad compatibility 5.20+ |
| Unknown | Ask. Use `perl-development:writing-perl-5-44` as the default if the user confirms | |

## Return Value

This skill returns three pieces of information to the skill that called it:

1. **Version string**, for example `5.42.0`
2. **Detection source**, for example `.perl-version`, `pvm current`, or `use VERSION scan`
3. **Recommended skill name**, for example `perl-development:writing-perl-5-42`
