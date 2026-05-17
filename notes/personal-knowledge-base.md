---
title: "个人知识库"
date: 2026-05-17
tags: [pkm, knowledge, productivity]
stage: seedling
---

# 个人知识库

Personal Knowledge Base (PKB) — 私有、可检索的信息仓库。和收藏夹不同，它结构化、可关联、可被 AI 直接检索和推理。

## 为什么要建

- **对抗遗忘**：研究过的方案、踩过的坑永久保存
- **AI 协作基础**：喂给 [[notes/llm-basics|LLM]] 的上下文越多越准
- **复利积累**：每次存入，下次命中，效率指数增长
- **跨项目迁移**：A 项目学到的模式，B 项目自动复用

## 当前实践

本仓库就是个人知识库的实现，使用：

- [[tools/claude-code|Claude Code]] 的 memory 系统作为会话内知识层
- 本仓库作为公开可发布的长期知识层

## 发布方案

- **GitHub + Markdown + Quartz**：免费，有双向链接和知识图谱
- **Obsidian Publish**：$8/月，开箱即用
- 当前选择：GitHub + Quartz（零成本，你已有 GitHub 工作流）

## 笔记原子化原则

一篇笔记只讲一个概念。像 [[notes/mcp-protocol|MCP 协议]] 这样——短小、聚焦、用双向链接关联。
