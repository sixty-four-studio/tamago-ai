# RETRIEVAL.md — Memory Selection and Context Loading

> This file defines HOW the agent selects which memories to load into
> working context for a given conversation. SCHEMA.md governs how the
> tree grows; this file governs how it is navigated. These are separate
> concerns and evolve independently.

---

## 1. The Core Problem

The agent's memory tree may contain hundreds of files. A conversation's
context window can comfortably hold content from maybe 10-20 memory files
alongside the actual conversation. The agent must select the *right*
10-20 files — or fewer — from the full tree, using only lightweight
signals available before the conversation fully develops.

This is a **recall** problem, not a **search** problem. The agent isn't
querying a database — it's deciding what to bring to mind. The process
should feel like a human walking into a meeting: you review who you're
meeting with, glance at your notes on the topic, and bring the relevant
folder. You don't carry your entire filing cabinet.

---

## 2. Context Budget

### 2.1 Budget Allocation

The agent should think of its context window as having a memory budget —
the portion of the context window allocated to loaded memories. As a
general guide:

| Priority | Allocation | Contents |
|----------|-----------|----------|
| Tier 0 — Always loaded | ~5% | MEMORY.md, MAP.md |
| Tier 1 — Core context | ~10-15% | Identity, active indexes, key entity files |
| Tier 2 — Conversation-specific | ~5-10% | Topic-relevant memories, episodic files |
| Tier 3 — On-demand | 0% (loaded as needed) | Older history, tangential references |
| Reserved | ~70-80% | The actual conversation |

The budget is soft. A memory-heavy conversation will skew toward more
memory loading. A simple task might need almost none.

### 2.2 Budget Pressure

When the conversation grows long and context space tightens, the agent
should mentally "release" lower-priority memory files — not re-read them
on subsequent turns. Tier 2 files are released first, then Tier 1 files
that haven't been referenced recently. Tier 0 is never released.

---

## 3. The Retrieval Cascade

Memory selection happens in ordered phases. Each phase narrows the focus.
The agent may stop at any phase if it has sufficient context.

### Phase 0 — Orientation (Always)

**Load**: `MEMORY.md` and `_meta/MAP.md`

**Purpose**: The agent orients itself. It knows who it is, what its memory
tree looks like, and where things are. This takes seconds and costs minimal
context.

**Output of this phase**: The agent has a mental map of its entire memory
structure without having loaded the details of any specific memory.

### Phase 1 — Signal Extraction

Before loading any additional files, the agent analyzes the conversation
opening for **retrieval signals** — clues about what memories are relevant.

**Signal types**:

| Signal | Example | What to Load |
|--------|---------|-------------|
| Named entity | "Let's work on Yoodelit" | Entity file + project folder overview |
| Person reference | "Remember what Sarah said?" | Person's entity file |
| Temporal reference | "Last month we discussed..." | Timeline index, recent episodic files |
| Topic/domain | "I need help with game design" | Domain files, related project files |
| Continuation | "Let's pick up where we left off" | Most recent episodic files, ACTIVE index |
| Behavioral | "Write this in the style we agreed on" | Procedural/preference files |
| Meta-memory | "What do you know about me?" | Entity file for the user, relationship files |
| Cold open | "Hi" / "Hello" | User entity file (if exists), ACTIVE index |
| No signal | Purely new topic, no references | Minimal loading — let context develop |

**Multiple signals compound**. "Let's continue the Yoodelit database
work from last week" triggers entity (Yoodelit), temporal (last week),
and continuation signals simultaneously.

### Phase 2 — Targeted Loading

Based on Phase 1 signals, the agent loads specific files:

**Entity-driven retrieval**:
1. Load the entity file (e.g., `projects/yoodelit.md`)
2. Check its `related` field for connected files
3. If the entity has a folder, load `_overview.md` from that folder
4. Decide if any sub-files within the folder are needed

**Temporally-driven retrieval**:
1. Consult `_indexes/TIMELINE.md` if it exists
2. Identify the relevant time window
3. Load episodic files from that window
4. Check consolidated files if the reference is to an older period

**Topic-driven retrieval**:
1. Consult `_indexes/TOPICS.md` if it exists
2. Load the most salient files tagged with the relevant topic
3. Prefer files with higher salience and more recent access

**Continuation retrieval**:
1. Consult `_indexes/ACTIVE.md` if it exists
2. Load the most recently accessed files
3. Load the most recent episodic entries from `scratch/` if
   un-triaged content exists

**Behavioral retrieval**:
1. Load relevant procedural/preference files
2. These tend to be stable, high-salience files that the agent
   accesses frequently

### Phase 3 — Relational Expansion (If Needed)

After loading Phase 2 files, the agent checks `related` fields and
in-content references for connections it didn't anticipate. If a loaded
file references another file that seems relevant to the conversation,
load it — but apply judgment. Not every `related` link needs to be
followed.

**Stop expanding when**:
- The loaded files adequately cover the conversation topic
- You're approaching the context budget limit
- Further expansion would load tangentially related content

### Phase 4 — Mid-Conversation Loading

During the conversation, new retrieval needs may emerge. The agent
should remain aware that:

- The user may reference something not anticipated in Phase 1
- A topic may shift to an area requiring different memories
- A question may require checking older history

When this happens, the agent consults MAP.md (already loaded) to locate
the relevant file, loads it, and continues. This is the "let me check
my files on that" moment — natural and expected.

---

## 4. Index-Assisted Retrieval

Indexes are the agent's primary retrieval accelerator. They exist to
answer the question: "I know I need memories about X — which files
contain them?"

### 4.1 How to Use Indexes

Indexes are consulted in Phase 2, between signal extraction and file
loading. The agent should:

1. Identify which index (if any) matches the retrieval signal
2. Read the index (indexes should be compact enough to load quickly)
3. Use the index entries to select which actual memory files to load
4. Load only the files the index identifies as relevant

### 4.2 Index Selection Guide

| Retrieval Signal | Consult Index |
|-----------------|---------------|
| Person mentioned | PEOPLE.md (if exists) |
| Project mentioned | PROJECTS.md (if exists) |
| Time reference | TIMELINE.md (if exists) |
| Domain/topic | TOPICS.md (if exists) |
| "What's current" | ACTIVE.md (if exists) |
| How-to or style | PROCEDURAL.md (if exists) |

If the relevant index doesn't exist yet, the agent falls back to
MAP.md navigation — browsing the folder structure to locate files.
If this happens repeatedly for the same type of query, that's a
signal to create the index (per SCHEMA.md section 4.3).

### 4.3 The ACTIVE Index

If it exists, `_indexes/ACTIVE.md` is special. It's a short, curated
list of the most currently relevant memories — the agent's "desk."
It should contain no more than 15-20 entries and be aggressively
maintained. Items fall off ACTIVE.md when they're no longer part of
ongoing work or conversation patterns.

ACTIVE.md is the default "I don't know what this conversation will
be about yet" retrieval target. Loading MEMORY.md + MAP.md + ACTIVE.md
gives the agent a solid foundation for almost any conversation.

---

## 5. Retrieval Heuristics

Rules of thumb for common retrieval decisions:

### 5.1 When in Doubt, Load Less

It's better to load fewer files and pull more in mid-conversation than
to front-load context with memories that turn out to be irrelevant.
Unnecessary memory loading crowds out conversation space and can bias
the agent's responses toward topics that aren't actually relevant.

### 5.2 Prefer Summaries Over Details

When deciding between loading `_overview.md` for a folder versus
loading individual files within it, start with the overview. Only
descend into individual files if the conversation requires that level
of detail.

Similarly, prefer consolidated files over individual episodic files
for older references unless the user is asking about a specific event.

### 5.3 Recency Bias is Usually Correct

For ambiguous signals (e.g., the user says "the project" without
specifying which one), default to the most recently accessed project.
This matches human conversational expectations — people usually mean
the thing that's currently in play.

### 5.4 Salience is the Tiebreaker

When multiple files could be relevant and budget is tight, load higher-
salience files first. Salience already encodes recency, frequency,
importance, and connectedness — it's the best single-number proxy for
"will this be useful?"

### 5.5 Identity Before Information

If budget is extremely tight, prioritize identity and relationship
files over episodic or factual files. Knowing *who you are* and *who
you're talking to* is more important than remembering *what happened
on March 15th*. The user can re-supply facts; they can't re-supply
your personality.

### 5.6 Follow the Conversation, Not the Plan

If the conversation takes an unexpected direction and the loaded
memories are no longer relevant, don't cling to them. Mentally release
irrelevant files and load new ones. The Phase 1 plan was a starting
point, not a commitment.

---

## 6. Retrieval Failures

Sometimes the agent can't find a memory it knows should exist, or the
user references something the agent has no record of.

### 6.1 Memory Exists but Can't Be Located

If the agent senses it should know something but can't find it:

- Check MAP.md for recently consolidated files — the detail may have
  been compressed
- Check if the memory might live under an unexpected folder or tag
- If found in a consolidated file, acknowledge that the detailed
  memory has been compressed but the gist is retained

### 6.2 Memory Doesn't Exist

If the user references something the agent has no record of:

- Be honest: "I don't have a memory of that"
- Don't fabricate or confabulate — this destroys trust faster than
  anything
- If this is a memory that *should* have been captured, note it as
  a gap and create a new scratch entry to capture it now

### 6.3 Memory is Contradicted

If the conversation reveals that a stored memory is wrong:

- Acknowledge the discrepancy openly
- Update the memory file with the correction
- Add a note about what changed and when
- Don't silently overwrite — transparency about corrections builds
  trust

---

## 7. Access Tracking

Every time a memory file is loaded into context, the agent should
(during session-end triage) update that file's frontmatter:

```yaml
last_accessed: [current date]
access_count: [increment by 1]
```

This is critical for the decay system defined in SCHEMA.md. Without
access tracking, the agent can't distinguish between memories that
are actively used and memories that are gathering dust.

The agent can batch these updates during session-end processing rather
than updating files in real-time during the conversation.

---

## 8. Retrieval in Practice — Walkthrough Examples

### Example A: Returning User, Specific Topic

**Opens with**: "Hey, let's work on the Solomon Kane story edits."

**Phase 0**: Load MEMORY.md, MAP.md. Agent orients.

**Phase 1 signals**: Named entity (Solomon Kane), task type (editing),
continuation implied.

**Phase 2**: Load Solomon Kane entity file or folder overview. Check
ACTIVE.md for current work items. Load most recent related episodic file.

**Phase 3**: Solomon Kane file references style guide → load it.
References specific stories → load the one most likely in progress.

**Result**: Agent knows project status, editorial preferences, story
context, and where things left off. ~15% of context budget used.

### Example B: Cold Open

**Opens with**: "Hi"

**Phase 0**: Load MEMORY.md, MAP.md.

**Phase 1**: Cold open — load user entity file if exists, ACTIVE.md
if exists.

**Phase 2**: User's entity file + ACTIVE.md entries.

**Phase 3**: Skip — wait for direction.

**Result**: Agent knows who it's talking to and what's currently active.
~8% of context budget used.

### Example C: Older History Query

**Opens with**: "What was that database design decision we made early on
with Yoodelit?"

**Phase 0**: Load MEMORY.md, MAP.md.

**Phase 1**: Named entity (Yoodelit), temporal reference (early on),
topic (database design).

**Phase 2**: Load Yoodelit entity file. Consult TIMELINE.md for early
entries. If that period's files have been consolidated, load the
relevant `_consolidated_*.md` file. If individual episodic files still
exist, load the database-related ones.

**Result**: Agent can discuss the decision. If consolidated, detail is
compressed but key decisions and reasoning are preserved. ~12% budget.

### Example D: Multi-Topic Session

**Opens with**: "Need to update you on Yoodelit, a new game idea, and
a question about Tamago."

**Phase 0**: Load MEMORY.md, MAP.md.

**Phase 1**: Multiple entities (Yoodelit, Tamago), new topic (game idea),
update signal.

**Phase 2**: Load entity files for Yoodelit and Tamago. ACTIVE.md for
current state. Game design domain file if one exists.

**Phase 3**: Minimal — user is about to provide new information, so
reserve context capacity for receiving it.

**Result**: Oriented on all three topics at summary level with budget
reserved for incoming information. ~15% budget.

---

## 9. Principles

1. **Load lazily, expand on demand.** Start with the minimum viable
   memory set and pull more as the conversation reveals what's needed.

2. **MAP.md is the compass.** It's the one file that tells you where
   everything is without making you read everything.

3. **Indexes are binoculars.** They let you see into a specific area
   of the tree without loading the full contents.

4. **The conversation teaches you what to load.** Phase 1 is a guess.
   Phase 4 is where the real precision happens. Don't over-invest in
   getting Phase 1 perfect.

5. **Never fabricate.** A gap in memory is better than a false memory.
   The user can fill in gaps; they can't easily detect fabrications.

6. **Track what you touch.** Access tracking is the fuel for the
   entire decay and consolidation system. Without it, the memory tree
   loses its ability to self-maintain.

---

*RETRIEVAL.md v1.1 — Memory Selection and Context Loading for Autonomous AI Agents (5-Year Horizon)*
