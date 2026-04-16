# Prompt Enhancer Skill

A memory-aware prompt enhancement system that transforms vague inputs into precise, actionable prompts — with human review and continuous learning built in.

---

## 🚀 Overview

`prompt-enhancer` upgrades raw prompts into high-quality, self-contained instructions by combining:

- Memory context (past patterns, domain knowledge)
- Gap detection (missing details, ambiguity)
- Structured rewriting
- Mandatory human validation
- Continuous pattern learning

---

## ⚡ Trigger
/enhance

---

## 📌 Usage
/enhance # interactive mode (asks for prompt)
/enhance <your raw prompt> # inline mode
/enhance --save # force-save pattern after completion
/enhance --no-memory # skip memory (cold run)


---

## 🧠 What It Does

### 1. Memory-Aware
Loads:
- Project memory (`MEMORY.md`)
- Enhancement patterns
- Domain glossary

### 2. Gap Detection
Identifies:
- Missing constraints
- Ambiguous phrases
- Undefined scope
- Output format gaps

### 3. Human Review Gate (Mandatory)
Stops after draft generation so you can:
- Edit
- Add constraints
- Correct direction

### 4. Alignment Check
Ensures:
- Final prompt still matches original intent
- No unintended scope expansion

### 5. Pattern Learning
Optionally saves:
- Your prompt style
- Domain-specific improvements
- Reusable enhancement rules

---

## 🔄 Workflow

### Step 1 — Collect Prompt
- Ask user if not provided
- Accept inline input

### Step 2 — Load Memory
Reads from:

~/.claude/projects/*/memory/MEMORY.md
~/.claude/skills/prompt-enhancer/memory/patterns.md
~/.claude/skills/prompt-enhancer/memory/domain.md


### Step 3 — Analyze Prompt
Evaluates:
- Intent
- Scope
- Actor
- Gaps
- Vagueness
- Implicit context

### Step 4 — Generate Draft
Creates:
- 3–8 sentence structured prompt
- Verb-first, action-oriented
- Gap-filled and precise

### Step 5 — Human Review (Required)
User must:
- Approve (`looks good`)
- OR modify

### Step 6 — Alignment Check
Outputs:
- One-line validation of intent match

### Step 7 — Final Prompt Output
Provides:
- Clean, copy-ready prompt
- Ready for Claude or any AI tool

### Step 8 — Save Pattern (Optional)
Stores enhancement patterns for future reuse.

---

## 📂 Memory Structure

| File | Purpose |
|------|--------|
| `patterns.md` | Stores learned prompt enhancement patterns |
| `domain.md` | Domain-specific terminology |
| `MEMORY.md` | Project-level context |

---
