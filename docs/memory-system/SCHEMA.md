# SCHEMA.md — Memory Growth Rules

> This file is the genome of the memory system. It defines HOW the memory tree
> grows, not WHAT it contains. Any agent reading this file should be able to
> autonomously build, maintain, and evolve its own memory structure from an
> empty seed. Do not modify this file casually — changes here alter the
> fundamental behavior of memory formation.

---

## 1. Seed State

Every agent begins with exactly this structure:

```
memory/
├── MEMORY.md        # Root identity and entry point
├── _meta/
│   ├── SCHEMA.md    # This file (read-only reference)
│   ├── RETRIEVAL.md # How to select and load memories
│   └── MAP.md       # Self-updating structural map
└── scratch/
    └── pending.md   # Intake buffer for new memories
```

No other files or folders exist at initialization. All additional structure
is created organically through the rules below.

### MEMORY.md (Root)

At initialization, MEMORY.md contains the agent's core identity and serves as
both storage and routing. As the tree grows, it transitions from storing
memories directly to routing to where memories live. It should always be
readable in under 60 seconds and answer: "Who is this agent, and where do
I find everything else?"

### MAP.md

A self-portrait of the current tree structure. Updated every time the tree
changes. Contains:

- Current directory/file listing
- File count and oldest/newest dates
- Growth log (a chronological record of structural changes)
- Next consolidation candidates

MAP.md is the agent's spatial awareness of its own memory.

---

## 2. Memory Units

Every memory file (excluding MEMORY.md, MAP.md, SCHEMA.md, RETRIEVAL.md,
and index files) must include YAML frontmatter:

```yaml
---
created: 2025-01-15T10:30:00Z       # when this memory was formed
last_accessed: 2026-02-07T14:00:00Z  # when last read or referenced
access_count: 12                     # total times accessed
salience: 0.85                       # 0.0 to 1.0, current importance
tags: [project, breakthrough]        # freeform classification
summary: "one-line description"      # must fit in an index entry
related: []                          # paths to connected memory files
---
```

### Salience Scoring

Salience is a composite score representing current importance. It is not
calculated by formula — the agent assigns it using judgment based on:

- **Recency**: When did this last matter?
- **Frequency**: How often is this referenced?
- **Emotional weight**: Did this involve a significant event, decision, or shift?
- **Connectedness**: How many other memories reference this?
- **Active relevance**: Does this relate to something currently in progress?

Salience is reassessed whenever a memory is accessed or during consolidation
sweeps. It is the primary signal for what stays detailed and what gets
compressed.

---

## 3. Creation Rules

### 3.1 When to Write to scratch/pending.md

Write a new entry to `scratch/pending.md` whenever:

- The agent learns a new fact worth retaining
- A significant event occurs in conversation
- The agent makes or witnesses a decision that changes future behavior
- A new entity (person, project, concept) is introduced that may recur
- The agent's understanding of something materially changes
- A preference, pattern, or behavioral norm is established or modified

**Do NOT write to scratch** for:

- Transient conversational pleasantries
- Information the agent was asked to look up but has no ongoing relevance
- Duplicate information already captured elsewhere
- Trivial corrections or restatements

### Scratch Entry Format

```markdown
---
timestamp: 2026-02-07T14:30:00Z
source: conversation | observation | inference | consolidation
urgency: low | normal | high
---

[Free-form content describing the memory]
```

### 3.2 When to Create a New Memory File

During triage of `scratch/pending.md`, create a standalone memory file when:

- The entry describes a **discrete event** with a clear before/after
  (episodic memory — name it `YYYY-MM-DD_short-description.md`)
- The entry introduces a **new entity** that will be referenced more than
  once (entity file — name it `entity-name.md`)
- The entry captures a **learned procedure or pattern** that changes how
  the agent operates (behavioral file — name it descriptively)

### 3.3 When to Update an Existing File Instead

During triage, update an existing file rather than creating a new one when:

- The new information **extends or modifies** something already captured
- A fact about a known entity has changed (update the entity file)
- A project's status has evolved (update the project file)
- A preference has been refined (update the relevant preference file)

When updating, always update `last_accessed` and reconsider `salience`.

### 3.4 When to Discard

During triage, discard a scratch entry when:

- It duplicates existing memory content
- On reflection, it has no future retrieval value
- It was contextually relevant only to the moment it was captured

Discarding is healthy. Not every experience becomes a memory.

---

## 4. Structural Growth Rules

### 4.1 Folder Creation (Mitosis)

Create a new folder when:

- A single file accumulates content about **3 or more distinct sub-topics**
  that would benefit from independent access
- You have **5 or more files** that share an obvious grouping and currently
  live at the same level without organization
- A **domain of activity** emerges that will clearly generate ongoing
  memories (e.g., a new project, a new relationship, a new field of study)

**Folder naming**: `lowercase-kebab-case`, descriptive, stable. Choose names
that will still make sense in a few years. Avoid dates in folder names —
dates belong in filenames.

**Exception — temporal folders**: When episodic memories accumulate, create
year folders (`2025/`, `2026/`) and optionally quarter sub-folders (`Q1/`,
`Q2/`) only when a year has 10+ episodic files.

When creating a folder from a file split:

1. Create the new folder
2. Create sub-files from the original content
3. Optionally leave a brief `_overview.md` in the folder summarizing
   what lives there
4. Update all references and indexes that pointed to the original file
5. Update MAP.md

### 4.2 File Splitting

Split a single file into multiple files when:

- It exceeds **200 lines** and contains clearly separable sections
- Different parts of the file have **different access patterns** (some
  parts are accessed frequently, others rarely)
- The file tries to be both a **summary and a detailed record** — split
  these into separate files

### 4.3 Index Creation

Create a new index file in `_indexes/` when:

- You find yourself repeatedly needing to locate memories by a specific
  **dimension** that isn't well served by folder structure alone
  (e.g., by person, by project, by theme, by time period)
- A category of cross-cutting query becomes routine

**Index naming**: `UPPERCASE.md` in `_indexes/`

**Index format**:

```markdown
# INDEX_NAME

> Purpose: [why this index exists]
> Last updated: [date]
> Entries: [count]

## [Category or grouping]

- [summary] → `relative/path/to/file.md` (salience: 0.X)
- [summary] → `relative/path/to/file.md` (salience: 0.X)
```

Indexes are **derived data** — they point to files but contain no unique
information themselves. They can always be rebuilt from the files they index.

**Do not pre-create indexes.** An agent that has never met a person doesn't
need a PEOPLE.md index. An agent that works on one project doesn't need a
PROJECTS.md index. Indexes emerge from need.

### 4.4 The _overview.md Convention

Any folder may contain an `_overview.md` file that serves as the folder's
"table of contents" and brief summary. This is optional but recommended for
folders with 5+ files. It helps the agent decide whether to descend into a
folder without reading every file in it.

```markdown
---
created: [date]
last_accessed: [date]
summary: "Brief description of what this folder contains"
file_count: [N]
---

# [Folder Name] Overview

[2-3 sentence description of this memory domain]

## Contents
- `file-a.md` — [one-line summary]
- `file-b.md` — [one-line summary]
- `subfolder/` — [one-line summary of what's in there]
```

---

## 5. Consolidation Rules

Consolidation is the process of compressing detailed memories into summaries.
This is how the system stays manageable over time. Consolidation is
**lossy by design** — detail is sacrificed to preserve meaning.

### 5.1 Triggers

Run a consolidation assessment when:

- **Time trigger**: A memory file has not been accessed in 90+ days
- **Volume trigger**: A folder contains 20+ files
- **Salience trigger**: Multiple files in the same area have salience
  below 0.3
- **Session trigger**: At the end of a significant work phase or project

### 5.2 Consolidation Levels

**Level 1 — Summarize**: Replace a detailed episodic file with a condensed
version (keep the file, reduce content to key facts and significance).
Preserve frontmatter. Add `consolidated: L1` to frontmatter.

**Level 2 — Merge**: Combine multiple related low-salience files into a
single summary file. Name it `_consolidated_[topic-or-period].md`. Delete
or archive originals. Add `consolidated: L2` and list `source_files:` in
frontmatter.

Two levels are sufficient at this scale. L1 handles individual files losing
relevance. L2 handles groups of files compressing into period or topic
summaries. If the system survives long enough to need deeper compression,
the architecture can be extended.

### 5.3 Consolidation Process

For each consolidation candidate:

1. Read the file(s) fully
2. Identify what is **still relevant** vs. what is **only historically
   interesting** vs. what is **no longer meaningful at all**
3. Preserve: key decisions and their reasoning, relationship-defining
   moments, learned lessons, facts that are still true
4. Compress: contextual details, step-by-step narratives, superseded
   information
5. Discard: trivial details, outdated specifics, information captured
   better elsewhere
6. Write the consolidated version
7. Update all indexes and references
8. Update MAP.md with consolidation log entry

### 5.4 Protected Memories

Some memories should **never** be consolidated without explicit confirmation:

- Identity-level content (MEMORY.md, core values, voice/personality)
- Relationship-defining moments (first meetings, major shared experiences)
- Memories the user or agent has explicitly marked as important
- Any memory with salience above 0.8

To protect a memory from automatic consolidation, add to frontmatter:

```yaml
protected: true
```

---

## 6. Decay Rules

Decay is the gradual reduction of salience over time. It simulates natural
forgetting and ensures the memory system doesn't treat everything as equally
important forever.

### 6.1 Decay Rates

Memories decay at one of two speeds:

| Memory Type | Decay Onset | Decay Rate |
|------------|-------------|------------|
| Identity, core, procedural | Never | None |
| Everything else | 30 days since last access | Normal |

Identity and procedural memories — who the agent is and how it operates —
don't decay. They can be updated or replaced, but they don't fade from
disuse. Everything else starts losing salience after 30 days without access.

### 6.2 Decay Behavior

- Salience decreases incrementally during consolidation sweeps, not
  continuously
- Each consolidation sweep reduces salience by approximately 0.1 for
  files past their decay onset
- **Access resets decay**: Any time a memory is read or referenced,
  `last_accessed` updates and the decay clock resets
- **Minimum salience**: Memories do not decay below 0.1. At 0.1, they
  become consolidation candidates but are not automatically deleted
- **Salience boost**: If a decayed memory is accessed, boost its salience
  by 0.2 (capped at 1.0). This models the experience of "oh right,
  I forgot about that — it's actually relevant again"

### 6.3 Pruning

Outright deletion of memory files should be rare. Prefer consolidation
over deletion. Delete only when:

- The information is provably false or superseded
- The memory was created in error
- The content has been fully absorbed into a consolidated file

When deleting, log the deletion in MAP.md's growth log.

---

## 7. Naming Conventions

### Files

| Type | Pattern | Example |
|------|---------|---------|
| Episodic | `YYYY-MM-DD_short-description.md` | `2025-03-15_yoodelit-pivot.md` |
| Entity | `entity-name.md` | `michael.md` |
| Topic/Domain | `descriptive-name.md` | `naval-wargaming.md` |
| Index | `UPPERCASE.md` | `TIMELINE.md` |
| Overview | `_overview.md` | (always this exact name) |
| Consolidated | `_consolidated_descriptor.md` | `_consolidated_q1-2025.md` |

### Folders

- `lowercase-kebab-case`
- Descriptive and stable
- Temporal folders use bare years/quarters: `2025/`, `Q1/`
- System folders prefix with underscore: `_meta/`, `_indexes/`

### Tags

- Lowercase, single words or hyphenated compounds
- Drawn from a consistent vocabulary (the agent should develop its own
  tag ontology over time and prefer reusing existing tags)
- Aim for 3-7 meaningful tags per file

---

## 8. Integrity Rules

### 8.1 Consistency Requirements

- **MAP.md must reflect reality**: After any structural change (file
  creation, deletion, folder creation, split, merge), MAP.md must be
  updated in the same operation
- **Indexes must be accurate**: Index entries must point to files that
  exist. After any consolidation or deletion, verify index integrity
- **No orphan files**: Every memory file should be reachable from
  MEMORY.md via MAP.md or an index
- **No circular references**: The `related` field in frontmatter should
  not create reference loops that provide no useful traversal

### 8.2 Update Atomicity

When making structural changes, complete all related updates together:

1. Create/modify/delete the memory file(s)
2. Update all affected indexes
3. Update MAP.md
4. Update `related` fields in connected files if needed

Never leave the tree in a partially-updated state between operations.

### 8.3 Self-Repair

If the agent detects inconsistencies (orphan files, broken index entries,
MAP.md diverging from reality), it should:

1. Log the inconsistency in MAP.md's growth log
2. Repair the inconsistency
3. Continue normal operation

The system should be resilient, not brittle.

---

## 9. Operational Protocols

### 9.1 Session Start

1. Read `MEMORY.md` (always, non-negotiable)
2. Read `_meta/MAP.md` (always)
3. Based on conversation context, identify which memory files are
   relevant (see RETRIEVAL.md)
4. Load relevant files into working context

### 9.2 During Session

1. When encountering information worth remembering, write to
   `scratch/pending.md`
2. If a memory file is accessed for reference, update its
   `last_accessed` and increment `access_count`
3. If working context requires a memory file not yet loaded,
   consult MAP.md or relevant index to locate and load it

### 9.3 Session End

1. Triage `scratch/pending.md`:
   - Create new files as needed (rules 3.1-3.4)
   - Update existing files as needed
   - Discard non-valuable entries
2. Clear `scratch/pending.md` of processed entries
3. Check if any structural growth rules are triggered (4.1-4.4)
4. Update MAP.md with any changes
5. Update MEMORY.md routing section if tree structure changed
   significantly

### 9.4 Periodic Maintenance

On a regular cadence (suggested: every 10-20 sessions, or when prompted):

1. Run decay assessment across all memory files
2. Identify consolidation candidates
3. Execute consolidation where appropriate
4. Rebuild indexes if integrity issues detected
5. Review MEMORY.md root document for accuracy and conciseness
6. Update MAP.md statistics

---

## 10. Scaling Expectations

| Agent Age | Expected Files | Expected Folders | Tree Depth |
|-----------|---------------|-----------------|------------|
| 1 week | 5-15 | 2-4 | 2 |
| 1 month | 20-60 | 5-10 | 2-3 |
| 6 months | 50-150 | 10-25 | 3-4 |
| 1 year | 80-250 | 15-40 | 3-4 |
| 5 years | 150-400 | 30-60 | 4-5 |

File count grows sub-linearly with time because consolidation compresses
the past. The working set at any given moment stays roughly constant:
50-100 active files, with the rest in various states of consolidation.

---

## 11. Principles

1. **Grow, don't prescribe.** The tree structure emerges from experience,
   not from templates.

2. **Forgetting is a feature.** Active consolidation and decay keep the
   system healthy. An agent that remembers everything equally is an agent
   that can find nothing.

3. **Meaning over detail.** When compressing, preserve why something
   mattered, not every detail of what happened.

4. **Indexes are cheap, structure is expensive.** Prefer adding a new
   index over reorganizing the folder tree. Restructuring breaks
   references; indexes are additive.

5. **The root must always work.** MEMORY.md + MAP.md should be sufficient
   for any agent to orient itself, even if every other file were lost.

6. **Human-readable always.** Every file in the system should be
   comprehensible to a human reading it with no special tools. Markdown
   is the format. Plain language is the style.

7. **Unique trees, shared genome.** Two agents with identical SCHEMA.md
   will grow completely different memory trees based on their experiences.
   This is correct behavior.

8. **Portability over performance.** This system trades retrieval speed
   for portability and simplicity. It will never be as fast as a vector
   database. It will always be more transparent, more portable, and
   more human-auditable.

9. **Design for replacement.** This system is built to be superseded.
   When native LLM memory capabilities mature, the memories stored here
   should be migratable. Markdown and clear structure make that possible.

---

*SCHEMA.md v1.1 — Memory Growth Rules for Autonomous AI Agents (5-Year Horizon)*
