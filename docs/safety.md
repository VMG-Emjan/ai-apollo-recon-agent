[← Back to README](../README.md)

# Safety and rules

## Safety and rules

These rules come from [`AGENT.md`](../veri-analizi-agent/AGENT.md), [`RULES.md`](../veri-analizi-agent/RULES.md) and `SKILL.md`:

- Never invents data. Cells it cannot fill stay empty.
- Uses Apollo's paid reveal for e-mails and phone numbers only when the user explicitly asks.
- Does not try to get past CAPTCHAs, login walls or Cloudflare checks. It records that the site exists, leaves the gaps and moves on.
- Never sends e-mails or messages. It only collects data and reports.
- Does not decide which companies or sectors to target; a person provides the list.
- Before changing the skill, it writes the reason in its journal.
- Output files start with the date, so existing files are never overwritten.
- It hands control back to a person when a column keeps coming back empty, a login wall keeps blocking it, the list is broken, or KPIs fall without a clear reason.
