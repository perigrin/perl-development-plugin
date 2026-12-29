---
name: regression-testing
description: Run tests against a matrix of Perl versions using PVM's binary cache — named matrices, version justifications, failure triage. Use when testing across multiple Perl versions for compatibility
---

I'm using the perl-development:regression-testing skill to test across Perl versions.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

This skill requires PVM. PVM downloads a compiled perl in seconds when there is one
for the platform. If there is none, it compiles that version from source, which can
take 30-60 minutes. PVM 1.0.0-rc78 has compiled perls for 5.44.0, 5.42.0, 5.40.2 and
5.38.0 on Linux (amd64) and macOS (arm64).

Before you install a matrix, find out which versions need a build. Tell the user
how many there are, and ask if you should continue.

## Named Matrices

| Matrix | Versions | Justification |
|---|---|---|
| `pvm-legacy` | 5.26, 5.32 | RHEL 8 (until 2029), RHEL 9 / AL2023 (until 2032) |
| `pvm-stable` | 5.34, 5.36, 5.38, 5.40 | Ubuntu 22.04, Debian 12, Ubuntu 24.04, RHEL 10, Debian 13 |
| `pvm-current` | 5.42, 5.44 | Upstream maintained |
| `pvm-modern` | 5.32-5.44 | Broad compatibility excluding RHEL 8 |
| `pvm-full` | 5.26-5.44 (all 8) | Maximum production coverage |
| `pvm-toolchain` | all 8 | CPAN distribution releases |

These names are for you and the user. They are not a feature of PVM.

## Version Justifications

| Version | Platform | Supported until |
|---|---|---|
| 5.26 | RHEL 8 (AlmaLinux / Rocky) | 2029 full / 2032 ELS |
| 5.32 | RHEL 9, Amazon Linux 2023, Debian 11 | 2032 / 2029 / Aug 2026 |
| 5.34 | Ubuntu 22.04, macOS system Perl | 2027 std / 2032 ESM |
| 5.36 | Debian 12 Bookworm | June 2028 |
| 5.38 | Ubuntu 24.04, Alpine 3.20, WSL default | 2029 std / 2036 ESM |
| 5.40 | RHEL 10, Debian 13, Docker maintained | ~2035 |
| 5.42 | Docker, Alpine 3.23, Lambda layers | Upstream maintained |
| 5.44 | Upstream release of 2026 | Upstream current |

The matrices do not include 5.28 and 5.30. No major distribution supplies them in
active support.

## Workflow

Install each version of the matrix:

```bash
for version in 5.40.2 5.42.0 5.44.0; do command pvm install "$version"; done
```

Then run the tests with each version:

```bash
for version in 5.40.2 5.42.0 5.44.0; do
    PERL=$(command pvm perl resolve "$version" 2>/dev/null | sed -n 's/.*Path: //p')
    if [ -z "$PERL" ] || [ "$("$PERL" -e 'printf "%vd", $^V')" != "$version" ]; then
        echo "$version: not installed"
        continue
    fi
    lib="$PWD/local-$version"
    PVM_PERL_VERSION=$version command pvm module install --notest --install-dir "$lib" >"$lib.log" 2>&1 ||
        echo "$version: some modules did not install, see $lib.log"
    if PERL5LIB="$lib/lib/perl5" "$PERL" -S prove -lr t/ >"$lib.out" 2>&1; then
        echo "$version: PASS"
    else
        echo "$version: FAIL, see $lib.out"
    fi
done
```

- **Each version has its own `local-<version>/` directory.** A compiled module works
  only with the perl that it was built for.
- **The script compares the version before it runs the tests.** PVM can give a
  different perl for a version that is not installed.
- **Do not use `PVM_PERL_VERSION=<version> pvx prove`.** It does not run the tests with
  that version.

Add `local-*` to `.gitignore`. "Not installed" is not a pass. Report it to the user.

## Failure Triage

1. **Isolate:** Run the test that failed alone, with the `PERL` and `PERL5LIB` of that
   version: `"$PERL" -S prove -lv t/failing.t`
2. **Check the syntax:** `"$PERL" -Ilib -wc lib/Affected.pm`
3. **Classify:**
   - **Syntax incompatibility:** The feature is not available in that version.
   - **Missing module:** The module is not in core (`corelist <Module>`).
   - **Logic failure:** This is an actual bug, and does not depend on the version.
