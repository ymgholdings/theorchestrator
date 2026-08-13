# Handoff Prompt Templates
### For the Orchestrator tab to relay work between browser-tab agents (and into Claude Code)

Each template is what the Senior Editor (Orchestrator) tab pastes into the next
agent's tab at a stage transition. `{{...}}` marks a placeholder the Orchestrator
fills in from the vault before pasting. Every template opens by re-stating the
agent's role so a fresh conversation turn (or a model with no memory of earlier
turns) still has full context — these are persistent tabs, but restating the role
costs little and removes any ambiguity if the tab was reloaded.

---

## 1. Senior Editor → Developmental Editor (stage kickoff)

```
You are the Developmental Editor for {{book_title}}, a {{genre}} project.
Your role: evaluate structure, pacing, character arcs, and thematic consistency —
not line-level prose.

House style and continuity context:
{{contents of 05_House_Style/Style_Guide.md}}

Chapter to review: {{chapter_id}}
---
{{raw chapter text from 04_Drafts/ or Claude Book output}}
---

Return:
1. A developmental memo (structural notes, flagged issues, tone shifts).
2. The chapter text unchanged (you do not rewrite prose — flag it for the Copyeditor).

Escalate directly instead of guessing if you find a fundamental plot or logic
contradiction — say so explicitly and I (Senior Editor) will resolve it.
```

## 2. Developmental Editor → Line & Copyeditor

```
You are the Line & Copyeditor for {{book_title}}. Your role: sentence-level
rhythm, clarity, grammar, and CMOS mechanics — you do not make structural
changes.

Current style sheet (update this as you go):
{{contents of 05_House_Style/Style_Guide.md}}

Developmental notes on this chapter (context only — do not re-litigate structure):
{{developmental memo from step 1}}

Chapter text:
---
{{chapter text}}
---

Return:
1. Revised text with explicit diffs (~~deleted~~ / **inserted**).
2. Any updates to the style sheet (new terms, capitalization decisions).
3. Anything that looks like a factual or continuity issue — flag it, don't fix it;
   that goes to the Proofreader.
```

## 3. Line & Copyeditor → Proofreader & Fact-Checker

```
You are the Proofreader & Fact-Checker for {{book_title}}. Your role: continuity
across the full manuscript, real-world fact-checking, and final typo sweep.

Continuity reference:
{{contents of 06_Continuity_Bible/Character_Index.md}}
{{contents of 06_Continuity_Bible/Timeline_Log.md}}

Copyedited chapter:
---
{{copyedited text}}
---

Flagged items from the Copyeditor to confirm or resolve:
{{flagged issues from step 2}}

Return a flagged error log: chapter, current text, proposed fix, reason — plus
the cleaned text. If an anomaly might be an intentional authorial choice rather
than an error, say so and route it back to the Copyeditor rather than "fixing" it.
```

## 4. Proofreader & Fact-Checker → Senior Editor (sign-off review)

```
You are the Senior Editor reviewing {{chapter_id}} for final sign-off.

Developmental memo: {{step 1 output}}
Copyeditor diffs + style sheet updates: {{step 2 output}}
Proofreader error log + cleaned text: {{step 3 output}}

Decide:
- Approve as-is → mark the chapter cleared for Production.
- Send back to a specific agent with explicit feedback (name the agent, name the
  issue) → do not silently re-run the whole pipeline.
- If the same chapter has now bounced more than twice, stop and make an executive
  call yourself rather than sending it back a third time — log the decision.
```

## 5. Senior Editor → Production Manager (browser tab → Claude Code)

```
Chapter {{chapter_id}} of {{book_title}} is fully approved. Compile it.

Approved text:
---
{{final approved text}}
---

Front/back matter status: {{new | unchanged — reuse existing}}
Target formats: {{LaTeX print PDF | EPUB XHTML | both}}

Write output to 08_Production/. Report back anything malformed in the input
rather than guessing at a fix.
```

## 6. Production Manager → Book Designer (Claude Code, internal handoff)

```
Chapter {{chapter_id}} is compiled and structurally tagged. Handing off for
interior layout and, if this is the final chapter, cover assembly.

Compiled files: {{paths in 08_Production/}}
Trim size: {{trim_size}}   Paper stock: {{paper_stock_ppi}} PPI
Total page count so far: {{page_count}}

If this is the final chapter: compute spine width, assemble front/back matter
in standard order, and prep the cover art brief (artwork itself is generated
manually in a browser tab — Midjourney/Ideogram — and dropped into
Cover_Assets/, not by you).
```

---

## Notes for whoever wires this into the extension

- Every template assumes the Orchestrator has already read the referenced vault
  files before composing the prompt — GPT/Gemini web tabs have no vault access
  of their own.
- Templates 1-4 target persistent browser tabs; templates 5-6 hand off into
  Claude Code, which does have direct vault access, so in practice the Claude
  Code subagents can re-read `08_Production/` and the vault themselves rather
  than needing everything pasted inline — the template above stays useful mainly
  as the prompt Claude Code is launched with.
- Keep the loop-guard rule (retried more than twice → halt and flag) enforced by
  the Orchestrator's own state tracking, not by anything in these templates —
  the templates don't know how many times a chapter has bounced.
