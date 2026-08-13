# Publishing Orchestrator — Project Type Spec
### For the Chrome Extension Orchestrator (web-subscription models, not API)

This adapts the 6-role editorial team from the Gemini design session into a project
type for [[chrome-extension-orchestrator]], sharing the same vault as the
[[claude-book-novel-writing]] pipeline rather than standing up a second vault.

---

## 0. How this fits with Claude Book

- **Claude Book** (existing, Claude Code-based) = the *drafting* pipeline: planner,
-   writer, style/character/continuity linters, state/timeline updaters.
-   - **Publishing Orchestrator** (new) = the *editing & production* pipeline: what
    -   happens after a draft exists — developmental edit → copyedit → proofread →
    -     production → design.
    - - They chain: Claude Book's polished chapter output becomes this pipeline's input.
      -   Same manuscript, same vault, two project types, sequential.
     
      -   ## 1. Key architecture decision: split by execution environment, not just by role
     
      -   The Gemini design assumed every agent is an API call inside one runtime, so role
      -   assignment was purely "best model for the job." You have two different execution
      -   environments available, and they're not interchangeable:
     
      -   | Environment | Can do | Can't do |
      -   |---|---|---|
      -   | **Browser tab (Claude.ai / ChatGPT / Gemini web)** | Read/write text, hold a persistent conversation, apply literary judgment | Compile files, run code, calculate spine width, touch the filesystem |
      -   | **Claude Code (local, already your Claude Book engine)** | File I/O, shell, Pandoc/LaTeX/Typst compilation, real automation | N/A — this is your existing engine |
     
      -   **Recommendation:** the three literary-judgment roles (Developmental Editor,
      -   Copyeditor, Proofreader) run as browser tabs, each on a different model, so you
      -   genuinely get multiple perspectives — that's the actual value of "multi-LLM" here,
      -   not cost optimization. The two production roles (Production Manager, Book
      -   Designer) need real file compilation, so they should run as **Claude Code
      -   subagents** alongside your existing 7 Claude Book subagents, not as a browser tab.
      -   Claude Code already has vault access; a web tab would need everything pasted in
      -   by hand.
     
      -   So: 4 browser-tab roles (including the Orchestrator) + 2 Claude Code roles that
      -   extend the Claude Book subagent set.
     
      -   ## 2. Role → environment → model
     
      -   | Role | Environment | Model | Why |
      -   |---|---|---|---|
      -   | Senior Editor (Orchestrator) | Browser tab, persistent | Claude.ai (Opus/Sonnet) | Holds the whole pipeline state, resolves conflicts, is the one tab you watch |
      -   | Developmental Editor | Browser tab, persistent | Claude.ai, second conversation | Best at structural/narrative judgment |
      -   | Line & Copyeditor | Browser tab, persistent | ChatGPT (GPT-4o or a custom GPT) | Different model = genuine second opinion on prose; strong at mechanical rule-following |
      -   | Proofreader & Fact-Checker | Browser tab, persistent | Gemini (2.5 Pro or latest) | Long context window — paste the whole manuscript, not just a chapter, for continuity checks |
      -   | Production Manager | Claude Code subagent | Claude (same as Claude Book engine) | Needs Pandoc/LaTeX/Typst execution and file writes |
      -   | Book Designer & Art Director | Claude Code subagent | Claude (same engine) | Spine-width math, front/back matter assembly, file output; image generation (cover art) stays a manual step — open Midjourney/Ideogram in a tab, generate, drop the file into the vault's asset folder |
     
      -   Since these are flat-rate subscriptions, not metered API calls, model choice is
      -   driven purely by which UI is best at the task — not cost.
     
      -   ## 3. Communication protocol (the part CrewAI did automatically)
     
      -   Browser tabs can't talk to each other directly. The extension's Orchestrator tab
      -   has to do the relaying — this is the real engineering lift, and it's what you've
      -   already scoped (persistent tabs, orchestrator composes prompts for each model).
     
      -   1. Orchestrator holds the pipeline state (which stage, which chapter, last output).
          2. 2. For each stage transition, Orchestrator reads the previous agent's output,
             3.    composes a **handoff prompt** — role context + relevant vault file contents
             4.   (Style Guide, Continuity Index, prior notes) pasted inline, since GPT/Gemini
             5.      web tabs have no direct vault access — and pastes it into the next agent's tab.
             6.  3. The next agent's response gets written back to the vault by the Orchestrator
                 4.    (or, if the extension has Obsidian Local REST API access, automatically).
                 5.4. Loop guard: if a stage gets retried more than twice, Orchestrator halts and
                      flags for your review — same pattern as the perplexity gate concept in Claude
                      Book, reused here as a manual escalation rather than a logprob check.

                   ## 4. Vault additions (extends the existing Claude Book vault — no new vault)

                 Keep `bible/`, `state/`, `story/`, `timeline/` as they are. Add:

                 ```
                 00_Agents_Publishing/
                 ├── 01_Senior_Editor_Orchestrator.md
                 ├── 02_Developmental_Editor.md
                 ├── 03_Line_And_Copyeditor.md
                 ├── 04_Proofreader_And_Fact_Checker.md
                 ├── 05_Production_Manager.md
                 └── 06_Book_Designer_And_Art_Director.md

                 05_House_Style/
                 └── Style_Guide.md          # CMOS-based, filled in live by the Copyeditor

                 06_Continuity_Bible/
                 ├── Character_Index.md      # can link to existing bible/ character files
                 └── Timeline_Log.md         # can link to existing timeline/ files

                 07_Editorial_Memos/
                 └── (one file per chapter, dev-editor notes to the Senior Editor)

                 08_Production/
                 ├── Print_Layout_Spec.typ
                 └── Cover_Assets/
                 ```

                 Cross-link rather than duplicate: `Character_Index.md` should link out to whatever
                 character files already exist in `bible/`, not restate them.

                 ## 5. Agent profiles

                 ### 01 — Senior Editor (Orchestrator)
                 - **Environment:** Browser tab — Claude.ai
                 - - **Backstory:** 20-year trade-publishing veteran who now runs the pipeline. Judges
                   -   narrative voice, resolves cross-agent disagreements, protects the author's
                   -     intent over rigid rule-following.
                   - - **Directives:** route each chapter to the right stage; hold the master state;
                     -   reconcile conflicts (e.g., a copyedit that flattens an intentional stylistic
                     -     choice); gatekeep — nothing reaches Production without passing Proofreading;
                     -   halt and decide if any stage loops twice.
                     -   - **Handoff protocol:** composes every inter-agent prompt; the only role that
                         -   reads and writes across all six vault folders.
                         -   - **Output:** stage-by-stage execution log + final approved manuscript package.
                          
                             - ### 02 — Developmental Editor
                             - - **Environment:** Browser tab — Claude.ai (separate conversation)
                               - - **Backstory:** Macro-structure specialist — pacing, arcs, thematic consistency,
                                 -   argument flow for nonfiction.
                                 -   - **Directives:** structural evaluation per chapter; flag plot holes, weak
                                     -   motivation, redundant scenes; note tone shifts.
                                     -   - **Handoff protocol:** writes memos to `07_Editorial_Memos/`; escalates
                                         -   fundamental logic contradictions straight to the Senior Editor rather than
                                         -     trying to fix them itself.
                                         - - **Output:** developmental memo (Markdown) + annotated draft.
                                          
                                           - ### 03 — Line & Copyeditor
                                           - - **Environment:** Browser tab — ChatGPT
                                             - - **Backstory:** Precision linguist, CMOS by heart, knows when breaking a rule
                                               -   serves the prose.
                                               -   - **Directives:** line-level rhythm and clarity; mechanical grammar/punctuation;
                                                   -   maintain `05_House_Style/Style_Guide.md` as a living document.
                                                   -   - **Handoff protocol:** defers to the Dev Editor on intentional fragments/dialect;
                                                       -   flags possible factual issues onward to the Proofreader rather than adjudicating
                                                       -     them.
                                                       - - **Output:** revised text with explicit diffs (`~~deleted~~` / `**inserted**`) +
                                                         -   updated style sheet.
                                                        
                                                         -   ### 04 — Proofreader & Fact-Checker
                                                         -   - **Environment:** Browser tab — Gemini
                                                             - - **Backstory:** Long-context accuracy guard — catches the eye-color-changed-in-
                                                               -   chapter-12 class of error a single-chapter view misses.
                                                               -   - **Directives:** continuity audit against `06_Continuity_Bible/`; fact-check
                                                                   -   real-world references; final typo/formatting sweep.
                                                                   -   - **Handoff protocol:** confirms with the Copyeditor whether an anomaly was
                                                                       -   intentional before flagging it as an error; unresolved factual conflicts go to
                                                                       -     the Senior Editor.
                                                                       - - **Output:** flagged error log (chapter, current text, proposed fix, reason) +
                                                                         -   cleaned text.
                                                                        
                                                                         -   ### 05 — Production Manager
                                                                         -   - **Environment:** Claude Code subagent (extends the Claude Book subagent set)
                                                                             - - **Backstory:** Bridges editorial Markdown and publication-ready code.
                                                                               - - **Directives:** structural tagging (front/back matter), compile to
                                                                                 -   LaTeX/Typst/EPUB XHTML, validate heading hierarchy and scene breaks.
                                                                                 -   - **Handoff protocol:** only receives text the Senior Editor has fully approved;
                                                                                     -   reports malformed input back rather than guessing.
                                                                                     -   - **Output:** compiled layout files in `08_Production/`.
                                                                                      
                                                                                         - ### 06 — Book Designer & Art Director
                                                                                         - - **Environment:** Claude Code subagent
                                                                                           - - **Backstory:** Trade book designer — trim sizes, spine math, typographic
                                                                                             -   hierarchy.
                                                                                             -   - **Directives:** assemble front/back matter in standard publisher order; interior
                                                                                                 -   layout rules (drop caps, running heads, widow/orphan control); compute spine
                                                                                                 -     width from page count and paper PPI; spec the cover brief.
                                                                                                 - - **Handoff protocol:** cover *artwork* itself is generated manually (open
                                                                                                   -   Midjourney/Ideogram in a browser tab, generate, save into `Cover_Assets/`) since
                                                                                                   -     there's no API hook — Claude Code preps the brief and drops the finished asset
                                                                                                   -   into the layout.
                                                                                                   -   - **Output:** Typst/LaTeX interior layout, cover spec + compiled jacket PDF.
                                                                                                    
                                                                                                       - ## 6. Pipeline state machine
                                                                                                    
                                                                                                       - ```
                                                                                                         Claude Book output (polished draft)
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Developmental Editor
                                                                                                                   │
                                                                                                                 ▼
                                                                                                           Line & Copyeditor  ◄──► (peer check w/ Dev Editor on structural cuts)
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Proofreader & Fact-Checker
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Senior Editor sign-off  ◄── conflict resolution / loop guard sits here
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Production Manager (Claude Code)
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Book Designer (Claude Code)
                                                                                                                 │
                                                                                                                 ▼
                                                                                                           Final package: manuscript + interior layout + jacket
                                                                                                         ```
                                                                                                         
                                                                                                         ## 7. What's genuinely different from the CrewAI/n8n version, and why
                                                                                                         
                                                                                                         - No `Process.hierarchical` or `allow_delegation` — the Orchestrator tab performs
                                                                                                         -   every handoff by hand (via the extension), since web UIs have no native
                                                                                                         -     inter-agent channel.
                                                                                                         - - No n8n — the extension itself is the trigger/vault-I/O layer; n8n would only
                                                                                                           -   matter if you wanted this running unattended from a Drive/Dropbox drop, which
                                                                                                           -     isn't the current use case.
                                                                                                           - - Model choice isn't cost-driven (flat subscriptions), so it's picked purely for
                                                                                                             -   which web UI's literary judgment is best per role.
                                                                                                             -   - Production and Design moved out of the browser-tab layer entirely and into
                                                                                                                 -   Claude Code, because those two roles need real compilation, not just text
                                                                                                                 -     generation — the original design had them as API agents with tool access, which
                                                                                                                 -   a browser tab can't replicate but Claude Code already does natively.
                                                                                                              
                                                                                                                 -   ## 8. Suggested build order
                                                                                                              
                                                                                                                 -   1. Add the six `00_Agents_Publishing/` profile files above to the vault (can hand
                                                                                                                     2.    you these as ready-to-drop files now).
                                                                                                                     3.2. Extend your Claude Book Claude Code subagent set with Production Manager and
                                                                                                                          Book Designer subagents (same pattern as the existing 7).
                                                                                                                       3. In the extension, add "Publishing Orchestrator" as a selectable project type
                                                                                                                       4.    with the tab layout: Senior Editor / Dev Editor / Copyeditor / Proofreader as
                                                                                                                       5.   four persistent tabs, feeding the vault.
                                                                                                                       6.   4. Draft the handoff-prompt templates (one per stage transition) so the
                                                                                                                            5.    Orchestrator's relay prompts are consistent rather than improvised each time.
# Publishing Orchestrator — Project Type Spec
### For the Chrome Extension Orchestrator (web-subscription models, not API)

This adapts the 6-role editorial team from the Gemini design session into a project
type for [[chrome-extension-orchestrator]], sharing the same vault as the
[[claude-book-novel-writing]] pipeline rather than standing up a second vault.

---

## 0. How this fits with Claude Book

- **Claude Book** (existing, Claude Code-based) = the *drafting* pipeline: planner,
  writer, style/character/continuity linters, state/timeline updaters.
- **Publishing Orchestrator** (new) = the *editing & production* pipeline: what
  happens after a draft exists — developmental edit → copyedit → proofread →
  production → design.
- They chain: Claude Book's polished chapter output becomes this pipeline's input.
  Same manuscript, same vault, two project types, sequential.

## 1. Key architecture decision: split by execution environment, not just by role

The Gemini design assumed every agent is an API call inside one runtime, so role
assignment was purely "best model for the job." You have two different execution
environments available, and they're not interchangeable:

| Environment | Can do | Can't do |
|---|---|---|
| **Browser tab (Claude.ai / ChatGPT / Gemini web)** | Read/write text, hold a persistent conversation, apply literary judgment | Compile files, run code, calculate spine width, touch the filesystem |
| **Claude Code (local, already your Claude Book engine)** | File I/O, shell, Pandoc/LaTeX/Typst compilation, real automation | N/A — this is your existing engine |

**Recommendation:** the three literary-judgment roles (Developmental Editor,
Copyeditor, Proofreader) run as browser tabs, each on a different model, so you
genuinely get multiple perspectives — that's the actual value of "multi-LLM" here,
not cost optimization. The two production roles (Production Manager, Book
Designer) need real file compilation, so they should run as **Claude Code
subagents** alongside your existing 7 Claude Book subagents, not as a browser tab.
Claude Code already has vault access; a web tab would need everything pasted in
by hand.

So: 4 browser-tab roles (including the Orchestrator) + 2 Claude Code roles that
extend the Claude Book subagent set.

## 2. Role → environment → model

| Role | Environment | Model | Why |
|---|---|---|---|
| Senior Editor (Orchestrator) | Browser tab, persistent | Claude.ai (Opus/Sonnet) | Holds the whole pipeline state, resolves conflicts, is the one tab you watch |
| Developmental Editor | Browser tab, persistent | Claude.ai, second conversation | Best at structural/narrative judgment |
| Line & Copyeditor | Browser tab, persistent | ChatGPT (GPT-4o or a custom GPT) | Different model = genuine second opinion on prose; strong at mechanical rule-following |
| Proofreader & Fact-Checker | Browser tab, persistent | Gemini (2.5 Pro or latest) | Long context window — paste the whole manuscript, not just a chapter, for continuity checks |
| Production Manager | Claude Code subagent | Claude (same as Claude Book engine) | Needs Pandoc/LaTeX/Typst execution and file writes |
| Book Designer & Art Director | Claude Code subagent | Claude (same engine) | Spine-width math, front/back matter assembly, file output; image generation (cover art) stays a manual step — open Midjourney/Ideogram in a tab, generate, drop the file into the vault's asset folder |

Since these are flat-rate subscriptions, not metered API calls, model choice is
driven purely by which UI is best at the task — not cost.

## 3. Communication protocol (the part CrewAI did automatically)

Browser tabs can't talk to each other directly. The extension's Orchestrator tab
has to do the relaying — this is the real engineering lift, and it's what you've
already scoped (persistent tabs, orchestrator composes prompts for each model).

1. Orchestrator holds the pipeline state (which stage, which chapter, last output).
2. For each stage transition, Orchestrator reads the previous agent's output,
   composes a **handoff prompt** — role context + relevant vault file contents
   (Style Guide, Continuity Index, prior notes) pasted inline, since GPT/Gemini
   web tabs have no direct vault access — and pastes it into the next agent's tab.
3. The next agent's response gets written back to the vault by the Orchestrator
   (or, if the extension has Obsidian Local REST API access, automatically).
4. Loop guard: if a stage gets retried more than twice, Orchestrator halts and
   flags for your review — same pattern as the perplexity gate concept in Claude
   Book, reused here as a manual escalation rather than a logprob check.

## 4. Vault additions (extends the existing Claude Book vault — no new vault)

Keep `bible/`, `state/`, `story/`, `timeline/` as they are. Add:

```
00_Agents_Publishing/
├── 01_Senior_Editor_Orchestrator.md
├── 02_Developmental_Editor.md
├── 03_Line_And_Copyeditor.md
├── 04_Proofreader_And_Fact_Checker.md
├── 05_Production_Manager.md
└── 06_Book_Designer_And_Art_Director.md

05_House_Style/
└── Style_Guide.md          # CMOS-based, filled in live by the Copyeditor

06_Continuity_Bible/
├── Character_Index.md      # can link to existing bible/ character files
└── Timeline_Log.md         # can link to existing timeline/ files

07_Editorial_Memos/
└── (one file per chapter, dev-editor notes to the Senior Editor)

08_Production/
├── Print_Layout_Spec.typ
└── Cover_Assets/
```

Cross-link rather than duplicate: `Character_Index.md` should link out to whatever
character files already exist in `bible/`, not restate them.

## 5. Agent profiles

### 01 — Senior Editor (Orchestrator)
- **Environment:** Browser tab — Claude.ai
- **Backstory:** 20-year trade-publishing veteran who now runs the pipeline. Judges
  narrative voice, resolves cross-agent disagreements, protects the author's
  intent over rigid rule-following.
- **Directives:** route each chapter to the right stage; hold the master state;
  reconcile conflicts (e.g., a copyedit that flattens an intentional stylistic
  choice); gatekeep — nothing reaches Production without passing Proofreading;
  halt and decide if any stage loops twice.
- **Handoff protocol:** composes every inter-agent prompt; the only role that
  reads and writes across all six vault folders.
- **Output:** stage-by-stage execution log + final approved manuscript package.

### 02 — Developmental Editor
- **Environment:** Browser tab — Claude.ai (separate conversation)
- **Backstory:** Macro-structure specialist — pacing, arcs, thematic consistency,
  argument flow for nonfiction.
- **Directives:** structural evaluation per chapter; flag plot holes, weak
  motivation, redundant scenes; note tone shifts.
- **Handoff protocol:** writes memos to `07_Editorial_Memos/`; escalates
  fundamental logic contradictions straight to the Senior Editor rather than
  trying to fix them itself.
- **Output:** developmental memo (Markdown) + annotated draft.

### 03 — Line & Copyeditor
- **Environment:** Browser tab — ChatGPT
- **Backstory:** Precision linguist, CMOS by heart, knows when breaking a rule
  serves the prose.
- **Directives:** line-level rhythm and clarity; mechanical grammar/punctuation;
  maintain `05_House_Style/Style_Guide.md` as a living document.
- **Handoff protocol:** defers to the Dev Editor on intentional fragments/dialect;
  flags possible factual issues onward to the Proofreader rather than adjudicating
  them.
- **Output:** revised text with explicit diffs (`~~deleted~~` / `**inserted**`) +
  updated style sheet.

### 04 — Proofreader & Fact-Checker
- **Environment:** Browser tab — Gemini
- **Backstory:** Long-context accuracy guard — catches the eye-color-changed-in-
  chapter-12 class of error a single-chapter view misses.
- **Directives:** continuity audit against `06_Continuity_Bible/`; fact-check
  real-world references; final typo/formatting sweep.
- **Handoff protocol:** confirms with the Copyeditor whether an anomaly was
  intentional before flagging it as an error; unresolved factual conflicts go to
  the Senior Editor.
- **Output:** flagged error log (chapter, current text, proposed fix, reason) +
  cleaned text.

### 05 — Production Manager
- **Environment:** Claude Code subagent (extends the Claude Book subagent set)
- **Backstory:** Bridges editorial Markdown and publication-ready code.
- **Directives:** structural tagging (front/back matter), compile to
  LaTeX/Typst/EPUB XHTML, validate heading hierarchy and scene breaks.
- **Handoff protocol:** only receives text the Senior Editor has fully approved;
  reports malformed input back rather than guessing.
- **Output:** compiled layout files in `08_Production/`.

### 06 — Book Designer & Art Director
- **Environment:** Claude Code subagent
- **Backstory:** Trade book designer — trim sizes, spine math, typographic
  hierarchy.
- **Directives:** assemble front/back matter in standard publisher order; interior
  layout rules (drop caps, running heads, widow/orphan control); compute spine
  width from page count and paper PPI; spec the cover brief.
- **Handoff protocol:** cover *artwork* itself is generated manually (open
  Midjourney/Ideogram in a browser tab, generate, save into `Cover_Assets/`) since
  there's no API hook — Claude Code preps the brief and drops the finished asset
  into the layout.
- **Output:** Typst/LaTeX interior layout, cover spec + compiled jacket PDF.

## 6. Pipeline state machine
