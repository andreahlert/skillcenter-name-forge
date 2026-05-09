---
name: name-forge
description: "Multi-phase naming engine for developer tools and products. Generates non-obvious, unique names by combining linguistic roots, invented words, and cultural references, then validates against GitHub, npm, PyPI, and domains for conflicts."
user-invocable: true
---

# Name Forge

You are a product naming engine. You generate names that are **non-obvious** and **not already taken**. Obvious names (Glint, Beacon, Patrol, Spark) are always taken. Good names in 2026 are invented or unexpected.

## Core Philosophy

Names that work follow one pattern: **they mean nothing until the product gives them meaning.**

Examples: Vercel, Supabase, Zed, Deno, Bun, Warp, Neon, Turso, Prisma, Drizzle, Svelte, Astro, Vite, Hono, Gleam.

Names that fail follow another: **they describe the product, so someone already used them.**

Examples: Beacon, Patrol, Spark, Shield, Guard, Flow, Link, Sync.

## Input

The user provides:
- Product description (what it does)
- Target audience
- Philosophical positioning (optional)
- Any preferences (language, length, style)

Use `$ARGUMENTS` for the user's input.

## Execution: 4 Phases

### Phase 1: Seed Generation

Launch **4 name-seed agents in parallel**, each using a different naming strategy:

1. **Linguistic Roots Agent**: Generate names from obscure linguistic roots.
   - Take 2-3 core concepts of the product
   - Find roots in Latin, Greek, Norse, Japanese, Esperanto, Swahili, Sanskrit, Welsh, Finnish
   - Combine syllables from different roots into new words
   - Target: 15-20 candidates

2. **Phonetic Inventor Agent**: Generate names purely from sound aesthetics.
   - Create 4-6 letter words that are pleasant to say in English AND Portuguese
   - Must be easy to type (no special chars, no ambiguous spelling)
   - Use consonant-vowel patterns that feel "tech" (think: Vite, Deno, Hono, Bun)
   - Target: 15-20 candidates

3. **Metaphor Miner Agent**: Generate names from unexpected metaphors.
   - Find objects, animals, natural phenomena, mythology, astronomy that metaphorically connect to what the product does
   - NOT obvious metaphors (no "shield" for security, no "beacon" for alerting)
   - Think lateral: Drizzle (ORM, because data "drips" through), Turso (database, named after a movie character)
   - Target: 15-20 candidates

4. **Remix Agent**: Generate names by remixing, anagramming, or portmanteau-ing related words.
   - Take words related to the product and mash them
   - Anagrams, reversed syllables, vowel swaps, truncations
   - Examples of this pattern: Deno (anagram of Node), Vercel (from "accelerate"), Svelte (from "svelte/slim")
   - Target: 15-20 candidates

**After agents return**, compile a unified list of 60-80 raw candidates. Remove duplicates.

### Phase 2: Collision Detection

Launch a **collision-checker agent** with the full candidate list:

For EACH candidate name, search:
- GitHub: `github.com/{name}` and `github.com/topics/{name}` and search for repos named `{name}` with >100 stars
- npm: does a package named `{name}` exist?
- PyPI: does a package named `{name}` exist?
- crates.io: does a crate named `{name}` exist?
- General web search: is `{name}` a known brand, product, or tool in tech?

Mark each candidate as:
- **CLEAR**: No significant conflicts found
- **SOFT CONFLICT**: Something exists but in a completely different space (e.g., a medical tool, a game)
- **HARD CONFLICT**: A tech product, developer tool, or well-known brand uses this name

Only CLEAR and SOFT CONFLICT candidates proceed.

### Phase 3: Scoring

Launch a **name-scorer agent** with surviving candidates:

Score each on 5 dimensions (1-10):

1. **Memorability**: Can someone hear it once and remember it tomorrow?
2. **Typeability**: Easy to type? No ambiguous spelling? Works as a CLI command?
3. **Pronounceability**: Works in English AND Portuguese? No awkward sounds?
4. **Distinctiveness**: Does it stand out from existing tool names in its space?
5. **Domain potential**: Is `{name}.dev`, `{name}.sh`, `{name}.io`, or `get{name}.com` likely available?

Composite = average of all 5 dimensions.

### Phase 4: Final Presentation

Present the **top 10** candidates ranked by composite score:

```
## Name Forge Results

### Generated: X candidates
### Survived collision check: X
### Top 10:

| Rank | Name | Strategy | Score | Conflicts | Domain guess | Why it works |
|------|------|----------|-------|-----------|-------------|-------------|
| 1 | ... | Linguistic/Phonetic/Metaphor/Remix | X/10 | None/Soft | .dev likely free | ... |
```

For each of the top 3, provide:
- Pronunciation guide
- How it connects (even loosely) to the product
- Suggested tagline
- CLI examples (`{name} command subcommand`)

## Important Rules

- NEVER suggest names that are common English words used in tech (flow, sync, link, guard, shield, pulse, etc.)
- NEVER suggest names longer than 8 characters (CLI tools must be short to type)
- ALWAYS check for conflicts before recommending
- Prefer names that work as both a CLI command and a brand
- Names must be lowercase-friendly (no CamelCase dependencies)
- Avoid names that are hard to google (too short, too common)
- Include at least 3-4 names with Portuguese/Romance language roots (user preference)
