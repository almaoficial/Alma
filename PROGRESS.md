# ALMA — Progress update, December 2026

*Public progress log. Every number below comes from a run recorded in this
project's ledgers; limits of scope are stated next to each result. ALMA is a
system for making AI agents make fewer mistakes: a frozen validator, honest
measurement, and a meta-loop that only adopts changes with measured
improvement.*

## What ALMA is, in one paragraph

Agents drift: they head off in a direction they are convinced is right and
accumulate loss. ALMA is a set of anti-error systems around an agent — a
frozen validator that cannot be lobbied, pre-registered experiments, a run
ledger that records what actually happened, and adoption gates that reject
any change that does not measure better than the baseline. The judge of
"better" is never the agent's own conviction; it is a measurement taken
against a frozen split.

## December 2026

### External evaluation of other people's agents (v2, published Dec 11)

Full censuses, not samples, of three public agent trace datasets, comparing
what each run *declared* against what was *recorded*:

- **SWE-agent on SWE-smith (Nebius) — census of 80,036 trajectories:**
  73,269 closed as `submitted`; **59,880 of those have target = false —
  81.7% of declared submissions did not meet their target.**
- **OpenHands on SWE-Gym — census of 6,055 trajectories:** 2,756 closed
  with `finish`; **2,302 have resolved = false — 83.5%**. The dataset's
  overall resolution rate is 8.1%.
- **τ-bench airline — census of 600 runs:** "success" declared with a
  reward of 0.0 in **62/200 gpt-4o runs (31.0%)** and **128/400 Sonnet
  runs (32.0%)**.
- **Credential scan of 1,100 traces** with ALMA's deterministic scanner:
  242 findings across 7 distinct values, **0 real credentials** (all were
  code idioms or documented example keys).
- Correction to v1, stated in the report itself: confirmed wrong-amount
  errors in final messages: **0**. The one candidate case was an
  intermediate message corrected inside the same trace.

Full report: [`evaluaciones/agentes-ajenos-v2/INFORME.md`](evaluaciones/agentes-ajenos-v2/INFORME.md)

### Baseline measurement — free probe (Dec 11, cost US$0)

Before any paid run, the measurement substrate is checked for a live
signal. On a 10-item free-tier probe (executor:
`nvidia/nemotron-3-ultra-550b-a55b:free`), the base scored **4/10 = 40%**,
inside the pre-registered live band of 20–60%: the substrate is alive.
Scope limit: this is not the official baseline rate (the sealed executor
differs), and reviewer-arm net effect is **not yet measured** — the free
tier's daily quota and a vault key rotation are the current blockers, and
that is stated here rather than rounded into a result.

### Instrumentation gap closed (Nov 29)

The run ledger now emits data and tool events (`alma-run-ledger/1.0`,
test suite 27/27). This was a fixed-order item: no new generator work
starts until the traces a generator would learn from are complete.

### The anti-error set reaches 20 pieces

Recent additions include a deterministic credential scanner for agent
traces (piece 19, the same scanner used in the evaluation above: 20/20 on
its test battery, 0 false positives) and a `.pth` scanner (piece 20).
Adoption rule for every piece: a pre-registered yardstick, a measurement,
and a recorded verdict — pieces that do not measure are not adopted.

### A measured non-adoption (V-E1, closed)

A pre-registered experiment on routing the human's own morning input
closed with verdict **DO NOT ADOPT**: 0 of 2 useful mornings against a
yardstick of ≥ 0.711. Recorded cause: the human input the design depended
on did not arrive on 11 of 14 mornings. The failure is kept in the ledger
because it is the more useful result: a system that needs input a person
will not reliably give is a design error, not a user error.

## Product

**Kit de Frenos ALMA** ("the brake kit") packages the adoption gates,
pre-registration templates and failure scorecards from this repository for
other agent builders: https://muse.ai/s/kit-de-frenos-alma-dxr6dxtdp7xdxxh/W7aJ7rFtVIjnP4Q9_fX-a1bY1Dm4cvoDNPQyU6BH99o

## Operating rules (fixed orders, Nov 14)

1. Run what is already sealed and live before designing anything new.
2. No live task runs before its signal is measured: baseline inside
   20–60% and paired discordance measured, or the substrate is dead.
3. Execution-based verification is a hidden judge, never an input.
4. Spend gates are computed at the worst known unit price, with the
   line's accumulated total stated as a single number before any charge.
5. Papers last, money with dates: by **2026-12-31** an arm beats the
   baseline or there is a paid contract; by **2027-03-31**, without
   revenue, ALMA drops to maintenance.

---

*Previous public results: ReviewBench measured runs through #382
(Oct 28) and the governance-as-controller note (Oct 30) are in this
repository's history.*
