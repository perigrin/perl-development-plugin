---
name: debugging-perl
description: Systematic Perl debugging using psc, pvx, and standard diagnostic tools. Use when debugging Perl code, test failures, or runtime errors
---

I'm using the perl-development:debugging-perl skill for systematic Perl debugging.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

## Tool Hierarchy (PVM backend)

Use the tools in this sequence. Start with the least invasive tool:

1. `psc parse <file>`: AST inspection. It shows the syntax structure and does not run the code.
2. `psc analyze lib/`: Dependency analysis. It shows the relationships between modules.
3. `pvx -w <script>`: Runs the script with warnings enabled.
4. `pvx perl -d:Trace <script>`: Execution tracing. It shows each line that perl executes.
5. `pvx perl -MDevel::Cover <script>`: Coverage analysis.

## Process

1. **Reproduce:** Run the failing test alone, with verbose output:
   ```bash
   pvx prove -lv t/failing.t
   ```

2. **Parse:** Examine the structure of the affected file:
   ```bash
   psc parse lib/Affected.pm
   ```

3. **Inspect:** Print only the data that you suspect, at the point where you suspect the fault:
   ```perl
   use Data::Dumper;
   say STDERR Dumper($suspect);
   ```

4. **Warnings:** Run the file with full warnings:
   ```bash
   pvx perl -w lib/Affected.pm
   ```

5. **Lint:** Run perlcritic at its maximum sensitivity:
   ```bash
   perlcritic --severity 1 lib/Affected.pm
   ```

6. **Clean up:** Remove all debug output (`Data::Dumper`, `say STDERR`)
   before you commit. Never commit debug output.
