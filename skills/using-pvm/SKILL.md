---
name: using-pvm
description: How to install PVM and how to run perl, tests and modules with it. PVM is the reference Perl toolchain backend. Use before you run perl, prove, or a CPAN tool in a project that uses PVM
---

# perl-development:using-pvm

PVM is the reference Perl toolchain backend. This skill tells you how to install
PVM and how to use it. All other skills that must run Perl include this skill.

The commands here were run on PVM 1.0.0-rc78.

## Installation

### Step 1: Look for PVM

```bash
command pvm version
```

If this prints a version, PVM is installed. Go to "Run perl".

### Step 2: Confirm with user

> "PVM is not installed. I'll run its installer from https://pvm.tools, which
> puts `pvm`, `pvx`, `pm` and `psc` in `~/.local/bin/`. Install now?"

Do not continue until the user confirms.

### Step 3: Install

```bash
curl -fsSL https://pvm.tools/install.sh | sh
```

The installer supports Linux (amd64, arm64) and macOS (arm64). It stops with a
message on other systems. To use a different directory, set `PVM_INSTALL_DIR`.

### Step 4: Verify

```bash
export PATH="$HOME/.local/bin:$PATH"
command pvm version
psc --version
```

The two commands must succeed. If a command fails, report the specific error.
Do not continue without a report.

If `~/.local/bin` is not in the user's PATH, tell the user to add it to their
shell profile. Do not edit the profile without permission.

## Run perl

**Warning:** Write `command pvm`, not `pvm`. PVM's shell integration defines a
function with the name `pvm`. That function can fail in the shell of an agent
with "permission denied".

Find the perl of the project, and run that perl by its path. Do this at the
start of each shell command, because an agent's shell does not keep variables:

```bash
PERL=$(command pvm perl resolve 2>/dev/null | sed -n 's/.*Path: //p')
export PERL5LIB="$PWD/local/lib/perl5" PATH="$PWD/local/bin:$PATH"
```

`PERL` is the perl that `.perl-version` names. `local/` is where PVM installs the
modules of a project. Then use these commands:

```bash
"$PERL" -S prove -lr t/              # All tests
"$PERL" -S prove -lv t/some.t        # One test, verbose
"$PERL" -Ilib bin/script.pl          # A script
"$PERL" -Ilib -wc lib/My/Module.pm   # A syntax check
"$PERL" -S perltidy -b lib/My/Module.pm
```

`-S` finds the program in the PATH and runs it with this perl. Do not run
`prove`, `perltidy` or `perlcritic` directly. Their `#!` line can name another
perl, or a perl that is not there.

### A specific version

```bash
version=5.42.0
PERL=$(command pvm perl resolve "$version" 2>/dev/null | sed -n 's/.*Path: //p')
[ -n "$PERL" ] && [ "$("$PERL" -e 'printf "%vd", $^V')" = "$version" ] || echo "$version is not installed"
```

**Warning:** Always do this check. If the version is not installed, `resolve` can
give the path of a different perl and report no error.

## Capability Map

| Capability | Command |
|---|---|
| Install Perl version | `command pvm install <version>` |
| Install latest stable Perl | `command pvm install latest` |
| Available (upstream) versions | `command pvm available` |
| Installed versions | `command pvm versions` |
| Current version | `command pvm current` |
| Switch Perl version | Write the version to `.perl-version` |
| Path of the perl | `command pvm perl resolve [version]`, on the line `Path:` |
| Install CPAN module | `command pvm module install --notest <Module>` |
| Install from cpanfile | `command pvm module install --notest` |
| Is a module installed | `"$PERL" -M<Module> -e1` |
| Run a script | `"$PERL" -Ilib <script>` |
| Run all tests | `"$PERL" -S prove -lr t/`, or `command pvm test` |
| Check types | `psc check -I lib -I local/lib/perl5 lib/` |
| Parse source / AST | `psc parse --format sexpr <file>` |
| List the modules a file uses | `psc analyze lib/` |
| Regression matrix | See `perl-development:regression-testing` |

`command pvm install` downloads a compiled perl when there is one for the
platform. If there is none, it builds from source, which can take many minutes.
To prevent a build, add `--binary-only`.

## Commands that do not do what they seem to do

- **`pvx prove`, `pvx perl`, `pvx -w`:** These fail with "Unknown shorthand flag".
  With `pvx -- prove -lr t/`, the command runs, but possibly with the system perl
  and without the modules of the project.
- **`pvm test t/some.t`:** The argument is a pattern for a file name in `t/`, not
  a path. This command prints "No tests found" and exits with 0, as if the tests
  passed. Use `prove` for one file.
- **`PVM_PERL_VERSION=<version> pvm test`:** `pvm test` ignores this variable.
- **`pvm module list`:** It can fail, or not list modules that are installed. To
  find out if a module is installed, load it.

## Limits of PVM 1.0.0-rc78 and earlier

- **The versions in cpanfile are ignored.** PVM installs the latest release of
  each module.
- **`requires 'perl'` in cpanfile makes `pvm module install` report a failure.**
  PVM installs the other modules. If "perl" is the only failure, continue, and
  load each module to make sure.
- **`pvm module sync` writes a `cpanfile.snapshot` that is not true.** Its versions
  are not the installed versions. Do not commit it, and do not install from it.
