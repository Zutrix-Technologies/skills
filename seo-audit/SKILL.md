---
name: SEO Audit
description: Run a comprehensive technical SEO audit on any URL and get actionable recommendations
version: 1.0.0
author: Zutrix Technologies
tags:
  - seo
  - audit
  - technical-seo
  - on-page
---

# SEO Audit

Run a comprehensive technical SEO audit on a webpage and provide actionable recommendations.

## Workflow

1. **Get domain context** — Use `get_domain_overview` with the target domain to understand its current metrics (organic traffic, domain rank, backlinks summary).

2. **Run the audit** — Use `get_site_audit` with the full URL to perform a technical SEO analysis. This returns page performance data, meta tags, headings, images, links, and more.

3. **Analyze and report** — Structure your findings into these categories:
   - **Critical Issues** — Problems that significantly impact SEO (missing title, broken canonical, no H1, 4xx/5xx errors)
   - **Warnings** — Issues that should be addressed (title too long/short, missing meta description, duplicate content signals)
   - **Optimizations** — Improvements that could boost performance (image optimization, render-blocking resources, missing structured data)
   - **Passed Checks** — Things that are correctly implemented

4. **Provide recommendations** — For each issue found, explain:
   - What the problem is
   - Why it matters for SEO
   - How to fix it (specific, actionable steps)

## Example Prompt

> Run an SEO audit on https://example.com and give me a prioritized list of fixes.

## MCP Tools Used

- `get_site_audit` — Performs the technical page audit
- `get_domain_overview` — Provides domain-level context and metrics
