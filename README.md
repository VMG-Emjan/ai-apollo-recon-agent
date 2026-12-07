<div align="center">

<img src="docs/assets/logo.svg" alt="Apollo Recon Agent logo" width="120">

# Apollo Recon Agent

**Turn a filtered Apollo.io company list into a clean lead spreadsheet.**

A Claude Code agent and `web-recon` skill that reads each company from Apollo, then its own website.<br />
It fills an 11-column Excel layout, never invents a cell and never sends a message.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill%20%2B%20agent-d97757?style=flat-square)](web-recon/SKILL.md)
[![Playwright MCP](https://img.shields.io/badge/Playwright-MCP-2ead33?style=flat-square)](https://github.com/microsoft/playwright-mcp)
[![Output](https://img.shields.io/badge/output-.xlsx%20%2B%20.csv-217346?style=flat-square)](docs/reference.md)
[![No credits](https://img.shields.io/badge/Apollo%20credits-not%20used%20by%20default-f4c430?style=flat-square)](docs/safety.md)

<sub>**English** · [Türkçe sürüm (Releases)](https://github.com/VMG-Emjan/ai-apollo-recon-agent/releases/tag/turkce)</sub>

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/safety.md"><img alt="Safety and rules" src="https://img.shields.io/badge/Safety%20and%20rules-24292f?style=for-the-badge" height="40"></a> <a href="docs/architecture.md"><img alt="How it works" src="https://img.shields.io/badge/How%20it%20works-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="Apollo search, Apollo company page, company website, 11-column row, xlsx and csv with a KPI report." width="1000" />

<sub>One company at a time: Apollo for who they are, their own website for how to reach them.</sub>

<img src="docs/assets/readme/screen-extractor.jpg" alt="Output of the web-recon step 2 extractor on two fictitious local pages." width="1000" />

<sub>Real output of the skill's own website extractor (step 2 of `SKILL.md`), run on two fictitious pages served on localhost. No Apollo or third-party site was contacted.</sub>

</div>

## What Apollo Recon Agent does

Building a lead list from Apollo by hand means opening every company, copying its website and people, then
hunting for a phone number and e-mail on its site. This project gives Claude Code a skill that does that
loop through Playwright MCP and an agent that runs it, reports KPIs and improves the skill under set rules.
You log in to Apollo yourself; the skill only reads.

| Part | What it does |
|---|---|
| [`web-recon/SKILL.md`](web-recon/SKILL.md) | Browser flow, JavaScript extractors, Excel export |
| [`veri-analizi-agent/`](veri-analizi-agent/) | Runs the skill, reports results and KPIs, journals skill changes |
| Company list | Read from an Apollo search URL, page by page past 25 results |
| Contacts | Two most senior people from Apollo's suggested leads |
| Phone / e-mail | `tel:` and `mailto:` links first, then page text, then the contact page |
| AI flag | English and Turkish keywords, then a context check (names do not count) |
| Output | `YYYY-MM-DD_web-recon.xlsx`, a UTF-8 CSV backup and a short report |

## Get started

You need Claude Code, Playwright MCP and an Apollo.io account (you log in manually). `.xlsx` output needs Excel on Windows; otherwise the skill writes CSV only.

1. Copy `web-recon/` to `~/.claude/skills/web-recon/` and restart Claude Code.
2. Optionally copy `veri-analizi-agent/` into your agent workspace.
3. Run `/web-recon <apollo-search-url>`, log in when the Apollo login page appears and reply "tamam".

Full steps: [setup and reference](docs/reference.md#getting-started) and [KURULUM.md](KURULUM.md).

## Showcases

### Phone, e-mail and AI flag from a company website

<img src="docs/assets/readme/extractor.svg" alt="The step 2 extractor finds mailto, tel, contact links and AI keywords; a company called AI Turkey with no AI content gets AI = no." width="800" />

<img src="docs/assets/readme/screen-extractor.jpg" alt="JSON results of the step 2 extractor for the two fictitious pages." width="800" />

<sub>Real output of the JavaScript in `SKILL.md` step 2, run with Playwright on two fictitious local pages (example.com addresses, 555 test number).</sub>

The second page is the trap the skill warns about: a studio called "AI Turkey" that makes animation. The
extractor finds no AI keywords in its content, so the company is marked `no`.

### Exactly the target Excel layout

<img src="docs/assets/readme/layout.svg" alt="The 11 output columns and where each comes from." width="800" />

<img src="docs/assets/readme/screen-output-layout.jpg" alt="The output section of web-recon/SKILL.md rendered by GitHub." width="800" />

<sub>The output contract as written in `web-recon/SKILL.md`, rendered with GitHub's Markdown API.</sub>

### Rules the agent works under

<img src="docs/assets/readme/screen-rules.jpg" alt="veri-analizi-agent/RULES.md rendered by GitHub: what the agent can and cannot do, and when it hands off." width="800" />

<sub>`veri-analizi-agent/RULES.md` rendered with GitHub's Markdown API (first screen).</sub>

## How it works

The skill reads pages with `browser_evaluate` instead of snapshots, because Apollo snapshots are about 67 KB of
noise. Each company becomes one 11-column row; the rows go to Excel through COM automation and to a CSV backup.
[Flow, output columns and AI detection →](docs/architecture.md)

## Quality

- The step 2 extractor was run for this README on fictitious local pages (screenshot above).
- `AGENT.md` sets KPI targets (≥70% cells filled, ≥85% websites correct, ≥90% AI flags correct). The docs report one first batch of 10 companies at 80%, 100% and 100%, measured by the author.
- There are no automated tests: the project is Markdown instructions plus JavaScript snippets.

## Known limitations

- Depends on Apollo's current interface and on company websites being reachable.
- `.xlsx` export only works on Windows with Excel installed.
- The output contains business contact details: follow Apollo's terms and data-protection law.

More in [status and limitations](docs/limitations.md).

## Documentation

| Page | Contents |
|---|---|
| [Overview and features](docs/overview.md) | The two parts and the feature list |
| [How it works](docs/architecture.md) | Flow, output columns, AI detection |
| [Safety and rules](docs/safety.md) | Rules from `AGENT.md`, `RULES.md` and `SKILL.md` |
| [Setup and reference](docs/reference.md) | Tech stack, getting started, project structure |
| [Status and limitations](docs/limitations.md) | KPIs, dependencies, missing files |
| [IS_TANIMI_VE_KULLANIM.txt](IS_TANIMI_VE_KULLANIM.txt) · [KURULUM.md](KURULUM.md) | Usage and installation (Turkish) |
