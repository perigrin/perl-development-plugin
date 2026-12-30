# perl-development

Agentic Perl development skills for Claude Code. Version-aware code
generation, Test2 testing, dependency management, static analysis, and
regression testing across the production version matrix.

PVM is the reference toolchain backend. Alternative backends (plenv,
perlbrew, custom) are a community contribution path.

## Installation

```
/plugin marketplace add perigrin/claude-plugins-marketplace
/plugin install perl-development
```

## Quick Start

```
/perl-development:setup  # Configure toolchain and Perl version
/perl-development:write-perl  # Write version-appropriate Perl code
/perl-development:test-perl  # Write and run Test2::V0 tests
/perl-development:review-perl  # Static analysis with perlcritic
```

## Skills

Claude Code puts the name of the plugin before each skill, as in
`perl-development:testing-perl`. It selects a skill from its description, or you
can use a command.

| Skill | Command | Purpose |
|---|---|---|
| `setup` | `/perl-development:setup` | Select backend, scaffold project |
| `using-pvm` | (injected by setup) | PVM install + capability map |
| `require-toolchain` | (internal) | Verify backend configured |
| `detect-version` | (internal) | Detect active Perl version |
| `writing-perl-5-44` | `/perl-development:write-perl` (dispatched) | Modern Perl 5.44 |
| `writing-perl-5-42` | `/perl-development:write-perl` (dispatched) | Modern Perl 5.42 |
| `writing-perl-5-40` | `/perl-development:write-perl` (dispatched) | Perl 5.40 |
| `writing-perl-5-38` | `/perl-development:write-perl` (dispatched) | Perl 5.38 |
| `writing-perl-5-36` | `/perl-development:write-perl` (dispatched) | Perl 5.36 |
| `writing-perl-toolchain` | `/perl-development:write-perl` (dispatched) | CPAN / toolchain 5.20+ |
| `writing-perl-traps` | (included) | What not to write, on every version |
| `testing-perl` | `/perl-development:test-perl` | Test2::V0, prove, real-data testing |
| `testing-mojolicious` | `/perl-development:test-mojolicious` | Test::Mojo |
| `debugging-perl` | `/perl-development:debug-perl` | Source analysis, debugging |
| `managing-perl-deps` | `/perl-development:manage-deps` | Module install, cpanfile |
| `reviewing-perl` | `/perl-development:review-perl` | perlcritic, perltidy |
| `regression-testing` | `/perl-development:regression-test` | Matrix testing via binary cache |
| `using-nytprof` | (selected by description) | Find slow code with Devel::NYTProf |

## Community Contribution Path

To add a new toolchain backend (e.g. plenv):

1. Create `skills/using-plenv/SKILL.md` with install procedure and
   capability table
2. Update `setup` to offer plenv as an option
3. Update `require-toolchain` to recognize `<!-- Backend: plenv -->`
4. Document any limitations clearly

The writing, testing, and review skills require no changes — they work
through the capability abstraction.

## License

Artistic License 2.0
