# 后端常用代码片段（Express / FastAPI）

## Express 入口 + 统一错误处理

```js
// server/src/index.js
import express from "express";
import cors from "cors";
import "dotenv/config";
import { router as bookingsRouter } from "./routes/bookings.js";

const app = express();
app.use(cors());              // 开发期允许跨域（上线配置白名单）
app.use(express.json());

app.use("/api/bookings", bookingsRouter);

// 统一错误处理（最后注册）
app.use((err, req, res, next) => {
  console.error(err);
  res.status(500).json({ message: "服务器开小差了，请稍后重试" });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server on http://localhost:${PORT}`));
```

## 鉴权中间件（JWT 简单版）

```js
// server/src/auth.js
import jwt from "jsonwebtoken";

export function authRequired(req, res, next) {
  const token = req.headers.authorization?.replace("Bearer ", "");
  if (!token) return res.status(401).json({ message: "请先登录" });
  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ message: "登录已过期，请重新登录" });
  }
}
```

## FastAPI 版（Python）

```python
# server/main.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Booking(BaseModel):
    phone: str
    booking_date: str
    time_slot: str
    pet_count: int = 0

@app.get("/api/bookings")
def list_bookings():
    # 查询数据库返回
    return {"code": 0, "data": []}

@app.post("/api/bookings")
def create_booking(b: Booking):
    if not b.phone.startswith("1") or len(b.phone) != 11:
        raise HTTPException(status_code=400, detail="手机号格式不对")
    # 入库
    return {"code": 0, "data": {"id": 1}}
```

## 文件上传（Express + multer）

```bash
npm install multer
```

```js
import multer from "multer";
const upload = multer({
  dest: "uploads/",
  limits: { fileSize: 5 * 1024 * 1024 },   // 5MB 上限
  fileFilter: (req, file, cb) => {
    const ok = ["image/jpeg", "image/png", "image/webp"].includes(file.mimetype);
    cb(ok ? null : new Error("只支持图片格式"), ok);
  },
});

app.post("/api/upload", upload.single("file"), (req, res) => {
  res.json({ code: 0, data: { url: "/uploads/" + req.file.filename } });
});
```

注意：上传文件不要放可执行目录，重命名（时间戳+随机），大小/类型校验（见安全审计专家）。

## 常见坑

| 坑 | 现象 | 解法 |
|---|---|---|
| CORS 没配 | 前端调不通 | 开发期 cors() 全开，上线白名单 |
| 错误信息英文堆栈 | 用户看不懂 | 统一中文 message + 日志里保留堆栈 |
| 端口冲突 | EADDRINUSE | 换 PORT 或杀进程 |
| 中文乱码 | 数据库显示 ?? | 连接 charset=utf8mb4 |
| 时区差 8 小时 | 时间显示不对 | 统一东八区或 UTC + 前端转换 |
