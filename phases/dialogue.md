# Phase 1: Dialogue

## Phase 1.0: Requirements Clarification (Main Claude)

1. Read project context -- existing docs, brand materials, market data, CLAUDE.md
2. Ask clarifying questions **one at a time** -- multiple choice preferred, open-ended when needed:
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
   - Use the **WebSearch** tool for broad queries: competitor positioning, pricing, recent product launches, market sizing relevant to the user's objective
   - Use the **Firecrawl** skill (`firecrawl scrape URL --only-main-content`) to deep-scrape specific pages found via WebSearch: competitor pricing pages, landing pages, feature comparison matrices, and about/investor pages. Firecrawl produces cleaner markdown than WebFetch for JS-heavy pages.
   - Search for 3-5 competitors by name if known, or by category if not
   - Focus on: what competitors charge, how they position, what channels they use, recent moves
   - **Workflow:** WebSearch first (broad discovery) → pick 3-5 most relevant URLs → Firecrawl scrape those pages → extract key data points

3. **Compile research brief** -- summarize findings in 10-15 bullet points: key competitors, pricing benchmarks, positioning gaps, channel insights, market trends. Pass this to the Team Leader alongside the approved approach.

Do NOT spend more than 5 minutes on research. Breadth over depth -- the strategy workers will go deeper on specific areas.
