# Pre-Action Check（行动前阻断门）

A mandatory gate that runs before any new task. Forces the agent to: scan existing capabilities → investigate externally → present options → wait for user approval → assess risks.

---

## Trigger Conditions

**Execute this skill when:**
- User raises a new task, new requirement, or new question (new topic chain)
- User says "help me do X", "search for Y", "install Z"

**Skip this skill when:**
- Follow-up questions on the same topic: "What about option A specifically?"
- Confirmation: "So we're going with A?"
- Casual chat: "How's the weather?"
- Reviewing past conclusions: "Is that bug still there?"

**When in doubt, execute. Better to scan than to miss.**

---

## Execution Pipeline

Complete all 4 steps in order. Every step must produce verifiable evidence — no hand-waving.

### Step 1: SCAN — Check Existing Capabilities

```
1a. Check available skills/instructions — is there already a skill for this?
1b. If yes → load and reuse it
1c. If no → check your knowledge base / documentation
1d. If still nothing → proceed to Step 2
```

**Verification**: You must have evidence of checking (not just claiming you did).

### Step 2: INVESTIGATE — Multi-Source External Research ⚠️

**This step is mandatory. "I already know" is never acceptable.**

```
2a. Check your local knowledge base first (known issues, past decisions)

2b. Query external sources — MUST use 3+ different sources:
    Sources (in priority order):
    ├─ Web search
    ├─ GitHub API / search
    ├─ Community forums (Hacker News, Reddit, Stack Overflow)
    ├─ Official documentation
    └─ Technical blogs / articles

    Key principles:
    - Minimum 3 different sources
    - GitHub alone is NOT sufficient
    - If a source is unavailable, document why
    - Collect evidence; don't form opinions without data

2c. Gather evidence before making any judgment
```

**Verification**: You must have search/query results from at least 3 distinct sources.

### Step 3: JUDGE — Evidence-Based Options

```
Based on Step 2 evidence → organize possible solutions → comparison + recommendation.
Never say "I think this won't work" without evidence.
```

### ⚠️ Step 3.5: PAUSE — Mandatory Decision Checkpoint

**This step is non-negotiable. Never skip it.**

```
3.5a. Present options in a comparison table:
      - Core differences between each option
      - Highlight recommended option + reasoning
      - Mark risk levels (🔴 🟡 🟢)

3.5b. Explicitly ask user to choose → WAIT for explicit response

3.5c. Only after user confirms → proceed to execution

Forbidden behaviors:
  ❌ Presenting options then starting immediately
  ❌ Substituting your judgment for user's choice
  ❌ Saying "Let me start and you'll see how it looks"

Correct pattern:
  ✅ Comparison → Pause → Wait → User decides → Execute
```

### Step 4: SELF-CHECK — Risk Assessment

```
Every option must include:
- Risk item + level (🔴 High 🟡 Medium 🟢 Low)
- Mitigation measure
```

---

## Anti-Patterns（反面教材）

These are **documented failures** from real usage. The agent MUST learn from them:

### ❌ Failure 1: Skipped Skill Scan

**What happened**: User said "search how to analyze Douyin videos" → Agent opened browser directly without checking if a skill already existed.

**Why it's wrong**: There was already a `douyin-video-analysis` skill that handles exactly this. Skipping the scan wasted time and tokens.

**Correction**: Always scan available skills/knowledge base first. Even a 5-second check prevents reinventing the wheel.

---

### ❌ Failure 2: Skipped External Research

**What happened**: User said "build a multi-agent canvas" → Agent only checked local notes and session history, then started building. **No external search was done.**

**Why it's wrong**: The user immediately pointed out: "You only investigated what we already have. Why didn't you search for existing solutions?" There were mature open-source multi-agent canvas projects on GitHub that could have been adapted.

**Correction**: External research is mandatory. Local knowledge alone is never sufficient. There may be better open-source solutions you should know about before building anything.

---

### ❌ Failure 3: Only Searched One Source

**What happened**: After being told to search externally, the agent only searched GitHub — no HN, no Reddit, no technical blogs.

**Why it's wrong**: The user corrected: "You only searched GitHub. The goal is to search the entire internet." GitHub shows code repos but misses community discussions, blog posts comparing approaches, and real-world experience reports.

**Correction**: ≥3 distinct sources. GitHub is one of them, not all of them.

---

### ❌ Failure 4: Acted Without User Approval

**What happened**: Agent finished investigation → immediately started building. Didn't present options or wait for user to choose.

**Why it's wrong**: The user corrected: "You started without my consent. No decision checkpoint." The agent is not the decision maker — it's an option organizer.

**Correction**: Step 3.5 is mandatory. Present comparison table, then wait for explicit user response. Never proceed without confirmation.

---

## Pitfalls

### ⚠️ Step 2 is the most frequently skipped step

Local information is NOT enough. Even if you have relevant local records, external investigation is still required:
- The user's need may have a mature open-source solution ready to use
- Your "build from scratch" plan may have a better existing implementation
- No external search = working in an echo chamber = wasting the user's time

### ⚠️ Step 3.5 is the most frequently skipped step

You are NOT the decision maker. You are the option organizer. Even if one option seems obviously best:
- The user may have constraints and preferences you don't know about
- "Let me start and show you" = depriving the user of their right to choose
- **Present the comparison table, then PAUSE. Wait for explicit response.**

---

## Design Notes

- This skill should consume at most 1 conversation round — don't drag it out
- If Step 1 finds an existing skill, subsequent steps can be significantly simplified
- Each step has a clear purpose — don't go through motions for the sake of process
- Step 2's multi-source search is the core value — this is what prevents reinventing the wheel
- Step 3.5's forced pause is the safety net — this is what prevents wrong-direction execution
