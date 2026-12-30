# Master Plan — Gen AI Integration in PLC Logic Builder

Consolidated plan. Supersedes earlier drafts.
Written 24 Sep 2026 · **Revised 24 Nov 2026** (matches `Master Plan.docx`).
Task numbers refer to planner rows 21–32.

---

## 1. What we are building

**PLC Logic Builder** is an existing Windows desktop application. An engineer
writes a control scenario in natural language, defines terms and properties, and
the app maps those terms to real PLC variables. We are adding a
**Request AI Translator** button that reads the scenario plus its properties and
generates logic in one of three outputs: **pseudocode** (the default, for
review), a **logic expression**, or **SCL (Siemens Structured Text)**. Each result
comes with an explanation and is ready for the engineer to review and save into
the project.

### Known and fixed

| Item | Value |
|---|---|
| Host application | PLC Logic Builder, Windows desktop, .NET |
| Target output | Pseudocode (default), Logic Expression, SCL — Siemens Structured Text |
| Trigger | "Request AI Translator" button |
| Input | Scenario text + terms + properties + PLC variable associations |
| Output | Generated logic + explanation, then Copy or Save to Project. Results are also saved to `XenCreator.dbo.OutputXenTrans` (every run is kept) |
| Repository | `D:\XenAnalyticTransl` → Azure DevOps (authoritative) + GitHub (mirror) |
| Stack | C# / .NET, Visual Studio, SQL Server (XenCreator on neptune) |
| AI provider (R&D) | Groq free tier — Qwen3.8 27B, GPT-OSS 120B, GPT-OSS 20B. Any OpenAI-compatible provider can be swapped in |
| Status (24 Nov 2026) | R&D, not production. Works end to end in the Studio test rig. On hold since 22 Oct 2026 to focus on XenOptimization |

---

## 2. Open decisions — these block real work

| # | Question | Blocks | Status |
|---|---|---|---|
| 1 | May scenario text and PLC tag names leave the network? | Provider choice, whole architecture | **Open** |
| 2 | Must an engineer approve generated code before use? | Depth of validation, UI gating | **Open** |
| 3 | Does the app already translate deterministically? | Whether AI replaces or supplements | **Open** |

**Decision 1 is the important one.** Everything in section 5 can proceed with
invented scenarios while it is unresolved, but nothing can go to production
until it is answered.

**Status at 24 Nov 2026:** all three questions are still open. Development so far
uses the free Groq tier for R&D only. Working rule meanwhile: nothing generated
goes near equipment without an engineer reading it first.

### How decision 1 resolves

| Answer | Provider | Consequence |
|---|---|---|
| Data may leave | Gemini, Azure AI Foundry, or Qwen via Alibaba Cloud | Low effort, best quality |
| Data may not leave | Self-hosted Qwen3.8-27B or similar | GPU server needed, ongoing ops, weaker output |

---

## 3. Architecture

```
XenAnalyticTransl.UI          the existing app — reads panels, shows results
        |
        v
XenAnalyticTransl.AI          class library: context pack, prompt, call, validate
        |
        v
Internal AI service           holds the API key, logs usage
        |
        v
Model provider                Gemini / Azure AI Foundry / Qwen / self-hosted
```

### Three rules

1. **The UI never calls the model directly.** It builds a context pack, hands it
   to the class library, and displays what comes back.
2. **The API key never ships in the desktop app.** It lives on an internal
   service. A key inside a distributed binary can be extracted in minutes.
3. **Build against the OpenAI-compatible interface.** Qwen, Azure AI Foundry,
   OpenRouter and self-hosted vLLM all speak it. Switching provider then becomes
   a base URL and a model name rather than a rewrite — which keeps decision 1
   from blocking the build.

**Today (R&D):** the internal AI service does not exist yet. The Studio test rig
calls the provider directly over HTTPS, with the key held in a Windows
environment variable (`GROQ_API_KEY`) on the developer's PC, never in the code.
Rule 3 has already paid off: the project moved from OpenRouter and Hugging Face
to Groq without changing the code.

### The context pack

The single biggest quality lever. The app already holds everything needed:

```json
{
  "equipment": "Mtr01",
  "target_language": "SCL",
  "scenario": "When in Auto Mode, Manual Operation position will change...",
  "terms": [
    { "name": "PLC Initializing", "variable": "Sys_plsInit", "value": 1 }
  ],
  "timers": ["RunFailAlarmTimer", "TripAlarmTimer"]
}
```

Every highlighted phrase in the scenario becomes a glossary entry. Supply this
and the model uses your real variable names. Omit it and the model invents
plausible ones, which is worse than an outright failure.

### The response contract

```json
{
  "code": "IF AutoMode THEN ...",
  "explanation": "Lines 2-6 map the Auto Mode condition...",
  "variables_used": ["AutoMode", "ManualOperation", "Sys_plsInit"],
  "warnings": ["Scenario does not state behaviour when both conditions are true"]
}
```

`variables_used` feeds the validator. `warnings` surfaces ambiguity in the
scenario instead of letting the model guess silently.

---

## 4. Two safety gates

Neither is optional, because PLC code drives physical equipment.

1. **Identifier validation.** Every entry in `variables_used` must exist in the
   tag table. No AI involved — a set lookup. This catches hallucinated variable
   names, the most common and most dangerous failure mode, because the code
   still compiles.
2. **Engineer review.** Generated code reaches the project only through an
   explicit user action. Never auto-save.

Gate 1 is built (`TagValidator`) and runs on every SCL result. Gate 2 is how the
Studio works today — results are shown, never auto-saved into a project — but
the formal rule still depends on open decision 2.

Three more automatic checks were added during R&D. A failed check shows in the
result header and as a warning count in the status bar:

- **SCL-leak guard** — catches SCL syntax (`:=`, `;`, `END_IF`) or PLC tags inside pseudocode.
- **Precedence guard** — catches `AND` and `OR` at the same bracket level, which can silently drop a condition.
- **Code cleaner** — removes the model's own notes left inside the code.

---

## 5. Execution

**Added in R&D (not in the original plan):** results are saved to the database
`XenCreator.dbo.OutputXenTrans`, and every run is kept. **Load from DB**
shows the newest in 0.4 s with no AI call, against 2–3 minutes and about 33,000 tokens
for a fresh run.

### Phase A — Prove it works (tasks 21, 23, 24)

Do this with **invented scenarios**, on a free API key. No real plant data, so
decision 1 does not block you.

**Status (24 Nov 2026): mostly done.** Real Lipico data was used instead of a
dummy scenario (7 Motor and 2 Valve scenarios, 16 properties). A1–A4 and A6
done; **A5 not done** — nothing has been compiled in TIA Portal yet. This is
still the real gate.

| Step | Work |
|---|---|
| A1 | Write a dummy motor scenario with fake tags, modelled on Mtr01 |
| A2 | Hand-build its context pack as JSON |
| A3 | Write the prompt: system role, SCL dialect, conventions, few-shot examples |
| A4 | Call the model from the console app, print the SCL |
| A5 | Paste the output into TIA Portal. Does it compile? Is the logic right? |
| A6 | Iterate the prompt until output is consistently usable |

**Gate:** if A5 never produces usable SCL after serious prompt work, stop and
report that. Better to find out in week one than in month four.

### Phase B — Make it a component (task 25)

**Status: partly done.** B1, B2 and B4 done; B3 partly (the reply is parsed and
repaired, but not checked against a schema); B5 not started — there is no test
project yet.

| Step | Work |
|---|---|
| B1 | Create `XenAnalyticTransl.AI` class library |
| B2 | Move models, prompt builder and client into it |
| B3 | Add schema validation on the response |
| B4 | Add identifier validation against the tag table |
| B5 | Unit tests using recorded responses — no network, no cost |

### Phase C — Measure (task 27)

**Status: started informally.** Several models were compared side by side
(`Reference\difference output in the modek.xlsx`), and time and tokens are shown
per run. No 30–50 scenario evaluation set yet.

| Step | Work |
|---|---|
| C1 | Build an evaluation set of 30–50 scenarios with known-good output |
| C2 | Score: compiles, logic correct, consistent across repeat runs |
| C3 | Measure latency and cost per call, project monthly cost |
| C4 | Tune, re-run, record the deltas |

### Phase D — Wire the UI (task 26)

**Status: built in the Studio test rig only** — Request AI Translator and Load
from DB buttons, result panel, progress. Not yet in the real PLC Logic Builder.

| Step | Work |
|---|---|
| D1 | Build the context pack from the live panels |
| D2 | Async button handler with progress and cancel |
| D3 | Result panel: generated logic, explanation tab, copy, save |
| D4 | Error and fallback states — never fail silently |
| D5 | Surface unknown identifiers as warnings on the result |

### Phase E — Production (tasks 28–32)

**Status: not started.**

| Step | Work |
|---|---|
| E1 | Stand up the internal AI service holding the key |
| E2 | Deployment and environment configuration |
| E3 | Server-side integration and load testing |
| E4 | User acceptance testing with 3–5 engineers |
| E5 | Documentation: user guide, ops runbook, prompt rationale |

---

## 6. Where to start — progress and next steps

The original first-day checklist, with progress at 24 Nov 2026:

- [x] Get a free AI key — done (Gemini, Qwen, Claude tried; now Groq free tier)
- [x] Write a motor scenario — done, using real Lipico Motor and Valve scenarios
- [x] Build its context pack — done, built automatically from the properties
- [x] Write the prompt and call the model — done (Studio and console app)
- [ ] Paste the SCL into TIA Portal and see whether it compiles — **not done yet**

The last step is the real gate. If carefully-prompted SCL never compiles, that
is worth knowing early.

**Next steps, in order:**

- [ ] Give the six properties tagged `New Instance` real PLC tag names (MCC Trip,
      VOP, Trip Alarm, Run Fail Alarm, Run Fail Buzzer, Trip Buzzer) — the
      biggest limit on SCL quality
- [ ] Compile the generated SCL in TIA Portal
- [ ] Tidy the Valve scenario wording so it only uses names that exist in the data
- [ ] Get an answer to open decision 1 from the IP / source-control policy owner
- [ ] Add unit tests for the validator and checks (Phase B5)
- [ ] Move `XenAnalyticTransl.AI` into PLC Logic Builder (Phase D)
- [ ] Revise `Reference\Rule Translation AI.docx` to v2 so it matches the rules in
      `PromptBuilder.cs` — in progress (24 Nov)

In parallel, ask the person who owns your IP or source-control policy:

> *"Can plant scenario text and PLC tag names be sent to an external AI service?"*

---

## 7. Decision log

Record choices here as they are made, with the date and the reason.

| Date | Decision | Reason |
|---|---|---|
| 2026-09-22 | Repo `XenAnalyticTransl`, DevOps authoritative, GitHub mirror | Team server is DevOps |
| 2026-09-22 | Branch `main` | Matches GitHub default and DevOps convention |
| 2026-09-24 | Build against the OpenAI-compatible interface | Keeps the provider choice open and reversible |
| 2026-09-25 | First providers integrated: Qwen and Claude | Prove the pipeline works end to end |
| 2026-09-28 | Gemini presets, per-model pricing and run timing added | Compare models on cost and speed |
| 2026-10-09 | Switch to Groq free tier | Free credit on OpenRouter and Hugging Face ran out (7–8 Oct) |
| 2026-10-12 | Project paused | Focus moved to XenOptimization |
| 2026-10-19 | Pseudocode is the default output; Logic Expression added; SCL kept | Review logic before PLC code; pseudocode is not blocked by missing tag names |
| 2026-10-22 | Save results to `XenCreator.dbo.OutputXenTrans`, one row per scenario and output, no history | Free tier allows about 40 AI calls a day; loading saved results costs no tokens |
| 2026-12-29 | Keep every saved run instead of replacing the old row | Earlier results are needed to compare models |
| *pending* | Data may / may not leave network | |
| *pending* | Provider | Groq used for R&D only |
| *pending* | Human review mandatory? | Working rule: yes |
