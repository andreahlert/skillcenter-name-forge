# Name Forge Report — `apache/airflow-steward`

**Date**: 2026-05-09
**Subject**: Candidate names for the Apache maintainership-agent framework currently published as `apache/airflow-steward`.
**Method**: `name-forge`, a 4-phase naming pipeline (seed generation → collision detection → scoring → presentation).

---

## 1. What is `name-forge`?

`name-forge` is a multi-agent naming engine for developer tools and products. It exists because the obvious names — Beacon, Patrol, Spark, Steward, Guard — are always already taken. The engine biases toward names that **mean nothing until the product gives them meaning** (Vercel, Deno, Bun, Turso, Drizzle, Astro, Hono).

It runs four phases. Each phase is a separate sub-agent (or set of parallel sub-agents) with a narrowly-scoped prompt.

### Phase 1 — Seed generation (parallel)

Four sub-agents run at the same time, each with a different naming strategy:

1. **Linguistic Roots**: combines syllables from Latin, Greek, Norse, Japanese, Sanskrit, Welsh, Finnish, Portuguese, etc., into invented words.
2. **Phonetic Invention**: builds 3 to 8-character words from sound patterns common in successful tech names (CVCV, CVCCV, CVC).
3. **Metaphor Mining**: pulls names from indirect domains (typography, cartography, astronomy, mythology, old trades) that don't obviously map to the product.
4. **Remix**: anagrams, truncations, vowel swaps, and portmanteaus of words related to the product.

Output: ~72 raw candidates.

### Phase 2 — Collision detection

A single sub-agent checks every candidate against:

- GitHub repos and topics
- npm, PyPI, crates.io
- General web presence (brands, products, trademarks)

Candidates are bucketed `CLEAR` / `SOFT CONFLICT` / `HARD CONFLICT`. Only `CLEAR` and `SOFT` survive.

### Phase 3 — Scoring

A scorer sub-agent grades surviving candidates on five dimensions, 1 to 10:

- **Memorability**
- **Typeability** (works as a CLI command)
- **Pronounceability** (English AND Portuguese)
- **Distinctiveness** (against existing tooling in the space)
- **Domain potential** (`.dev`, `.sh`, `.io` likely free)

Composite = average of the five.

### Phase 4 — Presentation

The pipeline returns the top 10 ranked candidates plus a deeper write-up of the top 3 (pronunciation, semantic connection, suggested tagline, sample CLI invocations).

---

## 2. Input for this run

The product is `apache/airflow-steward`, described in its repository as:

> Agent-assisted maintainership framework for Apache projects — triage (Mode A) and agent-authored fixes with human review (Mode C); mentoring (Mode B) and narrowly-scoped auto-merge (Mode D) on the roadmap.

Core concepts mined: maintainership, custodianship, triage, judgment, mentoring, delegation under review, careful pace, watchful caretaker, vouching/trust.

Audience: Apache committers, maintainers of large OSS projects.

Constraint set: 3 to 8 characters, CLI-friendly, lowercase, pronounceable in English and Portuguese, with at least 3 to 4 candidates rooted in Romance languages.

---

## 3. Pipeline output

| Phase | Count |
|-------|-------|
| Raw candidates generated | 72 |
| Survived collision check | 48 |
| Final top 10 | 10 |

### Notable HARD CONFLICTS removed

| Name | Reason |
|------|--------|
| `custos` | Collides with [Apache Airavata Custos](https://github.com/apache/airavata-custos), a sibling Apache project. |
| `vigil` | Collides with [valeriansaliou/vigil](https://github.com/valeriansaliou/vigil) status-page tool. |
| `tutor` | Collides with [Open edX Tutor](https://github.com/overhangio/tutor). |
| `arbiter` | Multiple dev-tool uses (LLM eval, Kubernetes scheduler, Rust agent framework). |
| `caret` | Collides with [Caret](https://caret.io), a markdown editor. |
| `stadia` | Strong residual brand recall from Google Stadia. |
| `lavra` | Already a [Claude Code plugin](https://github.com/roberto-mello/lavra). |
| `curat` | Already an [npm AI-context tool](https://www.npmjs.com/package/curat). |
| `regen` | Common in finance and crypto; npm package exists. |
| `mentro` | Collides with [Mentro-Org](https://github.com/Mentro-Org). |
| `vigora` | Pharmaceutical brand (sildenafil). Embarrassing for a dev tool. |

---

## 4. Top 10 candidates

| Rank | Name | Strategy | Score | Conflicts | Domain guess | Why it works |
|------|------|----------|-------|-----------|--------------|--------------|
| 1 | **truvo** | Phonetic | 8.8 | None | `.dev` / `.sh` likely free | 5 chars, abstract, no semantic baggage, clean as a CLI command. |
| 2 | **nuvel** | Phonetic | 8.8 | None | `.dev` likely free | Soft sound, faint echo of "novel" and Portuguese "nuvem" (cloud), reads well in both languages. |
| 3 | **zarev** | Phonetic | 8.8 | None | `.dev` / `.sh` likely free | Distinctive, codename-feel, faint resonance with "regent". |
| 4 | **vouchi** | Linguistic | 8.6 | None | `.dev` likely free | Semantic fit: "vouch" aligns with human-review and trust delegation. |
| 5 | **alkai** | Remix (alcaide) | 8.6 | None | `.dev` / `.sh` likely free | Romance root disguised; exotic, short, CLI-friendly. |
| 6 | **talvo** | Phonetic | 8.6 | Soft (a personal GH user only) | `.dev` likely free | Neutral, brief, Vercel-shape silhouette. |
| 7 | **arven** | Linguistic | 8.6 | Soft (PyPI placeholder, no product) | `.dev` uncertain | Soft sound, faint Tolkien echo that resonates with hacker-developer audiences. |
| 8 | **olvo** | Phonetic | 8.6 | None | `.dev` / `.sh` likely free | 4 characters, abstract, very high domain registrability. |
| 9 | **brimo** | Phonetic | 8.6 | None | `.dev` likely free | Percussive, memorable, very low collision surface. |
| 10 | **zelan** | Remix (zelador) | 8.6 | None | `.dev` likely free | Pure Portuguese root: `zelar` is the verb a steward performs. |

Tied at #10 with `kuram` (Sanskrit *kṛ* + Latin *cura*) and `curim` (Latin *cura* + Portuguese suffix). `zelan` was selected for the strongest direct semantic fit.

---

## 5. Deep dive on the top 3

### 1. `truvo`

**Pronunciation**: TROO-voh (EN), TRU-vu (PT-BR). Clean syllables, no ambiguity.
**Connection**: faintly echoes "trove" (a curated collection) and "truth" (judgment). The meaning is empty enough that the product gets to fill it.
**Tagline candidate**: "the maintainer's trove."
**Sample CLI**:
```
truvo triage --repo airflow
truvo review #1234
truvo merge --mode D --scope tests/
```

### 2. `nuvel`

**Pronunciation**: NOO-vel (EN), NU-vél (PT-BR). Liquid close.
**Connection**: faint echo of "novel" (renewal) and the Portuguese "nuvem" (cloud). A steward tending the cloud of PRs and issues.
**Tagline candidate**: "tend the cloud of code."
**Sample CLI**:
```
nuvel triage --since 7d
nuvel fix --human-review
nuvel mentor --contributor @new-dev
```

### 3. `zarev`

**Pronunciation**: ZAH-rev (EN), ZÁ-rev (PT-BR). Z-onset is memorable, voiced close.
**Connection**: faint resonance with "czar / regent" without naming it directly. An agent that governs under human review, authority delegated.
**Tagline candidate**: "the agent regent."
**Sample CLI**:
```
zarev triage
zarev fix --auto-merge=narrow
zarev vouch @contributor
```

---

## 6. Recommendation

The Apache context wants a neutral, globally registrable name with no friction in either English or Portuguese. On those criteria:

- **`truvo`** optimizes neutrality and registrability. No collisions found. Reads cleanly as a CLI command and a brand. Default pick.
- **`vouchi`** has the strongest narrative fit. "Vouching" is exactly what an agent-assisted maintainership tool does — it attests, with a human in the loop, that a change is safe. If you want a name that tells the product's story, this is it.
- **`zelan`** is the pick if Romance-language identity matters. `zelar` is the verb a steward performs in Portuguese; the name is short, untaken, and semantically precise.

Trade-off, plainly: `truvo` (memorable, neutral, brandable) vs. `vouchi` (semantic narrative) vs. `zelan` (regional and precise). Without further input, the order of preference is `truvo` → `vouchi` → `zelan`.

---

## 7. How to reproduce this run

```
# In Claude Code, with name-forge skill installed:
/name-forge <product description and constraints>
```

Skill source: `/home/ahlert/Dev/skillcenter/name-forge/`. Sub-agents live under `agents/`. The pipeline is fully described in `SKILL.md` and runs without manual intervention once invoked.
