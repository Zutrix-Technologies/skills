---
name: Backlink Analysis
description: Analyze your backlink profile including new, lost, and broken links with domain authority insights
version: 1.0.0
author: Zutrix Technologies
tags:
  - seo
  - backlinks
  - link-building
  - analysis
---

# Backlink Analysis

Analyze your backlink profile to understand link quality, find new and lost links, and identify broken links that need attention.

## Workflow

1. **Get domain context** — Use `get_domain_overview` for your domain to see the overall backlink summary (total backlinks, referring domains, domain rank).

2. **Get detailed backlink data** — Use `get_backlinks` for your project to fetch individual backlinks with their details (source URL, anchor text, first seen, status).

3. **Analyze the backlink profile** — Categorize and analyze:
   - **Summary** — Total links tracked, new links, lost links, broken links
   - **New Links** — Recently acquired backlinks (potential partnership signals or content success)
   - **Lost Links** — Recently lost backlinks (may need outreach to recover)
   - **Broken Links** — Links pointing to 404 pages (fix with redirects or content updates)
   - **Link Quality** — Distribution of domain authority from linking domains
   - **Anchor Text** — Most common anchor text patterns (look for over-optimization)

4. **Provide recommendations** — Based on findings:
   - Fix broken links with appropriate redirects
   - Reach out to recover high-value lost links
   - Analyze what content attracted the best new links
   - Flag any suspicious or spammy link patterns
   - Suggest link building opportunities based on gaps

## Example Prompts

> Analyze my backlink profile and find any issues I should fix.
>
> Show me new and lost backlinks from the last 30 days.

## MCP Tools Used

- `get_backlinks` — Gets detailed backlink data for a project
- `get_domain_overview` — Provides domain-level backlink summary and metrics (uses explorer credits)
