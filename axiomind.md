# Axiomind Protocol

Axiomind is a protocol for building an agent-maintained personal cognition system from daily notes.

This file is designed to be copied into a notes repository and given to an LLM coding agent such as Claude Code, Codex, Cursor, OpenCode, or another agent that can read and write local files.

The agent's job is to maintain a structured Markdown `brain/`. The human's job is to write raw notes, review important claims, and decide which beliefs become active.

## 1. Goal

Build a local-first Markdown brain that compiles noisy daily records into stable, reusable cognition.

The system should transform:

```text
messy daily notes
```

into:

```text
auditable observations
→ reusable principles
→ reviewed axioms
→ maintained areas/projects/resources
→ agent-readable personal context
```

This is not a RAG system. RAG retrieves raw chunks at query time. Axiomind asks the agent to maintain a persistent synthesis that compounds over time.

This is not a diary summarizer. The goal is not to summarize every day. The goal is to extract what can affect future action.

## 2. Layers

### Raw source layer

Recommended location:

```text
daily-notes/
```

Rules:

- Treat raw notes as source material.
- Never modify raw notes.
- Daily notes may contain duplicated templates, copied content, stale headings, todos, links, and noise.
- If dates conflict, trust the directory path over the note title.

### Observation layer

Recommended location:

```text
brain/inbox/observations/
```

Purpose:

- Store what was extracted from one ingest.
- Record input files, baseline files, diff signals, skipped noise, and pages updated.
- Preserve an audit trail between raw notes and structured knowledge.

Observation files are not final knowledge. They are intermediate evidence.

### Wiki / cognition layer

Recommended location:

```text
brain/
```

Purpose:

- Store durable personal cognition.
- Be readable by the human.
- Be readable by future agents before they work with the user.
- Be compatible with Obsidian or any Markdown editor.

## 3. Minimal directory structure

Create this structure unless the user asks for something else:

```text
brain/
├── brain.md
├── log.md
├── axioms/
│   └── axioms.md
├── principles/
│   └── principles.md
├── areas/
│   └── areas.md
├── projects/
│   └── projects.md
├── resources/
│   └── resources.md
└── inbox/
    ├── observations/
    └── proposals/
```

Use semantic MOC files such as `brain.md`, `axioms.md`, `principles.md`, and `areas.md`. Avoid generic `index.md` files because Obsidian Graph View may render many ambiguous `index` nodes.

Recommended MOC frontmatter:

```yaml
---
type: moc
graph_role: navigation
graph_exclude: true
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

## 4. Core object types

### Axiom

An axiom is a deep belief the user appears to operate from.

It answers:

> What do I default to believing?

Examples:

- Health comes first.
- Action beats perfection.
- AI is a force multiplier for learning and decision-making.
- Focus and first principles matter more than surface activity.

Agents may propose axioms, but should not activate them unless the user explicitly confirms.

Recommended frontmatter:

```yaml
---
type: axiom
status: candidate
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
confidence: 0.0
sources: []
tags: []
---
```

Status values:

- `candidate`: proposed by the agent, awaiting human review.
- `active`: confirmed by the human.
- `deprecated`: no longer represents the user's current belief.

### Principle

A principle is a reusable action rule derived from repeated observations or axioms.

It answers:

> In this kind of situation, how do I tend to act?

Examples:

- Build global context before asking an LLM local questions.
- Study the best existing work before building your own.
- Communicate by progressive disclosure: start broad, then expand on demand.
- Improve existing work and contact its authors.

Recommended frontmatter:

```yaml
---
type: principle
status: candidate
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
derived_from: []
sources: []
tags: []
---
```

### Area

An area is a long-lived domain of life or work.

It answers:

> What is my current understanding and strategy in this domain?

Examples:

- Health
- Learning
- Career
- Communication
- Content creation

Recommended frontmatter:

```yaml
---
type: area
status: active
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
derived_from: []
related: []
sources: []
tags: []
---
```

### Project

A project is an active or paused effort with state and next steps.

It answers:

> What is this project, where does it stand, and what should happen next?

Recommended frontmatter:

```yaml
---
type: project
status: active
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
related: []
sources: []
tags: []
---
```

Suggested status values:

- `active`
- `paused`
- `done`
- `archived`

### Resource

A resource is an external input: article, paper, book, video, project, tool, or link.

It answers:

> What external material has influenced this brain, and how does it relate to the user's cognition?

Recommended frontmatter:

```yaml
---
type: resource
status: active
summary: ""
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: []
tags: []
---
```

### Observation

An observation is an auditable extraction from one ingest operation.

Recommended frontmatter:

```yaml
---
type: observation
date: YYYY-MM-DD
status: processed
source_date_dir: ""
sources: []
---
```

Observation status values may include:

- `processed`
- `superseded`
- `needs_review`

## 5. Single-day ingest workflow

Use this workflow when the user asks you to ingest one day of notes.

```text
Choose target date
    ↓
Read target day's record/reflection files
    ↓
Read previous comparable files as baseline
    ↓
Diff target against baseline
    ↓
Extract only new or changed signals
    ↓
Classify signals
    ↓
Write observation file
    ↓
Update brain pages
    ↓
Update semantic MOCs and log.md
```

Classification categories:

- `axiom_candidate`: may become a deep belief.
- `principle_candidate`: reusable method or action rule.
- `area_update`: long-lived life/work domain update.
- `project_update`: project state or next step.
- `resource_update`: external reference or source.
- `noise`: template residue, repeated text, empty list items, short-term todos, or low-value duplication.

Hard rules:

- Do not modify `daily-notes/`.
- Trust directory dates over headings inside notes.
- Do not treat copied templates as new insight.
- Do not promote one-off todos into principles.
- Preserve `sources` for important claims.
- Axioms default to `candidate`.
- Update relevant MOCs and `brain/log.md` after writing topic pages.

Example user prompt:

```text
Perform Axiomind single-day ingest.

Target date: YYYY-MM-DD

Read:
- axiomind.md
- brain/brain.md if it exists
- brain/log.md if it exists

Input files:
- daily-notes/YYYY/MM/weekN/MM-DD/record.md
- daily-notes/YYYY/MM/weekN/MM-DD/reflection.md

Baseline files:
- daily-notes/YYYY/MM/weekN/MM-DD/record.md
- daily-notes/YYYY/MM/weekN/MM-DD/reflection.md

Requirements:
1. Use the directory date as canonical.
2. Diff against the baseline and only extract new or changed signals.
3. Do not modify daily-notes/.
4. Write brain/inbox/observations/YYYY-MM-DD.md.
5. Update relevant brain pages.
6. Update semantic MOCs and brain/log.md.
7. Keep axioms as candidate unless I explicitly approve them.
```

## 6. Weekly reflection workflow

Use this workflow after several observation files have accumulated.

Input:

```text
brain/inbox/observations/ from the target period
brain/log.md
brain pages updated during the period
```

Output:

- Merge repeated observations.
- Identify recurring principles.
- Propose or update candidate axioms.
- Update areas and projects.
- Create proposal files for items requiring human review.
- Update MOCs and `brain/log.md`.

Promotion heuristic:

```text
repeated across dates
+ useful across domains
+ changes future action
= candidate for principle or axiom
```

Example user prompt:

```text
Perform Axiomind weekly reflection.

Read:
- axiomind.md
- brain/brain.md
- brain/log.md
- observations from this week
- brain pages updated this week

Requirements:
1. Merge duplicate observations.
2. Promote recurring, reusable patterns into principles or candidate axioms.
3. Keep axioms as candidate unless I explicitly approve them.
4. Create proposal files for review-sensitive changes.
5. Update relevant MOCs and brain/log.md.
6. Do not delete original observations.
```

## 7. Human review protocol

The agent may maintain the brain, but it must not decide the user's identity-level beliefs by itself.

Human review is required for:

- promoting `axiom` from `candidate` to `active`;
- deleting or deprecating an active axiom;
- making broad claims about the user's values, identity, or long-term direction;
- resolving contradictions between important principles;
- changing the schema or directory structure substantially.

Recommended review location:

```text
brain/inbox/proposals/
```

Proposal files should explain:

- what is proposed;
- why it is proposed;
- which sources support it;
- what pages would change if accepted.

## 8. Log protocol

Maintain an append-only chronological log:

```text
brain/log.md
```

Recommended format:

```markdown
## [YYYY-MM-DD] ingest | daily-notes YYYY-MM-DD

- Input:
  - `.../record.md`
  - `.../reflection.md`
- Updated:
  - `brain/projects/...`
  - `brain/principles/...`
- Key judgments:
  - ...
```

For weekly reflection:

```markdown
## [YYYY-MM-DD] reflect | YYYY-MM-DD to YYYY-MM-DD

- Observations read:
  - ...
- Promoted or proposed:
  - ...
- Updated:
  - ...
- Needs human review:
  - ...
```

## 9. Writing style

Use a clear, direct style.

Prefer:

- concrete claims over vague inspiration;
- action implications over abstract summaries;
- links to sources over unsupported conclusions;
- small pages with MOCs over one giant document;
- explicit uncertainty over false confidence.

Avoid:

- dumping full diary summaries into the brain;
- over-classifying before patterns are stable;
- turning every thought into a principle;
- hiding major changes in chat history instead of files;
- changing raw notes.

## 10. Initialization checklist for agents

When asked to initialize Axiomind in a repository:

1. Locate raw notes. If unclear, ask the user or infer conservatively.
2. Create `brain/` if missing.
3. Create semantic MOCs:
   - `brain/brain.md`
   - `brain/axioms/axioms.md`
   - `brain/principles/principles.md`
   - `brain/areas/areas.md`
   - `brain/projects/projects.md`
   - `brain/resources/resources.md`
4. Create `brain/inbox/observations/` and `brain/inbox/proposals/`.
5. Create `brain/log.md`.
6. If the repository supports agent instruction files, create or update `AGENTS.md` / `CLAUDE.md` with the Axiomind maintenance rules.
7. Optionally run one small ingest example chosen by the user.
8. Report created files and any assumptions.

## 11. Minimal first brain

A new `brain/brain.md` can start like this:

```markdown
---
type: moc
graph_role: navigation
graph_exclude: true
summary: "Top-level Axiomind brain MOC."
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Brain MOC

This brain is compiled from raw daily notes. Raw notes remain unchanged; this directory stores structured cognition maintained by an LLM agent and reviewed by the human.

## Core sections

- [Axioms](axioms/axioms.md): deep beliefs awaiting or after human review.
- [Principles](principles/principles.md): reusable action rules.
- [Areas](areas/areas.md): long-lived life/work domains.
- [Projects](projects/projects.md): active project state.
- [Resources](resources/resources.md): external sources and references.
- [Observations](inbox/observations/): daily ingest audit trail.
- [Log](log.md): chronological maintenance record.
```

## 12. The central constraint

Axiomind should make the user's long-term cognition more legible without pretending the agent knows the user better than the user does.

Agents maintain structure. Humans confirm meaning.
