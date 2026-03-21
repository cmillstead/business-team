# business-team

Self-contained agent team skill for [Claude Code](https://claude.com/claude-code). Analyze, strategize, plan, execute, and deliver business work — end to end.

## What it does

Assembles specialist agent teams to collaboratively work through business tasks. The skill routes your request to the right phase, assembles the right team, and manages the full lifecycle:

1. **Dialogue** — clarify objectives, research market, propose approaches, get alignment
2. **Strategy team** — specialist workers analyze the challenge from multiple angles
3. **Strategic brief approval** — save and confirm the synthesized brief
4. **Planning** — detailed execution plan with deliverables, timelines, budgets
5. **Execution** — task-by-task deliverable creation with two-stage review
6. **Completion** — save deliverables, extract learnings, memory nudge

Each phase loads on demand — the main SKILL.md is a ~220 line router.

## Architecture

### Composable phases

The main SKILL.md is a router that knows the phase sequence, input/output contracts, and which file to read for details. Phase files load on demand.

| Invocation | Loaded | Lines |
|---|---|---|
| `/business-team` (router decides) | Main SKILL.md | ~220 |
| `/business-team` → Phase 2 (strategy) | Main + `phases/strategy-team.md` | ~376 |
| `/business-team` → Phase 6 (completion) | Main + `phases/completion.md` | ~369 |
| `/business-team` → Phase 4 (planning) | Main + `phases/planning.md` | ~280 |

### Agent teams vs subagents

Uses the same coordination mode detection as coding-team. Agent teams for cross-review (workers challenging each other's strategy), subagents for independent parallel work.

### Model routing

| Phase | Model | Why |
|---|---|---|
| Phase 2 workers | opus | Strategy requires judgment and synthesis |
| Phase 4 planning | sonnet | Structured output from approved brief |
| Phase 5 complex deliverables | sonnet | Multi-section content, research-backed |
| Phase 5 simple deliverables | haiku | Single-format output with clear spec |
| Phase 5 reviewers | sonnet | Quality judgment on business content |

### Self-improving memory

After every session, the completion phase extracts:
- **Codebase facts** → project-local `docs/team-memory.md` (max 10 per section, archive rotation)
- **Cross-project patterns** → `memory/patterns.md`
- **Structured episodes** → Obsidian vault (pattern-rich for vector_search retrieval)

Before Phase 2, the skill retrieves relevant past episodes via QMD `vector_search` and reads `docs/team-memory.md` for business context and known issues.

## Specialist roles

| Role | Focus |
|------|-------|
| Strategist | Market positioning, competitive analysis, business model, pricing |
| Growth Marketer | Acquisition channels, content strategy, social media, SEO, viral loops |
| Product Analyst | User needs, feature prioritization, feedback synthesis, behavioral insights |
| Project Coordinator | Timeline, resources, delivery milestones, risk management, process |
| Media Buyer | Paid advertising, tracking, attribution, budget allocation, ROAS |
| Copywriter / Content Strategist | Tone of voice, messaging hierarchy, headlines, CTAs, brand consistency |
| Financial Analyst | Unit economics, CAC/LTV modeling, scenario analysis, break-even, ROI forecasting |

## Key features

- **Market research** (Phase 1.5) — WebSearch for competitor positioning and pricing before strategy
- **Results review** — route prior initiative results through comparison against plan metrics
- **Variant generation** — 2-3 variants for testable marketing deliverables (subject lines, ad copy, headlines)
- **Plan reviewer** — automated check that metrics match objectives, budgets add up, timelines are realistic
- **Context inheritance** — golden principles, team memory, research briefs, and episodes flow to the right agents

## Installation

```bash
git clone git@github.com:cmillstead/business-team.git ~/.claude/skills/business-team
```

## Usage

```
/business-team

Plan a product launch for our new API analytics dashboard targeting mid-market SaaS companies
```

## File structure

```
SKILL.md                          # router + phase contracts (~220 lines)
README.md                         # this file
phases/                           # phase details (loaded on demand)
  dialogue.md                     #   Phase 1 — clarify + market research
  strategy-team.md                #   Phase 2 — specialist workers + synthesis
  planning.md                     #   Phase 4 — execution plan + review
  execution.md                    #   Phase 5 — deliverable creation + review
  completion.md                   #   Phase 6 — save, memory nudge, session complete
memory/                           # cross-project patterns (gitignored)
```

## Output files

- `docs/plans/YYYY-MM-DD-<initiative>-brief.md` — strategic brief (after Phase 3)
- `docs/plans/YYYY-MM-DD-<initiative>.md` — execution plan (after Phase 4)
- `docs/deliverables/` — execution outputs (saved in Phase 6 if chosen)
- `docs/team-memory.md` — project-local business context (maintained by completion phase)

## License

MIT
