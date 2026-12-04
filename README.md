# Apollo Recon Agent

> 🇹🇷 **Türkçe sürüm:** Bu projenin Türkçe belgeli hâli [Releases → Türkçe sürüm](https://github.com/VMG-Emjan/ai-apollo-recon-agent/releases/tag/turkce) altında. *(A Turkish-language edition is available under Releases.)*

A Claude Code agent and `web-recon` skill that turns a filtered Apollo.io company list into a spreadsheet of leads. From Apollo it takes each company's website, LinkedIn page, employee count and most senior people. From the company's own website it takes a phone number, an e-mail address and a yes/no flag for whether the company works on AI.

<!-- TODO: add demo GIF here -->

## Overview

The project has two parts, both written in Markdown and run by Claude Code with Playwright MCP:

- **[`web-recon/SKILL.md`](web-recon/SKILL.md)** is the skill. It controls the browser, reads page data with JavaScript and writes the spreadsheet.
- **[`veri-analizi-agent/`](veri-analizi-agent/)** ("data analysis agent") runs the skill and reports results and KPIs. It also improves the skill over time, following set rules.

Additional docs: [IS_TANIMI_VE_KULLANIM.txt](IS_TANIMI_VE_KULLANIM.txt) (what it does and how to use it) and [KURULUM.md](KURULUM.md) (installation).

## Features

- Reads the company list straight from an Apollo search URL, page by page when there are more than 25 results
- Picks the two most senior contacts from Apollo's suggested leads, with C-suite, founders and directors first
- Finds a phone number and e-mail on the company website. It checks `tel:` and `mailto:` links first, then the page text, then the contact page.
- Marks whether the company actually works on AI, using a keyword search in English and Turkish followed by a context check
- Spends no Apollo credits unless the user asks; contact details come from public websites
- Writes an `.xlsx` file, a UTF-8 CSV backup and a short report at the end of each run

## How it works

```
Apollo search URL  (the user logs in to Apollo manually)
  0. Companies page → company links + total count
  ── for each company ──
  1. Apollo company page → website, LinkedIn, employee count, suggested leads
  2. Company website     → tel/mailto links, e-mails, phones, AI keyword matches
  3. Build an 11-column row
  ──
  .xlsx + .csv → report: companies, websites found, AI = yes, missing cells, blocked sites
```

The skill reads data with `browser_evaluate` instead of page snapshots. Apollo snapshots are large (about 67 KB) and full of noise, which fills up the model's context.

**Output columns:** `Marka Ismi` (company), `Kisi Ismi` and `Kisi Ismi 2` (top two contacts), `Telefon no` and `Telefon no 2`, `E-Mail` and `E-Mail 2`, `WebSitesi`, `AI Prodducts yes/no`, `Calisan Sayisi` (employee count) and `LinkedIn`. Company, contacts, website, employee count and LinkedIn come from Apollo; phones, e-mails and the AI flag come from the company website. Headers are kept exactly as written, including the misspelled `Prodducts`, because the output has to match the target Excel layout.

**AI detection:** the skill searches the page text for terms such as "artificial intelligence", "machine learning", "LLM", "GPT", "chatbot", "computer vision", "generative" and their Turkish equivalents. If nothing matches, the company is marked `no`. Any match is then checked in context: "AI" in the company name, or one employee's AI job title, is not enough. Doubtful cases are marked `no` and mentioned in the chat.

## Safety and rules

These rules come from [`AGENT.md`](veri-analizi-agent/AGENT.md), [`RULES.md`](veri-analizi-agent/RULES.md) and `SKILL.md`:

- Never invents data. Cells it cannot fill stay empty.
- Uses Apollo's paid reveal for e-mails and phone numbers only when the user explicitly asks.
- Does not try to get past CAPTCHAs, login walls or Cloudflare checks. It records that the site exists, leaves the gaps and moves on.
- Never sends e-mails or messages. It only collects data and reports.
- Does not decide which companies or sectors to target; a person provides the list.
- Before changing the skill, it writes the reason in its journal.
- Output files start with the date, so existing files are never overwritten.
- It hands control back to a person when a column keeps coming back empty, a login wall keeps blocking it, the list is broken, or KPIs fall without a clear reason.

## Tech stack

Claude Code (skills and agents), Playwright MCP (`browser_navigate`, `browser_evaluate`, `browser_wait_for`, `browser_tabs`), JavaScript for reading page content, and PowerShell with Excel COM automation for `.xlsx` output, plus CSV.

## Getting started

You need Claude Code, Playwright MCP and an Apollo.io account (you log in manually). Producing `.xlsx` files also needs Microsoft Excel on Windows; without it, the skill writes CSV only.

1. Copy `web-recon/` to `~/.claude/skills/web-recon/` and restart Claude Code. The skill then appears as `/web-recon`.
2. Optionally, copy `veri-analizi-agent/` into your agent workspace. If the skill lives somewhere else, update the path in `skills/WEB_RECON.md`.
3. Run either of these:
   ```
   /web-recon <apollo-search-url>
   ```
   ```
   Use veri-analizi-agent to scan this Apollo list: <apollo-search-url>
   ```
   When the browser reaches Apollo's login page, log in yourself and reply "tamam" (OK). The results are saved as `outputs/YYYY-MM-DD_web-recon.xlsx` and `.csv`.

## Project structure

```
web-recon/SKILL.md            the skill: flow, JavaScript extractors, Excel export
veri-analizi-agent/
├── AGENT.md                  mission, KPIs, input/output contracts
├── RULES.md                  limits, when to hand off to a person, file safety
└── skills/WEB_RECON.md       pointer to the installed skill
KURULUM.md                    installation
IS_TANIMI_VE_KULLANIM.txt     what it does and how to use it
```

## Status and limitations

- KPI targets in `AGENT.md`: at least 70% of cells filled, at least 85% of websites correct and at least 90% of AI flags correct, checked by sampling. The docs report one first batch of 10 companies at 80%, 100% and 100%. That is a small sample measured by the author.
- It depends on Apollo's current interface (for example, the "Suggested leads" section) and on company websites being reachable.
- `.xlsx` export only works on Windows with Excel installed.
- `KURULUM.md` mentions `HEARTBEAT.md`, `MEMORY.md` and sample outputs that are not in this repo.
- The output contains business contact details. Follow Apollo's terms and data-protection law when you use it.
- Related project: `auto-n8n-email-outreach` reads this column layout, with an added `Gönderildi` (sent) status column.
