# Iris Lin

**Applied AI & Automation Engineer**

Building AI-powered applications and reliable business automation workflows.

Python · FastAPI · TypeScript · React · Next.js · LLM Integration · Agent Workflows · API Integration · PostgreSQL · Workflow Automation

📍 Guangdong, China · Open to remote / full-time / contract  
✉️ [l13288435197@gmail.com](mailto:l13288435197@gmail.com) · [GitHub](https://github.com/Iris-Lin-Automation)

I build systems that connect LLMs to real business data and workflows — with clear APIs, human review where decisions matter, and demos you can open without a local setup.

---

## Featured Projects

### 1. Nova Flow — B2B AI Workbench

<a href="https://novaflow-desk.vercel.app/workbench">
  <img src="./assets/nova-flow-workbench.png" alt="Nova Flow inquiry workbench" width="820" />
</a>

**Problem**  
Export / B2B teams lose time when inquiries arrive from email and other channels: triage is manual, English replies are slow, and price / payment terms must stay under human control.

**What I Built**  
An inquiry workbench with queue management, customer context, AI English draft generation, quality checks before send, and a human approval step. Also shipped a public landing site and case demos.

**Engineering Highlights**
- End-to-end inquiry path: ingest → customer match → knowledge retrieval → draft → quality gate → status / follow-ups
- Productized UX for recruiters and operators (not a notebook demo)
- Optional persistence via Neon Postgres; works in in-memory mode when no database is configured

**Architecture**
```text
Next.js (landing + API routes)
  ├── /workbench SPA  →  /api/workbench/*
  ├── reply / retrieve / quality-gate modules
  └── Neon Postgres (optional)  or  in-memory demo store
```

**Verification**
- Live workbench and landing are publicly reachable
- Unit tests under `tests/` for retrieval / scoring / quality review / demo store
- Known limits: WhatsApp is not a live production channel; price and payment terms require human confirmation; without `DATABASE_URL` the workbench uses demo data

**Live Demo:** [Workbench](https://novaflow-desk.vercel.app/workbench) · [Landing](https://nova-flow-dusky.vercel.app)  
**GitHub:** [Iris-Lin-Automation/nova-flow](https://github.com/Iris-Lin-Automation/nova-flow)

---

### 2. Remote Work Radar — Job Intelligence Pipeline

**Problem**  
Remote job boards are noisy. Candidates waste time on listings that are not truly remote, poorly matched, or unsuitable for applicants based in China.

**What I Built**  
A multi-source aggregation and scoring pipeline: ingest listings, apply hard filters (including China eligibility signals), score matches with an LLM, persist results, and notify via Telegram. Includes Docker Postgres setup, n8n workflow assets, and GitHub Actions scheduling scripts.

**Engineering Highlights**
- Script-first pipeline (`scripts/run-radar-cycle.js` and related fetch / match / notify modules)
- Layered filtering before LLM scoring to control cost and noise
- Optional Postgres persistence + local JSON state; Cloudflare Worker path for Telegram webhook

**Architecture**
```text
Job sources (RSS / ATS / career sites)
  → ingest & dedupe scripts
  → rule filters + LLM scoring
  → PostgreSQL / local JSON
  → Telegram notify (optional Worker)
```

**Verification**
- Jest + ESLint configured (`npm test` / `npm run lint`)
- GitHub Actions workflow assets for periodic runs
- Known limits: **no public web demo URL** in this profile; production depends on configured API keys and source availability; treat site TOS / rate limits carefully when running crawlers

**Live Demo:** Source / local run only (no public hosted UI linked here)  
**GitHub:** [Iris-Lin-Automation/remote-work-radar](https://github.com/Iris-Lin-Automation/remote-work-radar)

---

### 3. Heal Companion — Long-term Memory Chat App

<a href="https://heal-companion.onrender.com">
  <img src="./assets/heal-chat.png" alt="Heal Companion chat UI" width="420" />
</a>

**Problem**  
Typical chatbots forget user preferences and important events across sessions, so conversations feel shallow and hard to personalize safely.

**What I Built**  
A full-stack companion app with account isolation, streaming chat, structured long-term memory (view / edit / delete), and a React front end. Auth and data prefer Supabase; local file storage is available as a fallback.

**Engineering Highlights**
- FastAPI SSE streaming chat + OpenAI-compatible `/v1` entrypoint
- Memory extract / merge after conversation turns; notebook UI for user control
- JWT-based user isolation (`sub`); optional BYOK model key in the browser

**Architecture**
```text
React (Vite)  →  FastAPI
                  ├── Supabase Auth (JWT)
                  ├── Postgres memories / messages (or data/users file store)
                  └── LLM (DeepSeek / OpenAI-compatible)
```

**Verification**
- Live app: [heal-companion.onrender.com](https://heal-companion.onrender.com) (login required; Render free tier may cold-start)
- pytest coverage under `tests/`
- Known limits: cold starts on free hosting; memory recall is keyword-based (not a vector DB); production depends on configured Supabase / model keys

**Live Demo:** [heal-companion.onrender.com](https://heal-companion.onrender.com)  
**GitHub:** [Iris-Lin-Automation/heal-companion](https://github.com/Iris-Lin-Automation/heal-companion)

---

## Secondary Projects

| Project | One-liner | Links |
| --- | --- | --- |
| **GlassPortal** | Notion pages → branded client portals (passcode, sync, PDF) | [Demo](https://glassportal.vercel.app) · [Repo](https://github.com/Iris-Lin-Automation/glassportal) |
| **Qianchuan Assistant** | E-commerce metrics cleanup + Feishu daily / weekly cards (RPA-assisted) | [Repo](https://github.com/Iris-Lin-Automation/qianchuan-assistant) · [Case video](https://nova-flow-dusky.vercel.app/demo/qianchuan) |
| **B2B Lead Generation** | Rule-based lead cleaning + LLM outreach drafts for human review | [Repo](https://github.com/Iris-Lin-Automation/b2b-lead-generation) |
| **AI Product Intelligence** | Evidence-based Research → Design → Build workbench for AI products | [Repo](https://github.com/Iris-Lin-Automation/ai-product-intelligence) |

---

## How I Work

- Ship **runnable demos** and readable repos, not slide-only narratives
- Keep **humans in the loop** for irreversible actions (pricing, outreach send, approvals)
- Prefer **clear module boundaries**: API routes / scripts / stores with testable units
- Document **limits honestly** (cold start, demo data, missing channels)

---

## Contact

Email: [l13288435197@gmail.com](mailto:l13288435197@gmail.com)  
GitHub: [github.com/Iris-Lin-Automation](https://github.com/Iris-Lin-Automation)

Happy to walk through a live demo or complete a short paid trial task.

---

<details>
<summary><strong>中文简介</strong></summary>

<br/>

**Iris Lin｜Applied AI & Automation Engineer**  
做 AI 应用与可靠的业务自动化：LLM 接入、Agent / 工作流、前后端交付与可演示上线。

**代表项目**
1. **Nova Flow** — 外贸询盘工作台（队列、草稿、人审）· [工作台](https://novaflow-desk.vercel.app/workbench)
2. **Remote Work Radar** — 远程岗位聚合与匹配流水线 · [源码](https://github.com/Iris-Lin-Automation/remote-work-radar)
3. **Heal Companion** — 长期记忆对话应用 · [体验](https://heal-companion.onrender.com)

次级：GlassPortal、千川助手、B2B 线索草稿、AI Product Intelligence。

邮箱：l13288435197@gmail.com

</details>
