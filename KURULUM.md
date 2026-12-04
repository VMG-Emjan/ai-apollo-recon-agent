# Transfer Package — Data Analysis Agent + web-recon Skill

This folder was prepared to be moved to another system. Contents:

```
Chrome/
├── web-recon/
│   └── SKILL.md              ← Claude Code skill (Apollo → .xlsx veri toplama)
└── veri-analizi-agent/       ← Agent (skill'i yönetir, raporlar)
    ├── AGENT.md  HEARTBEAT.md  RULES.md  MEMORY.md
    ├── skills/WEB_RECON.md   ← skill'e pointer
    └── outputs/              ← batch1 örnek çıktı (.xlsx + .csv)
```

(`web-recon/SKILL.md` is the Claude Code skill that collects Apollo data into `.xlsx`; `veri-analizi-agent/` is the agent that manages the skill and reports; `skills/WEB_RECON.md` is a pointer to the skill; `outputs/` holds the batch1 sample output.)

## Installation on the New System

### 1. Place the skill
Copy the `web-recon/` folder into the Claude Code skills directory:
```
<yeni-sistem>/.claude/skills/web-recon/SKILL.md
```
Windows: `C:\Users\<kullanici>\.claude\skills\web-recon\SKILL.md`
Mac/Linux: `~/.claude/skills/web-recon/SKILL.md`

Restart the Claude Code session → the skill is loaded as `/web-recon`.

### 2. Place the agent
Copy the `veri-analizi-agent/` folder into the agent workspace:
```
<workspace>/Agent Dosyaları/agents/veri-analizi-agent/
```
Add a row to `AGENT_REGISTRY.md` (status: Active).

### 3. Requirements
- **Playwright MCP** must be installed (browser tools). It is defined in `.mcp.json`.
- **Microsoft Excel** must be installed (.xlsx output uses Excel COM). Without Excel
  the skill produces CSV only — skip the xlsx step in SKILL.md.
- **Apollo.io account** — a manual login is requested while the skill runs.

### 4. WEB_RECON.md pointer path
`veri-analizi-agent/skills/WEB_RECON.md` points to the skill at the path `~/.claude/skills/web-recon/SKILL.md`.
If the path is different on the new system, update the pointer.

## Running
```
"veri-analizi-agent ile şu Apollo listesini tara: <apollo-search-url>"
```
(“Use veri-analizi-agent to scan this Apollo list: <apollo-search-url>”)
or run the HEARTBEAT.md loop. Flow: Apollo login → org list →
company by company (Apollo data + website contact details + AI detection) → .xlsx + .csv → KPI report.

## Current KPI Baseline (batch1, 10 companies)
- Filled cells: 80% · Website accuracy: 100% · AI label: 100%
