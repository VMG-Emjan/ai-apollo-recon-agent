---
name: web-recon
description: >
  Scans an Apollo.io filtered company list and, for each company, pulls the website +
  LinkedIn + employee count + key contacts from Apollo, then visits the company's
  website to collect phone + e-mail and detects whether the company makes AI
  products / does AI work. Writes the result to an .xlsx (plus a backup CSV) table
  that matches the Excel column layout exactly. Uses Playwright MCP: browser_navigate,
  browser_evaluate, browser_snapshot, browser_wait_for, browser_tabs. Triggers:
  "şirket tara", "apollo listesini işle", "iletişim bilgisi topla",
  "AI iş yapıyor mu", "şirket websitelerini kontrol et", "scan companies",
  "process the apollo list", "collect contact info", "does it do AI work",
  "check company websites", /web-recon.
---

# web-recon — Apollo Recon & Data Collection Skill

## Purpose

Apollo.io filtered search (or a company list) → for each company: website +
LinkedIn + employee count + key contacts (from Apollo) + phone + e-mail +
AI status (from the company website) → an Excel-ready **.xlsx** table.

> **Main lesson (batch1, 2026-06-15):** The Apollo org page gives website/LinkedIn/employees/
> leads 100% of the time → the most reliable source. No Google search needed. Phone/email
> are locked in Apollo (credits) → take them from the company website.

## Required Tools (Playwright MCP — load with ToolSearch)

| Tool | What for |
|------|----------|
| `browser_navigate` | Open the Apollo org page / company website |
| `browser_evaluate` | Pull data from the page with JS (the main work tool — faster/cleaner than snapshot) |
| `browser_wait_for` | Apollo leads load async; wait until "Suggested leads" appears |
| `browser_tabs` | Switch between the Apollo companies tab ↔ org tab |
| `browser_snapshot` | Element refs if needed; evaluate is usually enough |
| `browser_press_key` | `Escape` if the Apollo "Quick search" dialog steals focus |

> **Rule:** Pull data with `browser_evaluate`. An Apollo snapshot is ~67KB of noise
> (the Quick search dialog steals focus) → read directly from the DOM with evaluate.

## Prerequisite — Apollo login

Apollo requires a login. The Playwright browser is a separate session.
1. Go to the org link → if it lands on `/login`, ask the user for a **manual login**
   (with Google/email in the open window). Continue when they say "tamam".
2. **Revealing email/phone spends Apollo credits** → default: do not use it, take them from the
   website. If the user says "Apollo kredisi kullan" (use Apollo credits), press the "Access email" button.

## Input

- **Apollo filtered search URL** (`app.apollo.io/#/companies?...`) — preferred.
- Or a list of org links / company names.
- If there is no list, ask the user for one.

## Output — EXACTLY matching the Excel column layout

Primary: **`<outputs>/YYYY-MM-DD_web-recon.xlsx`** (separate columns, opens directly in Excel).
Backup: a `.csv` with the same name (UTF-8 BOM).

Column order:
```
Marka Ismi,Kisi Ismi,Kisi Ismi 2,Telefon no,Telefon no 2,E-Mail,E-Mail 2,WebSitesi,AI Prodducts yes/no,Calisan Sayisi,LinkedIn
```

| Column | Source | Rule |
|--------|--------|------|
| Marka Ismi | Apollo | company name |
| Kisi Ismi | Apollo leads | most senior person (CEO/Founder/Managing Director/GM) |
| Kisi Ismi 2 | Apollo leads | second most senior, otherwise empty |
| Telefon no | website Contact | primary; a `tel:` link is the most reliable |
| Telefon no 2 | website Contact | second one if any, otherwise empty |
| E-Mail | website Contact | primary; `mailto:` is the most reliable |
| E-Mail 2 | website Contact | second one if any, otherwise empty |
| WebSitesi | Apollo | official domain |
| AI Prodducts yes/no | website content | `yes`/`no` — look at the CONTENT, NOT the NAME |
| Calisan Sayisi | Apollo | number (no need for LinkedIn) |
| LinkedIn | Apollo | company LinkedIn URL |

> A cell that cannot be found stays **empty** — never fabricate.

## Flow (repeat for each company)

### 0. Get the company list
In the Apollo companies tab, pull the org links + total count with `browser_evaluate`:
```js
() => {
  const t=document.body.innerText;
  const total=(t.match(/of\s+([\d,]+)\b/)||[])[0];
  const seen=new Set(), companies=[];
  for(const a of document.querySelectorAll('a[href*="/organizations/"]')){
    const href=a.href.split('?')[0], name=a.innerText.trim();
    if(name && !seen.has(href)){seen.add(href); companies.push({name,href});}
  }
  return {total, companies};
}
```
> If the list is >25, pagination (`page=2...`) is required; pull each page in order.

### 1. Apollo org page → website + LinkedIn + employees + leads
1. `browser_navigate` to the org link.
2. `browser_wait_for` text `"Suggested leads"` (async; ~8s).
3. `browser_evaluate`:
```js
() => {
  const out={};
  out.name=document.title.replace(' - Apollo','').trim();
  const ext=[...document.querySelectorAll('a[href]')].map(a=>a.href)
    .filter(h=>/^https?:/.test(h)&&!/apollo\.io/.test(h));
  out.externalLinks=[...new Set(ext)]; // website + linkedin (+ facebook vb)
  const t=document.body.innerText;
  out.employees=(t.match(/([\d,]+)\s+employees/i)||[])[1]||null;
  const i=t.indexOf('Suggested leads');
  out.leadsSeg=i>=0?t.slice(i,i+700):null; // isim + ünvan + departman
  return out;
}
```
4. From `externalLinks`, separate the website (not linkedin/facebook) + the LinkedIn URL.
5. From `leadsSeg`, the 2 most senior people → Kisi Ismi, Kisi Ismi 2 (by title: C-Suite/
   Founder/Director/Manager take priority).

### 2. Company website → phone + email + AI
1. `browser_navigate` to the website. (If Cloudflare shows "Bir dakika lütfen" ("One moment, please"), wait 5-6s/reload.)
2. `browser_evaluate`:
```js
() => {
  const A=[...document.querySelectorAll('a[href]')];
  const mailto=[...new Set(A.filter(a=>a.href.startsWith('mailto:')).map(a=>a.href.slice(7).split('?')[0].trim()))];
  const tel=[...new Set(A.filter(a=>a.href.startsWith('tel:')).map(a=>a.href.slice(4)))];
  const contact=[...new Set(A.filter(a=>/contact|iletisim|iletişim/i.test(a.href+a.innerText)).map(a=>a.href))].slice(0,4);
  const t=document.body.innerText;
  const emails=[...new Set((t.match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g)||[]))];
  const phones=[...new Set((t.match(/(\+?\d[\d\s().\-\/]{8,}\d)/g)||[]))].slice(0,6);
  const kw=['yapay zeka','artificial intelligence','machine learning','makine öğren','deep learning','derin öğren',' LLM','GPT','neural','sinir ağ','chatbot','computer vision','görüntü işleme','data science','veri bilimi','generative','üretken'];
  const aiHits=kw.filter(k=>new RegExp(k,'i').test(t));
  return {mailto,tel,contact,emails,phones,aiHits};
}
```
3. If the homepage has no phone/email, go to the `contact` link and run it again.
4. `mailto`/`tel` take priority (cleanest). Otherwise the text regex. Fill in.
5. **AI label:** if `aiHits` is empty → `no`. If it is not empty, check the **context** — is it a real AI product/
   service, or a name/coincidence? If in doubt → `no` + mention it in the chat.
   > Trap: "AI Turkey" = Animation International (company name), not artificial intelligence.
   > An employee's "AI Content Creator" title ≠ the company has an AI product.

### 3. Accumulate the row
Add the data to the array as an 11-field row.

## At the end — produce the .xlsx (Excel COM, PowerShell)

Because Turkish-locale Excel expects `;`, a CSV piles up into a single column → **write a real .xlsx**:
```powershell
$excel = New-Object -ComObject Excel.Application
$excel.Visible=$false; $excel.DisplayAlerts=$false
$wb=$excel.Workbooks.Add(); $ws=$wb.Worksheets.Item(1); $ws.Name="Sirketler"
# $data = başlık + satırlar (object[,]); $rows,$cols
$range=$ws.Range($ws.Cells.Item(1,1),$ws.Cells.Item($rows,$cols))
$range.NumberFormat="@"          # metin -> telefon baştaki 0/+ korunur
$range.Value2=$arr
$ws.Rows.Item(1).Font.Bold=$true
[void]$ws.Columns.AutoFit()
$wb.SaveAs($xlsx,51); $wb.Close($false); $excel.Quit()  # 51=xlsx
```
Backup: also write a UTF-8 BOM `.csv` from the same data (for Google Sheets/backup).

## At the end — report
- Summary: how many companies, how many websites, how many `yes` AI, which cells are missing.
- Measure KPIs: filled-cell rate, website accuracy, AI label (spot-check).
- File paths (.xlsx + .csv).
- If any company was blocked (Cloudflare/login), list it separately.

## Limits / Caution
- Apollo email/phone reveal spends credits → do not use it by default.
- Never fabricate an email/phone/name; if missing, leave it empty.
- Do not force a Cloudflare/captcha/login wall → mark that the website exists, leave it incomplete, move on.
- Never label AI by looking at the name — look at the content.
- Do not take unnecessary screenshots/snapshots between companies → context bloats; use evaluate.

## Quick start
"web-recon ile şu Apollo listesini tara" ("scan this Apollo list with web-recon") → verify the Apollo login →
pull the org list → process company by company → produce .xlsx + .csv → report KPIs.
