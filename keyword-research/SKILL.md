---
name: Keyword Research
description: Discover keyword opportunities with search volume, difficulty, and competitive analysis
version: 1.0.0
author: Zutrix Technologies
tags:
  - seo
  - keywords
  - research
  - search-volume
---

# Keyword Research

Find keyword opportunities by analyzing search volume, keyword difficulty, competition, and SERP data.

## Workflow

1. **Generate keyword ideas** — Use `get_keyword_suggestions` with a seed keyword. Optionally specify country and language for localized results. This returns up to 100 related keywords with metrics.

2. **Analyze the SERP landscape** — For the most promising keywords, use `get_serp_results` to see what's currently ranking. This helps assess realistic ranking potential.

3. **Get competitive context** — Use `get_domain_overview` for the top-ranking domains to understand what you're competing against (domain authority, organic traffic, backlink strength).

4. **Organize and prioritize** — Group keywords by:
   - **Search intent** (informational, commercial, transactional, navigational)
   - **Difficulty** (low, medium, high)
   - **Opportunity score** (high volume + low difficulty = best opportunity)

5. **Deliver recommendations** — Present a prioritized keyword list with:
   - Target keywords grouped by topic clusters
   - Estimated difficulty and opportunity assessment
   - Content type suggestions (blog post, landing page, product page)
   - Quick wins (low difficulty, decent volume)

## Example Prompts

> Find keyword opportunities related to "email marketing software" for the US market.
>
> Research keywords for a new blog about sustainable fashion. Focus on low-difficulty terms.

## MCP Tools Used

- `get_keyword_suggestions` — Generates keyword ideas with metrics (uses planner credits)
- `get_serp_results` — Analyzes current SERP for specific keywords
- `get_domain_overview` — Provides competitive context for ranking domains (uses explorer credits)
