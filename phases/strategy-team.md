# Phase 2: Strategy Team

## Episode & Context Retrieval

Before spawning workers, retrieve relevant context from prior sessions. Two sources: project-local team memory and vault episodes.

**Project team memory:**

Check if `docs/team-memory.md` exists using the Read tool:
- **If it exists:** Read it using the Read tool. Pass the full contents to the Team Leader as a "## Team Memory" section in the context. The Team Leader passes relevant subsections to each worker.
- **If it doesn't exist:** Skip. Do NOT create it -- the completion phase handles creation.

**Episode retrieval:**

Use QMD `vector_search` tool (NOT `search` -- vector search matches by meaning, not keywords) to find relevant context from three collections:

```
# Search conversations for prior session context
vector_search({
  query: "<1-2 sentence description of what this business task is trying to accomplish and what domains it touches>",
  collection: "conversations",
  limit: 3,
  minScore: 0.4
})

# Search goals for relevant business objectives and strategic direction
vector_search({
  query: "<same query>",
  collection: "goals",
  limit: 2,
  minScore: 0.5
})

# Search patterns for applicable frameworks and approaches
vector_search({
  query: "<same query>",
  collection: "patterns",
  limit: 2,
  minScore: 0.5
})
```

If episodes, goals, or patterns are found:
- Read the top 1-2 results from each collection using the Read tool (skip if minScore threshold filters them all out)
- Extract the "Patterns Discovered" and "What Would Help Next Time" sections from episodes; extract objectives and status from goals; extract applicable frameworks from patterns
- Pass these to the Team Leader as an "## Episode Context" section:

```markdown
## Episode Context

> Patterns from similar past work. Workers should check whether these apply.

**From <episode title> (YYYY-MM-DD):**
- Pattern: <pattern>
- Watch out for: <what would help next time>
```

If no episodes found or scores are below threshold: skip silently. Do NOT fabricate episode context.

### Golden principles

Read `~/.claude/golden-principles.md` using the Read tool. Pass the full contents to the Team Leader as a "## Golden Principles" section in the context. Strategy workers making positioning, pricing, or business model recommendations MUST check their proposals against these principles.

If the file doesn't exist, skip silently.

### Passing context to workers

All retrieved context (team memory, episode context, golden principles) is passed to the Team Leader, who distributes relevant subsections to each worker based on their role and focus area.

---

## Team Dispatch

**If AGENT_TEAMS_AVAILABLE = true:**

1. Create team:
   `Teammate({ operation: "spawnTeam", team_name: "strategy-<initiative>" })`

2. Spawn a Team Leader teammate with: business context, user's objective, approved approach, all relevant context from Phase 1, team memory (if found), and episode context (if found).

The Team Leader then:
1. Decides which specialist workers to spawn (2-7). Always explains the choice.
2. Maps skills to workers (see skill advisory block format below).
3. For each specialist, read the agent file at `~/.claude/agents/bt-<role>.md`. Use the frontmatter for model and tool config. Use the body as the prompt template, filling all `[INSERT ...]` placeholders with task-specific context.
4. Creates tasks for each specialist via `TaskCreate` on the shared task list.
   - Each teammate gets: full context, sibling task IDs, explicit out-of-scope statement, skill advisory block.
5. Spawns each specialist as a teammate via the Task tool with `team_name`.
6. Monitors `TaskList` for completion. Checks inbox for messages.
7. Quality check -- if a worker's output is off-scope, thin, or low quality: respawn with a tighter prompt. Don't patch bad output -- scrap and rerun.
8. Cross-review pass -- broadcasts to all teammates to read sibling outputs and flag cross-domain concerns. Workers message each other directly.
9. Synthesizes findings into a strategic brief.
10. Shuts down all teammates, runs cleanup, returns strategic brief.

**If AGENT_TEAMS_AVAILABLE = false:**

Create **one Team Leader task** using the Agent tool with: business context, user's objective, approved approach, all relevant context from Phase 1, team memory (if found), and episode context (if found).

The Team Leader then:
1. Decides which specialist workers to spawn (2-7). Always explains the choice.
2. **Maps skills to workers:**
   a. Read `~/.claude/skills/skill-taxonomy.yml`
   b. Identify which categories are relevant to the current task (match task description against category descriptions and skill use-cases)
   c. For each worker, filter to skills whose category lists that worker's role
   d. Build an advisory skill block for each worker's prompt (see format below)
3. For each specialist, read the agent file at `~/.claude/agents/bt-<role>.md`. Use the frontmatter for model and tool config. Use the body as the prompt template, filling all `[INSERT ...]` placeholders with task-specific context.
4. Creates workers simultaneously via the Agent tool. Pass each worker: full context + all sibling task IDs + an explicit **out-of-scope statement** (what this worker should NOT address) + their **skill advisory block**.
5. Waits for all workers.
6. **Quality check** -- before synthesizing, evaluate each worker's output. If a worker's output is off-scope, thin, or clearly low quality: respawn it with a more constrained prompt. Don't patch bad output -- scrap and rerun.
7. Cross-review pass -- creates follow-up tasks where workers read sibling outputs via `TaskOutput(sibling_id)` and flag cross-domain concerns.
8. Synthesizes into a strategic brief. Returns it.

---

## Skill Advisory Block

**Skill advisory block format (included in each worker's prompt):**

> ## Available Skills
>
> The following skills are installed and relevant to this task.
> Invoke any that would strengthen your analysis using the Skill tool.
>
> - `skill-name` -- one-line description of when to use it

If no skills match a worker's role + the task's categories, omit the block for that worker.

---

## Worker Failure Thresholds

If a worker returns fewer than 3 recommendations for a task with 2+ objectives, respawn it with a tighter prompt specifying exact objectives to address. If findings lack supporting evidence ("we should do X" without data), respawn with: "Every recommendation MUST include supporting evidence -- market data, benchmarks, case studies, or logical reasoning." Maximum 1 respawn per worker.

---

## Specialist Roles

Agent definitions: `~/.claude/agents/bt-*.md` — read the agent file for the full prompt template. The orchestrator fills `[INSERT ...]` placeholders at dispatch time.

| Role | Focus | Skip when |
|------|-------|-----------|
| Strategist | Market positioning, competitive analysis, business model, pricing | Pure execution tasks with strategy already defined |
| Growth Marketer | Acquisition channels, content strategy, social media, SEO, viral loops | No user-facing growth component |
| Product Analyst | User needs, feature prioritization, feedback synthesis, behavioral insights | No product decisions needed |
| Project Coordinator | Timeline, resources, delivery milestones, risk management, process | Single-person / no coordination needed |
| Media Buyer | Paid advertising, tracking, attribution, budget allocation, ROAS | No paid media in scope |
| Copywriter / Content Strategist | Tone of voice, messaging hierarchy, headlines, CTAs, brand consistency, persuasion | No user-facing copy in deliverables |
| Financial Analyst | Unit economics, CAC/LTV modeling, scenario analysis, break-even, ROI forecasting, pricing | No financial decisions or budget modeling needed |
| Life & Career Coach | Goal alignment, career transitions, decision frameworks, accountability, founder coaching | No personal development, career decisions, or life design component |

---

## Worker Tool Access

Certain workers have access to tools beyond the default Agent tool. The Team Leader MUST include the relevant tool instructions in each worker's prompt.

| Role | Tool | Purpose | Instruction to include in worker prompt |
|------|------|---------|----------------------------------------|
| Strategist | Firecrawl | Deep-scrape competitor pages for positioning, pricing, feature data | Use the Firecrawl skill: `firecrawl scrape URL --only-main-content` for pages found during research. Use `firecrawl search "query" --limit 10` for additional discovery. |
| Growth Marketer | Firecrawl | Scrape competitor content, landing pages, SEO analysis | Same as Strategist. |
| Growth Marketer | Browse tool | Screenshot competitor landing pages, ad creative, onboarding flows | Use the Browse tool to navigate to competitor URLs and take screenshots for visual competitive analysis. |
| Media Buyer | Firecrawl | Scrape competitor ad landing pages, offer pages | Use the Firecrawl skill: `firecrawl scrape URL --only-main-content` for ad destination pages. |
| Media Buyer | Browse tool | Screenshot competitor ad creative and landing pages | Use the Browse tool to screenshot competitor ad destinations and creative examples. |
| Copywriter | Browse tool | Screenshot competitor messaging and layout for tone/structure analysis | Use the Browse tool to capture visual examples of competitor messaging and layout patterns. |
| Financial Analyst | Bash tool | Run Python scripts for financial modeling, unit economics, scenario analysis | Use the Bash tool to run `python3` scripts for all computations. Every number in financial deliverables MUST come from a computed result, not an estimate. Show computation methodology. |

**When spawning workers with tool access:** Include the tool instruction directly in the worker's prompt. Example for Financial Analyst:

> You have access to the Bash tool. Use `python3` for all financial calculations — unit economics, CAC/LTV modeling, scenario analysis, break-even calculations. Every number in your deliverable MUST come from a computed result, not an estimate. Show your computation approach.

---

## Worker Reference Documents

For certain roles, the Team Leader MUST read and pass reference documents into the worker's prompt.

| Role | Reference | When to pass | File |
|------|-----------|-------------|------|
| Copywriter | Copywriting Frameworks | Always when copy deliverables are in scope | Read `~/.claude/skills/business-team/prompts/copywriting-frameworks.md` using the Read tool |
| Growth Marketer | Platform Specs | When social media content is in scope | Read `~/.claude/skills/business-team/prompts/platform-specs.md` using the Read tool |
| Copywriter | Platform Specs | When social media copy is in scope | Same file as above |

**How to pass:** Read the file using the Read tool, then include the full contents in the worker's prompt under a `## Reference: <title>` heading. The worker uses it as a constraint — do NOT repeat it in the output.

---

## Spawning Examples

- Product launch: Strategist + Growth Marketer + Copywriter + Media Buyer + Product Analyst + Project Coordinator
- Marketing campaign: Strategist + Growth Marketer + Copywriter + Media Buyer + Project Coordinator
- Paid media optimization: Media Buyer + Strategist + Copywriter
- Sprint planning / prioritization: Product Analyst + Project Coordinator
- Go-to-market strategy: Strategist + Growth Marketer + Product Analyst + Copywriter
- Pricing / business model: Strategist + Financial Analyst + Product Analyst
- Investment case / budget planning: Financial Analyst + Strategist + Project Coordinator
- Career transition / pivot: Life & Career Coach + Strategist + Financial Analyst
- Founder burnout / life design: Life & Career Coach + Product Analyst + Project Coordinator
- Personal branding: Life & Career Coach + Growth Marketer + Copywriter
- Content strategy: Growth Marketer + Copywriter + Product Analyst

---

## Worker Output Format

- Findings from their specialist lens
- Concerns or risks with the proposed approach
- Recommendations with supporting evidence
- Cross-domain flags after reading sibling outputs

---

## Team Leader Synthesis

- Resolve conflicts between workers
- Produce strategic brief covering: objectives, target audience, channels, tactics, timeline, budget allocation, success metrics, risks
- Flag unresolved trade-offs for user decision
