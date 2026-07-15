# Phase 4: Planning

## Context Inheritance

Before dispatching the planning worker, pass these additional context files alongside the strategic brief:

1. **Golden principles:** Read `~/.claude/golden-principles.md` using the Read tool.
2. **Team memory:** Read `docs/team-memory.md` using the Read tool (if it exists). The planning worker checks Known Landmines before finalizing the plan.
3. **Research brief:** If Phase 1.5 produced a research brief, pass it to the planning worker.
4. **Episode context:** If episodes were retrieved during Phase 2, pass the extracted patterns.

If any file doesn't exist, skip it. Do NOT fabricate context.

---

## Planning Worker

Create a **Planning Worker task** using the Agent tool (model: sonnet) with: strategic brief + full project context.

Worker is Strategist + Project Coordinator. Produces execution plan:
- Exact deliverables with owners and deadlines
- Channel-specific tactics with target metrics
- Budget breakdown by channel/activity
- Content calendar or campaign timeline (if applicable)
- Dependencies and critical path
- Risk mitigation steps
- Measurement framework (what to track, how often, what triggers a pivot)
- **Model tier per task** -- assign haiku for single-format deliverables with clear spec, sonnet for multi-section content or research-backed work

**Quality gate -- self-review before returning:**

1. Pick 3 tasks at random -- could someone execute each without asking a single question? If not, add the missing detail.
2. Does every tactic have a measurable success metric?
3. Does the budget add up and match the approved allocation?
4. Are there dependencies not called out?
5. Is there any step that assumes context the executor won't have?

Save plan to: `docs/plans/YYYY-MM-DD-<initiative>.md`

---

## Plan Review

After the planning worker returns, dispatch a read-only review agent -- read `~/.claude/agents/bt-plan-reviewer.md` -- via the Agent tool (model: sonnet):

> You are reviewing a business execution plan for **<initiative>**.
>
> **Strategic brief:** <paste full brief>
> **Execution plan:** <paste full plan>
>
> Check:
> 1. Do the plan's metrics match the brief's success criteria? Flag any metric in the plan that doesn't trace back to a brief objective.
> 2. Does the budget add up? Sum all line items -- does it match the approved total?
> 3. Are timelines realistic given the scope? Flag any task with less than 2 days allocated for multi-step work.
> 4. Does every deliverable have a clear owner and deadline?
> 5. Are there dependencies the plan doesn't account for?
>
> Report: APPROVED or ISSUES FOUND with specifics.

If issues found: fix and re-review (maximum 2 iterations). If still failing after 2 rounds, surface issues to user.
