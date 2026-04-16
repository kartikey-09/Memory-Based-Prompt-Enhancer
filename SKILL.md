---
name: prompt-enhancer
description: Long-term memory-based prompt enhancer — gathers raw prompt, loads memory context, enhances via Claude, pauses for human review, alignment-checks, outputs final prompt, and optionally saves patterns to memory.
trigger: /enhance
---

# /enhance

Transform a vague or incomplete prompt into a precise, self-contained, action-oriented prompt — with memory-backed context and a mandatory human review gate before the final output.

## Usage

```
/enhance                          # asks for your raw prompt interactively
/enhance <your raw prompt here>   # accepts prompt inline
/enhance --save                   # after output, force-saves pattern to memory
/enhance --no-memory              # skip loading memory context (cold run)
```

## What This Skill Does

Five things a plain prompt cannot do on its own:

1. **Memory-aware** — pulls your past enhancement patterns, domain terms, and working style from `~/.claude/skills/prompt-enhancer/memory/` and the project's `MEMORY.md`.
2. **Gap detection** — identifies what's vague, missing, or ambiguous in the raw prompt before rewriting.
3. **Human gate** — always pauses after generating the enhanced draft so you can add, cut, or redirect before it finalises.
4. **Alignment check** — one-sentence verification that the final prompt still serves your original goal (catches drift from the enhancement step).
5. **Pattern learning** — saves successful enhancement patterns to memory so future runs get progressively better for your style.

---

## What You Must Do When Invoked

Follow these steps in order. Do not skip or reorder.

### Step 1 — Collect the Raw Prompt

If the user typed `/enhance` with no additional text, say exactly:

> **What's your raw prompt?** Paste it here — rough is fine, even a sentence fragment works.

Wait for the user to respond. Do not proceed until you have the raw prompt.

If the user typed `/enhance <text>`, treat `<text>` as the raw prompt and proceed immediately to Step 2.

### Step 2 — Load Memory Context

Unless `--no-memory` was given, read the following files silently (do not print their contents):

1. **Project memory index**: find the current project's `MEMORY.md` at `~/.claude/projects/*/memory/MEMORY.md` that matches the current working directory path. Read it and any linked memory files that seem relevant to the prompt's domain.

2. **Enhancement patterns**: read `~/.claude/skills/prompt-enhancer/memory/patterns.md` if it exists. This contains past enhancement rules the user has validated.

3. **Domain glossary**: read `~/.claude/skills/prompt-enhancer/memory/domain.md` if it exists. This contains domain-specific terms and conventions.

Do not mention which files you read unless a file is missing that the user might want to create. After reading, extract:
- User's known role / expertise level
- Any domain terminology relevant to the prompt
- Past enhancement patterns that apply (style preferences, scope signals, formatting rules)
- Project context that adds implicit constraints

### Step 3 — Analyze the Raw Prompt

Silently assess (do not print this analysis):

| Dimension | What to check |
|-----------|--------------|
| **Intent** | What task type is this? (feature, bugfix, refactor, research, explain, generate, review, infrastructure) |
| **Scope** | Trivial / Small / Medium / Large / Epic |
| **Actor** | Who is being asked to act? (Claude, a tool, a subagent, the user themselves) |
| **Gaps** | What's missing that would cause the AI to guess or hallucinate? (file paths, constraints, output format, acceptance criteria) |
| **Vagueness** | Which phrases are too broad to act on without interpretation? |
| **Implicit context** | What does the user know that the AI won't? (codebase conventions, prior decisions, domain rules) |

### Step 4 — Generate Enhanced Draft

Rewrite the prompt as a **single, self-contained, action-oriented block**. Rules:

- **Short and focused**: target 3–8 sentences. Long prompts drift — cut anything the AI can infer.
- **Verb-first**: start with what should happen (`Implement`, `Explain`, `Fix`, `Generate`, `Review`).
- **Fill gaps**: add the missing constraints, output format, or acceptance criteria you identified.
- **Use domain terms from memory**: replace generic language with the precise terms from the glossary.
- **No meta-commentary**: the enhanced prompt should read as if the user wrote it, not as if an AI polished it.
- **Preserve original intent exactly**: do not add scope, features, or assumptions not implied by the raw prompt.

Then display the enhanced draft clearly:

---

**Enhanced Prompt Draft:**

```
[enhanced prompt here]
```

**What I changed:**
- [bullet: gap filled or vague term replaced — one line each, max 4 bullets]

---

### Step 5 — Human Review Gate (MANDATORY)

After displaying the draft, always ask:

> **Review this draft.** Does it capture everything you meant? Add anything that got missed, cut anything wrong, or approve it as-is.
> 
> Type your changes, or just say **"looks good"** to proceed.

**Wait for the user's response. Do not proceed until they reply.**

If the user provides changes: incorporate them into the prompt. Do not re-display the whole draft again — just confirm what you changed in one line.

If the user says "looks good" or equivalent approval: proceed to Step 6 with the draft as-is.

### Step 6 — Alignment Check

Before outputting the final prompt, do a silent check:

- Does the final prompt still serve the same goal as the raw prompt?
- Did the enhancement or the user's additions shift the scope significantly?

Then say one sentence — only one — that tells the user whether the final prompt is aligned:

> **Alignment:** ✓ Final prompt matches your original goal — [one phrase summarising the intent].

Or if drift occurred:

> **Alignment note:** The scope expanded slightly (you added X). Still on-goal, but worth knowing.

### Step 7 — Output Final Prompt

Display the final prompt in a clean, copyable block:

---

**Final Prompt — copy and use:**

```
[final prompt here]
```

---

Then say:
> Ready to use. Paste this directly into Claude Code or any AI tool.

### Step 8 — Save to Memory (Optional)

Ask once:

> **Save this enhancement pattern to memory?** (yes / no)
> If yes, I'll remember how you prefer prompts in this domain so future runs need less editing.

If the user says yes (or if `--save` was given):

1. Read `~/.claude/skills/prompt-enhancer/memory/patterns.md` (or create it if missing).
2. Append a new entry in this format:

```markdown
## [short label — 3-5 words describing the pattern]
- **Domain**: [what type of work / domain this applies to]
- **Pattern**: [what the key enhancement was — one sentence]
- **Example raw → enhanced**: [raw phrase] → [enhanced phrase]
- **Date**: [today's date]
```

3. If the raw prompt contained domain-specific terms not in `domain.md`, add them there too:

```markdown
## [Term]
[one-line definition in the user's context]
```

4. Confirm: "Saved. Future `/enhance` runs in this domain will use this pattern."

If the user says no: say "OK, skipped." and stop.

---

## Memory File Locations

| File | Purpose |
|------|---------|
| `~/.claude/skills/prompt-enhancer/memory/patterns.md` | Enhancement patterns the user has validated |
| `~/.claude/skills/prompt-enhancer/memory/domain.md` | Domain glossary — terms and conventions |

These files grow over time. The skill reads them on every run (unless `--no-memory`).

---

## Constraints

- **Never execute the enhanced prompt yourself** — this skill only outputs the prompt. Redirect "just do it" requests to normal task invocation.
- **Never pad** — if the raw prompt is already good, say so and make minimal changes.
- **Never skip Step 5** — the human review gate is non-negotiable. Enhancement without human review defeats the purpose.
- **Keep final prompt under 150 words** — if it's longer, it's too complex. Break it up or ask the user which part to focus on.
- **For Epic-scope prompts** — flag it: "This is an epic-scope task. Consider `/plan` first to break it into sessions, then enhance each session prompt separately."
