---
name: Rank Tracking Report
description: Generate comprehensive ranking reports with trends, movers, and performance insights
version: 1.0.0
author: Zutrix Technologies
tags:
  - seo
  - rank-tracking
  - reporting
  - rankings
---

# Rank Tracking Report

Generate a comprehensive ranking report showing keyword positions, trends, and performance changes.

## Workflow

1. **List projects** — Use `get_projects` to show available projects and their features.

2. **Get current rankings** — Use `get_project_keywords` for the selected project. This returns all tracked keywords with their current positions, search volumes, and metadata.

3. **Analyze historical trends** — For important keywords (top traffic drivers, biggest movers), use `get_keyword_history` to show ranking changes over the requested time period.

4. **Build the report** — Structure the report with:
   - **Summary** — Total keywords tracked, average position, position distribution (top 3, top 10, top 20, 20+)
   - **Top Performers** — Keywords ranking in positions 1-3 with their search volumes
   - **Biggest Movers** — Keywords with the largest position changes (up and down)
   - **Opportunities** — Keywords on page 2 (positions 11-20) that could be pushed to page 1
   - **At Risk** — Keywords that have dropped significantly
   - **Trend Charts** — For key keywords, describe the ranking trajectory

5. **Actionable insights** — For each category, suggest what actions to take (e.g., "Keyword X dropped 5 positions — check for content freshness issues").

## Example Prompts

> Generate a rank tracking report for my project over the last 30 days.
>
> Show me which keywords improved and which declined this week.

## MCP Tools Used

- `get_projects` — Lists available projects
- `get_project_keywords` — Gets tracked keywords with current positions
- `get_keyword_history` — Gets historical ranking data for trend analysis
