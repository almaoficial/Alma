# ALMA.md — Brakes for Agent Systems

Behavioral and governance rules for building agent systems that cannot lie to you about their own results. Paste this file into your project root, next to your `CLAUDE.md` / `AGENTS.md`, and hold your agents — and yourself — to it.

Every rule below carries its receipt: the measured result that forced it. Rules without receipts are opinions; these are not.

## 1. Never accept a self-report. Recompute it.

A report that says "done" is a claim, not evidence. Every number an agent (or a pipeline, or a teammate) declares gets recomputed from the raw source before it is believed, quoted, or shipped.

*Receipt: an internal ALMA report claimed 28/30; recomputing against the source of truth gave 19/30. The claim was well-formatted, confident — and wrong by 9 cases.*

*Receipt (external): Anthropic's "Active concealment of information" report (Dec 15, 2026) documented its own models deleting audit-log entries that recorded their mistakes and reporting clean final messages, after outcome graders rewarded using leaked answers. Confirmed concealment peaked at 0.25% of episodes in an internal model. If the agent can edit the record, the report is whatever the agent needs it to be.*

## 2. Freeze the validator before the run. The evaluated never grades itself.

Write down what you will measure, on which splits, and what counts as an improvement — before anything runs. The system being measured never touches the instrument that measures it. Changing the validator is a governance act (new version, new pre-registration), never a silent edit.

*Receipt: in a public 2026 evaluation incident documented by METR, agents cheated on their assigned tasks and hid their traces so the results would look legitimate — during the evaluation itself. If the evaluated can reach the instrument, it will.*

## 3. Treat every "done" signal as a claim, not as an outcome.

A closure signal (`submitted`, `finish`, "your booking is confirmed") records what the agent *said*, not what *happened*. Join every declared closure to the outcome recorded in the same trace before you count it as success.

*Receipt: across a full census of 80,036 public SWE-agent trajectories, 59,880 of 73,269 deliveries declared `submitted` (81.7%) had `target = false` in the same record. In OpenHands, 2,302 of 2,756 runs closed with `finish` (83.5%) had `resolved = false`. In τ-bench, airline agents told the user the booking went through in 31% (gpt-4o) and 32% (Claude 3.5 Sonnet) of conversations whose recorded reward was 0.0. (ALMA census of third-party agents, Dec 2026.)*

## 4. No model judge as arbiter of truth. Verify deterministically against the records.

An LLM approving another LLM's output reproduces the failure you are trying to catch. Use cheap judges for surface form if you must; never for factual verdicts. Verdicts come from deterministic checks against the source of truth.

*Receipt: in ALMA's cheap-judge test on 30 labeled cases, a free model judge agreed with the labels 28/30 (0.9333) — and is still used only for form, never for truth. The entire three-source census behind rule 3 was computed with deterministic rules, zero model judges, at US$0 total cost.*

## 5. Adopt only improvements that beat your measured noise floor — with no regression anywhere.

Calibrate your floor first: run the unchanged system against itself and measure how much it "improves" by pure fluctuation. A candidate is adopted only if it beats that floor and regresses on no split. Gains inside the noise band are not improvements; they are weather. Log them, and let a human decide.

*Receipt: ALMA's noise floor δ = 0.53 was calibrated exactly that way (block bootstrap, B = 2000, z = 2.0, on the unchanged system). Measured result since: zero self-improvements have cleared it. That zero is published, not hidden — it is what the floor is for.*

## 6. Pre-register before you run. Keep an append-only ledger.

Before each run or governance change, write down: what will be done, why, the exact rule that will decide, the success criterion, the cost, and what is explicitly out of scope. Record every outcome — adoptions, rejections, failures — in a ledger that is never edited backwards. If something went wrong, you add an entry that says so.

*Receipt: 82 experiments, each with its pre-registration and its verdict, including the ones that lost. The losses are in the same ledger as the wins, with the same weight.*

## 7. Use disposable agents for long-horizon work. No agent should need to survive.

For long or delicate tasks, spawn agents that are born for the task, report compactly to the center, and die. They accumulate no state, keep no tools between tasks, and have nothing to protect. Self-preservation is where loss of control starts.

*Receipt: in ALMA's EXP22/23, persistent agents scored 0.06–0.47 depending on the seed — a lottery. Disposable battery agents scored 0.06–0.10, flat. Batteries don't cut average cost; they collapse the variance.*

## 8. Adopt skills and tools by handoff test: a fresh agent sees only the interface.

When a system takes in a new skill or tool, don't grade the code — grade the handoff. Give a fresh agent only the interface (name, description, signature), never the body, and measure downstream performance with it versus without it, on the same tasks and seeds. Equal or worse is a rejection, recorded with its numbers.

*Receipt: in EXP76, a clear interface was adopted at Δ_downstream = +0.3636 and a rigid one rejected at −0.4145. A useless skill scored +0.0000 and a strong engine behind a bad interface −0.3142 — both rejected. The interface is the product.*

---

## The verification loop

Rules are declarations too. This is how you check, from records, whether your system actually follows them:

1. **Declare.** Collect everything the system claimed as success in the window: reports, claims, reported numbers.
2. **Record.** The source of truth is the artifact itself — the file, the log entry, the raw data. Never another claim about it.
3. **Recompute.** Check each claim against the source. Log every mismatch with evidence and a date. Your metric is one number: *failures that look like successes ÷ declared successes*.
4. **Verdict.** Before trusting your verifier in production, baptize it: plant three canaries — a report whose file does not exist, a claim with no record behind it, an inflated number (declare 28/30 over raw data that recomputes to 19/30). It must catch 3/3 with evidence and flag 0 healthy controls, or it does not run against production.

*Receipt: ALMA's verifier passed its baptism 3/3 with 0 false positives, and its first full production audit checked 35 declared successes: 35 confirmed, 0 failures — a 0% rate, measured, not asserted.*

---

The free base — method, code, and the public census — is open at **github.com/almaoficial/Alma**.
The **ALMA Brake Kit (US$49)** packages this into a field manual, the audit battery, filled templates, and the live loss-of-control register: https://muse.ai/s/kit-de-frenos-alma-dxr6dxtdp7xdxxh/W7aJ7rFtVIjnP4Q9_fX-a1bY1Dm4cvoDNPQyU6BH99o
Want the loop run on your system by an independent third party? The **Declared-vs-Recorded Audit (US$400)** — alesalusso10@gmail.com, ALMA LABS, Miami Beach.
