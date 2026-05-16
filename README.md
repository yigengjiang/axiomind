# Axiomind

Axiomind is a lightweight protocol for turning messy daily notes into an agent-maintained personal cognition system.

It is not a note-taking app, a RAG pipeline, or another folder template. It is a copy-pasteable Markdown protocol that tells an LLM coding agent how to compile your journals into an Obsidian-compatible `brain/` made of observations, principles, axioms, areas, projects, resources, MOCs, and an audit log.

> Early demo: a real Axiomind brain has been successfully rendered in Obsidian Graph View: [`assets/axiomind-ob-graph-view.png`](assets/axiomind-ob-graph-view.png).

![Axiomind rendered in Obsidian Graph View](assets/axiomind-ob-graph-view.png)

## The core idea

Most personal knowledge systems help you **store** notes. Axiomind helps you **consolidate** them.

Daily notes are noisy: repeated templates, todos, mood logs, links, half-formed ideas, project updates, and occasional deep insights. Axiomind treats those files as raw sources, then asks an LLM agent to incrementally build a structured cognition layer on top of them.

```text
daily-notes/                  # raw source, never modified
    ↓ ingest
brain/inbox/observations/     # daily extracted observations, auditable
    ↓ weekly reflect + human review
brain/{axioms,principles,areas,projects,resources}/
    ↓
agent-readable personal context
```

The key artifact is not the chat history. The key artifact is the maintained Markdown `brain/`.

## What Axiomind produces

A typical Axiomind brain looks like this:

```text
brain/
├── brain.md                  # top-level MOC
├── log.md                    # chronological audit log
├── axioms/                   # what you default to believing
│   └── axioms.md             # semantic MOC
├── principles/               # reusable action rules
│   └── principles.md
├── areas/                    # long-lived life/work domains
│   └── areas.md
├── projects/                 # active project state
│   └── projects.md
├── resources/                # external references
│   └── resources.md
└── inbox/
    ├── observations/         # daily ingest outputs
    └── proposals/            # items requiring human review
```

The taxonomy is intentionally small:

- **Observation**: an auditable extraction from one day of notes.
- **Principle**: a reusable way of acting in recurring situations.
- **Axiom**: a deeper belief that can generate many principles.
- **Area**: a long-lived domain such as health, learning, career, communication, or creation.
- **Project**: an active effort with current state and next steps.
- **Resource**: an external article, paper, tool, link, or source.
- **MOC**: a semantic map-of-content file used for navigation instead of generic `index.md` files.

## How to use it

1. Put your raw notes somewhere, for example:

   ```text
   daily-notes/YYYY/MM/weekN/MM-DD/record.md
   daily-notes/YYYY/MM/weekN/MM-DD/reflection.md
   ```

2. Copy [`axiomind.md`](axiomind.md) into your repo or paste it into Claude Code, Codex, Cursor, OpenCode, or another LLM coding agent.

3. Ask the agent to instantiate Axiomind:

   ```text
   Read axiomind.md and create an Axiomind brain for this notes repository.
   Do not modify daily-notes/. Create the brain/ structure, schema, agent rules,
   and a first ingest example for YYYY-MM-DD.
   ```

4. Run daily or weekly maintenance by asking the agent to:

   ```text
   Perform Axiomind single-day ingest for YYYY-MM-DD.
   ```

   or:

   ```text
   Perform Axiomind weekly reflection for this week's observations.
   ```

5. Review candidate axioms and principles. The agent may propose them, but you decide what becomes active.

## How this differs from Andrej Karpathy's `llm-wiki`

Axiomind is directly inspired by Andrej Karpathy's [`llm-wiki`](https://github.com/karpathy/llm-wiki) pattern: raw sources are compiled by an LLM into a persistent Markdown wiki instead of being rediscovered from scratch at query time.

The difference is that `llm-wiki` is a general pattern for maintaining a wiki over arbitrary sources, while Axiomind is a more opinionated protocol for **personal cognition**.

| Dimension | `llm-wiki` | Axiomind |
|---|---|---|
| Primary input | Any curated sources: papers, articles, books, documents | Daily notes, reflections, journals, tasks, project logs |
| Primary output | A maintained topic/entity wiki | A personal cognition system: observations, principles, axioms, areas, projects, resources |
| Core loop | Ingest source → update wiki | Ingest day → extract observations → weekly reflect → propose principles/axioms → human review |
| Human role | Source curator and reviewer | Reviewer of identity-level claims; only the human can promote core axioms to active |
| Special concern | Keeping a knowledge wiki current | Separating repeated noise from stable personal beliefs and action rules |
| Navigation | Usually `index.md` + `log.md` | Semantic MOCs + `log.md`, to avoid ambiguous graph nodes like many `index` pages |
| Agent use | Answer questions from a maintained wiki | Give future agents durable personal context before they act |

In short:

> `llm-wiki` compiles sources into a wiki. Axiomind compiles daily life into an agent-readable personal cognition layer.

## Design principles

- **Local-first Markdown**: the brain is just files.
- **Raw notes are immutable**: agents read `daily-notes/` but never edit it.
- **Diff-first ingest**: copied templates and repeated daily content are filtered out.
- **Auditability over magic**: every ingest creates an observation file and every major change is logged.
- **Human-in-the-loop**: agents can propose axioms; humans activate them.
- **Progressive disclosure**: MOCs summarize; topic pages hold detail; sources preserve traceability.
- **Agent-native**: the output is designed to be read by coding agents before they help you think or act.

## Status

This repository currently ships the minimal open-source form of Axiomind:

- [`README.md`](README.md): project overview.
- [`axiomind.md`](axiomind.md): the copy-pasteable protocol.
- [`assets/axiomind-ob-graph-view.png`](assets/axiomind-ob-graph-view.png): example Obsidian graph rendering from a real brain.

Future versions may add examples, templates, lint checks, or a CLI. The protocol should remain useful even without any tooling.

## License

The Axiomind protocol, documentation, and included media are licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).

You are free to share and adapt the material for any purpose, including commercial use, as long as you give appropriate credit, provide a link to the license, and indicate if changes were made. See [LICENSE](LICENSE) for the full license text.
