# Agent Pre-Action Check（行动前阻断门）

> **让你的 AI agent 先调研再行动，先对比再决策，先询问再执行。**

一个结构化决策框架，给 AI agent 加上**强制阻断门**。丢进任何 agent 的 skill/指令文件，它就会在每个新任务前执行四步强制管线。

---

## 🤔 解决什么痛点？

AI coding agent 很强，但有三个反复出现的翻车模式：

| 翻车 | 表现 | 实际代价 |
|------|------|---------|
| 🔍 **跳过调研** | Agent 不知道已有方案，从零造轮子 | 浪费几小时重复造轮子 |
| 🚫 **擅自行动** | Agent 不等你同意就开始干 | 方向错了，token 白烧，心态炸裂 |
| 🎯 **不评估风险** | Agent 闷头冲进去，不管有什么坑 | 踩雷了才发现，推倒重来 |

**这个框架强制 agent 停下来想一想**——就像一个靠谱的工程师在动手写代码之前会做的事。

---

## ⚙️ 工作流程

```
收到新任务
      │
      ▼
┌─────────────────────────────────┐
│ 第1步：扫描                      │  「我们已经有这个了吗？」
│ 检查已有 skill / 工具             │  不重复造轮子。
├─────────────────────────────────┤
│ 第2步：调查 ⚠️                   │  「外面的人怎么做？」
│ 多源外部搜索（≥3个来源）          │  GitHub + 文档 + 社区。
│ 不可跳过——必须执行！             │  不准说「我已经知道了」。
├─────────────────────────────────┤
│ 第3步：判断                      │  「有哪些真正的选项？」
│ 基于证据的对比分析               │  对比表格，不凭感觉。
├─────────────────────────────────┤
│ 第3.5步：暂停 🛑                 │  「你选哪一个？」
│ 强制用户决策点                   │  Agent 不能自己决定。
│ Agent 摆选项 → 等人拍板          │  这一步不可协商。
├─────────────────────────────────┤
│ 第4步：自检                      │  「可能出什么问题？」
│ 每个选项标注风险 + 缓解措施       │  🔴高 🟡中 🟢低
└─────────────────────────────────┘
```

---

## 🔑 核心规则（不可协商）

- **第2步是收集参考——不是找答案。** 外部信息是燃料，不是引擎。搜完之后必须有自己的分析和原创方案。可以提出任何搜索结果里都不存在的想法。
- **第3步强制分两部分**：Part A 全网已有方案 + Part B 我的原创提案（标记 ⭐[原创]）。Part B 不可省略。
- **第3.5步必须暂停等用户拍板**。Agent 是**选项整理者**，不是**决策者**。
- **每个选项必须带风险标签**（🔴/🟡/🟢）和具体缓解措施。

### 快速通道 — 什么时候不走框架

不是每个问题都需要完整四步：

| 用户说 | Agent 做 |
|--------|---------|
| "搜一下 / 查一下 / 帮我找..." | 跳过扫描 → 直接搜索 |
| "你觉得 / 帮我想想 / 怎么看..." | 跳过搜索 → 直接给分析 |
| "脑暴一下 / 有什么想法..." | 全跳过 → 自由头脑风暴 |
| "帮我做 / 装 / 搭 / 配置..." | 完整四步管线 |

框架是工具，不是枷锁。

---

## ❌ 内置反面教材

`SKILL.md` 里包含**真实的翻车案例 + 正确做法**，让 agent 从文档化的错误中学习，而不是重蹈覆辙。比如：

- ❌ 用户说「搜一下怎么看抖音视频」→ Agent 直接开浏览器（跳过了 skill 扫描）
- ❌ 用户说「做一个多 agent 画布」→ Agent 只查了本地笔记，直接开始写代码（跳过了外部调研）
- ❌ 用户说「装一下 XYZ」→ Agent 找到方案直接动手，没问用户（跳过了决策协商）

---

## 📦 安装

### 一行命令安装

```bash
# Hermes Agent
mkdir -p ~/.hermes/skills/pre-action-check && \
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  -o ~/.hermes/skills/pre-action-check/SKILL.md

# Claude Code（追加到 CLAUDE.md）
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> CLAUDE.md

# Codex CLI（追加到 AGENTS.md）
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> AGENTS.md

# Cursor（追加到 .cursorrules）
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  >> .cursorrules

# 通用 — 任何能读 markdown 指令的 agent
mkdir -p ~/.agent-skills/ && \
curl -fsSL https://raw.githubusercontent.com/jianchao0908-beep/agent-pre-action-check/main/SKILL.md \
  -o ~/.agent-skills/pre-action-check.md
```

### 手动安装

把 `SKILL.md` 放到对应目录即可。纯 markdown 格式，零依赖，无需特殊配置。

| Agent | 路径 |
|-------|------|
| **Hermes Agent** | `~/.hermes/skills/pre-action-check/` |
| **Claude Code** | `CLAUDE.md` |
| **Codex CLI** | `AGENTS.md` |
| **Cursor** | `.cursorrules` |

---

## 🧠 设计哲学

> *「Agent 不是决策者。Agent 是选项整理者——通过充分调研获得信任，然后请求许可再行动。」*

这个框架诞生于真实的日常使用——一个人 + AI 搭档（PengJC + Hermes）在不断磨合中迭代出了 AI agent 应该怎么接新任务的最佳实践。反复踩过同样的坑之后，我们把它们固化成了这个可复用的阻断门。

---

## 📄 License

MIT — 随便用、改、分享。如果它让你的 agent 少惹你生气，我们就成功了。
