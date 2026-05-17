---
title: "Claude Code"
date: 2026-05-17
tags: [claude, ai, coding, cli]
stage: seedling
---

# Claude Code

Anthropic 的终端原生 AI 编程助手。当前最强推理能力的编码工具。

## 核心能力

- **终端原生**：直接在命令行工作，读写文件、执行命令
- **MCP 原生**：通过 [[notes/mcp-protocol|MCP 协议]] 连接外部工具
- **Skills 系统**：可加载专业技能包（17 个官方 + 社区贡献）
- **`/goal` 命令**（v2.1.139）：定义完成条件，Agent 自主跨多轮工作
- **SWE-bench Verified**：93.9% pass@1（Claude Mythos Preview）

## 我的配置

- **已装插件**：context-mode, mxai, 等 7 个
- **ECC Rules**：完整规则体系（common + python + web + zh）
- **Memory 系统**：`~/.claude/projects/C--Users-ll/memory/`
- **编程宪法**：[[programming/constitution|编程底层规范]]

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| Alt+T | 切换扩展思考 |
| Ctrl+O | 查看思考输出 |
| `/caveman` | 精简模式 |

## 生态

- Skills 框架：SKILL.md（YAML frontmatter + body + scripts）
- SkillsMP：80 万索引
- 社区 Skills 库：Vercel 30+ Skills

## 相关

- [[projects/github-daily|GitHub 日报]] — 搜罗 Claude Code 生态新工具
- [[tools/mxai-api|MX AI API]] — 图片生成插件
