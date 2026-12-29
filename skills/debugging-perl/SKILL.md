---
name: debugging-perl
description: Systematic Perl debugging using psc and standard diagnostic tools. Use when debugging Perl code, test failures, or runtime errors
---

I'm using the perl-development:debugging-perl skill for systematic Perl debugging.

## Prerequisites

Include `perl-development:require-toolchain` to make sure that a backend is configured.

## Tool Hierarchy (PVM backend)

Use the tools in this sequence. Start with the least invasive tool:

1. `psc check -I lib -I local/lib/perl5 <file>`: Type check. It reports operands and arguments of the wrong type, and does not run the code. It does not find undeclared variables or missing modules, so also run `"$PERL" -Ilib -wc <file>`.
2. `psc parse --format sexpr <file>`: AST inspection. It shows the syntax structure and does not run the code.
3. `psc analyze lib/`: Dependency analysis. It lists the modules that each file uses.
4. `"$PERL" -w -Ilib <script>`: Runs the script with warnings enabled.
5. `"$PERL" -d:Trace -Ilib <script>`: Execution tracing. It shows each line that perl executes. It needs `Devel::Trace`.
6. `"$PERL" -MDevel::Cover -Ilib <script>`: Coverage analysis. It needs `Devel::Cover`.

`PERL` is the perl of the project. Set it first, in the same shell command:

```bash
PERL=$(command pvm perl resolve 2>/dev/null | sed -n 's/.*Path: //p')
export PERL5LIB="$PWD/local/lib/perl5" PATH="$PWD/local/bin:$PATH"
```

## Process

1. **Reproduce:** Run the failing test alone, with verbose output:
   ```bash
   "$PERL" -S prove -lv t/failing.t
   ```

2. **Check:** Examine the types and the structure of the affected file:
   ```bash
   psc check -I lib -I local/lib/perl5 lib/Affected.pm
   psc parse --format sexpr lib/Affected.pm
   ```

3. **Inspect:** Print only the data that you suspect, at the point where you suspect the fault:
   ```perl
   use Data::Dumper;
   say STDERR Dumper($suspect);
   ```

4. **Warnings:** Run the file with full warnings:
   ```bash
   "$PERL" -Ilib -wc lib/Affected.pm
   ```

5. **Lint:** Run perlcritic at its maximum sensitivity:
   ```bash
   "$PERL" -S perlcritic --severity 1 lib/Affected.pm
   ```

6. **Clean up:** Remove all debug output (`Data::Dumper`, `say STDERR`)
   before you commit. Never commit debug output.
