# 国内大模型 API 接入要点

## 选型（2026 年，国内直连）

| 服务 | 特点 | 适合 |
|---|---|---|
| DeepSeek | 便宜、性能好、OpenAI 兼容 | 默认首选 |
| 通义千问（阿里） | 稳定、生态全、有免费额度 | 阿里云用户 |
| Kimi（月之暗面） | 长文本强 | 文档问答 |
| 智谱 GLM | 免费额度多 | 起步省钱 |
| OpenAI | 需代理，贵 | 国内不推荐直连 |

## 通用接入（全部兼容 OpenAI SDK）

```bash
npm install openai
```

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: process.env.AI_BASE_URL,   // 各家的 base URL
  apiKey: process.env.AI_API_KEY,     // .env 里配，绝不写死
});

export async function chat(prompt, { system = "", maxTokens = 500 } = {}) {
  const res = await client.chat.completions.create({
    model: process.env.AI_MODEL,
    messages: [
      ...(system ? [{ role: "system", content: system }] : []),
      { role: "user", content: prompt },
    ],
    max_tokens: maxTokens,
  });
  return res.choices[0].message.content;
}
```

各家 baseURL / model：
- DeepSeek：`https://api.deepseek.com` / `deepseek-chat`
- 通义千问：`https://dashscope.aliyuncs.com/compatible-mode/v1` / `qwen-plus`
- Kimi：`https://api.moonshot.cn/v1` / `moonshot-v1-8k`
- 智谱：`https://open.bigmodel.cn/api/paas/v4` / `glm-4-flash`

## 安全与成本

- **密钥只在后端**：前端绝不出现 API Key（扒源码就能偷）；
- 后端代理：前端请求自己的 `/api/ai/chat`，后端再调大模型；
- **超时**：大模型接口 10-60 秒常见，设超时 + 前端 loading；
- **限流**：每个用户/每 IP 限制次数（防刷爆费用）；
- **成本控制**：max_tokens 限制、缓存重复请求、长文本先摘要；
- **内容**：敏感词过滤（接国内服务一般自带）；AI 生成内容标注"AI 生成"（合规要求）。

## 简单对话接口（Express）

```js
// routes/ai.js
import { Router } from "express";
import { chat } from "../ai.js";
import { authRequired } from "../auth.js";

const router = Router();

router.post("/chat", authRequired, async (req, res) => {
  const { message } = req.body;
  if (!message || message.length > 2000) {
    return res.status(400).json({ message: "消息太长或为空" });
  }
  try {
    const reply = await chat(message);
    res.json({ code: 0, data: { reply } });
  } catch (e) {
    res.status(502).json({ message: "AI 服务暂时不可用，请稍后再试" });
  }
});
```

## 常见坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 密钥写前端 | 被扒走盗刷 | 只放后端 |
| 无超时 | 请求挂死 | AbortController / 超时中间件 |
| 无限流 | 被刷爆账单 | 限流（每用户/每 IP） |
| 长文本 | 超 token 报错 | 截断/摘要后再调 |
| 流式输出 | 打字机效果 | SSE 流式（进阶，起步可不用） |
