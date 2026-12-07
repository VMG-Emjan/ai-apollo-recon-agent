# Heartbeat: Data Analysis Agent (Veri Analizi Agenti)

## Schedule
On demand: triggered when a human puts a new company list into `data/imports/`.
Also a weekly review (go over the skill's quality).

## Each Cycle

### 1. Read Context
- Is there a new, unprocessed list in `data/imports/`?
- Read the latest journal entries: what was left over or failed in the last scan?
- Read `MEMORY.md`: which source is reliable, which pitfalls are known.

### 2. Assess State
- Is there a list to process? If not → wait / do the weekly review.
- How many companies are in the list? Split it into batches (e.g. 10 each) so the context does not bloat.
- If a batch was left half-done, continue where it stopped.

### 3. Execute Skill
Decision tree:
- New list in `data/imports/` → run **web-recon** (company by company).
- No list and no pending batch → weekly review (below).
- The skill keeps failing at the same step → stop, write to the journal, ask the human.

Run it by following the `~/.claude/skills/web-recon/SKILL.md` flow. For each company:
website → contact details → AI → LinkedIn → write the row. Output: CSV in `outputs/`.

### 4. Log to Journal
- How many companies were scanned this cycle, how many complete / incomplete.
- Which companies hit a captcha or login wall (manual list).
- Next step: remaining batch / report / skill improvement proposal.

## Weekly Review

### 1. Gather Data
- Collect the week's CSVs from `outputs/`.

### 2. Score Against Targets
| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Filled-cell rate | ≥70% | | |
| Website accuracy (spot check of 10) | ≥85% | | |
| AI label accuracy (spot check of 10) | ≥90% | | |

### 3. Analyze Wins and Misses
- **Wins:** which source or search pattern filled the most cells? → MEMORY.md.
- **Misses:** which column stayed empty most often, and why? → hypothesis in MEMORY.md.

### 4. Update Memory
Add each confirmed pattern to the matching section of MEMORY.md.

### 5. Skill Improvement Loop
Recurring gap or error → propose a concrete change to the `web-recon` SKILL.md:
first write the reason to the journal, then edit, then note the change in the journal.

### 6. Log Weekly Summary to Journal
- Companies scanned, status against targets, biggest insight, proposal for next week.

## Monthly Review
- Trend of the 4 weekly reviews: is the filled-cell rate going up?
- Do the targets need adjusting?

## Escalation Rules
- A KPI drops 2+ weeks in a row.
- The skill systematically cannot fill a column (e.g. phone) → a new source or skill is needed.
- A captcha or login wall keeps blocking the scan.
- The list is ambiguous or broken (company names unreadable).

## Rules
- Read the journal before acting.
- One batch per cycle: split for context control.
- Never fabricate data; missing = empty + reason.
- Do no work that does not serve web-recon's goal.
