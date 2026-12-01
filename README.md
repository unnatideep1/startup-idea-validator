# Startup Idea Validator

Describe a business idea or a space. AI agents research it, try to kill it, and return the one idea most worth testing, with a source for every claim.

Works for consumer apps, B2B SaaS, traditional industries adopting AI, or any new space.

## How it helps

- **Saves weeks of desk research.** Agents work out the right sources for your space (government portals, industry bodies, reviews, forums, job posts) and collect the evidence.
- **No made-up claims.** Every data point links to its source.
- **Tests ideas before you build.** A red team tries to kill each idea on willingness to pay, distribution, competition and regulation. In the example run, it cut 10 ideas to 3.
- **Tells you what to test first.** The pick comes with its riskiest assumption and a cheap test to run.
- **You stay in control.** It stops for your approval after the brief, the top 10 and the pick.

Results show in one dashboard. See the [example run](#example-a-real-run).

## How it works

```
Brief (scope) ──▶ [you approve] ──▶ Industry scout (12-20 screened ──▶ ≈3 shortlisted)
      ──▶ Source hunter ⇄ Source checker (max 2 rounds, per shortlisted industry)
      ──▶ Researcher (evidence log) ──▶ Analyst (top 10 across industries) ──▶ [you review]
      ──▶ Red team (≈3 survive) ──▶ Entrepreneur (one industry + one solution) ──▶ [you review] ──▶ registry
```

| Agent | What it does | What it can't do |
|---|---|---|
| **industry-scout** | Scores 12-20 industries (or segments of a named one) on the playbook's `Industry screen` rubric with a sourced signal behind every high score, and shortlists about 3 | Build source plans, score ideas |
| **source-hunter** | Decomposes the brief across the shortlisted industries, lists research questions and maps each to at least 3 independent source types with named URLs, vetted for credibility, recency, bias, access and India relevance. After research, it records which sources produced evidence and proposes playbook updates. | Research claims, score ideas |
| **source-checker** | Drafts its own source list before reading the plan, then diffs. It runs a coverage checklist (government, industry bodies, competitors and pricing, customer voice, demand signals, funding, academic, local-language) and a bias check, and returns PASS or a numbered gap list. | Edit the plan |
| **researcher** | Executes the plan and writes `evidence.json` | Make unsourced claims, score |
| **analyst** | Generates ideas from every shortlisted industry and ranks them together on the playbook rubric | Invent criteria or facts, browse |
| **red-team** | Checks that the rubric was followed, then tests willingness to pay, distribution, why now, incumbents, regulation and the playbook's kill criteria. Founder fit runs only if you add a profile. | Change scores |
| **entrepreneur** | Picks one idea (and so one industry), explains both choices, and designs a test of 4 weeks or less with a success signal set in advance | Change scores or verdicts |

The `idea-pipeline` skill is the orchestrator. It's the only part that talks to you.

## Playbooks

A playbook tells every agent where to look, what signals matter, how to screen industries, how to score ideas and what kills an idea. The starter set is in [`playbooks/`](playbooks):

| Playbook | For | Screens | Ideas scored on |
|---|---|---|---|
| [`b2c-apps`](playbooks/b2c-apps.md) | Consumer apps | Consumer segments | Trends, revenue, willingness to pay, discoverability (ASO/SEO), retention, white space, rising apps |
| [`india-traditional-ai`](playbooks/india-traditional-ai.md) | AI for manufacturing, retail, construction, real estate, logistics, government in India | Industries | Pain and money at stake, who buys, sales cycle, integration effort, white space, why now (incl. UPI, ONDC, AA, ULI), newcomer success |
| [`b2b-saas`](playbooks/b2b-saas.md) | Software sold to businesses | Verticals or job functions | Pain, ACV, buyer = user, sales cycle, switching cost, churn risk, white space, why now |

A brief can add a secondary playbook, such as B2B SaaS for Indian manufacturers. If no playbook fits, the orchestrator drafts one from [`_template.md`](playbooks/_template.md) and asks you to approve it once. It's then saved in your data folder for future runs. Playbooks are a starting point: the hunter always looks beyond them.

## Your data (private)

Everything from your runs lives in an **`idea-pipeline-data/`** folder in your working folder, not in this repo:

```
idea-pipeline-data/
├── registry.json          # index of past runs, so new runs reuse earlier research
├── playbooks/             # playbooks you approved or updated (override the plugin's)
├── founder_profile.md     # optional: only used for the red team's founder-fit check
└── runs/<yyyy-mm-dd>-<slug>/
    ├── brief.md  brief.json  industry_scan.json  market.json
    ├── source_plan.json  checker_list.json  source_check.json
    ├── evidence.json  top10.json  redteam.json  pick.json
    ├── source_yield.json  playbook_proposals.md
    └── dashboard.html
```

`idea-pipeline-data/` is in `.gitignore`.

## The dashboard

`dashboard.html` is a single self-contained page with no build step and no external requests. It is re-rendered after every stage, and sections that haven't run yet show as pending:

1. Brief in short
2. Industry scan: the shortlisted industries (expand for why, scores and signals) and a table of the rest with "why not now"
3. Target market, by shortlisted industry
4. Sources, with links (and the checker's warning if gaps stayed open)
5. Top 10 ideas as short cards, tagged by industry. Expand one for the reasoning, scores, red-team verdict and cited evidence.
6. The pick: industry and solution, why each, and the riskiest assumption with its test

### Example (a real run)

 open [`example-data/runs/2026-11-20-ai-jio-moment-traditional-industries/dashboard.html`](example-data/runs/2026-11-20-ai-jio-moment-traditional-industries/dashboard.html), built from the brief in [`example-data/briefs/`](example-data/briefs/ai-jio-moment-traditional-industries.md): "find AI's Jio moment for traditional Indian industries". It screens 19 industries, runs a blind re-check of the screen, ranks a top 10 across the shortlisted industries on cited evidence, red-teams them and picks an expiry and returns claim agent for pharma distributors, with the riskiest assumption and a 4-week test. `playbook_proposals.md` shows the playbook changes the run suggested. The research is from November 2026 and has not been tested with customers.

## Install

**Requirements:** Python 3.9+ (standard library only) and web search/fetch tools for the hunter, checker, researcher and red team. If your tools have different names, update the `tools:` lines in `agents/`.

**Claude Code:**
```
/plugin marketplace add unnatideep1/startup-idea-validator
/plugin install startup-idea-validator@startup-idea-validator
```

**Cowork:** add `unnatideep1/startup-idea-validator` as a plugin source in the plugins settings, then install **startup-idea-validator**.

**Local clone:** `/plugin marketplace add /path/to/startup-idea-validator`.

## Use

Say "Run the idea pipeline" with your idea in a sentence or a paragraph. Examples:

- "AI for traditional Indian industries" (the pipeline picks the industry)
- "AI for Indian construction" (the pipeline picks the segment)
- "A B2C app for Indian college students preparing for placements"
- "B2B SaaS for Shopify merchants selling in India"

From a clone of this repo you can also run the scripts directly:

```
python skills/render-dashboard/scripts/render_dashboard.py idea-pipeline-data/runs/<run>

python skills/idea-registry/scripts/registry.py add idea-pipeline-data/runs/<run>
python skills/idea-registry/scripts/registry.py search "construction billing" --evidence
```

## Principles

- **Find the industry, don't assume it.** Screen broadly, research the shortlist side by side, rank ideas across industries.
- **Specific sources, checked twice.** Named sources with URLs, at least 3 independent types per question, and an independent checker.
- **No unsourced claims.** Every score of 4 or 5 and every fact on the dashboard links to evidence.
- **Same rubric every time.** The red team rejects scoring that strays from the playbook.
- **Try to kill before you pick.**
- **Reuse.** The registry and the source-yield log make each run smarter than the last.
- **Phase 1 stops at the pick.** No landing pages, ads or outreach.

## Status

v0.2: phase 1 (idea identification). The dashboard renderer and registry are tested on the example data. A full research run hasn't been done yet. Test a real install in Claude Code and Cowork to confirm `${CLAUDE_PLUGIN_ROOT}` paths and agent skill preloading.

## License

MIT
