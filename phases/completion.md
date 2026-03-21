# Phase 6: Completion

After all deliverables are complete:

## Step 1: Present Completion Options

```
All deliverables complete. What would you like to do?

1. Save all deliverables to docs/deliverables/
2. Share deliverables (I'll list them -- you handle distribution)
3. Keep as-is
4. Discard this work (type "discard" to confirm)

Which option?
```

Execute the chosen option. For option 4, require the user to type "discard" before deleting any work.

---

## Step 2: Memory Nudge

Extract and persist learnings from this session. Three outputs: project-local facts, cross-project patterns, and a vault episode.

### Project-local facts

Check if `docs/team-memory.md` exists using the Read tool:
- **If it exists:** Read it. Identify new facts not already captured.
- **If it doesn't exist:** Create it using the Write tool with this template:

````markdown
# Team Memory

> Auto-maintained by business-team. Reviewed by human.
> Max 10 entries per section. When full, oldest entries rotate to docs/team-memory-archive.md.

## Business Context
- [fact]: [context/evidence] (discovered YYYY-MM-DD)

## Audience Insights
- [insight]: [source/evidence] (discovered YYYY-MM-DD)

## Channel Performance
- [finding]: [data] (discovered YYYY-MM-DD)
````

**Rotation rule:** When any section reaches 10 entries and a new entry needs to be added:
1. Read (or create) `docs/team-memory-archive.md` using the Read/Write tools
2. Move the oldest entry to the archive with a `[archived YYYY-MM-DD]` prefix
3. Add the new entry to team-memory.md

Do NOT delete rotated entries. Archived facts may become relevant again.

### Cross-project patterns

Check if `/Users/cevin/.claude/skills/business-team/memory/patterns.md` exists using the Read tool:
- **If it exists:** Read it. Only add patterns not already captured.
- **If it doesn't exist:** Create it using the Write tool with frontmatter:

````markdown
---
name: Cross-project recurring patterns
description: Patterns discovered across multiple business projects that inform future strategy and review -- auto-maintained by completion phase
type: feedback
---

# Recurring Patterns

- [pattern]: [evidence from N projects] (first seen YYYY-MM-DD)
````

Only add a pattern to cross-project memory if it appeared in 2+ sessions or is clearly universal (e.g., "B2B campaigns always need separate messaging for decision-makers vs end-users"). Do NOT add project-specific observations.

### Structured episode to vault

Write a structured episode using the Write tool to `~/Documents/obsidian-vault/AI/context/patterns/episodes/YYYY-MM-DD-<initiative-slug>.md`:

````markdown
# Episode: <Initiative Name> (YYYY-MM-DD)
> Part of [[business-team-episodes]]

**Project:** <project name>
**Scope:** <1-2 sentence description of what was analyzed/delivered>

## What Happened
- <key event 1 -- what was attempted, what was found>
- <key event 2>
- <key event 3>

## Decisions Made
- <decision>: <rationale>

## Patterns Discovered
- <pattern>: <when it applies>

## What Would Help Next Time
- <improvement or thing to check earlier>

## Related
- [[<previous related episode if any>]]
````

Write the episode description to be **pattern-rich, not keyword-specific.** The description should capture the underlying pattern so that QMD `vector_search` tool can match it to future situations with different surface details. For example:

- BAD: "Wrote email campaign for product launch" (keyword-specific, won't match future similar work)
- GOOD: "B2B SaaS launch campaign needed separate nurture sequences for technical evaluators and budget holders -- single-track messaging caused drop-off at the demo-request stage" (pattern-rich, matches any audience segmentation scenario)

### Present for review

```
## Memory Nudge

**Business context** (-> docs/team-memory.md):
- [fact 1]
- [fact 2]

**Cross-project patterns** (-> memory/patterns.md):
- [pattern 1] (or "None -- no new cross-project patterns")

**Episode** (-> vault):
- [episode title and 1-line summary]

Save these? (Y/n -- or edit any before saving)
```

If the user approves, write all three using the Write tool. If the user edits, apply edits then write. If the user declines, skip -- do NOT persist without approval.

**Future sessions:** Once the user has approved 3+ memory nudges without edits, add a note: "You've approved N memory nudges. Want me to auto-save going forward? (You can always review in the files.)" If they say yes, skip the review prompt in future sessions and save directly.

---

## Step 3: Session Complete

After the user chooses a completion option and memory is handled, print this block VERBATIM (substitute actual values):

> ---
>
> **Initiative complete.** Option: `<chosen option>`
>
> **Recommended next steps:**
>
> 1. Review deliverables with stakeholders
> 2. Set up measurement tracking per the plan's measurement framework
> 3. Schedule first check-in per the plan's timeline
>
> **Starting something new?** `/clear` then `/business-team` with your next task.
>
> ---
