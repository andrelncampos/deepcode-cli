# Roadmap — Deep Code CLI

**Project:** `@vegamo/deepcode-cli`  
**Current version:** v0.1.28  
**Last updated:** 2025-07

---

## Legend

| Symbol | Meaning |
|--------|---------|
| ✅ | Done |
| 🔧 | In progress |
| 📝 | Spec drafted (awaiting implementation) |
| ⬜ | Not started |
| 💡 | Proposed (needs approval) |

---

## Spec Inventory

| # | Spec | Status | Layer | Dependencies |
|---|------|--------|-------|-------------|
| 0001 | Dynamic Reasoning Effort Escalation | ✅ | Session Runtime | settings.ts, executor.ts |
| 0010 | (reserved for next spec) | ⬜ | — | — |

---

## Completed (v0.1.x)

| Feature | Spec | Notes |
|---------|------|-------|
| CLI entry point (`cli.tsx`) | — | Ink-based TUI, args parsing |
| Session management | — | Multiple named sessions, resume, compact |
| System prompt + tools | — | EJS templating, tool definitions |
| Tool execution (bash, read, write, edit, web search) | — | Handler pattern, timeout control |
| Ask-user-question tool | — | Interactive feedback loop |
| Update plan tool | — | AI-driven todo list |
| OpenAI-compatible client | — | DeepSeek-focused, thinking mode, KV cache |
| Permission system (10 scopes) | — | allow/deny/ask, project persistence |
| Hierarchical configuration | — | defaults → user → project → env |
| Skills / agents system | — | Dual-path interoperable skills |
| MCP client + manager | — | Stdio transport, tool discovery |
| File history (Git-based checkpoints) | — | Rollback support |
| Context compaction (structured JSON) | — | Summary, decisions, files, errors |
| Notify scripts | — | Post-turn external notifications |
| Debug logging | — | Session-scoped debug output |
| Telemetry (anonymous) | — | Prompt count reporting |
| Slash commands + keyboard shortcuts | — | Skills menu, prompt buffer |
| Clipboard image paste | — | Multimodal input support |
| Dynamic reasoning effort escalation | 0001 | Runtime adaptation (high ↔ max) |

---

## In Progress

| Feature | Spec | Notes |
|---------|------|-------|
| SDD pipeline formalization | — | Creating foundational docs (visao, arquitetura, ADR, licoes) |
| Audit report for spec 0001 | 0001 | Pending re-audit after manager implementation |

---

## Short-term (v0.2.x candidates)

| Feature | Priority | Rationale |
|---------|----------|-----------|
| Session export/import | Medium | Allow sharing sessions between machines |
| Enhanced compact (multi-level) | High | Improve compaction quality for very long sessions |
| Custom tool plugins | Medium | Third-party tool handlers |
| Streaming tool output | High | Show bash output in real-time (not just after completion) |
| Model fallback chain | Medium | If primary model fails, try alternatives |
| Session analytics dashboard | Low | Post-session metrics (tokens, tools, errors) |
| Multi-modal image analysis | Medium | Support for image understanding in prompts |

---

## Medium-term (v0.3.x+)

| Feature | Priority | Rationale |
|---------|----------|-----------|
| Team collaboration (shared sessions) | Low | Multi-user session sharing |
| Web UI companion | Low | Optional browser-based interface |
| Plugin marketplace | Low | Community tool/skill sharing |
| Local model support (Ollama) | Low | Offline-capable coding assistant |
| Automated regression testing | Medium | AI-driven test generation and execution |

---

## Spec Roadmap

```
v0.1.x (current)
  └─ 0001: Dynamic Reasoning Effort ✅

v0.2.x (next)
  ├─ 0010: (reserved)
  ├─ 0020: Enhanced Context Compaction
  ├─ 0030: Streaming Tool Output
  └─ 0040: Model Fallback Chain

v0.3.x (future)
  ├─ 0050: Session Analytics
  ├─ 0060: Plugin System
  └─ 0070: Local Model Support
```

---

## Dependency Graph

```
Config (settings.ts)
  ├── Session (session.ts)
  │     ├── Prompt (prompt.ts)
  │     │     ├── Tools (tools/)
  │     │     │     ├── Bash, Read, Write, Edit, WebSearch
  │     │     │     └── AskUserQuestion, UpdatePlan
  │     │     └── MCP (mcp/)
  │     ├── Permissions (common/permissions.ts)
  │     ├── File History (common/file-history.ts)
  │     ├── Compaction (session.ts)
  │     └── Reasoning Effort Manager (common/reasoning-effort-manager.ts) ← Spec 0001
  ├── OpenAI Client (common/openai-client.ts)
  │     └── Thinking Options (common/openai-thinking.ts)
  └── UI (ui/) ← Ink
```

---

## Notes

- Spec numbering uses increments of 10 (0001, 0010, 0020...) to allow insertion.
- Foundational SDD documents (visao, arquitetura, ADR, licoes) are tracked separately in `docs/`.
- Each spec references its position in this roadmap via `specs/SPEC-MAP.md`.
