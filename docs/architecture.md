[← Back to README](../README.md)

# How it works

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
