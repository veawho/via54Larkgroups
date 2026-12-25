---
name: via54-feishu
description: Use when integrating AI agents with Feishu/Lark bots (WebSocket long-connection or webhook), configuring permission scopes, archiving group chats with via54Larkgroups, or diagnosing Lark IPC issues.
license: MIT
metadata:
  author: veawho
  version: 2.0.0
  tags: feishu lark bot websocket archive ipc runbook
---

# via54-feishu — Feishu/Lark Bot Integration, Archiving & Runbook

> **中文摘要**: via54-feishu — 飞书/Lark 机器人集成、群归档与排障。Use when integrating AI agents with Feishu/Lark bots (WebSocket long-connection or webhook), configuring permission scopes, archiving group chats with via54Larkgroups, or diagnosing Lark IPC issues.

## When to Use

- Building or debugging Feishu/Lark bot integrations (WebSocket vs Webhook, permission scopes, event dedup).
- Choosing Pattern A (inbox/outbox bridge) vs Pattern B (direct SDK adapter) across macOS/Windows/Linux.
- Archiving group messages and attachments with `via54Larkgroups`.

## When NOT to Use

- Do NOT hardcode real App IDs, secrets, tenant tokens, or chat IDs in public configs or skills (use `via54-askpass` / env vars).
- Do NOT use for Hermes gateway-specific SQLite/memory bugs (use `via54-hermes-pitfalls`).

## Integration Pattern Choice

| Pattern | Best For | Pros |
|---|---|---|
| **Pattern A: Inbox/Outbox Bridge** | Local desktop agents / multi-tool hosts | Zero public ingress, easy audit & retry |
| **Pattern B: Direct SDK Adapter** | Standalone Go/Python bots (`oapi-sdk-go`) | Low latency, native WebSocket long-connection |

## Essential Safeguards

1. Deduplicate inbound events by `message_id` (TTL >= 10m) before dispatching to any LLM.
2. Keep `gorilla/websocket >= v1.5.3` in Go bots (`GHSA-w67g-5rqw-f597`).
3. Use `<feishu-app-id>` / env injection; never commit credentials.

> **中文注释**: 详细权限清单、多系统部署与历史排障案例已拆入 `references/bot-and-ipc-runbook.md`。
