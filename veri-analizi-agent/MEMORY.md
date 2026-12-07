# Memory: Data Analysis Agent (Veri Analizi Agenti)

> **Example template.** The author's working memory contains notes about real companies and is not
> published. This file shows the structure the agent fills in; the bullets below are made-up examples.

Agent-local learnings. Updated during the weekly review and whenever a pattern is confirmed.

<!-- Only write patterns confirmed by several data points. One-off observations → journal. -->

## What Works
<!-- Proven patterns, with evidence. -->
- *Example:* The Apollo organisation page is the main source: website, LinkedIn and employee count come from one page (evidence: batch N, x/y rows filled).

## What Doesn't Work
<!-- Proven anti-patterns, with evidence. -->
- *Example:* Labelling a company as "AI" from its name alone is wrong; check the website content (AI / ML / LLM keywords in context).

## Patterns Noticed
<!-- Early signals that still need confirming. -->
- *Example:* Small companies put phone and e-mail on a contact sub-page, not on the home page; look for the contact link first.

## Source Reliability
<!-- Which source fills which column, and how reliably. -->
| Column | Source | Hit rate (evidence) |
|--------|--------|---------------------|
| Website | Apollo organisation page | x/y |
| Phone | Website contact page | x/y |
| E-mail | Website contact page / mailto | x/y |

## Process Improvements
<!-- How the web-recon skill flow should improve. -->
- *Example:* On a "please wait" protection page, wait a few seconds and reload; if it still does not pass, mark the website as present and leave phone / e-mail empty.

## Last Updated
- YYYY-MM-DD (batch N: n companies, KPI filled x% / website x% / AI x%)
