---
title: "MCP 协议"
date: 2026-05-17
tags: [ai, protocol, mcp, agent]
stage: seedling
---

# MCP 协议

Model Context Protocol (MCP) — Anthropic 提出的 AI Agent 与外部工具/数据源的标准通信协议。

## 类比

USB-C for AI agents。USB-C 统一了数据传输+视频输出+充电，MCP 统一了 AI 与工具的连接方式。

## 核心概念

- **MCP Server**：暴露工具/资源的服务端，实现 MCP 协议
- **MCP Client**：AI 应用（Claude Code, Cline 等）作为客户端调用 Server
- **传输层**：stdio（本地进程）或 HTTP（远程服务）

## 为什么重要

2026 年 GitHub 已有 **15,000+** MCP 相关仓库。不做 MCP Server 的工具会被边缘化——用户期望 AI 能直接操作所有工具。

## 相关资源

- [[tools/claude-code|Claude Code]] 原生支持 MCP
- 官方 GitHub MCP Server ⭐4,200+
- MCP Hive（5月11日发布）

## 参考

- [Model Context Protocol 官方文档](https://modelcontextprotocol.io)
