---
title: "MX AI API"
date: 2026-05-17
tags: [ai, image-generation, api, seedream]
stage: seedling
---

# MX AI API

国内 AI 图片生成 HTTP API（mcp.mxai.cn），底层模型 `seedream-5.0-pro`。

## 端点

```
POST https://mcp.mxai.cn/v1/images/generate
Authorization: Bearer <api_key>
Content-Type: application/json

{
  "prompt": "...",
  "model": "seedream-5.0-pro",
  "size": "1024x1024",
  "n": 1
}
```

## 使用经验

- **并发限制**：同时进行任务数有上限，超过 10 个会拒绝
- **应对**：分批提交，每批 10 个，轮询完成后再下一批
- **适用场景**：小红书配图、头像生成、产品图

## 成本

按 API Key 调用付费，比即梦/豆包等 GUI 工具更适合脚本批量化。

## 相关

- [[projects/red-book-snack|零食账号]] — 用 MX AI 生成零食配图
- [[projects/red-book-books|书单号]] — 用 MX AI 生成书图素材
- [[tools/claude-code|Claude Code]] — 通过插件集成 MX AI
