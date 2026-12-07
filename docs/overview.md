[← Back to README](../README.md)

# Overview and features

A Claude Code agent and `web-recon` skill that turns a filtered Apollo.io company list into a spreadsheet of leads. From Apollo it takes each company's website, LinkedIn page, employee count and most senior people. From the company's own website it takes a phone number, an e-mail address and a yes/no flag for whether the company works on AI.

## Overview

The project has two parts, both written in Markdown and run by Claude Code with Playwright MCP:

- **[`web-recon/SKILL.md`](../web-recon/SKILL.md)** is the skill. It controls the browser, reads page data with JavaScript and writes the spreadsheet.
- **[`veri-analizi-agent/`](../veri-analizi-agent/)** ("data analysis agent") runs the skill and reports results and KPIs. It also improves the skill over time, following set rules.

Additional docs: [IS_TANIMI_VE_KULLANIM.txt](../IS_TANIMI_VE_KULLANIM.txt) (what it does and how to use it) and [KURULUM.md](../KURULUM.md) (installation).

## Features

- Reads the company list straight from an Apollo search URL, page by page when there are more than 25 results
- Picks the two most senior contacts from Apollo's suggested leads, with C-suite, founders and directors first
- Finds a phone number and e-mail on the company website. It checks `tel:` and `mailto:` links first, then the page text, then the contact page.
- Marks whether the company actually works on AI, using a keyword search in English and Turkish followed by a context check
- Spends no Apollo credits unless the user asks; contact details come from public websites
- Writes an `.xlsx` file, a UTF-8 CSV backup and a short report at the end of each run
