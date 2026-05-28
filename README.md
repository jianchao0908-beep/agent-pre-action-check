# Agent Pre-Action Check（行动前阻断门）

[English](#) | [中文](README.zh.md)

> **Make your AI agent research before acting, compare before deciding, and pause before executing.**

A structured decision framework that adds a **mandatory pre-action gate** to AI agents. Drop it into any agent's skill/instruction files, and it will enforce a 4-step pipeline before every new task.

---

## 🤔 What Pain Does This Solve?

AI coding agents are powerful but have three recurring failure modes:

| Failure | What happens | Real cost |
|---------|-------------|-----------|
| 🔍 **Skips research** | Agent builds from scratch without checking if a solution already exists | Hours wasted reinventing the wheel |
| 🚫 **Acts without approval** | Agent starts executing before you've agreed on the approach | Wrong implementation, wasted tokens, frustration |
| 🎯 **No risk awareness** | Agent dives in without identifying what could go wrong | Surprise failures, broken assumptions, rollbacks |

**This framework forces the agent to pause and think** — just like a good engineer would before writing code.

---

## ⚙️ How It Works

```
New Task Received
      │
      ▼
┌─────────────────────────────────┐
│ STEP 1: SCAN                    │  "Do we already have this?"
│ Check existing skills & tools   │  Don't build what already exists.
├─────────────────────────────────┤
│ STEP 2: INVESTIGATE ⚠️          │  "What does the world know?"
│ Multi-source research (≥3)      │  GitHub + Docs + Community.
│ NOT optional — must execute!    │  No "I already know this."
├─────────────────────────────────┤
│ STEP 3: JUDGE                   │  "What are the real options?"
│ Evidence-based comparison       │  Comparison table, not gut feeling.
├─────────────────────────────────┤
│ STEP 3.5: PAUSE 🛑              │  "Which one do YOU choose?"
│ MANDATORY user decision point   │  Agent CANNOT decide alone.
│ Agent presents options → waits  │  This step is non-negotiable.
├─────────────────────────────────┤
│ STEP 4: SELF-CHECK              │  "What could go wrong?"
│ Risk level + mitigation per opt │  🔴 High / 🟡 Medium / 🟢 Low
└─────────────────────────────────┘
```

---

## 🔑 Key Rules (Non-Negotiable)

- **Step 2 gathers references — not answers.** External sources inform your thinking; they don't dictate it. After searching, do your own synthesis. Propose ideas that don't exist in any source.
- **Step 3.5 must pause and wait** for explicit user choice. The agent is an *option organizer*, not a *decision maker*.
- **Every option must carry a risk label** (🔴/🟡/🟢) with concrete mitigation steps.

### Quick Path — When to skip the framework

Not every question needs the full pipeline. The framework includes a **Quick Path** that skips directly to the right mode:

| User says | Agent does |
|-----------|-----------|
| "搜一下 / 查一下 / 帮我找..." | Skip scan → search directly |
| "你觉得 / 帮我想想 / 怎么看..." | Skip search → give your analysis |
| "脑暴一下 / 有什么想法..." | Skip everything → brainstorm freely |
| "帮我做 / 装 / 搭 / 配置..." | Full pipeline |

The framework serves the user, not the other way around.

---

## ❌ Anti-Patterns Included

The `SKILL.md` file contains **real failure cases with exact corrections**, so the agent learns from documented mistakes instead of repeating them. Examples:

- ❌ User says "search how to analyze Douyin videos" → Agent opens browser directly (skipped skill scan)
- ❌ User says "build a multi-agent canvas" → Agent only checks local notes, starts coding (skipped external research)
- ❌ User says "install XYZ" → Agent finds solution and starts immediately without asking (skipped user decision)

---

## 📦 Installation

### One-Click Install

```bash
# Hermes Agent
mkdir -p ~/.hermes/skills/pre-action-check && \
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  -o ~/.hermes/skills/pre-action-check/SKILL.md

# Claude Code (append to CLAUDE.md)
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> CLAUDE.md

# Codex CLI (append to AGENTS.md)
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> AGENTS.md

# Cursor (append to .cursorrules)
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> .cursorrules

# Generic — any agent that reads markdown instructions
mkdir -p ~/.agent-skills/ && \
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  -o ~/.agent-skills/pre-action-check.md
```

### Manual

Drop `SKILL.md` into your agent's skill/instruction directory. It uses standard markdown — no dependencies, no special format requirements.

| Agent | Path |
|-------|------|
| **Hermes Agent** | `~/.hermes/skills/pre-action-check/` |
| **Claude Code** | `CLAUDE.md` |
| **Codex CLI** | `AGENTS.md` |
| **Cursor** | `.cursorrules` |

---

## 🧠 Philosophy

> *"The agent is not the decision maker. The agent is an option organizer who must earn trust through thorough research before asking for permission to act."*

This framework was born from real-world use — a human + AI pair (PengJC + Hermes) that iteratively refined how an AI agent should approach new tasks. After repeatedly catching the same failure modes, we codified them into this reusable gate.

---

## 📄 License

MIT — use it, modify it, share it. If it makes your agent less annoying, we've succeeded.
