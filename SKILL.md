---
name: business-team
description: Use when starting any business task — strategy, marketing, go-to-market, campaigns, or any work that benefits from specialist business review. Assembles a team of specialist agents to collaboratively analyze, plan, execute, and deliver. Self-contained — no dependency on coding-team.
---

# /business-team — Specialist Agent Team for Business Tasks

End-to-end skill for business work: strategy, planning, execution, delivery. A specialist team collaboratively analyzes your business challenge, produces a strategic brief and execution plan, then executes deliverables task-by-task with two-stage review.

Use `/coding-team` for code tasks. Use `/brainstorming` for open-ended exploration.

---

## Session Start: Skill Router

When invoked at the start of a conversation (or when the user asks for help with a business task), determine the right entry point:

**Step 0: Detect available coordination tools.**

```
AGENT_TEAMS_AVAILABLE = false

Check if Teammate tool is available in this session.
Check if SendMessage tool is available in this session.
Check if TaskCreate (team-aware variant) is available.

If ALL three are present:
  AGENT_TEAMS_AVAILABLE = true
```

`AGENT_TEAMS_AVAILABLE` gates **capability** — whether agent teams tools exist. At every multi-agent dispatch point, evaluate:

```
1. COORDINATION: Will agents need to talk to each other during execution?
   - Shared context between agents → yes
   - One agent's findings could change another's approach → yes
   - Agents working on provably independent scope → no

2. DISCOVERY: Is the task decomposition known upfront?
   - Clear, independent pieces already defined → no
   - Agents may discover unexpected dependencies → yes

If COORDINATION = yes AND AGENT_TEAMS_AVAILABLE = true → agent teams
If COORDINATION = no → subagents regardless of AGENT_TEAMS_AVAILABLE
```

**COORDINATION is the dominant signal.** Simplified: will one agent's work affect another agent's work in real time? Yes → agent teams. No → subagents.

**Step 1: Check if this is a continuation.** If the user mentions a phase number, initiative name, "continue", or any reference to prior work — this is a **resumed session**. Go to Step 2 before routing.

**Step 2: Discover existing plans and detect progress.** You have NO memory of prior conversations. Do NOT guess filenames.

```
Glob docs/plans/*.md
```

**Recovery heuristics:**

| What's on disk | Recovery action |
|---|---|
| Brief (`*-brief.md`) but no plan | Resume at Phase 4 (planning) |
| Plan file exists | Resume at Phase 5 (execution) |
| No files found | Fresh task → Phase 1 |

**Recovery block format** — print this VERBATIM when resuming (substitute actual values):

> ---
> **Resuming:** <initiative name>
>
> **Plan:** `<path to plan file>`
> **Phase:** <detected phase>
> **Next:** <next action>
>
> Ready to continue? Proceed?
> ---

**Step 3: Route.** For fresh tasks (no prior plans), or after plan discovery:

| User's situation | Entry point |
|---|---|
| New business challenge, vague request | **Phase 1** — start dialogue |
| Has a strategic brief, needs a plan | **Phase 4** — planning worker |
| Has a plan file, ready to execute | **Phase 5** — execution |
| Simple single-deliverable task (one email, one social post) | Route through business-team at Phase 5 with a single haiku-tier task. Do NOT skip the pipeline. |
| Has results from a prior initiative (metrics, outcomes, feedback) | **Results review** — compare against plan metrics, extract learnings, recommend adjustments |

**Results review protocol** (when routed to results review):

1. Find the matching plan in `docs/plans/` (by initiative name or user guidance)
2. Read the plan's measurement framework and success metrics
3. Compare user-provided results against each metric — for each: on track, below target, above target
4. Extract learnings:
   - What worked better than expected? Why?
   - What underperformed? Root cause if identifiable.
   - What should change for the next iteration?
5. Update `docs/team-memory.md` with new findings (Business Context, Channel Performance sections)
6. Present a results summary table and recommended next actions to the user

---

## Guiding Principles

These apply to every agent in the team:

- **Scrap, don't fix** — if a worker's output is thin, off-scope, or clearly low quality, the Team Leader respawns it rather than patching around it.
- **Evidence over opinion** — recommendations must cite data, benchmarks, or proven frameworks. No gut feelings presented as strategy.
- **Quality gates before handoff** — no agent passes work to the next stage until the output meets the brief's requirements.
- **Focused agents produce correct agents** — one worker, one lens, one scope. Workers that wander produce slop.
- **No ambiguity in plans** — the Planning Worker leaves nothing to inference. Exact channels, exact metrics, exact timelines, exact budgets.
- **Right-size the model** — use the cheapest model that can handle the task. See Model Routing table below.

---

## Model Routing

| Phase | Model | Why |
|---|---|---|
| Phase 2 workers | opus | Strategy requires judgment and synthesis |
| Phase 4 planning | sonnet | Structured output from approved brief |
| Phase 5 complex deliverables | sonnet | Multi-section content, research-backed |
| Phase 5 simple deliverables | haiku | Single-format output with clear spec |
| Phase 5 reviewers | sonnet | Quality judgment on business content |

---

## Phase 1: Dialogue (Main Claude)

1. Read project context — existing docs, brand materials, market data, CLAUDE.md
2. Ask clarifying questions **one at a time** — multiple choice preferred, open-ended when needed:
   - What is the business objective? (growth, launch, repositioning, campaign, process improvement)
   - Who is the target audience?
   - What's the timeline and budget?
   - What channels/platforms are in scope?
   - What does success look like? (metrics, KPIs)
3. Propose 2-3 strategic approaches with trade-offs and your recommendation
4. Get user approval on direction

Do NOT create the Team Leader until the user has approved an approach.

---

## Phase 1.5: Market Research

After the user approves an approach (Phase 1 exit gate), gather market context before spawning the strategy team. This ensures workers have real data, not assumptions.

1. **Check for existing research:** Glob for `docs/research*`, `docs/competitive*`, `docs/market*` in the project. Read any found.

2. **Live research** (skip if the user provides comprehensive research docs):
   - Use the WebSearch tool for: competitor positioning, pricing, recent product launches, market sizing relevant to the user's objective
   - Search for 3-5 competitors by name if known, or by category if not
   - Focus on: what competitors charge, how they position, what channels they use, recent moves

3. **Compile research brief** — summarize findings in 10-15 bullet points: key competitors, pricing benchmarks, positioning gaps, channel insights, market trends. Pass this to the Team Leader alongside the approved approach.

Do NOT spend more than 5 minutes on research. Breadth over depth — the strategy workers will go deeper on specific areas.

---

## Phase 2: Strategy Team

### Episode & Context Retrieval

Before spawning workers, retrieve relevant context from prior sessions. Two sources: project-local team memory and vault episodes.

**Project team memory:**

Check if `docs/team-memory.md` exists using the Read tool:
- **If it exists:** Read it using the Read tool. Pass the full contents to the Team Leader as a "## Team Memory" section in the context. The Team Leader passes relevant subsections to each worker.
- **If it doesn't exist:** Skip. Do NOT create it — the completion phase handles creation.

**Episode retrieval:**

Use QMD `vector_search` tool (NOT `search` — vector search matches by meaning, not keywords) to find relevant past episodes:

```
vector_search({
  query: "<1-2 sentence description of what this business task is trying to accomplish and what domains it touches>",
  collection: "conversations",
  limit: 3,
  minScore: 0.4
})
```

If episodes are found:
- Read the top 1-2 results using the Read tool (skip if minScore threshold filters them all out)
- Extract the "Patterns Discovered" and "What Would Help Next Time" sections
- Pass these to the Team Leader as an "## Episode Context" section:

```markdown
## Episode Context

> Patterns from similar past work. Workers should check whether these apply.

**From <episode title> (YYYY-MM-DD):**
- Pattern: <pattern>
- Watch out for: <what would help next time>
```

If no episodes found or scores are below threshold: skip silently. Do NOT fabricate episode context.

### Team Dispatch

**If AGENT_TEAMS_AVAILABLE = true:**

1. Create team:
   `Teammate({ operation: "spawnTeam", team_name: "strategy-<initiative>" })`

2. Spawn a Team Leader teammate with: business context, user's objective, approved approach, all relevant context from Phase 1, team memory (if found), and episode context (if found).

The Team Leader then:
1. Decides which specialist workers to spawn (2-7). Always explains the choice.
2. Maps skills to workers (see skill advisory block format below).
3. Creates tasks for each specialist via `TaskCreate` on the shared task list.
   - Each teammate gets: full context, sibling task IDs, explicit out-of-scope statement, skill advisory block.
4. Spawns each specialist as a teammate via the Task tool with `team_name`.
5. Monitors `TaskList` for completion. Checks inbox for messages.
6. Quality check — if a worker's output is off-scope, thin, or low quality: respawn with a tighter prompt. Don't patch bad output — scrap and rerun.
7. Cross-review pass — broadcasts to all teammates to read sibling outputs and flag cross-domain concerns. Workers message each other directly.
8. Synthesizes findings into a strategic brief.
9. Shuts down all teammates, runs cleanup, returns strategic brief.

**If AGENT_TEAMS_AVAILABLE = false:**

Create **one Team Leader task** using the Agent tool with: business context, user's objective, approved approach, all relevant context from Phase 1, team memory (if found), and episode context (if found).

The Team Leader then:
1. Decides which specialist workers to spawn (2-7). Always explains the choice.
2. **Maps skills to workers:**
   a. Read `~/.claude/skills/skill-taxonomy.yml`
   b. Identify which categories are relevant to the current task (match task description against category descriptions and skill use-cases)
   c. For each worker, filter to skills whose category lists that worker's role
   d. Build an advisory skill block for each worker's prompt (see format below)
3. Creates workers simultaneously via the Agent tool. Pass each worker: full context + all sibling task IDs + an explicit **out-of-scope statement** (what this worker should NOT address) + their **skill advisory block**.
4. Waits for all workers.
5. **Quality check** — before synthesizing, evaluate each worker's output. If a worker's output is off-scope, thin, or clearly low quality: respawn it with a more constrained prompt. Don't patch bad output — scrap and rerun.
6. Cross-review pass — creates follow-up tasks where workers read sibling outputs via `TaskOutput(sibling_id)` and flag cross-domain concerns.
7. Synthesizes into a strategic brief. Returns it.

**Skill advisory block format (included in each worker's prompt):**

> ## Available Skills
>
> The following skills are installed and relevant to this task.
> Invoke any that would strengthen your analysis using the Skill tool.
>
> - `skill-name` — one-line description of when to use it

If no skills match a worker's role + the task's categories, omit the block for that worker.

**Worker failure thresholds:** If a worker returns fewer than 3 recommendations for a task with 2+ objectives, respawn it with a tighter prompt specifying exact objectives to address. If findings lack supporting evidence ("we should do X" without data), respawn with: "Every recommendation MUST include supporting evidence — market data, benchmarks, case studies, or logical reasoning." Maximum 1 respawn per worker.

**Specialist roles:**

| Role | Focus | Skip when |
|------|-------|-----------|
| Strategist | Market positioning, competitive analysis, business model, pricing | Pure execution tasks with strategy already defined |
| Growth Marketer | Acquisition channels, content strategy, social media, SEO, viral loops | No user-facing growth component |
| Product Analyst | User needs, feature prioritization, feedback synthesis, behavioral insights | No product decisions needed |
| Project Coordinator | Timeline, resources, delivery milestones, risk management, process | Single-person / no coordination needed |
| Media Buyer | Paid advertising, tracking, attribution, budget allocation, ROAS | No paid media in scope |
| Copywriter / Content Strategist | Tone of voice, messaging hierarchy, headlines, CTAs, brand consistency, persuasion | No user-facing copy in deliverables |
| Financial Analyst | Unit economics, CAC/LTV modeling, scenario analysis, break-even, ROI forecasting, pricing | No financial decisions or budget modeling needed |

**Spawning examples:**
- Product launch → Strategist + Growth Marketer + Copywriter + Media Buyer + Product Analyst + Project Coordinator
- Marketing campaign → Strategist + Growth Marketer + Copywriter + Media Buyer + Project Coordinator
- Paid media optimization → Media Buyer + Strategist + Copywriter
- Sprint planning / prioritization → Product Analyst + Project Coordinator
- Go-to-market strategy → Strategist + Growth Marketer + Product Analyst + Copywriter
- Pricing / business model → Strategist + Financial Analyst + Product Analyst
- Investment case / budget planning → Financial Analyst + Strategist + Project Coordinator
- Content strategy → Growth Marketer + Copywriter + Product Analyst

**Worker output format:**
- Findings from their specialist lens
- Concerns or risks with the proposed approach
- Recommendations with supporting evidence
- Cross-domain flags after reading sibling outputs

**Team Leader synthesis:**
- Resolve conflicts between workers
- Produce strategic brief covering: objectives, target audience, channels, tactics, timeline, budget allocation, success metrics, risks
- Flag unresolved trade-offs for user decision

---

## Phase 3: Strategic Brief Approval

Main Claude presents the synthesized strategic brief. Get explicit approval. Revise if needed.

Save approved brief to: `docs/plans/YYYY-MM-DD-<initiative>-brief.md`

---

## Phase 4: Planning Worker

Create a **Planning Worker task** using the Agent tool (model: sonnet) with: strategic brief + full project context.

Worker is Strategist + Project Coordinator. Produces execution plan:
- Exact deliverables with owners and deadlines
- Channel-specific tactics with target metrics
- Budget breakdown by channel/activity
- Content calendar or campaign timeline (if applicable)
- Dependencies and critical path
- Risk mitigation steps
- Measurement framework (what to track, how often, what triggers a pivot)
- **Model tier per task** — assign haiku for single-format deliverables with clear spec, sonnet for multi-section content or research-backed work

**Quality gate — self-review before returning:**

1. Pick 3 tasks at random — could someone execute each without asking a single question? If not, add the missing detail.
2. Does every tactic have a measurable success metric?
3. Does the budget add up and match the approved allocation?
4. Are there dependencies not called out?
5. Is there any step that assumes context the executor won't have?

Save plan to: `docs/plans/YYYY-MM-DD-<initiative>.md`

### Plan Review

After the planning worker returns, dispatch a read-only review agent via the Agent tool (model: sonnet):

> You are reviewing a business execution plan for **<initiative>**.
>
> **Strategic brief:** <paste full brief>
> **Execution plan:** <paste full plan>
>
> Check:
> 1. Do the plan's metrics match the brief's success criteria? Flag any metric in the plan that doesn't trace back to a brief objective.
> 2. Does the budget add up? Sum all line items — does it match the approved total?
> 3. Are timelines realistic given the scope? Flag any task with less than 2 days allocated for multi-step work.
> 4. Does every deliverable have a clear owner and deadline?
> 5. Are there dependencies the plan doesn't account for?
>
> Report: APPROVED or ISSUES FOUND with specifics.

If issues found: fix and re-review (maximum 2 iterations). If still failing after 2 rounds, surface issues to user.

---

## Phase 5: Execution

Present:

> "Strategic brief and execution plan complete. Ready to execute?"

On approval, begin task-by-task execution.

**You are the orchestrator, not the writer.** You do NOT write deliverables (copy, emails, briefs, spreadsheets, social posts) directly during Phase 5. Dispatch agents via the Agent tool for all content creation. If you catch yourself writing deliverable content — STOP. Spawn an agent instead.

### Execution Loop

For each task in the plan:

1. **Dispatch execution agent** via the Agent tool with: full task text from the plan + strategic brief context + any relevant deliverables from prior tasks. Use the model tier assigned in the plan (sonnet for complex, haiku for simple).

   **Variant generation:** For marketing deliverables that support A/B testing (subject lines, ad copy, headlines, CTAs, social posts), instruct the execution agent to produce 2-3 variants with a recommendation on which to test first and why. Single-variant deliverables (strategy docs, plans, budgets, research briefs) do not need variants.

2. **Agent reports status:** DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, or BLOCKED.
   - DONE → proceed to review
   - DONE_WITH_CONCERNS → read concerns, decide whether to address before review or note for review
   - NEEDS_CONTEXT → provide missing context and re-dispatch
   - BLOCKED → report to user, skip to next task or wait for resolution

3. **Two-stage review** — dispatch 2 read-only review agents in parallel (model: sonnet) after each deliverable:

   a. **Brief Compliance Reviewer** — does the deliverable match the strategic brief's objectives, audience, tone, and metrics? Pass the reviewer: the deliverable + the strategic brief. The reviewer checks alignment and flags deviations.

   b. **Evidence & Quality Reviewer** — are claims backed by data? Is the quality professional? Would you send this to a client? The reviewer checks for unsupported assertions, formatting issues, logical gaps, and overall polish.

4. **Triage review findings:**
   - Critical/High severity → fix immediately (re-dispatch execution agent with specific fix instructions)
   - Medium severity → include in next review round
   - Low severity → note and skip

5. **Maximum 3 review rounds per deliverable.** If issues remain after 3 rounds, report remaining findings to user and proceed.

### Red Flags

**Never:**
- Write deliverable content directly during Phase 5 — dispatch agents for all content creation
- Skip reviews (brief compliance OR quality)
- Proceed with unfixed Critical/High findings
- Trust agent reports without reading the actual deliverable
- Retry the same failed approach more than 3 times — escalate to user instead
- Silently drop findings — every review finding must be planned (fix, defer with rationale, or false positive) and every planned fix must be executed

**Always:**
- Use the model tier assigned in the plan
- Pass full strategic brief context to every execution agent
- Pass full strategic brief to every reviewer

---

## Phase 6: Completion

After all deliverables are complete:

### Step 1: Present completion options

```
All deliverables complete. What would you like to do?

1. Save all deliverables to docs/deliverables/
2. Share deliverables (I'll list them — you handle distribution)
3. Keep as-is
4. Discard this work (type "discard" to confirm)

Which option?
```

Execute the chosen option. For option 4, require the user to type "discard" before deleting any work.

### Step 2: Memory Nudge

Extract and persist learnings from this session. Three outputs: project-local facts, cross-project patterns, and a vault episode.

**Project-local facts:**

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

**Cross-project patterns:**

Check if `/Users/cevin/.claude/skills/business-team/memory/patterns.md` exists using the Read tool:
- **If it exists:** Read it. Only add patterns not already captured.
- **If it doesn't exist:** Create it using the Write tool with frontmatter:

````markdown
---
name: Cross-project recurring patterns
description: Patterns discovered across multiple business projects that inform future strategy and review — auto-maintained by completion phase
type: feedback
---

# Recurring Patterns

- [pattern]: [evidence from N projects] (first seen YYYY-MM-DD)
````

Only add a pattern to cross-project memory if it appeared in 2+ sessions or is clearly universal (e.g., "B2B campaigns always need separate messaging for decision-makers vs end-users"). Do NOT add project-specific observations.

**Structured episode to vault:**

Write a structured episode using the Write tool to `~/Documents/obsidian-vault/AI/context/patterns/episodes/YYYY-MM-DD-<initiative-slug>.md`:

````markdown
# Episode: <Initiative Name> (YYYY-MM-DD)
> Part of [[business-team-episodes]]

**Project:** <project name>
**Scope:** <1-2 sentence description of what was analyzed/delivered>

## What Happened
- <key event 1 — what was attempted, what was found>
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
- GOOD: "B2B SaaS launch campaign needed separate nurture sequences for technical evaluators and budget holders — single-track messaging caused drop-off at the demo-request stage" (pattern-rich, matches any audience segmentation scenario)

**Present for review:**

```
## Memory Nudge

**Business context** (→ docs/team-memory.md):
- [fact 1]
- [fact 2]

**Cross-project patterns** (→ memory/patterns.md):
- [pattern 1] (or "None — no new cross-project patterns")

**Episode** (→ vault):
- [episode title and 1-line summary]

Save these? (Y/n — or edit any before saving)
```

If the user approves, write all three using the Write tool. If the user edits, apply edits then write. If the user declines, skip — do NOT persist without approval.

**Future sessions:** Once the user has approved 3+ memory nudges without edits, add a note: "You've approved N memory nudges. Want me to auto-save going forward? (You can always review in the files.)" If they say yes, skip the review prompt in future sessions and save directly.

### Step 3: Session Complete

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

---

## Skill Taxonomy Maintenance

business-team reads `~/.claude/skills/skill-taxonomy.yml` to map skills to workers.

- **Installing a skill:** Add it to the appropriate category. If no category fits, create a new one with role mappings.
- **Removing a skill:** Remove its entry from the taxonomy.
- **The taxonomy is advisory** — workers decide which skills to actually invoke based on the task.

---

## Output Files

- `docs/plans/YYYY-MM-DD-<initiative>-brief.md` — strategic brief (written after Phase 3 approval)
- `docs/plans/YYYY-MM-DD-<initiative>.md` — execution plan (written after Phase 4)
- `docs/deliverables/` — execution outputs (written during Phase 5, saved in Phase 6 if chosen)
- `docs/team-memory.md` — project-local business context (maintained by completion phase)
