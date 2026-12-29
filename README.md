---
title: LP Tracker
emoji: 🚗
colorFrom: indigo
colorTo: green
sdk: docker
app_port: 7860
pinned: false
---

# LP Tracker · 离谱汽车 动态轨迹私有服务端

只读采集服务端（FastAPI + SQLite/PostgreSQL），部署于 Hugging Face Docker Space。

- 健康检查：`GET /health` 返回 `{"status":"ok","service":"leapauto-tracker",...}`
- 业务接口：`/api/*` 需携带请求头 `X-Tracker-Secret: <API_SECRET>`
- 手机 App：填写本空间 Direct URL（`https://<owner>-<space>.hf.space`）+ 管理密码
