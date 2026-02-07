---
name: Competitor Analysis
description: Analyze competitor SEO strategies, find keyword gaps, and identify opportunities
version: 1.0.0
author: Zutrix Technologies
tags:
  - seo
  - competitors
  - keyword-gaps
  - analysis
---

# Competitor Analysis

Analyze your competitors' SEO strategies, find keyword and backlink gaps, and identify opportunities to outrank them.

## Workflow

1. **Get project and competitor data** — Use `get_competitors` for your project to see configured competitor domains, keyword gaps, and backlink gaps.

2. **Analyze competitor domains** — Use `get_domain_overview` for each competitor domain to compare:
   - Domain rank and authority
   - Organic traffic estimates
   - Backlink profiles
   - Historical trends

3. **Analyze SERP overlap** — For key keywords, use `get_serp_results` to see where you and competitors currently rank side by side.

4. **Build competitive analysis** — Structure findings as:
   - **Competitive Landscape** — Overview comparing your domain vs competitors on key metrics
   - **Keyword Gaps** — Keywords your competitors rank for but you don't (opportunities)
   - **Keyword Overlap** — Keywords where you directly compete (defend or improve)
   - **Backlink Gaps** — Where competitors are getting links that you're not
   - **Strengths & Weaknesses** — Your competitive advantages and areas for improvement

5. **Strategic recommendations** — Provide actionable next steps:
   - Priority keywords to target based on gap analysis
   - Content strategies to close keyword gaps
   - Link building targets from backlink gap data
   - Quick wins vs long-term plays

## Example Prompts

> Analyze my competitors and find keyword opportunities I'm missing.
>
> Compare my site against competitors and tell me where I'm falling behind.

## MCP Tools Used

- `get_competitors` — Gets competitor data, keyword gaps, and backlink gaps
- `get_domain_overview` — Provides domain metrics for competitive comparison (uses explorer credits)
- `get_serp_results` — Shows current SERP positions for head-to-head comparison
