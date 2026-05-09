# name-forge

A 4-phase naming engine for developer tools and products, packaged as a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills).

It generates names that are **non-obvious** and **not already taken** by running four naming strategies in parallel, checking every candidate against GitHub, npm, PyPI, and the open web, then scoring the survivors on memorability, typeability, pronounceability, distinctiveness, and domain potential.

The thesis: in 2026, names that describe the product (Beacon, Patrol, Spark, Steward, Guard) are always already taken. Names that work tend to **mean nothing until the product gives them meaning**, like Vercel, Deno, Bun, Turso, Drizzle, Astro, Hono.

## How it works

```
┌───────────────────────────────────────────────┐
│  Phase 1 — Seed generation (parallel)         │
│  ─────────────────────────────────            │
│  4 sub-agents, one per strategy:              │
│    • Linguistic Roots                         │
│    • Phonetic Invention                       │
│    • Metaphor Mining                          │
│    • Remix                                    │
│  Output: ~72 raw candidates                   │
└───────────────────────────────────────────────┘
                   │
                   ▼
┌───────────────────────────────────────────────┐
│  Phase 2 — Collision detection                │
│  ─────────────────────────────                │
│  Single sub-agent checks each name against    │
│  GitHub, npm, PyPI, crates.io, web brands.    │
│  Buckets: CLEAR / SOFT / HARD                 │
│  Only CLEAR + SOFT survive                    │
└───────────────────────────────────────────────┘
                   │
                   ▼
┌───────────────────────────────────────────────┐
│  Phase 3 — Scoring                            │
│  ─────────────                                │
│  Each survivor scored 1-10 on:                │
│    • Memorability                             │
│    • Typeability (CLI command)                │
│    • Pronounceability (EN + PT-BR)            │
│    • Distinctiveness                          │
│    • Domain potential                         │
└───────────────────────────────────────────────┘
                   │
                   ▼
┌───────────────────────────────────────────────┐
│  Phase 4 — Presentation                       │
│  ──────────────────────                       │
│  Top 10 ranked, with deep dive on top 3:      │
│    • Pronunciation guide                      │
│    • Semantic connection                      │
│    • Suggested tagline                        │
│    • Sample CLI invocations                   │
└───────────────────────────────────────────────┘
```

## Install

Clone or symlink into your Claude Code skills directory:

```bash
git clone https://github.com/andreahlert/skillcenter-name-forge.git \
  ~/.claude/skills/name-forge

# Or, if you want to keep the source tree elsewhere:
ln -s /path/to/skillcenter-name-forge ~/.claude/skills/name-forge
```

The skill ships three sub-agents under `agents/`. To make them resolvable as `subagent_type`, symlink them into `~/.claude/agents/`:

```bash
mkdir -p ~/.claude/agents
ln -s ~/.claude/skills/name-forge/agents/name-seed.md ~/.claude/agents/
ln -s ~/.claude/skills/name-forge/agents/collision-checker.md ~/.claude/agents/
ln -s ~/.claude/skills/name-forge/agents/name-scorer.md ~/.claude/agents/
```

## Usage

In Claude Code:

```
/name-forge <product description, audience, constraints>
```

The skill takes free-form input. The more detail you provide, the better the seed phase performs.

### Example

```
/name-forge An agent-assisted maintainership framework for Apache projects.
Triage of issues and PRs, agent-authored fixes with human review,
mentoring of new contributors, narrowly-scoped auto-merge.
Audience: Apache committers and OSS maintainers.
Preferences: 3 to 8 chars, CLI-friendly, English + Portuguese-friendly,
at least 3 candidates rooted in Romance languages.
```

A full worked example, generated for `apache/airflow-steward`, lives in [examples/airflow-steward.md](examples/airflow-steward.md).

## Repository layout

```
.
├── SKILL.md                  # Entry point loaded by Claude Code
├── agents/
│   ├── name-seed.md          # Seed generator (Phase 1)
│   ├── collision-checker.md  # Conflict detector (Phase 2)
│   └── name-scorer.md        # Scorer (Phase 3)
├── examples/
│   └── airflow-steward.md    # Worked example
├── LICENSE
└── README.md
```

## License

Apache License 2.0. See [LICENSE](LICENSE).
