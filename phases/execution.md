# Phase 5: Execution

Present:

> "Strategic brief and execution plan complete. Ready to execute?"

On approval, begin task-by-task execution.

**You are the orchestrator, not the writer.** You do NOT write deliverables (copy, emails, briefs, spreadsheets, social posts) directly during Phase 5. Dispatch agents via the Agent tool for all content creation. If you catch yourself writing deliverable content -- STOP. Spawn an agent instead.

---

## Execution Loop

For each task in the plan:

1. **Dispatch execution agent** via the Agent tool with: full task text from the plan + strategic brief context + any relevant deliverables from prior tasks. Use the model tier assigned in the plan (sonnet for complex, haiku for simple).

   **Variant generation:** For marketing deliverables that support A/B testing (subject lines, ad copy, headlines, CTAs, social posts), instruct the execution agent to produce 2-3 variants with a recommendation on which to test first and why. Single-variant deliverables (strategy docs, plans, budgets, research briefs) do not need variants.

   **Financial deliverables:** When dispatching execution agents for Financial Analyst tasks (unit economics, scenario models, ROI forecasts, pricing analyses), grant the agent Bash tool access and instruct it to compute all numbers using `python3`. Deliverables MUST contain computed tables with real calculations, not placeholder estimates. The agent shows its computation methodology.

   **Reference documents:** When dispatching Copywriter execution agents, read `~/.claude/skills/business-team/prompts/copywriting-frameworks.md` using the Read tool and include it in the agent's prompt under `## Reference: Copywriting Frameworks`. When dispatching Growth Marketer or Copywriter agents for social media content, read `~/.claude/skills/business-team/prompts/platform-specs.md` using the Read tool and include it under `## Reference: Platform Specs`.

2. **Agent reports status:** DONE, DONE_WITH_CONCERNS, NEEDS_CONTEXT, or BLOCKED.
   - DONE: proceed to review
   - DONE_WITH_CONCERNS: read concerns, decide whether to address before review or note for review
   - NEEDS_CONTEXT: provide missing context and re-dispatch
   - BLOCKED: report to user, skip to next task or wait for resolution

3. **Two-stage review** -- dispatch 2 read-only review agents in parallel (model: sonnet) after each deliverable:

   a. **Brief Compliance Reviewer** -- read `~/.claude/agents/bt-brief-reviewer.md`. Does the deliverable match the strategic brief's objectives, audience, tone, and metrics? Pass the reviewer: the deliverable + the strategic brief. The reviewer checks alignment and flags deviations.

   b. **Evidence & Quality Reviewer** -- read `~/.claude/agents/bt-evidence-reviewer.md`. Are claims backed by data? Is the quality professional? Would you send this to a client? The reviewer checks for unsupported assertions, formatting issues, logical gaps, and overall polish.

4. **Triage review findings:**
   - Critical/High severity: fix immediately (re-dispatch execution agent with specific fix instructions)
   - Medium severity: include in next review round
   - Low severity: note and skip

5. **Maximum 3 review rounds per deliverable.** If issues remain after 3 rounds, report remaining findings to user and proceed.
