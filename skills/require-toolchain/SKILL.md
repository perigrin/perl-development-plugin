---
name: require-toolchain
description: Shared dependency gate. Makes sure that a Perl toolchain is configured before other skills continue. Users do not invoke it directly.
---

# perl-development:require-toolchain

Make sure that a Perl toolchain is configured for the current project. All
skills that must run Perl include this skill. Users do not invoke it directly.

## Process

1. Read the project's CLAUDE.md. Look in the current directory and in its
   ancestor directories.

2. Search for a `<!-- Backend: ... -->` HTML comment. `perl-development:setup` writes this
   comment, and a machine can read it.

3. **If you find it**, include the related backend skill:

   | Backend value | Skill to include |
   |---|---|
   | `pvm` | `perl-development:using-pvm` |
   | `custom` | `perl-development:using-custom` |
   | `plenv` | `perl-development:using-plenv` (not in v0.1: suggest PVM or custom) |
   | `perlbrew` | `perl-development:using-perlbrew` (not in v0.1: suggest PVM or custom) |

4. **If you do not find it**, stop and report:

   > "No Perl toolchain is configured for this project.
   > Run `perl-development:setup` to configure one."
   >
   > Do not proceed.

## Notes

- The `<!-- Backend: ... -->` comment is the only detection mechanism. Do not
  try to detect a toolchain automatically. That is the task of `perl-development:setup`.
- If you do not recognize the backend value, report that value. Suggest that
  the user run `perl-development:setup` to configure the project again.
- This skill never installs anything. It only reads the configuration and
  includes the correct backend skill.
