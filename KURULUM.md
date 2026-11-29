# Taşıma Paketi — Veri Analizi Agent + web-recon Skill

Bu klasör başka sisteme taşınmak için hazırlandı. İçindekiler:

```
Chrome/
├── web-recon/
│   └── SKILL.md              ← Claude Code skill (Apollo → .xlsx veri toplama)
└── veri-analizi-agent/       ← Agent (skill'i yönetir, raporlar)
    ├── AGENT.md  HEARTBEAT.md  RULES.md  MEMORY.md
    ├── skills/WEB_RECON.md   ← skill'e pointer
    └── outputs/              ← batch1 örnek çıktı (.xlsx + .csv)
```

## Yeni Sistemde Kurulum

### 1. Skill'i yerleştir
`web-recon/` klasörünü Claude Code skill dizinine kopyala:
```
<yeni-sistem>/.claude/skills/web-recon/SKILL.md
```
Windows: `C:\Users\<kullanici>\.claude\skills\web-recon\SKILL.md`
Mac/Linux: `~/.claude/skills/web-recon/SKILL.md`

Claude Code oturumu yeniden başlat → skill `/web-recon` olarak yüklenir.

### 2. Agent'ı yerleştir
`veri-analizi-agent/` klasörünü agent workspace'ine kopyala:
```
<workspace>/Agent Dosyaları/agents/veri-analizi-agent/
```
`AGENT_REGISTRY.md`'ye satır ekle (status: Active).

### 3. Gereksinimler
- **Playwright MCP** kurulu olmalı (tarayıcı araçları). `.mcp.json`'da tanımlı.
- **Microsoft Excel** kurulu olmalı (.xlsx üretimi Excel COM kullanır). Excel yoksa
  skill yalnızca CSV üretir — SKILL.md'deki xlsx adımını atla.
- **Apollo.io hesabı** — skill çalışırken manuel login istenir.

### 4. WEB_RECON.md pointer yolu
`veri-analizi-agent/skills/WEB_RECON.md` skill'i `~/.claude/skills/web-recon/SKILL.md`
yolundan gösterir. Yeni sistemde yol farklıysa pointer'ı güncelle.

## Çalıştırma
```
"veri-analizi-agent ile şu Apollo listesini tara: <apollo-search-url>"
```
veya HEARTBEAT.md döngüsünü çalıştır. Akış: Apollo login → org listesi →
şirket şirket (Apollo veri + website iletişim + AI tespiti) → .xlsx + .csv → KPI rapor.

## Mevcut KPI Baseline (batch1, 10 şirket)
- Dolu hücre: %80 · Website isabeti: %100 · AI etiketi: %100
