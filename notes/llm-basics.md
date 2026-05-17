---
title: "LLM 基础"
date: 2026-05-17
tags: [ai, llm, foundation]
stage: seedling
---

# LLM 基础

Large Language Model（大语言模型）— 用海量文本训练的神经网络，能理解和生成人类语言。

## 工作原理

1. **训练阶段**：用互联网文本、书籍、代码训练超大规模神经网络，学习语言规律
2. **推理阶段**：输入一段文字，模型逐词预测最合理的下一个词
3. **涌现能力**：规模足够大后，出现训练数据中没有直接教过的能力（推理、编程等）

## 主流模型

| 模型 | 开发者 | 特点 |
|------|--------|------|
| Claude 4.x | Anthropic | 强推理，MCP 原生 |
| GPT-4o | OpenAI | 多模态，生态广 |
| DeepSeek | 深度求索 | 开源，性价比高 |
| Gemini 2.5 | Google | 超长上下文 |

## LLM 的局限

- 知识截止于训练数据日期
- 不是真正"思考"，是概率预测
- 会编造事实（幻觉）
- [[notes/mcp-protocol|MCP 协议]]和工具调用弥补了部分局限

## 相关笔记

- [[notes/personal-knowledge-base|个人知识库]] — 如何喂给 LLM 更准确的上下文
- [[tools/claude-code|Claude Code]] — LLM 作为编程工具
