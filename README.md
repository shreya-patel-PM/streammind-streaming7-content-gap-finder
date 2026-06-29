# StreamMind — Streaming Agent #7: Content Gap Finder

**Part of the [StreamMind](https://github.com/shreya-patel-PM) AI Product Builder portfolio — 21 agents across streaming, PM automation, and pharma.**

## What it does

Every Friday, the agent reads 50 search queries from the platform's search log, clusters them into themes using Claude, researches the competitive landscape for each theme using Perplexity, then generates a gap analysis with recommendations and publishes a weekly executive report to Notion.

The goal: surface content strategy signal from search data instead of letting search logs sit unread.

## Architecture
Scheduler (Friday 2 PM)

→ Airtable Search (50 unprocessed queries from this week)

→ Text Aggregator (combine all queries into one block)

→ Claude API #1 (cluster 50 queries into ~10 themes)

→ Parse JSON (themes array)

→ Iterator (one theme at a time)

→ Set Variable (Perplexity research query)

→ Create JSON (Perplexity API body)

→ HTTP Perplexity API (market research per theme)

→ Set Variable (gap analysis prompt with Perplexity research)

→ Create JSON (Claude API body)

→ HTTP Claude API #2 (gap analysis + recommendation)

→ Set Variable (clean JSON)

→ Parse JSON (gap assessment)

→ Text Aggregator (combine all theme analyses)

→ Claude API #3 (executive summary across all themes)

→ Notion Create Page (weekly report)

**Stack:** Make.com · Airtable · Claude API (Sonnet 4.5) · Perplexity API (Sonar) · Notion

This is the most complex StreamMind agent — 3 separate AI calls (clustering, per-theme gap analysis, executive summary) plus an external research API. The architecture separates concerns: Claude clusters and analyzes, Perplexity researches, Notion publishes.

## The three-stage AI pipeline

| Stage | Model | Purpose | Input | Output |
|---|---|---|---|---|
| 1. Clustering | Claude | Group 50 raw queries into 8-12 themes by user intent | Raw search queries with categories | Themes array with signal strength |
| 2. Gap analysis | Perplexity + Claude | Research market, assess gap, recommend action | Theme + queries + Perplexity market research | Per-theme gap assessment JSON |
| 3. Executive summary | Claude | Synthesize all themes into a VP-level weekly briefing | All theme analyses combined | Markdown report for Notion |

## Gap assessment framework

Each theme receives a structured assessment:

| Field | Values | Purpose |
|---|---|---|
| gap_assessment | none / partial / significant | How well-served is the demand |
| recommendation | acquire / commission / monitor / no_action | What StreamMind should do |
| dominant_platform | specific platform name | Who leads this space |
| specific_opportunity | 1-2 sentences | What exactly to do |
| watchouts | specific risks | What could go wrong |

## Calibration rules

The prompt enforces recommendation distribution to prevent "acquire everything" bias:

1. "significant" gap only when no platform has strong coverage AND 4+ queries
2. "acquire" or "commission" only for 5+ queries AND significant/partial gap
3. "no_action" only if gap is "none" OR fewer than 3 queries
4. Watchouts must be specific (rights complexity, audience too narrow) not generic hedging
5. dominant_platform must name a specific platform, not "multiple"

## Notion report structure

The weekly Notion page contains:

- **Executive Summary** — 3-4 sentences on what search data tells us, biggest opportunity, most important decision
- **Top 3 Priorities (act now)** — themes with acquire/commission recommendations
- **Monitor List** — themes worth watching but not acting on yet
- **No Action Required** — themes where the market is well-served
- **Key Watchouts** — the 3-5 most important risks across all themes

Written for a senior executive with 3 minutes to read.

## Seed data

50 fake search queries across 6 categories, designed to cluster into ~11 themes:

| Theme | Queries | Signal | Expected recommendation |
|---|---|---|---|
| True Crime | 6 | Strong | Acquire/commission — partial gap in cold cases |
| Environmental/Nature | 6 | Strong | Monitor — well-served by Netflix/Disney+ |
| Representation/Diversity | 6 | Strong | Commission — significant gap |
| Kids/Family | 5 | Strong | Monitor — Disney+ dominates |
| Sports Docs | 5 | Strong | Partial gap in women's sports |
| Sci-Fi/Tech Thriller | 5 | Strong | Monitor — Black Mirror comparisons |
| Workplace/Satirical Comedy | 4 | Moderate | Partial gap in wealth satire |
| Food Content | 4 | Moderate | Monitor — well-served |
| Adult Animation | 3 | Moderate | Commission — underserved format |
| Comfort/Calming | 5 | Strong | Commission — gap in mood-first curation |
| Wealth Satire | 2 | Weak | No action — too narrow |

## Key design decisions

### Three-stage pipeline over single prompt
A single Claude call with "research and analyze 50 queries" would hallucinate market data. Separating into clustering → external research → analysis means each stage works with verified inputs. The Perplexity call provides real competitive data that Claude's analysis is grounded in.

### Perplexity for research, Claude for analysis
Perplexity excels at current market research with citations. Claude excels at structured analysis and synthesis. Using each for its strength produces better output than either alone.

### Clustering before research
Sending 50 individual queries to Perplexity would be 50 API calls. Clustering into ~10 themes first reduces it to ~10 calls while actually improving research quality — "True Crime & Mystery Investigations" is a better research query than "korean thriller series".

### Text Aggregator between loop and summary
Same pattern from Streaming #9 — the aggregator collects all per-theme analyses into one text block, then a single Claude call generates the executive summary. Without aggregation, you'd need to manually concatenate or run summary inside the loop.

### Assistant prefill for JSON stages
Same pattern from Streaming #6 — pre-fill assistant response with { to prevent markdown fencing. Used for the clustering call and per-theme gap analysis call. Not used for the executive summary call (Markdown output, not JSON).

## Problems solved during build

| Problem | Solution |
|---|---|
| Perplexity API rejects manually constructed JSON body | Used Create JSON module with auto-generated data structure from sample JSON |
| Perplexity API key auth error | Regenerated key at perplexity.ai/settings/api, verified Bearer format |
| Claude clustering JSON wouldn't parse | Added trim() to Set Variable before prepending { |
| Notion Create Page block type error | Turned off Map toggle on Text field, mapped content into sub-field |
| 50 Perplexity calls too expensive | Clustering step reduces to ~10 calls — research at theme level, not query level |
| Executive summary too long for Notion block | Prompt cap at 800 words for executive reading time |

## What "shipped" looks like

- [x] 50 search queries seeded across 6 categories
- [x] Claude clusters into ~11 themes with signal strength ranking
- [x] Perplexity researches competitive landscape per theme with real platform data
- [x] Claude generates structured gap assessment per theme
- [x] Recommendations vary across acquire/commission/monitor/no_action
- [x] Executive summary published to Notion as weekly report
- [x] Report structured for VP-level reading (Top 3, Monitor, No Action, Watchouts)
- [x] Processed flag prevents re-running same queries

## Related agents

- [Streaming #1 — Content Tagger](https://github.com/shreya-patel-PM/streammind-streaming1-content-tagger) — catalog tagging with controlled vocabulary
- [Streaming #2 — Copy Generator](https://github.com/shreya-patel-PM/streammind-streaming2-copy-generator) — marketing copy variants from title briefs
- [Streaming #6 — Win-Back Campaign](https://github.com/shreya-patel-PM/streammind-streaming6-winback-campaign) — personalized 3-email win-back sequences
- [Streaming #9 — Licensing Monitor](https://github.com/shreya-patel-PM/streammind-streaming9-licensing-monitor) — renewal briefs with Gmail digest
- [PM #3 — PRD Studio](https://github.com/shreya-patel-PM/PRD-Generator-form) — PRD generator with AI Feature toggle

## License

MIT
