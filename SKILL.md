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

## Phase Sequence

Each phase reads its detail file on entry. Do not read ahead — load only the active phase.

### Phase 1: Dialogue
**Purpose:** Clarify requirements, research market, propose approaches, get user approval.
**Input:** User's request + project context.
**Output:** Approved approach with trade-offs + market research brief.
**Detail:** Read `phases/dialogue.md`
**Exit gate:** User has approved an approach. Do NOT proceed without approval.

### Phase 2: Strategy Team
**Purpose:** Specialist workers analyze the business challenge from multiple angles.
**Input:** Approved approach + market research + project context.
**Output:** Synthesized strategic brief.
**Detail:** Read `phases/strategy-team.md`
**Exit gate:** User has approved the strategic brief.

### Phase 3: Strategic Brief Approval
**Purpose:** Write and save the approved brief.
**Input:** Approved strategic brief from Phase 2.
**Output:** Saved brief at `docs/plans/YYYY-MM-DD-<initiative>-brief.md`.
**Exit gate:** Brief saved and user confirmed.

### Phase 4: Planning
**Purpose:** Produce detailed execution plan with deliverables, timelines, budgets.
**Input:** Approved brief + project context.
**Output:** Reviewed plan at `docs/plans/YYYY-MM-DD-<initiative>.md`.
**Detail:** Read `phases/planning.md`
**Exit gate:** Plan passes automated review.

### Phase 5: Execution
**Purpose:** Task-by-task deliverable creation with two-stage review.
**Input:** Approved plan.
**Output:** Completed deliverables, reviewed and approved.
**Detail:** Read `phases/execution.md`
**Exit gate:** All deliverables pass review.

### Phase 6: Completion
**Purpose:** Save deliverables, extract learnings, memory nudge.
**Input:** Completed execution.
**Output:** Saved deliverables + persistent memory updates.
**Detail:** Read `phases/completion.md`
**Exit gate:** User has chosen a completion option and memory is handled.

---

## Red Flags

**Never:**
- Write deliverable content directly during Phase 5 — dispatch agents for all content creation
- Skip reviews (brief compliance OR quality)
- Proceed with unfixed Critical/High findings
- Trust agent reports without reading the actual deliverable
- Retry the same failed approach more than 3 times — escalate to user instead
- Silently drop findings

**Always:**
- Use the model tier assigned in the plan
- Pass full strategic brief context to every execution agent and reviewer
- Present exactly 4 structured completion options
- Get confirmation before discarding work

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

---

## Reference Files

**Phase details** (loaded on demand by the active phase):

| Phase | File |
|-------|------|
| Dialogue + Market Research | `phases/dialogue.md` |
| Strategy Team | `phases/strategy-team.md` |
| Planning | `phases/planning.md` |
| Execution | `phases/execution.md` |
| Completion | `phases/completion.md` |

**Agent definitions** (worker prompt templates with native frontmatter):

| Agent | File | Purpose |
|-------|------|---------|
| Strategist | `~/.claude/agents/bt-strategist.md` | Market positioning, competitive analysis |
| Growth Marketer | `~/.claude/agents/bt-growth-marketer.md` | Acquisition channels, content strategy |
| Product Analyst | `~/.claude/agents/bt-product-analyst.md` | User needs, feature prioritization |
| Project Coordinator | `~/.claude/agents/bt-project-coordinator.md` | Timeline, resources, milestones |
| Media Buyer | `~/.claude/agents/bt-media-buyer.md` | Paid advertising, tracking, ROAS |
| Copywriter | `~/.claude/agents/bt-copywriter.md` | Messaging, headlines, CTAs |
| Financial Analyst | `~/.claude/agents/bt-financial-analyst.md` | Unit economics, modeling, forecasting |
| Brief Reviewer | `~/.claude/agents/bt-brief-reviewer.md` | Brief compliance review |
| Evidence Reviewer | `~/.claude/agents/bt-evidence-reviewer.md` | Evidence & quality review |
| Life & Career Coach | `~/.claude/agents/bt-life-career-coach.md` | Goal alignment, career transitions, coaching |
| Plan Reviewer | `~/.claude/agents/bt-plan-reviewer.md` | Plan review |
