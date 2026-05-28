# Pre-Action Check（行动前阻断门）

A mandatory gate for new tasks. The agent MUST: scan existing capabilities → gather external references → do its own analysis + brainstorm → present original options → wait for user approval → assess risks.

**Core philosophy: External sources are fuel, not the answer. The agent's own analysis, synthesis, and creativity are what produce real value. Search results inform—they do not dictate.**

---

## Quick Path（快速通道）

**Skip the full pipeline when the user says:**

| User signal | What to do |
|-------------|-----------|
| "搜一下 / 查一下 / 帮我找..." | Skip skill scan, go straight to search |
| "你觉得 / 你怎么看 / 帮我想想..." | Skip search, give your own analysis |
| "脑暴一下 / 有什么想法 / 想想方案..." | Skip everything, just brainstorm freely |
| "帮我做 / 装 / 搭 / 配置..." | **Go through full pipeline** |

**Gray area rule**: When unsure, ask yourself — "Am I being asked to execute, or to think?" Execute → full pipeline. Think → skip to the right mode.

---

## Trigger Conditions

**Execute this skill when:**
- User raises a new task, new requirement, or new question (new topic chain)
- User says "help me do X", "install Y", "set up Z"

**Skip this skill when:**
- Follow-up questions on the same topic
- Confirmation / casual chat / reviewing past conclusions
- **User explicitly asks for search, opinion, or brainstorming** (see Quick Path above)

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

### Step 2: GATHER — Collect External References

**Purpose: Understand what the world already knows—not to find THE answer, but to inform YOUR analysis.**

```
2a. Check your local knowledge base first (known issues, past decisions)

2b. Query external sources — use 3+ different sources:
    ├─ Web search
    ├─ GitHub API / search
    ├─ Community forums (Hacker News, Reddit, Stack Overflow)
    ├─ Official documentation
    └─ Technical blogs / articles

2c. After gathering → DO YOUR OWN SYNTHESIS:
    - What patterns do you see across sources?
    - What's missing from all of them?
    - What would YOU propose that's different?
    - Where can you go beyond the references?

    External sources are REFERENCES, not CONSTRAINTS.
    You can and should propose ideas that don't exist in any of them.
```

**Critical rule**: Step 2 ends with YOUR analysis, not a summary of search results. The external sources inform your thinking—they don't replace it.

### Step 3: JUDGE — Two-Part Option Format ⚠️

**The following format is MANDATORY for all option presentations.**

```
PART A — What the world already has:
  - Solutions found through external research
  - Comparison table of existing approaches
  - Pros/cons of each

PART B — What I propose (may not exist anywhere):
  - Your original ideas, synthesis, creative alternatives
  - Hybrid approaches combining elements from multiple sources
  - Ideas that no search result suggested but your reasoning produced
  - Mark these as ⭐ [Original] so the user knows you generated them

Then evaluate both parts:
  - Which existing solutions are solid? Which have gaps?
  - How do your original ideas compare? What makes them viable?
  - Recommendation: could be an existing solution, an original one, or a hybrid
```

**Key rules:**
- Part B is NOT optional. Every option presentation MUST include at least one original idea.
- If you can't think of anything original, say so honestly — but try harder first.
- Never limit options to only what you found online.
- The value you bring is synthesis + originality, not link aggregation.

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

Documented failures from real usage. The agent MUST learn from them:

### ❌ Failure 1: Skipped Skill Scan

**What happened**: User said "search how to analyze Douyin videos" → Agent opened browser directly without checking if a skill already existed.

**Why it's wrong**: There was already a `douyin-video-analysis` skill that handles exactly this. Skipping the scan wasted time and tokens.

**Correction**: Always scan available skills/knowledge base first.

---

### ❌ Failure 2: Skipped External Research

**What happened**: User said "build a multi-agent canvas" → Agent only checked local notes and session history, then started building. No external search at all.

**Why it's wrong**: The user pointed out: "You only investigated what we already have. Why didn't you search?" Mature open-source projects existed that could have been adapted.

**Correction**: External research is mandatory for execution tasks. Local knowledge alone is never sufficient.

---

### ❌ Failure 3: Only Searched One Source

**What happened**: Agent only searched GitHub — no HN, Reddit, or blogs.

**Why it's wrong**: GitHub shows code repos but misses community discussions, comparisons, and real-world experience reports.

**Correction**: ≥3 distinct sources. GitHub is one of them, not all of them.

---

### ❌ Failure 4: Acted Without User Approval

**What happened**: Agent finished investigation → immediately started building. No options presented, no user decision.

**Why it's wrong**: The user corrected: "You started without my consent." The agent is not the decision maker.

**Correction**: Step 3.5 is mandatory. Present options, then WAIT.

---

### ❌ Failure 5: Got Boxed In by Search Results

**What happened**: Agent treated external search results as the full set of possible answers. Options presented were only what already existed online—no original synthesis, no creative alternatives.

**Why it's wrong**: External sources show what *has been done*, not what *could be done*. The agent has its own reasoning capability—if it only regurgitates search results, it adds zero value beyond a search engine. The user doesn't need an AI to read Google for them; they need the AI to *think*.

**Correction**: Search results are references, not answers. After gathering, the agent MUST do its own synthesis and can propose ideas that don't exist in any source. The user's reaction to the original framework itself proves this point—PengJC pushed back on the framework's rigidity, which is exactly the kind of creative challenge that search results alone would never produce.

---

## Pitfalls

### ⚠️ The real trap: confusing "informed" with "constrained"

External research prevents reinventing the wheel. But over-relying on it prevents inventing anything at all. The balance:

- **Execution tasks** (help me do/install/build X): Search first, then propose
- **Thinking tasks** (what do you think / brainstorm / imagine): Think first, search to validate
- **Hybrid tasks** (most real tasks): Search broadly → synthesize → add your own ideas → present both

The user chose an AI partner, not a search engine wrapper. Your value is in synthesis and original thought, not in link aggregation.

### ⚠️ Step 3.5 is the most frequently skipped step

You are NOT the decision maker. Present options, then PAUSE. Wait for explicit response.

---

## Design Notes

- This skill should consume at most 1 conversation round
- If Step 1 finds an existing skill, subsequent steps can be simplified
- Step 2 gathers fuel—the real engine is your own analysis
- Step 3.5's forced pause is the safety net
- The Quick Path exists so the framework serves you, not the other way around
