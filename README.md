# 🤖 AI Job Search Agent — Scraper, Matcher & Auto-Apply

An **autonomous, self-hosted job-hunting agent** built in **n8n**. On a schedule it scrapes
job offers from **7 different sources**, de-duplicates them, fetches the full job description,
scores each one against my CV using a **local LLM (Ollama)**, and emails me the matched offers
with a ready-to-paste application packet.

> Built end-to-end on my own homelab server (Docker + n8n + Ollama + SQLite). No paid APIs required —
> the matching runs on a locally-hosted model.

---

## ✨ What it does

```
                         ┌──────────────────────────────────────────────┐
   Interval (30 min) ──▶ │  SCRAPE 7 SOURCES                             │
                         │  JustJoin · NoFluffJobs · Pracuj.pl · LinkedIn│
                         │  RocketJobs · RemoteOK · Useme                │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  MERGE & NORMALISE (JS)                       │
                         │  • unify schema across all sources            │
                         │  • de-dupe against SQLite (stable hash IDs)   │
                         │  • profile-keyword + commute-aware location    │
                         │  • round-robin interleave, cap N offers       │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  FETCH FULL JOB DESCRIPTION (per offer)       │
                         │  strip HTML → plain text, fallback to skills  │
                         │  → the LLM scores on REAL requirements        │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  LLM MATCHER (Ollama · qwen2.5:7b)            │
                         │  scores each offer 0–100 vs. candidate profile│
                         │  strict rubric → JSON {score, reason, …}      │
                         └───────────────────────┬──────────────────────┘
                                                 ▼
                         ┌──────────────────────────────────────────────┐
                         │  STORE (SQLite)  +  IF score ≥ 60             │
                         │  (freelance gigs bypass the threshold)        │
                         │           ▼                                   │
                         │  READ CV → EMAIL me the offer + prefilled     │
                         │  application data → mark as "sent"            │
                         └──────────────────────────────────────────────┘
```

## 🧠 Key engineering details

- **Multi-source aggregation** — 7 portals behind one pipeline, each with its own API quirks
  (JSON APIs, a POST `infiniteSearch` endpoint, raw-HTML scraping for LinkedIn/Useme, and a local
  proxy micro-service for Pracuj.pl, which blocks bots). LinkedIn is queried across **several
  CV-derived search phrases**, not a single keyword, for much wider coverage.
- **Full-description enrichment** — before scoring, each offer's page is fetched and stripped to
  plain text so the LLM judges the *real* requirements (years of experience, work mode, language) —
  with a graceful fallback to the scraped skill tags when a page is a SPA or blocks the request.
- **Deterministic de-duplication** — stable, hash-based offer IDs persisted in **SQLite** so the same
  job is never processed (or emailed) twice. Old rows auto-expire after 30 days.
- **Local-LLM scoring** — an Ollama `qwen2.5:7b-instruct` model grades each offer against a detailed
  candidate rubric and returns structured JSON. A dedicated parser hardens against malformed LLM
  output (code-fences, partial JSON, missing fields) so a bad generation never breaks the run.
- **Resilience** — every network node uses `continueRegularOutput` on error, so one dead source
  never kills the pipeline. The LLM node retries up to 3× with back-off.

## 🎯 Matching intelligence

The scoring rubric is tuned to a specific candidate profile and hard-rejects (score < 25) offers that:

- require **3+ years of commercial experience**, or are tagged Senior / Lead / Principal / Staff / Architect;
- are **region-locked outside Poland** (e.g. "US only", India) — even when labelled "remote";
- require **fluency in a third language** (German, French, …);
- use an **off-profile stack** (Java, .NET, Go, heavy MLOps, industrial automation, …);
- are **on-site / hybrid outside commuting range** (only Silesia + Kraków accepted; full-remote always OK).

Unknown locations default to *reject*, so stray small-town on-site roles don't slip through.
Freelance gigs (Useme) **bypass the score threshold** — they're valuable for building commercial
experience — while still passing a keyword-relevance filter.

## 🛠️ Tech stack

`n8n` · `Python` · `Ollama (local LLM)` · `SQLite` · `Docker` · `JavaScript` · `REST APIs` · `Web scraping` · `SMTP / Gmail`

## 📂 Repo contents

| Path | Description |
|------|-------------|
| `workflows/job-agent.json` | The full n8n workflow, importable into any n8n instance |
| `screenshots/` | Screenshots of the workflow canvas and a sample matched-offer email |

## 🚀 Run it yourself

1. Import `workflows/job-agent.json` into n8n (**Workflows → Import from File**).
2. Create the credentials the nodes reference (SQLite, Ollama, SMTP). **No secrets are stored in this
   file** — they are referenced by name only and must be re-created locally.
3. Point `Read CV File` at your own `cv.pdf` and edit the candidate profile inside the
   **LLM Matcher** node to match your own CV.
4. Make sure an Ollama server with `qwen2.5:7b-instruct` is reachable, then activate the workflow.

## 🗺️ Roadmap

- [ ] **Per-source detail APIs** for SPA boards (LinkedIn / JustJoin / NoFluff) so full descriptions
      are available for every source, not only HTML-serving ones.
- [ ] **Telegram digest** with inline *Applied / Skip / Remind* buttons instead of one email per offer.
- [ ] **Tailored CV & cover-letter generation** per offer (HTML → PDF via Gotenberg).
- [ ] **Application tracking** — follow-up reminders after N days.

## 🔒 A note on privacy

This is a sanitised copy for portfolio purposes: personal contact details and all credentials have
been removed/placeholdered. The workflow logic is unchanged.

---

*Built by [Wiktor Makowski](https://www.linkedin.com/in/wiktor4makowski/) · [GitHub](https://github.com/diablak04)*
