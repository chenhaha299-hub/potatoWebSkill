# 前端常用代码片段（Vue 3 + Vite 为主，React 思路相同）

## 请求封装（统一 loading + 错误）

```js
// src/api/client.js
const BASE = import.meta.env.VITE_API_BASE_URL || "http://localhost:3000";

export async function api(path, options = {}) {
  const res = await fetch(`${BASE}${path}`, {
    headers: { "Content-Type": "application/json" },
    ...options,
  });
  if (!res.ok) {
    const err = await res.json().catch(() => ({}));
    throw new Error(err.message || "请求失败，请稍后重试");
  }
  return res.json();
}
```

## 列表页（加载 + 空状态 + 错误）

```vue
<script setup>
import { ref, onMounted } from "vue";
import { api } from "../api/client";

const items = ref([]);
const loading = ref(true);
const error = ref("");

onMounted(async () => {
  try {
    const res = await api("/api/bookings");
    items.value = res.data;
  } catch (e) {
    error.value = e.message;
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <div v-if="loading">加载中...</div>
  <div v-else-if="error">{{ error }} <button @click="reload">重试</button></div>
  <div v-else-if="items.length === 0">还没有预约，去创建一个吧</div>
  <ul v-else>
    <li v-for="item in items" :key="item.id">{{ item.phone }} - {{ item.booking_date }}</li>
  </ul>
</template>
```

## 表单（校验 + 提交状态）

```vue
<script setup>
import { ref } from "vue";
import { api } from "../api/client";

const form = ref({ phone: "", booking_date: "", time_slot: "" });
const submitting = ref(false);
const msg = ref("");

async function submit() {
  if (!/^1\d{10}$/.test(form.value.phone)) {
    msg.value = "手机号格式不对";
    return;
  }
  submitting.value = true;
  msg.value = "";
  try {
    await api("/api/bookings", { method: "POST", body: JSON.stringify(form.value) });
    msg.value = "提交成功";
    form.value = { phone: "", booking_date: "", time_slot: "" };
  } catch (e) {
    msg.value = e.message;
  } finally {
    submitting.value = false;
  }
}
</script>

<template>
  <form @submit.prevent="submit">
    <input v-model="form.phone" placeholder="手机号" />
    <input v-model="form.booking_date" type="date" />
    <select v-model="form.time_slot">
      <option value="10:00-11:00">10:00-11:00</option>
      <option value="11:00-12:00">11:00-12:00</option>
    </select>
    <button :disabled="submitting">{{ submitting ? "提交中..." : "提交" }}</button>
    <p v-if="msg">{{ msg }}</p>
  </form>
</template>
```

## 移动端适配要点

- 用 Tailwind 断点：`sm:`（≥640px）`md:`（≥768px）`lg:`（≥1024px）；
- 或 CSS：`@media (max-width: 768px) { ... }`；
- 手机布局：单列、大按钮（≥44px）、底部固定操作栏；
- 视口 meta：`<meta name="viewport" content="width=device-width, initial-scale=1">`；
- 图片 `max-width: 100%`，列表卡片圆角 + 留白。

## 常见坑

| 坑 | 现象 | 解法 |
|---|---|---|
| 跨域 | 前端调后端被 CORS 拦 | 后端加 cors 中间件 + 前端用相对路径/代理 |
| 硬编码地址 | 换环境要改代码 | 用 .env（VITE_API_BASE_URL） |
| 忘处理 loading | 请求慢页面空白 | 所有请求配 loading/骨架屏 |
| 响应式漏测 | 手机上破版 | 每个页面手机宽度过一遍 |
| 状态散乱 | 多个组件数据不同步 | 简单项目用 Pinia，别过度设计 |
