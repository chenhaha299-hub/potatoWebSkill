<p align="center">
  <img src="https://img.shields.io/badge/potatoWebSkill-v1.0.0-brightgreen?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/web--development-blue?style=for-the-badge" alt="Web Development">
  <img src="https://img.shields.io/badge/Codex-WorkBuddy-orange?style=for-the-badge" alt="Codex & WorkBuddy">
  <img src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ok-green?style=for-the-badge" alt="中文">
</p>

<h1 align="center">🥔 potatoWebSkill</h1>
<h3 align="center">把"需求 + 设计 + 数据模型"落地成能运行的网页应用</h3>

<p align="center">
  <strong>面向 Codex / WorkBuddy 的中文网页开发专家：覆盖从零搭建到本地跑通的完整流程，每一步都有验证，不让小白拿到一堆跑不起来的代码。</strong>
</p>

---

## 💡 为什么需要 potatoWebSkill？

和 AI 一起做网站，最常见的结局是：AI 一次性输出几百行代码，用户一运行全是报错；密钥写死在代码里、SQL 字符串拼接、前端直接调大模型 API；老项目改一处坏一片。

**potatoWebSkill 改变了这个流程。** 它把"开发网页应用"变成按步骤推进、每步可验证的过程：

- **先跑通最小闭环**：分步实现 + 每步本地验证，不做"一次输出几百行不验证"的代码；技术栈按项目规模选（展示页不上框架，中大型再上 Vue/React + Vite）
- **安全底线内置**：密钥一律放 `.env` 并进 `.gitignore`、SQL 全部参数化、AI 调用走后端代理（密钥绝不进浏览器）
- **老项目改造有章法**：先 `grep` 定位现状基线 → 最小改动 → 构建重启 → 回归验证，改完不引入新问题
- **交付自带运行说明**：技术栈说明、项目结构、功能清单、安装/配置/启动三步、本地验证结果，小白能照着跑

---

## 🎯 解决什么问题 / 使用场景

**适合谁**：和 AI 一起做网站、但经常拿到"跑不起来"或"不敢改"的代码的人——尤其是没有完整工程经验的小白开发者。

| 场景 | 怎么用 potatoWebSkill |
|------|------------------------|
| **从零做一个网站/网页应用** | 说清需求，AI 先确认技术栈（展示型不上框架、工具型上 Vue/React + Node/Python），再按"初始化 → 前端 → 后端 → 联调 → 本地验证"分步实现 |
| **已有项目加功能 / 修 bug** | 先定位现状（按钮在哪、文案是什么、接口长什么样），只做最小改动，改完构建重启并回归验证 |
| **前后端接口设计** | REST 约定（复数资源名、统一响应格式）、中文白话错误提示、统一错误处理中间件，不散落 try/catch |
| **接入 AI 功能** | DeepSeek / 通义千问 / OpenAI 兼容接口，后端代理调用，密钥只在服务端，带超时与限流 |
| **担心"能不能跑"** | 小白验收标准：打开本地页面，用鼠标完成一次"注册/下单/提交"，数据在数据库里能看到 |

**不适合**：界面视觉设计（用 UX/UI 设计专家）、数据库表结构设计（用数据建模专家）、服务器部署/域名/备案（用打包发布/部署监控专家）、深度性能优化（用性能优化专家）。

---

## 🚀 快速开始

### 安装

把整个目录复制到 Skill 目录：

```bash
# Codex
cp -r potatoWebSkill ~/.codex/skills/

# WorkBuddy
cp -r potatoWebSkill ~/.workbuddy/skills/
```

### 使用提示词

```text
帮我做一个宠物店预约的网页应用，前后端都要，能在本地跑起来。
```

AI 会先确认需求/设计/数据模型输入和技术栈，再分步实现，每完成一步都在本地验证一次。

### 验证提示词

```text
使用 $potatoWebSkill 简单介绍你能帮我做什么，先不要开始写代码。
```

---

## 🔒 隐私与安全

- **只基于你提供的项目与需求工作**：不把项目代码发送到外部服务；涉及 AI API 调用时，只发送必要的最小输入，并在代码中明确标注
- **密钥不入代码**：API Key、数据库密码一律放环境变量（`.env`，且加入 `.gitignore`），绝不写死在代码里
- **示例代码原创**：使用虚构业务命名，不复制其他项目或文章的整段代码
- **方法基于公共知识**：本技能基于 Web 开发通用实践（REST、组件化、状态管理、环境变量等公共知识）独立编写

---

## 📚 更多

**Potato 系列全家桶（21 个）**：

| 层 | Skill |
|----|-------|
| 公共层 | potatoMemorySkill（记忆协议）、potatoPRDSkill（PRD 专家）、potatoAssistantSkill（陪跑助手）、potatoOrchestratorSkill（总调度） |
| 网页线 | potatoArchitectureSkill（架构设计）、potatoRequirementSkill（需求澄清）、potatoDesignSkill（UX/UI）、potatoWebSkill（网页开发）、potatoQASkill（测试验收）、potatoDatabaseSkill（数据建模）、potatoAuthSkill（登录认证）、potatoSecuritySkill（安全审计）、potatoPerformanceSkill（性能优化）、potatoPublishSkill（打包发布）、potatoOpsSkill（部署监控） |
| 小程序 | potatoMiniProgramSkill（开发）、potatoMiniProgramPublishSkill（上架教学） |
| App | potatoAppSkill（开发）、potatoAppPublishSkill（上架教学） |
| 桌面 | potatoDesktopSkill（开发）、potatoDesktopPublishSkill（发布教学） |

**License**: [MIT](LICENSE)

---

## English

**potatoWebSkill** is a Chinese-language web development skill for Codex and WorkBuddy. It turns "requirements + design + data model" into a runnable web app: stack selection (Vue/React + Node/Python), frontend/backend project structure, REST API design, database access, local run & verification, and AI feature integration (DeepSeek / Qwen / OpenAI-compatible APIs).

- **Run the smallest loop first**: implement in steps, verify locally at every step — no more dumping hundreds of unverified lines
- **Safe on legacy code**: locate the current state with grep, make minimal changes, rebuild/restart, then run regression checks
- **Security baseline built in**: secrets only in `.env` (gitignored), parameterized SQL only, AI keys server-side (backend proxy, never in the browser)
- **Beginner-friendly delivery**: stack rationale, project structure, feature checklist, install/configure/start instructions, and local verification results

**Install**: `cp -r potatoWebSkill ~/.codex/skills/` and `~/.workbuddy/skills/`

**Usage**: "帮我做一个 XX 网页应用，前后端都要，能在本地跑起来". The skill confirms inputs and stack first, then implements step by step with local verification.

**Privacy**: works only from your project and requirements; code is never sent to external services (only minimal input for AI API calls); all examples are original with fictional business names; methodology is based on common public web development practices.

**License**: MIT
