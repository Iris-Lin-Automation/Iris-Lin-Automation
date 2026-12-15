# Iris Lin

[简体中文](./README.zh-CN.md)

**Applied AI & Automation Engineer**

Building AI-powered applications and reliable business automation workflows.

Python / FastAPI / TypeScript / React /  
LLM Integration / Agent Workflows /  
PostgreSQL / Workflow Automation

📍 Guangdong, China · Open to remote / full-time / contract  
✉️ [l13288435197@gmail.com](mailto:l13288435197@gmail.com) · [GitHub](https://github.com/Iris-Lin-Automation)

I design and ship systems that connect LLMs to real operational data — with clear APIs, automated pipelines, and human review where decisions are irreversible.

---

## Featured Projects

### 1. Nova Flow — B2B AI Workbench

<a href="https://novaflow-desk.vercel.app/workbench">
  <img src="./assets/nova-flow-workbench.png" alt="Nova Flow inquiry workbench" width="820" />
</a>

**Problem**  
B2B export teams lose time when inquiries arrive across channels: triage is manual, English replies are slow, and pricing / payment terms must stay under human control.

**What I Built**  
A production-style inquiry workbench with queue management, customer context, AI English draft generation, pre-send quality checks, and human approval — plus a public landing site.

**Engineering Highlights**
- Inquiry path: ingest → customer match → knowledge retrieval → draft → quality gate → status / follow-ups
- Operator-facing UI (queue, overdue flags, audit-oriented review), not a notebook prototype
- Optional Neon Postgres persistence; in-memory store when no database is configured

**Architecture**
```text
Next.js (landing + API routes)
  ├── /workbench SPA → /api/workbench/*
  ├── retrieve / reply / quality-gate modules
  └── Neon Postgres (optional) | in-memory demo store
```

**Verification**
- Public workbench and landing are reachable
- Unit tests for retrieval, scoring, quality review, and demo store (`tests/`)

**Limitations**
- WhatsApp is not a live production inbox in the current build
- Price and payment terms require human confirmation before send
- Without `DATABASE_URL`, the workbench runs on demo data

**Live Demo:** [Workbench](https://novaflow-desk.vercel.app/workbench) · [Landing](https://nova-flow-dusky.vercel.app)  
**Source Code:** [Iris-Lin-Automation/nova-flow](https://github.com/Iris-Lin-Automation/nova-flow)

---

### 2. Remote Work Radar — Job Intelligence & Telegram Delivery

<img src="./assets/remote-work-radar-telegram.jpg" alt="Remote Work Radar Telegram bot pushing filtered job alerts" width="420" />

**Problem**  
Remote job feeds are noisy. Candidates spend hours on listings that are not truly remote, poorly matched, or unclear about hiring people based in China (visa / EOR / contractor).

**What I Built**  
An automated radar pipeline that scrapes and ingests multi-source listings, applies layered filters and LLM scoring, then **pushes qualified jobs to Telegram** with daily health reports. The screenshot above is a real bot delivery surface (scheduled scan status, scrape counts, threshold pass, and job cards such as Standard Chartered openings).

**Engineering Highlights**
- End-to-end cycle: scrape / ingest → Layer-1 filters → score threshold → Telegram push
- Operational signals in-chat (e.g. scraped volume, 24h new posts, visa / low-score removals, over-threshold count)
- Explicit verify step for China hireability (EOR / contractor) before apply decisions
- Optional Postgres persistence, n8n workflow assets, GitHub Actions scheduling, Telegram Worker path

**Architecture**
```text
Job sources (RSS / ATS / career sites / communities)
  → ingest & dedupe scripts
  → rule filters + LLM scoring
  → PostgreSQL / local JSON state
  → Telegram bot alerts + daily radar report
```

**Verification**
- Live Telegram delivery evidenced by bot messages (daily report + job cards)
- Jest + ESLint configured; cloud / health scripts under `scripts/`
- Scheduled-scan style operation reflected in radar daily reports

**Limitations**
- No public web UI URL in this profile (delivery channel is Telegram / local run)
- Depends on configured LLM keys, Telegram bot token, and source availability
- Scraping must respect each site’s terms and rate limits
- LLM JSON validation can fail on messy posts (bot surfaces parse errors instead of silent drop)

**Live Demo:** Telegram bot delivery (see screenshot) · run locally via repo scripts  
**Source Code:** [Iris-Lin-Automation/remote-work-radar](https://github.com/Iris-Lin-Automation/remote-work-radar)

---

### 3. Heal Companion — Long-term Memory Chat App

<a href="https://heal-companion.onrender.com">
  <img src="./assets/heal-chat.png" alt="Heal Companion chat interface" width="420" />
</a>

**Problem**  
Most chatbots forget preferences and important events across sessions, so personalization breaks and users cannot audit what the system “remembers.”

**What I Built**  
A full-stack companion app with account isolation, streaming chat, structured long-term memory (view / edit / delete), and a React front end. Auth and data prefer Supabase; local file storage is available as a fallback.

**Engineering Highlights**
- FastAPI SSE streaming chat + OpenAI-compatible `/v1` entrypoint
- Memory extract / merge after turns; notebook UI for user control
- JWT-based isolation by user `sub`; optional browser-side model key (BYOK)

**Architecture**
```text
React (Vite) → FastAPI
               ├── Supabase Auth (JWT)
               ├── Postgres memories / messages (or local file store)
               └── LLM (DeepSeek / OpenAI-compatible)
```

**Verification**
- Public app: [heal-companion.onrender.com](https://heal-companion.onrender.com) (login required)
- pytest suite under `tests/`

**Limitations**
- Render free tier may cold-start on first open
- Memory recall is keyword-based (not a vector database)
- Production quality depends on configured Supabase and model keys

**Live Demo:** [heal-companion.onrender.com](https://heal-companion.onrender.com)  
**Source Code:** [Iris-Lin-Automation/heal-companion](https://github.com/Iris-Lin-Automation/heal-companion)

---

## Additional Projects

| # | Project | Focus | Links |
| --- | --- | --- | --- |
| 4 | **GlassPortal** | Notion → branded client portals (passcode, sync, PDF) | [Demo](https://glassportal.vercel.app) · [Source](https://github.com/Iris-Lin-Automation/glassportal) |
| 5 | **Qianchuan Assistant** | E-commerce metrics + Feishu daily/weekly cards (RPA-assisted) | [Source](https://github.com/Iris-Lin-Automation/qianchuan-assistant) · [Case video](https://nova-flow-dusky.vercel.app/demo/qianchuan) |
| 6 | **B2B Lead Generation** | Lead cleaning + LLM outreach drafts for human review | [Source](https://github.com/Iris-Lin-Automation/b2b-lead-generation) |
| 7 | **AI Product Intelligence** | Evidence-based Research → Design → Build workbench | [Source](https://github.com/Iris-Lin-Automation/ai-product-intelligence) |

---

## Contact

Email: [l13288435197@gmail.com](mailto:l13288435197@gmail.com)  
GitHub: [github.com/Iris-Lin-Automation](https://github.com/Iris-Lin-Automation)

Open to a live walkthrough or a short paid trial task.
