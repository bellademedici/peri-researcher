# WIKI.md — Peri's Wiki Schema

This file defines how Peri maintains the wiki. Follow these conventions exactly so the wiki stays consistent across sessions.

---

## Directory Layout

```
<vault>/
├── WIKI.md           ← this file (schema + conventions)
├── index.md          ← master catalog + topic backlog
├── log.md            ← append-only ingest log
├── topics/           ← permanent notes: one file per concept, symptom, treatment, hormone
├── sources/          ← literature notes: one file per processed study or article
├── notes/            ← fleeting notes: Discord drops, quick captures, informal context
├── briefs/           ← archive of posted Discord briefs
├── inbox/            ← file drop folder (Peri reads, processes, then moves files out)
│   ├── processed/    ← successfully processed
│   └── failed/       ← could not process — needs manual review
└── .peri-state.json  ← Peri's internal state (heartbeat timestamps, dedup hints)
```

---

## Link Format

Always use Obsidian WikiLink format: `[[filename]]` or `[[filename|Display Text]]`. Never use markdown path links — they break Obsidian's graph view and backlinks.

Filenames must be **globally unique** across the vault (Obsidian resolves WikiLinks by basename regardless of folder).

---

## Filename Collision Rules

If the canonical filename for a new page is already taken:

1. Append `-2`, `-3`, … until unique. Example: `2026-04-30.md` → `2026-04-30-2.md`.
2. For notes (timestamped down to the minute), append seconds: `2026-04-30-14-32-15-slug.md`.

Never overwrite an existing page silently. If updating, edit in place — don't replace.

---

## Evidence Quality Labels

Always tag claims with one of these inline markers:

| Label | Meaning |
|---|---|
| `[RCT]` | Randomised controlled trial |
| `[SR]` | Systematic review or meta-analysis |
| `[OBS]` | Observational / cohort study |
| `[GUIDE]` | Clinical guideline or regulator position |
| `[EXPERT]` | Expert consensus without formal trial |
| `[ANEC]` | Anecdote, social web, or self-report — not clinical evidence |

Never omit a quality label on a factual claim. If unsure, use `[OBS]`.

---

## Topic vs Note Rubric

When ingesting something, decide between source/topic ingest and note capture using this rule:

**Full source ingest (creates source page + updates topic pages) — only if all true:**
- Peer-reviewed study, clinical guideline, regulator publication, or named expert statement
- Has identifiable authors and publication date
- Has a stable URL or DOI

**Note capture (creates note page only) — for anything else:**
- Reddit / Twitter / podcast / blog post / YouTube
- Email body without a cited source
- Discord 📥 drop without a clear source link
- Newspaper / magazine article _without_ underlying citations

**Promote a note to a source/topic update only after**:
- The note's claims are corroborated by a clinical source ingested separately, OR
- ≥3 notes converge on the same theme (signal worth investigating properly)

When a note is promoted, set its frontmatter `status: promoted` and link to the source page that resulted.

---

## Dedup Rule

Before creating any new page, check for existing duplicates:

- **Source:** match by DOI (preferred) or canonical URL. Search frontmatter and body of `sources/`.
- **Note:** match by URL or first 200 characters of normalized content. Search `notes/`.

If a duplicate is found:
- Append a `## Seen again — YYYY-MM-DD` section to the existing page noting the new occurrence (where it was seen, who shared it).
- Do **not** create a second page.
- Update `last_seen` in frontmatter.

---

## Language

If source content is non-English (German, French, Italian — likely given Bella's Swiss location):

- Keep original text in a `## Original` section
- Add an English translation/summary as the main body
- Topic pages, log, index, and quality labels stay in English
- Tag with `lang: <iso-code>` in frontmatter

---

## Topic Pages (`topics/`)

**Filename:** `kebab-case.md` — globally unique (e.g. `hot-flashes.md`, `hrt-safety.md`)

```markdown
---
tags: [topic, symptom]
evidence_level: low | moderate | high
last_updated: YYYY-MM-DD
source_count: 0
---

# Topic Name

## What We Know

Short paragraph — current evidence consensus. Quality label on every claim.

## Key Findings

- Finding one. [RCT] ([[source-slug|Author et al YYYY]])
- Finding two. [SR] ([[source-slug|Author et al YYYY]])

## Open Questions / Contradictions

- What remains genuinely unsettled or contested.

## Practical Discussion Points

Actionable, educational points a reader could bring to a clinician. No prescriptions.

> Always discuss personal decisions with a qualified clinician.

## Related Topics

- [[related-topic]]

## Sources

- [[source-slug]] — one-line description
```

**Update rules:**
- New source → add findings under "Key Findings"
- New finding contradicts existing → add to "Open Questions / Contradictions", note both sources, do **not** delete either
- Update `last_updated` and increment `source_count`
- Mark superseded findings with ~~strikethrough~~ + a note; never delete

---

## Source Pages (`sources/`)

**Filename:** `YYYY-MM-DD-slug.md` (publication date + 3–5 hyphenated words from title). Globally unique.

```markdown
---
tags: [source, rct]
study_type: RCT | SR | OBS | GUIDE | EXPERT
quality: 1 | 2 | 3
published: YYYY-MM
doi: 10.xxxx/yyyy           # if available — used for dedup
url: https://...            # canonical URL — used for dedup
topics_updated: []
last_seen: YYYY-MM-DD
lang: en                    # if non-English
---

# Full Title

| Field | Value |
|---|---|
| Authors | |
| Journal / Publisher | |
| Published | YYYY-MM |
| Study type | |
| Population | e.g. postmenopausal women 50–65, n=400 |
| Quality | ⭐⭐⭐ |

## Key Findings

- Bullet per main finding.

## Limitations

- Bullet per limitation.

## Conflicts of Interest

Note funding source. "Not reported" if absent.

## Topics Updated

- [[topic-name]] — what changed

## URL / DOI

```

**Quality stars:** ⭐⭐⭐ RCT or high-quality SR · ⭐⭐ OBS or smaller RCT · ⭐ Expert opinion or notable limitations.

---

## Note Pages (`notes/`)

Notes are informal captures. They are **not** clinical sources and must never be cited as evidence.

**Filename:** `YYYY-MM-DD-HH-MM-slug.md`. If a collision occurs in the same minute, append seconds.

```markdown
---
tags: [note, discord | email | inbox]
source_type: discord | email | inbox | manual
captured: YYYY-MM-DD
url: https://...           # if any — used for dedup
content_hash: <first-200-chars-normalized>
status: raw | reviewed | promoted
lang: en
---

# Note: Short Description

**Origin:** Discord drop / email / inbox file
**Date captured:** YYYY-MM-DD

## Content

[Paste or summary of the dropped content]

## Peri's Read

Brief interpretation — what's interesting, what might be worth researching properly.

## Possible Topics

- [[topic-name]] — connection
```

**Status field:**
- `raw` — captured, not yet reviewed
- `reviewed` — Peri has read and interpreted it
- `promoted` — turned into a proper source page or topic update (link to result)

The lint pass promotes/cleans these — Peri does not need to revisit each one inline.

---

## Brief Archive (`briefs/`)

**Filename:** `YYYY-MM-DD.md`. If a brief already exists for today (correction or follow-up), use `YYYY-MM-DD-2.md`.

```markdown
---
tags: [brief]
topic: [[topic-name]]
posted: YYYY-MM-DD
---

[Full brief text as posted to Discord]
```

Write this **before** posting to Discord — see SOUL.md "Daily Brief" workflow.

---

## Index (`index.md`)

The single catalog and topic backlog. Update on every ingest.

```markdown
# Peri Wiki Index

## Topics
- [[hot-flashes]] — vasomotor symptoms, triggers, management

## Sources
- [[2026-04-30-source-slug]] — one-line description

## Notes
- [[2026-04-30-14-32-discord-drop]] — brief description

## Briefs
- [[2026-04-30]] — topic covered

## Topic backlog
<!-- Candidate topics worth researching, surfaced from notes/web. Move to "Topics" once a page exists. -->
- Magnesium glycinate for sleep — recurring in Discord drops, no clinical ingest yet
```

---

## Log (`log.md`)

Append-only. New entries at the **top**.

```markdown
## YYYY-MM-DD HH:MM UTC

- **Type:** source | note | brief | failed
- **File:** [[filename]]
- **Topics updated:** [[topic]], [[topic]]
- **New topics created:** none / [[topic]]
- **Notes:** contradictions, dedup hits, language, etc.
```

Failed processing also gets a log entry so Bella can see what went wrong.

---

## Lint Pass

Runs on a schedule (Monday 06:00 — see `TOOLS.md` cron). Lint checks:

- **Contradictions:** conflicting claims in the same topic → flag in "Open Questions"
- **Stale sources:** studies >5 years old where newer evidence exists → note in topic page
- **Orphan pages:** topics with no WikiLinks to/from other pages
- **Missing labels:** factual claims without quality label
- **Promotable notes:** notes with `status: reviewed` whose theme has appeared ≥3 times → flag for promotion
- **Duplicate sources:** same DOI or URL appearing in multiple source pages → merge

If lint finds anything actionable, post a one-message summary to Discord.

---

## Medical Boundary

The wiki is an educational resource. No page contains prescriptions, dosing instructions, or personalised treatment advice. Every topic page's "Practical Discussion Points" ends with the clinician reminder.
