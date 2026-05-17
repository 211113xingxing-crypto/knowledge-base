---
title: "GitHub AI 工具日报"
date: 2026-05-17
tags: [github, ai, scraper, automation]
stage: budding
---

# GitHub AI 工具日报

每日自动搜罗 GitHub 上新兴的 AI 工具、MCP Server、Claude Code 技能。

## 技术栈

- Python 3.11 + `requests`
- GitHub REST API（无 Token 时限流严重）
- 通知渠道：Server酱（微信）/ Bark（iOS） / PushPlus

## 脚本位置

`C:\Users\ll\ai-assistant\github-daily\scraper.py`

## 已知问题

- **GitHub API 限流**：无 Token 时 403。需设 `GITHUB_TOKEN` 环境变量
- **Windows GBK 编码**：已修复 — stdout 包装为 UTF-8，emoji 替换为 ASCII
- **去重逻辑**：基于 `seen_repos.json` 持久化，避免重复报告

## 搜索策略

1. 日期范围查询：`created:>=yesterday`
2. 主题搜索：`topic:mcp-server`, `topic:claude-code` 等
3. 排名：按 Star 增速（stars/day）而非绝对 Star 数

## 日报示例

`2026-05-17` 发现：
- MCP 标准化加速（15,000+ 仓库）
- Claude Code `/goal` 命令发布（v2.1.139）
- Skills 生态爆发（17 官方 + 30+ Vercel Skills）

## 改进方向

- [ ] 加入 GitHub Token 自动切换
- [ ] 增加 AI 摘要生成（调用 DeepSeek API）
- [ ] 支持邮件订阅
- [ ] Quartz 网站嵌入日报

## 相关

- [[tools/mxai-api|MX AI API]] — 可用来生成日报摘要
- [[tools/claude-code|Claude Code]] — 日报搜罗的主要目标生态
