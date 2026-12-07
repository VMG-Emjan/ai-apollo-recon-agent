[← Back to README](../README.md)

# Setup and reference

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
