# Contributing to perl-development

## What This Is

A Claude Code plugin providing agentic Perl development skills — version-aware
code generation, testing, debugging, dependency management, static analysis,
and regression testing across Perl's production version matrix.

## Project Structure

```
.claude-plugin/
  plugin.json           plugin metadata
skills/
  setup/                project scaffolding and toolchain selection
  detect-version/       active Perl version detection
  require-toolchain/    shared dependency gate for runtime skills
  using-pvm/            PVM backend: install procedure + capability map
  using-custom/         manual capability table for non-PVM setups
  writing-perl-5.44/    modern Perl 5.44 code generation
  writing-perl-5.42/    Perl 5.42 code generation
  writing-perl-5.40/    Perl 5.40 code generation
  writing-perl-5.38/    Perl 5.38 code generation
  writing-perl-5.36/    Perl 5.36 code generation
  writing-perl-toolchain/  CPAN/toolchain code targeting 5.20+
  testing-perl/         Test2::V0 testing patterns
  testing-mojolicious/  Mojolicious-specific testing (Test::Mojo, Test2::MojoX)
  debugging-perl/       systematic debugging with PSC and toolchain
  managing-perl-deps/   CPAN dependency management via cpanfile
  reviewing-perl/       perlcritic, perltidy, static analysis
  regression-testing/   version matrix testing via PVM binary cache
commands/
  setup.md              → perl:setup
  write-perl.md         → perl:detect-version + appropriate write skill
  test-perl.md          → perl:test
  test-mojolicious.md   → perl:test-mojolicious
  debug-perl.md         → perl:debug
  manage-deps.md        → perl:manage-deps
  review-perl.md        → perl:review
  regression-test.md    → perl:regression-test
```

## Developing Skills

Each skill is a markdown file in `skills/<name>/<name>.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: One-line description of what the skill does
---
```

Skills follow these conventions:

- **Self-announcing:** Each skill prints "I'm using the perl:<name> skill..." at invocation
- **Prerequisites:** Runtime skills include `perl:require-toolchain` to verify a backend is configured
- **Version-aware:** Writing skills are version-specific; the `write-perl.md` command handles dispatch

## Simplified Technical English

Every file under `skills/`, and `commands/write-perl.md`, is written in
Simplified Technical English (ASD-STE100). An agent reads a skill as
instructions, and STE was made for instructions that a reader must follow
exactly. The rules are those of
[crochet](https://github.com/perigrin/crochet/blob/pu/docs/contributing/coding-conventions.md#simplified-technical-english).

Apply these rules to the prose:

- Write one instruction in each sentence. Use the imperative for an
  instruction: "Run the tests", not "The tests should be run". Do not use it
  for a description.
- Keep a recommendation a recommendation. Where the text says "should", do not
  make it "must", and do not turn an example into a required list.
- Keep a procedural sentence to 20 words or fewer, and a descriptive sentence
  to 25 words or fewer.
- Use the active voice. Use the simple tenses: present, past and future.
- Give each paragraph one topic, in six sentences or fewer.
- Use a numbered list for steps that occur in sequence.
- Use one word for one meaning. When perl or PVM has a name for a thing, always
  use that name.
- Keep the articles ("a", "the").
- Put a warning before the step it applies to, as a separate sentence that
  starts with **Warning** or **Caution**.

These do not change:

- Commands, code spans and fenced blocks. An agent uses them as written.
- Headings. Other files can refer to them.
- The questions and messages in block quotes. The user sees that text.
- Frontmatter keys other than `description`.

A rewrite must not change what a skill tells an agent to do. When a sentence
cannot be made STE without a loss of meaning, keep the meaning. Nothing checks
STE mechanically, so read for it in review.

## Testing Skills

Skills are tested by invoking them against the four validation repositories:

| Repo | Perl version | Key stress |
|------|-------------|------------|
| Chalk (bootstrap branch) | 5.42 | class syntax, XS target |
| Iterum | 5.40 | Feature::Compat::Class, terminal UI |
| Blawd | older Perl | legacy Dist::Zilla, sparse history |
| Registry (Tamarou/Registry) | 5.40+ | Mojolicious, HTMX, PostgreSQL |

## Adding a New Toolchain Backend

See the plugin PRD's "Community Contribution Path" section. The key steps:

1. Create `skills/using-<backend>/using-<backend>.md` with install procedure and capability table
2. Update `perl:setup` to offer it as an option
3. Update `perl:require-toolchain` to recognize `<!-- Backend: <backend> -->`

## License

Artistic License 2.0
