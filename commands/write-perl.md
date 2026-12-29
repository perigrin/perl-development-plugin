---
name: write-perl
description: Write Perl code with automatic version detection and skill dispatch — the primary code generation entry point
---

# perl-development:write-perl

This command is the primary entry point to write Perl code. It detects the
active Perl version and dispatches to the writing skill for that version.

## Process

1. Invoke `perl-development:require-toolchain` to make sure that a backend is configured.
2. Invoke `perl-development:detect-version` to find the target Perl version.
3. Dispatch to the recommended writing skill:

| Detected version | Skill |
|---|---|
| 5.44.x | `perl-development:writing-perl-5-44` |
| 5.42.x | `perl-development:writing-perl-5-42` |
| 5.40.x | `perl-development:writing-perl-5-40` |
| 5.38.x | `perl-development:writing-perl-5-38` |
| 5.36.x | `perl-development:writing-perl-5-36` |
| < 5.36 or CPAN dist | `perl-development:writing-perl-toolchain` |

4. Obey the conventions of that skill for all code that you write in this
   session.

If `perl-development:detect-version` returns "unknown" and the user confirms a version,
dispatch to the skill for that version. If the user does not want to specify a
version, use `perl-development:writing-perl-5-44`, the highest available.
