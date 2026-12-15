# Iris Lin

[English Version](./README.md)

**Applied AI & Automation Engineer**

构建 AI 应用，以及可稳定运行的业务自动化工作流。

Python / FastAPI / TypeScript / React /  
LLM Integration / Agent Workflows /  
PostgreSQL / Workflow Automation

📍 Guangdong, China · Open to remote / full-time / contract  
✉️ [l13288435197@gmail.com](mailto:l13288435197@gmail.com) · [GitHub](https://github.com/Iris-Lin-Automation)

我做的是把大模型接到真实业务数据与流程上的工程系统：接口清晰、流水线可跑，涉及不可逆决策时保留人工审核。

---

## Featured Projects

### 1. Nova Flow — B2B AI Workbench

<a href="https://novaflow-desk.vercel.app/workbench">
  <img src="./assets/nova-flow-workbench.png" alt="Nova Flow 询盘工作台" width="820" />
</a>

**Problem**  
外贸 / B2B 团队面对多渠道询盘时，分拣靠人、英文回复慢，且报价 / 账期必须由人把关。

**What I Built**  
可演示的询盘工作台：队列管理、客户上下文、AI 英文草稿、发送前质量检查、人工审批；并附带公开落地站。

**Engineering Highlights**
- 询盘链路：入库 → 客户匹配 → 资料检索 → 草稿 → 质量闸门 → 状态 / 跟进
- 面向操作员的产品界面（队列、超时、审核），不是 notebook 原型
- 可选 Neon Postgres 持久化；未配置数据库时使用内存演示数据

**Architecture**
```text
Next.js（落地站 + API routes）
  ├── /workbench SPA → /api/workbench/*
  ├── retrieve / reply / quality-gate 模块
  └── Neon Postgres（可选）| 内存演示存储
```

**Verification**
- 工作台与落地站均可公网访问
- 检索、打分、质量闸门、demo store 有单测（`tests/`）

**Limitations**
- 当前构建未接真实 WhatsApp 生产收件箱
- 报价与账期必须人工确认后才能发出
- 无 `DATABASE_URL` 时使用演示数据

**Live Demo:** [Workbench](https://novaflow-desk.vercel.app/workbench) · [Landing](https://nova-flow-dusky.vercel.app)  
**Source Code:** [Iris-Lin-Automation/nova-flow](https://github.com/Iris-Lin-Automation/nova-flow)

---

### 2. Remote Work Radar — 岗位情报与 Telegram 推送

<img src="./assets/remote-work-radar-telegram.jpg" alt="Remote Work Radar Telegram 机器人推送筛选后的岗位" width="420" />

**Problem**  
远程岗位信息噪声大。候选人容易浪费时间在「假远程」、匹配差、或不清楚能否招中国候选人（签证 / EOR / 承包）的岗位上。

**What I Built**  
自动化雷达流水线：多源抓取与入库、分层过滤与 LLM 打分，再把合格岗位 **推送到 Telegram**，并发送日报健康状态。上方截图即真实机器人投递界面（定时扫描状态、抓取量、过阈值数量，以及如渣打相关岗位卡片）。

**Engineering Highlights**
- 端到端周期：抓取 / 入库 → Layer-1 过滤 → 分数阈值 → Telegram 推送
- 对话内运营信号（抓取量、24h 新帖、签证 / 低分剔除、过阈值条数等）
- 对中国可受雇性（EOR / contractor）设置显式 verify 步骤，再决定是否投递
- 可选 Postgres、n8n 工作流资产、GitHub Actions 调度、Telegram Worker 路径

**Architecture**
```text
岗位来源（RSS / ATS / 职业站 / 社区）
  → 采集与去重脚本
  → 规则过滤 + LLM 打分
  → PostgreSQL / 本地 JSON 状态
  → Telegram 机器人提醒 + 雷达日报
```

**Verification**
- Telegram 实推证据：日报 + 岗位卡片（见截图）
- 配置了 Jest + ESLint；`scripts/` 含云端 / 健康检查脚本
- 日报可反映定时扫描运行状态

**Limitations**
- 本主页未挂公开 Web UI（投递通道为 Telegram / 本地运行）
- 依赖已配置的 LLM Key、Telegram Bot Token 与数据源可用性
- 抓取需遵守各站条款与频率限制
- 脏数据可能导致 LLM JSON 校验失败（机器人会提示错误，而非静默丢弃）

**Live Demo:** Telegram 机器人推送（见截图）· 本地按仓库脚本运行  
**Source Code:** [Iris-Lin-Automation/remote-work-radar](https://github.com/Iris-Lin-Automation/remote-work-radar)

---

### 3. Heal Companion — 长期记忆对话应用

<a href="https://heal-companion.onrender.com">
  <img src="./assets/heal-chat.png" alt="Heal Companion 对话界面" width="420" />
</a>

**Problem**  
多数聊天机器人跨会话忘记偏好与重要事件，个性化断裂，用户也无法审计系统「记住了什么」。

**What I Built**  
全栈陪伴应用：账号隔离、流式对话、结构化长期记忆（查看 / 改写 / 删除）与 React 前端。身份与数据优先 Supabase；本地文件存储可作为回退。

**Engineering Highlights**
- FastAPI SSE 流式对话 + OpenAI 兼容 `/v1` 入口
- 对话后记忆抽取 / 合并；记忆本 UI 由用户掌控
- 基于 JWT `sub` 隔离；可选浏览器侧模型 Key（BYOK）

**Architecture**
```text
React (Vite) → FastAPI
               ├── Supabase Auth（JWT）
               ├── Postgres 记忆 / 消息（或本地文件存储）
               └── LLM（DeepSeek / OpenAI-compatible）
```

**Verification**
- 公网应用：[heal-companion.onrender.com](https://heal-companion.onrender.com)（需登录）
- `tests/` 下有 pytest

**Limitations**
- Render 免费实例首次打开可能冷启动
- 记忆召回为关键词方案（非向量库）
- 生产效果依赖已配置的 Supabase 与模型 Key

**Live Demo:** [heal-companion.onrender.com](https://heal-companion.onrender.com)  
**Source Code:** [Iris-Lin-Automation/heal-companion](https://github.com/Iris-Lin-Automation/heal-companion)

---

## Additional Projects

| # | Project | Focus | Links |
| --- | --- | --- | --- |
| 4 | **GlassPortal** | Notion → 品牌化客户门户（口令、同步、PDF） | [Demo](https://glassportal.vercel.app) · [Source](https://github.com/Iris-Lin-Automation/glassportal) |
| 5 | **Qianchuan Assistant** | 电商指标清洗 + 飞书日/周报卡片（可接 RPA） | [Source](https://github.com/Iris-Lin-Automation/qianchuan-assistant) · [案例视频](https://nova-flow-dusky.vercel.app/demo/qianchuan) |
| 6 | **B2B Lead Generation** | 线索清洗 + LLM 外联草稿（人工审核后发送） | [Source](https://github.com/Iris-Lin-Automation/b2b-lead-generation) |
| 7 | **AI Product Intelligence** | 证据驱动的 Research → Design → Build 工作台 | [Source](https://github.com/Iris-Lin-Automation/ai-product-intelligence) |

---

## Contact

Email: [l13288435197@gmail.com](mailto:l13288435197@gmail.com)  
GitHub: [github.com/Iris-Lin-Automation](https://github.com/Iris-Lin-Automation)

欢迎线上演示讲解，或短周期付费试用任务。
