# Tamago.ai Memory System — Design Summary for Implementation

> This document summarizes a memory system designed for OpenClaw AI agent
> workspaces. It is intended as a handoff to the implementation team/chat.
> The full design is captured in two companion files: SCHEMA.md (growth rules)
> and RETRIEVAL.md (memory selection and context loading). Both files should
> be included in every agent's `memory/_meta/` directory.

---

## What This Is

A portable, file-based memory system for AI agents that uses .md files
exclusively. No databases, no vector stores — just markdown files organized
in a self-growing directory tree. The system is human-readable, version-
controllable, and platform-agnostic.

## Core Concept

The memory tree is **grown, not planted**. Every agent starts with the same
minimal seed structure and the same set of growth rules (SCHEMA.md). The
tree that emerges is unique to each agent's experiences. Two agents with
identical SCHEMA.md will develop completely different memory trees based
on their conversations and activities.

## Seed Structure

Every new agent workspace gets this starting structure:

```
memory/
├── MEMORY.md              # Root identity and entry point
├── _meta/
│   ├── SCHEMA.md          # Growth rules (read-only reference)
│   ├── RETRIEVAL.md       # Context loading rules (read-only reference)
│   └── MAP.md             # Self-updating structural map
└── scratch/
    └── pending.md         # Intake buffer for new memories
```

MEMORY.md starts as the agent's identity document and evolves into a
routing file as the tree grows. MAP.md is the agent's awareness of its
own memory structure. pending.md is the inbox where new memories land
before being triaged.

## How the Tree Grows

All growth is governed by rules in SCHEMA.md. Key mechanisms:

**Creation**: New memories land in `scratch/pending.md` during conversations.
At session end, the agent triages pending entries — creating new files,
updating existing files, or discarding entries with no lasting value.

**Mitosis**: When a file accumulates 3+ distinct sub-topics or a folder
gets 5+ related files, the agent splits/organizes them into sub-folders.
Files over 200 lines get split into smaller files.

**Indexing**: When the agent repeatedly searches for the same type of
information across files, it creates an index file in `_indexes/`.
Indexes are derived data — pointers to files, not unique content.
Common indexes include ACTIVE.md (current working set), PEOPLE.md,
PROJECTS.md, TIMELINE.md — but none are pre-created. They emerge from need.

**Consolidation** (two levels):
- L1: Summarize an individual file, keeping the file but compressing content
- L2: Merge multiple low-salience files into a single summary file

**Decay**: All memories except identity/procedural ones lose salience after
30 days without access. Salience drops ~0.1 per consolidation sweep.
Minimum salience is 0.1 (becomes a consolidation candidate, never auto-deleted).

## Memory File Format

Every memory file uses YAML frontmatter:

```yaml
---
created: 2025-01-15T10:30:00Z
last_accessed: 2026-02-07T14:00:00Z
access_count: 12
salience: 0.85              # 0.0-1.0, judgment-based
tags: [project, breakthrough]
summary: "one-line description"
related: [path/to/other-file.md]
---
```

Salience is not formulaic — the agent assigns it using judgment based on
recency, frequency, emotional weight, connectedness, and active relevance.

## How the Agent Loads Memories (Retrieval)

Defined in RETRIEVAL.md. The key mechanism is a **four-phase retrieval
cascade**:

1. **Phase 0 — Orientation**: Always load MEMORY.md and MAP.md
2. **Phase 1 — Signal Extraction**: Analyze the conversation opening for
   retrieval signals (named entities, temporal references, topics,
   continuation cues, behavioral references, cold opens)
3. **Phase 2 — Targeted Loading**: Based on signals, load specific files
   using indexes or MAP.md navigation
4. **Phase 3 — Relational Expansion**: Follow `related` links from loaded
   files if they seem relevant
5. **Phase 4 — Mid-Conversation**: Load additional files as the
   conversation reveals new needs

**Context budget**: ~20-30% of context window for memories, ~70-80%
reserved for the actual conversation. Identity and relationship files
take priority over episodic detail.

**Key heuristic**: Load less up front, expand on demand. It's better to
pull files mid-conversation than to front-load irrelevant memories.

## Scaling (5-Year Horizon)

| Agent Age | Expected Files | Expected Folders | Tree Depth |
|-----------|---------------|-----------------|------------|
| 1 week | 5-15 | 2-4 | 2 |
| 1 month | 20-60 | 5-10 | 2-3 |
| 6 months | 50-150 | 10-25 | 3-4 |
| 1 year | 80-250 | 15-40 | 3-4 |
| 5 years | 150-400 | 30-60 | 4-5 |

File count grows sub-linearly because consolidation compresses the past.
The active working set stays roughly constant at 50-100 files regardless
of age.

## Integration with Tamago.ai

For Tamago.ai v1 implementation:

1. **Wizard output**: When the Tamago wizard generates an agent workspace,
   include the `memory/` seed structure with SCHEMA.md and RETRIEVAL.md
   pre-populated. MEMORY.md should be initialized with the agent's
   personality/identity as configured in the wizard. MAP.md should
   reflect the initial seed state. pending.md starts empty.

2. **SCHEMA.md and RETRIEVAL.md are static**: These files ship with every
   agent and don't change. They're the genome — identical across all agents.

3. **MEMORY.md is dynamic**: Its initial content comes from the wizard
   (personality, identity, voice, values). As the agent operates, it
   evolves this file from a storage document into a routing document.

4. **Agent instructions**: The agent's system prompt or operational
   instructions should reference the memory system — specifically,
   it should tell the agent to read MEMORY.md and MAP.md at session
   start, follow SCHEMA.md for memory management, and follow
   RETRIEVAL.md for context loading decisions.

## Design Principles

1. Grow, don't prescribe — structure emerges from experience
2. Forgetting is a feature — consolidation and decay keep the system healthy
3. Meaning over detail — preserve why, compress what
4. Indexes are cheap, restructuring is expensive
5. The root must always work — MEMORY.md + MAP.md = minimum viable orientation
6. Human-readable always — markdown, plain language, no special tools
7. Unique trees, shared genome — same rules, different organisms
8. Portability over performance — transparent and auditable over fast
9. Design for replacement — built to be superseded as LLM memory matures

## Files to Include

The two full design documents (SCHEMA.md and RETRIEVAL.md) should be
provided to the implementation chat alongside this summary. This document
is the overview; those are the complete specifications.

---

*Memory System Design Summary v1.1 — For Tamago.ai Integration*
