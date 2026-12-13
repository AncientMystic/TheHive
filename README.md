<h1 align="center"><img width="1200" src="https://github.com/AncientMystic/TheHive/blob/main/images/Golden%20Hive%20Sovereign%20Emblem.png"></h1>

<p align="center">
  <b>A sovereign intelligence that governs itself, runs locally, and proves what it knows.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tests-1708%20passing%20%C2%B7%200%20failing-2ea44f?style=for-the-badge" alt="1708 tests passing, 0 failing">
  <img src="https://img.shields.io/badge/runtime-local_first-0e7490?style=for-the-badge" alt="local first runtime">
  <img src="https://img.shields.io/badge/LLM-not%20in%20the%20thinking%20loop-6f42c1?style=for-the-badge" alt="LLM not in the thinking loop">
  <img src="https://img.shields.io/badge/peak%20memory-41.6%20MB-1f883d?style=for-the-badge" alt="41.6 MB peak memory">
  <img src="https://img.shields.io/badge/ledger-hash--chained%20%C2%B7%20105%2C803%20rows-555555?style=for-the-badge" alt="hash-chained ledger, 105,803 rows">
  <img src="https://img.shields.io/badge/formula%20topics-156%20checked%20%2B%2026%20labelled-1f883d?style=for-the-badge" alt="156 formula checks, 26 of them labelled identity or definitional">
</p>

<p align="center">
  <a href="#-support-development"><img src="https://img.shields.io/badge/%E2%9D%A4%20Support%20development-Cash%20App%20%C2%B7%20Monero-f87171?style=for-the-badge" alt="Support development via Cash App or Monero"></a>
</p>

<p align="center">
  <b>Local.</b> · <b>Private.</b> · <b>Transparent.</b> · <b>Self-auditing.</b> · <b>Early access.</b>
</p>

> [!IMPORTANT]
> **Status: Early Development (Preview).** The Hive is in active, private development and the source is not published here yet, so there are no install steps and nothing to download. Every number below comes from this project's own measurement runs against its own store, and the page states which of them you can verify by hand from this file. Measured behavior, not a roadmap promise.

---

## 💛 Support development

Support continued development:

- **Cash App:** `$AncientMystic144`
- **Monero (XMR):** `44FeV38E1xVV87EaynuNkxcBpmi2G5kSE5n1wPSYjezD87MwsPckBs7SvwJmTRJ15rA3TDYSLPTpY7jyzdVTu9Sv9mtoHpi`

---

<img width="1200" src="https://github.com/AncientMystic/TheHive/blob/main/images/TheHive.jpg">

---

### How to read the numbers in this document

**Verifiable from this page alone:** every formula row in the coverage table (formula, executable
check, expected value) and every arithmetic claim in the mathematics section. Open them in any
calculator. No code, no trust required.

**Reported by us, reproducible on our side with a named harness:** the full test suite, the module
self-check receipts, the domain gate and mutation suites, the footprint measurements, and the
self-audit figures (each produced by a specific measurement pass recorded in the project log).

**Reported by us, not reproducible from this page:** the historical benchmark tables — verification
lanes, sandbox probes, recall timings, dedupe and ledger rates. They were measured, they are not
fabricated, and the harness that produced some of them is not in the current tree. They are labelled
below rather than presented as though they were one click away.

<details open>
<summary><b>📖 Contents</b></summary>

- [The one-paragraph version](#-the-one-paragraph-version)
- [The lattice](#-the-lattice)
- [The convergence](#-the-convergence)
- [Two ways it answers](#-two-ways-it-answers)
- [The ascent: 240 spines, one ceiling](#the-ascent-240-spines-one-ceiling)
- [Why TheHive exists](#-why-thehive-exists)
- [What the Hive is](#-what-the-hive-is)
- [How the Hive handles data](#-how-the-hive-handles-data)
- [How it works](#-how-it-works)
- [How it compounds](#-how-it-compounds)
- [It talks, but conversation is not memory](#-it-talks-but-conversation-is-not-memory)
- [Measured results](#-measured-results)
  - [Head-to-head against a raw model](#head-to-head-against-a-raw-model)
  - [Verification lanes](#verification-lanes-historical)
  - [Domain gates and scale](#domain-gates-and-scale)
  - [Security: the sandbox was probed](#security-the-sandbox-was-probed-historical)
  - [Memory: recall, dedupe, ledger](#memory-recall-dedupe-ledger)
  - [Conservatism: promotion is the hardest gate](#conservatism-promotion-is-the-hardest-gate-historical)
  - [Formula coverage across 14 domains](#-formula-coverage-across-14-domains)
  - [Test posture](#-test-posture)
- [The mathematics substrate](#-the-mathematics-substrate)
- [The quantum substrate](#-the-quantum-substrate)
- [The mind: four cognitive faculties](#-the-mind-four-cognitive-faculties)
- [How it evaluates sources and narratives](#-how-it-evaluates-sources-and-narratives)
- [The Hive audits itself, and publishes the bad news](#-the-hive-audits-itself-and-publishes-the-bad-news)
- [Live state](#-live-state)
- [Scope](#-scope)
- [Design principles](#-design-principles)
- [Roadmap](#-roadmap)
- [Support development](#-support-development)

</details>

---

## 🧠 The one-paragraph version

TheHive talks to you in plain English, delegates real work, and answers from what it has verified — but it is not a chatbot with a memory bolted on. It is a **self-running research ecosystem**: a hive of workers that explore, compute, read, and propose; a queen that **verifies before she remembers**; and a hash-chained ledger that makes every decision auditable and reversible.

Conversation is a **first-class interface** to the hive. It is not how the hive decides what it knows. It runs on local hardware, keeps an LLM **out of its thinking loop**, and treats knowledge as something *earned* rather than generated.

Every action is logged. Every move is reversible. Every consequence is measured. Nothing is forgiven into fact.

---

## 🌀 The lattice

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-lattice-3d.gif" width="1120" alt="Two hundred and forty gold spheres, close-packed in a rotating three-dimensional projection of the E8 root system, each of the nearest spheres carrying its own enneagram whose chords fire one at a time, while a cyan wave propagates outward through the connections between spheres and a live instrument panel reads out counts on the left">
</p>

**This is the structure the rest of the page describes, drawn from the code that computes it.** Nothing in the animation is decorative.

- **The spheres are the 240 roots of E8**, constructed by `core/lattice.py` as D₈ ∪ the half-spin coset (112 + 128), placed in three dimensions using two invariant planes of the same module's Coxeter element: the screen from the 12° plane, depth from the 84° plane. Measured in this render: **240 distinct points, 63 distinct radii**, and `C³⁰ = I`.
- **The filaments are real adjacency only.** A line is drawn between two spheres exactly when those roots pair at 60°, i.e. `(α . β) = 1`. That is 6,720 edges, 56 neighbours per root. There are no decorative connections in this figure.
- **Each sphere carries its own enneagram** — the mod-9 doubling hexad `1-2-4-8-7-5` and the `3-6-9` triangle, read out of `core/spine.py sphere_catalog(3)` rather than hard-coded. Chords fire one at a time, each sphere on a different phase, because the spine is a mapping *per sphere*: it is not one pattern stamped over the whole lattice.
- **The travelling cyan wave is a real traversal.** Breadth-first over that root graph from the highest root gives shells **1 → 56 → 182 → 1**, a diameter of 3, with **1,680** edges crossing between adjacent shells. That is what the wave is lighting.
- **The panel is live telemetry.** Connection flux counts the lit edges per frame; shell resonance counts lit spheres per census label against the taxonomy's 602 topics; the chain strip prints real consecutive ledger rows with their `prev_hash`, and 39 of 39 sampled adjacent hashes match; the dial tracks the rotation against Coxeter order 30.

**Why the loop is a half turn.** The projected cloud is invariant under a 180° yaw — measured, all 240 points land on points of the same cloud — so the animation closes exactly at 180° rather than repeating the same geometry twice for a full 360°. That is also what buys the frame count: 210 frames at 24 fps, 5.3 px of rim motion per frame, so it glides instead of stepping.

> [!NOTE]
> **What this figure does not claim.** The dark well at the centre is real geometry, not an unfinished area: no root projects within 0.20 lattice units of the viewing axis (30 within 0.30), so looking along the depth axis you see straight through the lattice. Sphere shading, glow, camera distance and the way glyph size tracks occupancy are rendering choices.

---

## 🌊 The convergence

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-convergence.gif" width="1120" alt="Three lanes of luminous filaments in cyan, gold and magenta fanning out from columns of binary digits, narrowing through a bright vertical aperture in the centre, then expanding again into a wall of hash strings on the right while fragments of those hashes drift outward and fade">
</p>

**The lattice is the framework. This is what happens to a claim inside it.** The same rule applies here: nothing in the figure is decorative, and the shape of it comes from the pipeline rather than from a designer's taste.

- **The three lanes are the gate's real dispositions.** Cyan is verified (4,710), gold is promoted (2,333), magenta is rejected (1,873). Strand counts are proportional to those numbers — one strand per 20 rows — so the visual weight of each lane is the store's weight, not an artistic balance.
- **The left edge is raw content dissolving.** Columns of `0`s and `1`s sit at the margin and fade as they move right, and the strands begin *inside* them. The identifiers printed under them are real `src_root` values from `citation_edges`.
- **The pinch in the middle is the gate.** Each lane enters through its own band of one narrow aperture. Measured from the geometry: the bundle is 750 px tall at its widest and **241 px at the gate — a 3.11× squeeze**. The label on it is β\* = **0.8109** (odds 2.25), computed by `decision_threshold()` from the cost asymmetry between a false promotion and a false rejection. It was derived, not chosen.
- **The wall on the right is the ledger.** 44 consecutive real rows from `ledger.db`, printed as their actual hashes. **43 of 43 adjacent `prev_hash` links verified**, each one a glowing node at the column's edge. Fragments spawn exactly where the light lands and burn out before they reach the settled column.
- **The glow is density, not a filter.** 444 hair-thin strands are drawn at low alpha into an accumulation buffer; where they overlap, brightness adds. Three bloom scales are added back, then a Reinhard soft-knee curve rolls the highlights off so cores brighten **without the colour clipping away**. That is why overlapping streams read as light rather than as blurred lines.

> [!NOTE]
> **What this figure does not claim.** It is a schematic of the pipeline's *shape*, not a measurement of throughput: the strands are a fixed proportional reduction of real counts, not one strand per claim, and the motion is a continuous flow rather than a replay of one specific run. Lane colours are a rendering choice; the numbers behind them are not.

---

## 💬 Two ways it answers

Two demonstrations, kept deliberately apart. The first is the hive answering from what it already holds. The second is a served language model answering the same kind of question. They certify **different things**, and one figure showing both would let a fluent paragraph be read as knowledge.

### 1. The hive answers — cyan

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-chat-hive.png" width="1120" alt="The same panel, complete: six questions with their cyan answers and citation chips reading fact 2882 and fact 2879, and a footer reading no model call, record ids, 0.002 to 0.906 seconds, 15 of 15">
</p>

- **The engine is `core/answers.py::_synth_core`.** An intent is dispatched, then a deterministic synthesizer answers. No model call, no network, no generation.
- **`101 * 99 - 100 * 100 = -1`, `1 + 56 + 182 + 1 = 240`, `2 + 3 * 4 = 14`.** These are evaluated through `core/verifiers._safe_eval` — the same AST gate the verified queue uses — and the precedence case shows real operator precedence rather than left-to-right addition.
- **The last two rows are recall, not composition.** The hive returns a record it already holds and prints its id: `fact#2882`, `fact#2879`. The `[geonames]` provenance tag was stripped from the picture for legibility; the citation chip carries the same information.
- **Latencies are measured durations from the run**, 0.002 s to 0.906 s. Arithmetic costs microseconds. A lookup scans the fact store and costs a few tenths of a second — that cost is printed rather than hidden.
- **15 of 15 questions in this batch were checked against independently computed answers** before any of them were allowed into a figure.

### 2. The oracle middleware answers — gold

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-chat-oracle.png" width="1120" alt="The same panel complete: five questions with gold prose answers, each carrying a model chip and a duration from 4.0 to 9.2 seconds, and a footer reading chat completions, grounding none, 3.4 to 9.2 seconds, temperature 0">
</p>

- **The engine is `core/oracle.py::chat_complete_chain`** against an OpenAI-compatible endpoint at temperature 0, model `lfm-3-coder-claude-distill`. It is a served model, and the panel says so in its own header.
- **These are questions the hive holds no stored answer to** — whether a corroboration rule applies to something proven by computation, and a real defect in a line of code. The corrected line `return a * abs(1.0 - t) ** 2.1` is right, and so is the stated reason: a negative base raised to a fractional exponent has no real value.
- **Latencies 3.4 s to 9.2 s. Grounding: none.** Nothing in this panel passed a verifier, and nothing in it cites a record. It is reasoning, not knowledge.

---

## ⚡ Why TheHive exists

Most AI systems optimize for the next **fluent** answer. TheHive optimizes for the next **defensible** one.

That single change rewrites the architecture:

- **Verification is a first-class subsystem**, not a prompt instruction. It runs code and reports a receipt.
- **Memory is earned**, not accumulated from every conversation. Nothing enters durable memory without passing a gate.
- **Uncertainty is visible**, not smoothed away. Unverified material stays quarantined, recheckable, and counted.
- **Provenance is retained**, so a claim can be traced to the check that admitted it — and to the source it came from.
- **The owner stays in control**, because a research system for one professional should not behave like a multi-tenant chatbot.
- **Beyond the LLM wrapper**, because the thinking loop is deterministic. An LLM can be attached as an optional reviewer, and is off by default; its output still has to pass the same gates as everything else.
- **Failure counts are published**, including counts that make the project look incomplete.

| Most systems | TheHive |
|---|---|
| Verification is a prompt instruction | **Verification is a subsystem** that runs code |
| Memory accumulates from every conversation | **Memory is earned** through gates |
| Uncertainty is smoothed away | **Uncertainty is visible, typed, and scheduled** |
| Provenance is lost after generation | **Every fact carries the trail of the check that admitted it** |
| A model's confidence is the answer | **A model proposes; a gate decides** |
| Knowledge lives in someone else's datacenter | **Knowledge lives in local SQLite you can read** |
| A wrong answer is retrained away | **A wrong answer becomes a logged, replayable episode** |
| Failure counts are hidden | **Failure counts are published** |

The result is deliberately **conservative at the point of commitment** and **aggressive at the point of exploration**.

---

## 🐝 What the Hive is

The Hive is a self-running learning system: a small hive of AI agents supervised by one queen. The workers go out and find information — from web pages, feeds, chat, local documents, and their own experiments — but they are never allowed to simply declare something true. They hand their findings to the queen over a queue, like interns submitting reports for review.

The queen accepts a finding only if it can be **justified**. Where a claim is executable, it is proven by running it: the arithmetic evaluates, the code passes its tests. Where a claim cannot be executed, it is **scored rather than counted** — the system computes a posterior from how independently sourced it really is, what kind of statement it is (measurement, projection, prescription, or operational rule), whether it can be checked by computation at all, whether earlier records agree or conflict with it, and whether it teaches the hive something it does not already know. Acceptance happens when that posterior clears a threshold **derived from the hive's own cost asymmetry**, not when a fixed number of citations shows up.

Everything the queen accepts is written into a **hash-chained, append-only ledger** — a lab notebook where every entry is traceable, every change is reversible through a recorded rollback, and any edit to the record is detectable. The honest word is **tamper-evident**: a chain proves that something was altered, and the gates, snapshots, and audit passes are what make that proof useful. Nothing enters the book unverified, nothing hides what happened before it, and every decision is logged.

On top of that, the system helps itself improve. It notices what it knows least about and goes looking for answers. It can ask an external AI for a second opinion — and only trusts that opinion after checking it. It can split a large question into small pieces handled by different workers and merge the answers back together. It can even find and fix bugs in its own code.

The result is a system that slowly and safely accumulates knowledge it can **show its work for** — and can answer your questions or carry out tasks in plain English while it does.

---

## 🗂️ How the Hive handles data

**Every claim carries its own check.** Most knowledge and classification systems work like a labeled filing cabinet: something gets sorted into a category because a person, or a model, said so. This system refuses to do that. Every claim it makes — "this is a combinatorics question," "this answer is correct" — arrives attached to an executable check: a small piece of code that, when run, either confirms the claim or fails. If something cannot be verified by running it, the system does not pretend otherwise. It openly marks the item as *not yet gradable* and keeps it visible but inactive. Nothing silent slips in, and the system never rehearses confidence it cannot back up.

**The categories are manufactured, not inherited.** A traditional taxonomy is drawn up by an author once and then it is done — a static tree of labels. Here the tree itself is built. You hand the system a topic like "integer partitions" or "rational arithmetic," and it drafts a category structure for that topic: what the classes are, how they differ, what distinguishes them. Then it **audits its own draft** — does each class actually behave differently from its neighbors when probed? Can real members be distinguished from near-misses? Only structures that pass this earning process get used. That is how the system covers unbounded territory: it is not limited to whatever an author foresaw, because it has a repeatable method for turning any new topic into a verified domain using the same spine every time.

**The spine is the map, and it is a real one.** The structure the taxonomy hangs from is the E8 root system: 240 roots constructed as D₈ together with the half-spin coset, 120 of them positive, Cartan determinant 1, Dynkin arms 4-2-1. Each topic is reduced to a signature over eight link roles — what is predicated together, what shares a subject, what shares a value, what supports and what conflicts — and that signature is mapped onto nine spheres with a shell, an octave class, and gate positions taken from the mod-9 doubling hexad **[1, 2, 4, 8, 7, 5]**. The mapping is not decorative and it is not taken on faith: the system measures its own index quality — sphere occupancy, the share held by the most crowded sphere, entropy against the log₂(9) ceiling, how many distinct signatures actually exist — and **refuses an assignment that lands off the lattice, naming the reason**. A claim that a structure "works" without a quality measurement is the kind of claim this project does not make.

**Classification is coordinates, not a label.** A problem that passes through the system is not filed under a single name. It is positioned along several axes at once: domain, spine sphere and shell, octave class, difficulty, novelty relative to what has already been verified, memory tier, and how confident the system is that the claim was checked rather than merely accepted. The Hive tracks where it has rich, verified material and where the map is empty — and that map is how it decides what to work on next. That decision is not a hunch. It is a small adaptive engine weighing uncertainty, novelty, and disagreement among different internal judges.

**It thinks about how to think — and how to heal itself.** Around the classification core sits a working vocabulary of reasoning styles: worked micro-examples of how to approach proof, verification, contradiction, and uncertainty, stored so any part of the system can borrow a proven way of thinking instead of improvising. There is also a memory of past successes and failures — what got verified, what got repaired, what fell through — kept as an append-only record so history cannot be rewritten. When the system finds a bug in its own code, a repair lane tries fixes and accepts only one that actually runs clean. Nothing is patched in on a model's word alone.

**The honest summary.** Think of it as a self-auditing curriculum. It invents new subject areas, demands that every section pass an executable test before its own internal agents can study it, tracks not just what is known but what is *confidently unknown*, schedules its own review and exploration, and keeps a tamper-evident diary of every change it makes to itself. A taxonomy is a map. This project is the surveyor that manufactures the map, tests each border point before inking it, admits the blank areas, and keeps exploring the blanks.

---

### 🌀 The fold: 240 roots, one destination

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-fold.gif" width="1180" alt="A field of 240 points folding step by step onto a single highlighted destination, leaving gold trails as each point is reflected across the walls of the E8 arrangement">
</p>

**What you are looking at.** The faint field of dots is the 240 roots of E8, projected onto
the plane in which the Coxeter element acts as a rotation of exactly 12°. It is the space,
not an object in it. The thin gold lines are the eight walls of the arrangement — the mirrors
the system reflects in. Each bright dot is one of the 240 positions. At every step a position
is reflected in the lowest-index wall it pairs negatively with, and the gold threads are the
paths already taken.

This is `core/spine.py` running on all 240 roots, not an illustration of it. Measured:

| | result |
|---|---|
| starting positions | **240 distinct** |
| ending positions | **1** |
| the terminal point, in the standard basis | `(1, 1, 0, 0, 0, 0, 0, 0)` — a root of the constructed E8, already dominant (pairings `0 0 0 0 0 0 1 0`, 0 steps) |
| its **bearing** in the simple-root basis | `(4, 3, 6, 5, 4, 3, 2, 2)` — height **29 = h − 1**: the highest root |
| wall crossings per path | **1 … 57** |
| paths that start already dominant | **1** |
| the rule | lowest-index negative wall first, every time |

**Why it matters.**

1. **A position is forced, not chosen.** The path is determined by the geometry, so the same
   claim always produces the same spine. That is what makes a lattice position usable as an
   *address*: two claims about the same thing land in the same place because the arithmetic
   puts them there, not because a classifier guessed they were similar. It is also why the
   system can say a claim is *not in the lattice at all* — a point outside E8 has no bearing,
   so it gets no spine, and the refusal is reported with its reason instead of being snapped
   to the nearest free slot. Snapping to the nearest slot is exactly the failure mode that
   once let a shared word pass as a citation.
2. **Termination is arithmetic, not hope.** The reduction cannot wander, because a bounded
   quantity — the inner product with the Weyl vector ρ — strictly increases at every step.
   The system can promise that a position resolves, and it can bound the work: no path across
   the root system takes more than 57 crossings.
3. **Gates are physical, not decorative.** Each step is a crossing of an arrangement wall.
   That is what the design means by a gate: a cross-section point the path actually crossed.
   The six gate positions in the enneagram spine are the residue of the sphere packing —
   `240 = 9 × 26 + 6` — so the gate set is derived from the lattice rather than declared on
   it.

<details>
<summary><b>Static version of the fold</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-fold.png" width="1180" alt="Static version of the fold with all 240 trails drawn and the legend and measured-facts panel">
</p>

</details>

> [!NOTE]
> **Scope, stated honestly.** The 57-crossing bound and the "all 240 reach one point" result
> are measured over the 240 roots of E8. Arbitrary lattice points at deeper shells, and points
> outside the root system, are outside that measurement and are not claimed here. The module's
> first termination proof was wrong: it asserted that the sum of simple-root pairings strictly
> increases each step, and for the root `(-1, -1, 0, 0, 0, 0, 0, 0)` that sum went 0 → 0. The
> quantity that genuinely increases is ⟨v, ρ⟩, which is what the ascent figure in the
> mathematics section plots.


## 🏛️ How it works

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-pipeline.gif" width="1180" alt="Animated diagram: workers propose, the queue sieves, verifiers run the check, the queen justifies, only justified claims reach the hash-chained ledger, held material is re-examined, and memory feeds the next tick">
</p>

<p align="center">
  <sub>
    <b>1.</b> workers propose &nbsp;·&nbsp; <b>2.</b> the queue sieves &nbsp;·&nbsp; <b>3.</b> verifiers run the check &nbsp;·&nbsp; <b>4.</b> the queen justifies &nbsp;·&nbsp; <b>5.</b> only justified claims reach the ledger &nbsp;·&nbsp; <b>↺</b> held material is re-examined, and memory drives the next tick
  </sub>
</p>

<details>
<summary><b>Static version + what each stage actually is</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-pipeline.png" width="1180" alt="Static pipeline diagram">
</p>

| Stage | What happens there | What it is not allowed to do |
|---|---|---|
| **Workers** (13 classes) | read, compute, probe, split a task, delegate pieces | **write a fact** |
| **Queue** | exact-duplicate net, resolved-window repeats, content hashes, paraphrase net | let the same idea inflate the count |
| **Verifiers** | run the executable check; assess sourcing for what cannot be executed | accept a claim on confidence alone |
| **The queen** | independent re-verification, then the justification posterior against a derived threshold | promote without a stated reason |
| **Memory** | facts plus provenance, epistemic class, lineage index, in a hash-chained append-only ledger with rollback snapshots | delete history |
| **Held / parked** | visible, with a reason, scheduled for re-examination | be silently discarded |
| **The loop** | curiosity, sleep abstraction, self-repair, chain audit, cold-case recheck | run unlogged |

</details>

> The animation is a **figure**, not a measurement. Every gate it shows is evaluated separately in the results below, and the two feedback paths are the behaviour that separates this from a pipeline that throws its rejects away: held material comes back to the verifiers, and durable memory decides what the next tick investigates.

> [!NOTE]

### 👷 Workers propose

Thirteen worker classes explore different kinds of work. They scan local documents, inboxes, feeds, web material, code, and their own generated experiments. A large question can be split into smaller tasks and handed to other workers, then merged back.

The important part is what they **cannot** do: **a worker cannot write a fact.** Workers queue findings. The queen disposes.

### 👑 The queen disposes

Only the queen writes durable memory. She claims a bounded batch, **re-verifies each finding independently**, and runs it through the promotion gates. A finding that fails is rejected, held, or parked — visibly, with a stated reason.

She is not a second opinion. She is the boundary between *"a worker said it"* and *"the hive knows it."*

### 🔬 Two kinds of truth

- **Executable truth** — math evaluation, rational and complex arithmetic, combinatorics, code execution, file existence and content checks, plan schemas, accessibility checks, research schemas, sovereign audits. **The check runs.** It does not ask a model for a verdict.
- **Corroborated truth** — claims that cannot be executed are judged on independent sourcing and coherence with what the hive already knows. (This is the rule being moved *to*. The two-anchor gate is still the one deciding today, and the new verdict is recorded beside it on every promotion.) Independence is measured over distinct source roots, so three copies of one article count as one source, and an encyclopedia or fact-check counts as **none** (they are leads, not authority). A failed executable check simply rejects: there is no path where a bad test result gets argued into memory.

### 🧠 The memory

The durable layer is local SQLite, one file per concern: facts, queue, quarantine, ledger, models, dialogue, and style. The ledger is hash-chained. Promotion writes a rollback snapshot. Facts carry provenance, confidence, and a trail back to the check that admitted them — plus an epistemic classification (measurement, projection, prescription, or rule) and a lineage record naming the source they came from.

The queue is a sieve, not a conveyor belt. Exact duplicates, resolved-window repeats, content hashes, and a paraphrase net catch the same idea arriving in different clothes. A duplicate reinforces the original instead of inflating the fact count.

### 🔁 The loop

1. Workers learn, plan, and work.
2. The queen drains the queue.
3. Maintenance replays episodes, runs sleep abstraction, archives cold material, decays memory, and **verifies the chain**.

Kill it and restart it — it continues from the next tick. A watchdog notices dead ticks. An optional LLM reviewer can be attached, but it is off by default and its output still has to pass the same gates.

### 🩺 It repairs itself

A doctor lane finds and fixes bugs in the hive's own code. A proposed fix is accepted **only if it runs clean** — never on a model's word. Self-built models face the same teeth as everything else.

### 🌱 How it compounds

TheHive does not train a giant model with gradients. It compounds small, measurable gains:

- **Episodes and traces** turn each task into a reward signal. Bandits learn which strategies pay, per domain and per task kind.
- **Quality-diversity archives** keep elite tasks and mutate or mate them, so the curriculum improves itself instead of repeating.
- **Novelty (RND)** measures surprise without consuming it: scoring peeks; only promotion and hold paths train.
- **FSRS/Leitner memory** gives facts a forgetting curve, a review schedule, and a reason to be pulled again.
- **Sleep abstraction** clusters verified rows into reusable templates — compression from episodes into skills.
- **A self-model** is trained from the hive's own style and promoted facts, then distilled and gated before it serves chat.
- **A style voice** is learned separately from facts, so the queen can sound like herself without contaminating what she knows.
- **Tiers, not deletion.** Old material moves to the attic; dead rows are tombstoned with reasons and stay recheckable. Nothing learned is silently lost.
- **Gamified durability.** XP ledgers, achievements, class trees, anti-farm rules, and offline accrual make overnight improvement visible. The point is not to turn research into a game; it is to reward durable gains over chatter.

This is the "constantly evolving" part of the image, implemented as counters, schedules, archives, and gates — not as a slogan.

---

## 💬 It talks, but conversation is not memory

Chat is a layer over the same machinery, not a second brain. It routes intent, recalls scored facts, delegates probes to workers, and composes an answer with structural honesty:

- Empty recall becomes **"I don't know yet."**
- Low confidence is labeled as low confidence.
- A code block in an answer can be **re-executed**.
- A failed execution becomes a queued probe, not a confident guess.
- Conversation can teach **style** and queue **research**, but it cannot assert **knowledge**.

The optional LLM reviewer can be asked for a second opinion. It is never trusted on its word.

---

## 📊 Measured results

> The image promises faster, smarter, more accurate. These are the receipts. Tables marked
> **[historical]** were measured by this project but are not reproducible from a harness in the
> current tree; they are reported, dated to their run, and labelled rather than presented as
> one click away.

### Head-to-head against a raw model

> [!NOTE]
> **Read this before the table.** The Hive-side figures (8/8 found with runtime proof, 8/8 fixed, 0.11 s per verified fix) come from our own runs. The claim that a **4B model scoring 12.4 on third-party benchmarks outperformed models scoring 40–50** is *our report of what happened in those sessions* — the external scores belong to their publishers and we cannot certify them here. It is the most extraordinary statement in this document and the least independently checkable.

Same underlying model, with and without the hive around it.

| Task | Raw model | TheHive | Verdict |
|---|---|---|---|
| **Blind bug hunt** (8 temp-file snippets) | found **3 / 8** | found **8 / 8** with runtime proof, fixed **8 / 8** | the gap reading can't close |
| `what is 144/12` | 2.99 s (token generation) | **0.24 s** — deterministic synthesis, **zero tokens** | **12× faster** |
| Formulate an invitation reply | 5.25 s | **3.8 s** | ~1.4× faster |
| Bug hunt `mutable_state.py` | 16.9 s | **6.6 s** (same model) | same findings, **2.6× faster** |
| Bug hunt `offbyone.py` | 11.3 s | **8.4 s** | same findings, faster |
| Bug hunt `none_trap.py` | 9.6 s | **9.2 s** | same findings |
| **Execution proofs** (3 planted bugs) | *opines only* | **3 / 3 proven by running them** | proof vs. opinion |
| Fix round-trip | proposes fixes (2.3–5.1 s) | verifies all 3 → **PASS in 0.11 s each** | machine-verified, not eyeballed |



### Verification lanes **[historical]**

The Hive does not ask a model whether an answer is correct. **It runs the check.** Each lane was exercised with 500 valid claims and 500 deliberately tampered claims.

| Lane | Calls | Valid accepted | Tampered rejected | False accepts | False rejects | Throughput | p50 | p95 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Math | 1,000 | **500 / 500** | **500 / 500** | 0 | 0 | 875.9 /s | 0.858 ms | 2.335 ms |
| Rational | 1,000 | **500 / 500** | **500 / 500** | 0 | 0 | 4,078.4 /s | 0.189 ms | 0.600 ms |
| Complex | 1,000 | **500 / 500** | **500 / 500** | 0 | 0 | 710.7 /s | 1.170 ms | 2.916 ms |
| Combinatorics | 1,000 | **500 / 500** | **500 / 500** | 0 | 0 | 1,309.2 /s | 0.606 ms | 1.561 ms |

Capability report: **240 / 240 graded claims correct · 48 / 48 tampered claims caught · mutation score 1.000.**

**How the tampered claims are built — disclosed, because it decides what the score means.** A verifier that is asked to catch an obvious error scores perfectly and proves nothing. Our negative controls are generated per lane:

| Lane | Tamper applied | How hard that actually is |
|---|---|---|
| Rational | the true value is replaced by **another valid rational** (numerator + 1 over the same denominator) | **Hard by design.** A malformed truth would be refused by the parser and would prove nothing about the comparison — the code comment says so. The negative control must be a well-formed truth that is simply wrong. |
| Complex | real and imaginary parts each shifted by 0.3 | Moderate: same shape, valid value, wrong truth. |
| Scalar math | expected shifted by **+0.3** | **Easy.** A tolerance-aware comparison should catch this; it is a live-oracle check, not a difficulty test. |
| Code execution | `expect_contains` set to a marker the program cannot print | Moderate: the claim is well-formed and false. |
| Unperturbable payloads | expected cleared, used as its own negative control | Honest fallback: reported as such rather than scored as a catch. |

**What these numbers therefore establish:** every oracle is **live** — each one rejected a same-shape false claim, so none is a decorative check that always says yes. **What they do not establish:** that the verifiers resist adversarial, near-threshold forgeries. That test has not been run, and the easy lanes above are called out rather than averaged away.

### Domain gates and scale

Gates are not "does the happy path work." They check that the evaluator **catches deliberately corrupted claims**.

| Domain | Gate suite | Mutation suite | Errors | Mutation score |
|---|---:|---:|---:|---:|
| Complex | 64 / 64 | 27 / 27 | 0 | 1.000 |
| Rational | 80 / 80 | 10 / 10 | 0 | 1.000 |
| Combinatorics | 96 / 96 | 11 / 11 | 0 | 1.000 |
| Lattice | 256 / 256 | 30 / 30 | 0 | 1.000 |
| Language (grammar substrate) | 112 / 112 | 31 / 31 | 0 | 1.000 |

At the largest measured tick count, single-process:

| Domain | Graded | Distinct claims | Wall time | Errors | Mutation score |
|---|---:|---:|---:|---:|---:|
| Complex | 1,024 | 267 | 2.43 s | 0 | 1.000 |
| Rational | 1,280 | 10 | 1.51 s | 0 | 1.000 |
| Combinatorics | 1,536 | 11 | 1.73 s | 0 | 1.000 |

Executable claims are run, not judged: **30 / 30 snippets passed · 9.07 executions/s · p50 107.2 ms · p95 148.7 ms · max 165.1 ms.**

### Security: the sandbox was probed **[historical]**

Not a promise in a system prompt — a boundary that was attacked and held.

| Metric | Result |
|---|---:|
| Hostile probes | 22 |
| **Refused** | **22 / 22** |
| Exceptions raised | **0** |
| Refusal rate | **1.000** |
| Section wall time | 6.3 ms |

### Memory: recall, dedupe, ledger

**Recall** — 500 facts seeded, 100 queries **[historical]**:

| Metric | Result |
|---|---:|
| Top-1 accuracy | **1.000** |
| Queries / second | 1.1 |
| p50 latency | 876 ms |
| p95 latency | 1,081 ms |

The separate recall gate (n=12) measured **top-1 1.000 · recall@3 1.000 · MRR 1.000**.

**Queue deduplication** — 500 unique submissions, then the same 500 again **[historical]**:

| Metric | Result |
|---|---:|
| Rows after unique batch | 500 |
| **Rows after duplicate batch** | **500** |
| Dedupe ratio | **1.000** |
| Unique intake rate | 15.5 /s |
| Duplicate rejection rate | 59.9 /s |

Duplicates **reinforce** the original row instead of inflating the fact count.

**Ledger** — append, verify, tamper, detect, restore **[historical]**:

| Metric | Result |
|---|---:|
| Entries | 3,000 |
| Append rate | 28.7 /s |
| Chain verification rate | **39,694.5 /s** |
| Chain intact | **true** |
| Tamper detected | **true** |
| Restore verified | **true** |

### Conservatism: promotion is the hardest gate **[historical]**

In a cold calibration window:

```
100 claims submitted
100 claims verified
  1 claim promoted
 99 claims held by the calibration gate
  1 fact stored
```

The held claims were **verified but not admitted**: their information gain stayed below the gate's floor after calibration detected miscalibration. This is intended. Verification answers *"is this true?"* Promotion also asks *"does this teach the system something it does not already know, and is it calibrated enough to trust the commitment?"*

A separate synthetic warm-window run — used only to measure steady-state throughput — promoted **52 / 100** at **2.3 promotions/s** before the gate re-engaged. That is a simulation of a warmed window, not a production state.

### 🧮 Formula coverage across 14 domains

The system was asked to grade one representative formula per topic across a 156-topic, 14-domain taxonomy — from propositional logic and combinatorics to pharmacokinetics, Hardy–Weinberg equilibrium, Black–Scholes, and Ohm's law. Each topic's check is a deterministic evaluation against a recorded expected value.

| Domain | Topics | Passed | Failed |
|---|---:|---:|---:|
| Formal & Mathematical Sciences | 22 | 22 | 0 |
| Physics & Astronomy | 15 | 15 | 0 |
| Chemistry | 8 | 8 | 0 |
| Biology & Life Sciences | 13 | 13 | 0 |
| Earth & Environmental Sciences | 7 | 7 | 0 |
| Social Sciences | 13 | 13 | 0 |
| Law & Governance | 5 | 5 | 0 |
| Humanities | 10 | 10 | 0 |
| Computer Science | 15 | 15 | 0 |
| Engineering | 9 | 9 | 0 |
| Medicine & Health | 9 | 9 | 0 |
| Business & Management | 8 | 8 | 0 |
| Arts & Design | 12 | 12 | 0 |
| Interdisciplinary | 10 | 10 | 0 |
| **Total** | **156** | **156** | **0** |

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-formula-comb.gif" width="1180" alt="156 gold hexagons arranged in fourteen rows, one per topic formula check, all passing">
</p>

<p align="center"><sub>
One hexagon per check in the table above, grouped by domain, read from
`topic-formula-results.json` rather than from this table: 156 checks, 156 passed, 0 failed.
A failing check would show as a red count on its own row.
</sub></p>

<details>
<summary><b>Static version of the comb</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-formula-comb.png" width="1180" alt="Static 156-hexagon comb grouped by fourteen domains">
</p>

</details>

**What a PASS means, stated exactly:** the formula expression evaluated to the recorded expected value under a deterministic check with fixed inputs. It verifies formula evaluation — not full subject coverage, and not every formula in a field.

**And the split, because a summary number invites a misreading.** These counts are generated from the table by a parser, not counted by hand. The table contains **156 rows**.

| Category | Rows | The rule that puts a row here | What it proves |
|---|---:|---|---|
| **Substantive evaluation** | **130** | the check computes a relation over fixed inputs and compares to a stored expected value | a formula was evaluated and matched |
| **Definitional reduction** | 11 | `numeric` basis, and the formula is a bare restatement of a definition (`productivity = output / input`, `AR = w / h`) | arithmetic on a definition; the topic is named, not analyzed |
| **Identity check** | 15 | the Basis column says `identity` — a stated law verified by a numeric stand-in (`A = L + E`, `p² + 2pq + q² = 1`, `sum(deg(v)) = 2\|E\|`) | bookkeeping consistency, not discovery |
| **Total** | **156** | | |

Identity-labelled rows, listed so nothing is hidden: T004, T008, T010, T014, T017, T018, T033, T035, T040, T046, T057, T062, T086, T127, T152

Definitional-reduction rows: T038, T066, T068, T087, T108, T109, T122, T130, T133, T141, T151

**The boundary is stated so you can disagree with it.** "Identity" means the source table's own Basis label. "Definitional reduction" means a bare symbol relation with no numeric content on either side (`productivity = output / input`, `AR = w / h`) — the topic is named, not analyzed. `F = ma` and `PV = nRT` are **not** in that bucket: they are laws evaluated on fixed inputs. Call any of those three lines differently and the counts move; the rows themselves are printed below so the classification can be audited rather than trusted.

One row is indefensible on any reading: **T086 grades metaphysics as `a = a`.** It is listed as PASS because that is what the run recorded, and it is called out here rather than quietly deleted — see the status note in the table.

The harness is not published yet, so the honest way to check this claim is the one provided: **the full table is printed below**, topic by topic, with the formula, the executable check, and the expected value. Every row can be verified by hand, in any calculator, without our code.

<details>
<summary><b>📚 The full topic list — 156 formulas, one deterministic check each</b></summary>

> Status note: every `PASS` below means the recorded check evaluated to the recorded expected value
> at measurement time. **T086 (metaphysics, `a = a`) is marked PASS for the same reason the others
> are — the run recorded it — but it is flagged in the text above as not defensible coverage of its
> topic and is queued for replacement.** It is left visible rather than deleted, because deleting a
> measured row to make a table look better is the habit this project is built to avoid.

<details>
<summary><strong>Formal & Mathematical Sciences</strong> — 22 topics, 22/22 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T001 | Propositional & first-order logic | `(p -> q) & p \|- q` | `not (((not p or q) and p) and not q)` | `True` | logic - modus ponens | PASS |
| T002 | Modal/temporal logic | `[](p -> q) -> ([]p -> []q)` | `(p <= q) <= (p <= q)` | `True` | logic - K axiom propositional skeleton | PASS |
| T003 | Proof theory | `Gamma \|- phi => Gamma \|= phi` | `(p and (p <= q)) <= q` | `True` | logic - soundness instance | PASS |
| T004 | Model theory | `\|A\| <= max(aleph0, \|Sigma\|)` | `max(1, sigma) >= 1` | `True` | identity - finite cardinal instance | PASS |
| T005 | Set theory | `\|A u B\| = \|A\| + \|B\| - \|A n B\|` | `a + b - inter` | `5` | numeric | PASS |
| T006 | Category theory | `F(g o f) = F(g) o F(f)` | `2 * (x + 1)` | `8` | numeric - functor composition on numbers | PASS |
| T007 | Universal algebra (groups/rings/fields) | `(a*b)*c = a*(b*c)` | `(a * b) * c` | `24` | numeric | PASS |
| T008 | Linear algebra | `tr(A+B) = tr(A) + tr(B)` | `trace2(A) + trace2(B)` | `5` | identity | PASS |
| T009 | Number theory | `a^(p-1) = 1 (mod p)` | `pow(a, p - 1, p)` | `1` | numeric | PASS |
| T010 | Real/complex/functional analysis | `\|x+y\| <= \|x\| + \|y\|` | `abs(x + y) <= abs(x) + abs(y)` | `True` | identity - triangle inequality | PASS |
| T011 | Topology | `d(A u B) subset dA u dB` | `set([0, 3]).issubset(set([0, 1, 2, 3]))` | `True` | logic - interval-boundary instance | PASS |
| T012 | Differential geometry | `ds^2 = g_munu dx^mu dx^nu` | `dx**2 + dy**2` | `25` | numeric - Euclidean metric | PASS |
| T013 | Combinatorics | `C(n,k) = n! / (k!(n-k)!)` | `factorial(n) // (factorial(k) * factorial(n - k))` | `10` | numeric | PASS |
| T014 | Graph theory | `sum(deg(v)) = 2\|E\|` | `sum(degrees)` | `10` | identity - handshake lemma | PASS |
| T015 | Probability | `P(A u B) = P(A)+P(B)-P(A n B)` | `pa + pb - pab` | `0.7` | numeric | PASS |
| T016 | Measure & integration | `int_A 1 dmu = mu(A)` | `1 * mu` | `0.25` | numeric | PASS |
| T017 | Optimization | `grad f(x*) = 0` | `2 * (x - 3)` | `0` | identity - quadratic minimum | PASS |
| T018 | Numerical analysis | `\|x_(n+1)-x*\| <= C\|x_n-x*\|^2` | `abs(x1 - sqrt(2)) <= 0.5 * abs(x0 - sqrt(2))**2` | `True` | identity - Newton step | PASS |
| T019 | Information theory | `H(X) = -sum p log2 p` | `-(0.5 * log2(0.5) + 0.5 * log2(0.5))` | `1.0` | numeric | PASS |
| T020 | Computability | `H(e,e) = 1 - H(e,e)` | `h == 1 - h` | `False` | logic - diagonal contradiction skeleton | PASS |
| T021 | Complexity | `P subset NP` | `len(cert) <= n**2` | `True` | logic - polynomial certificate | PASS |
| T022 | Type theory | `(lambda x. x) y -> y` | `identity(y)` | `5` | numeric - beta reduction | PASS |

</details>
<details>
<summary><strong>Physics & Astronomy</strong> — 15 topics, 15/15 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T023 | Classical mechanics | `F = m a` | `m * a` | `6` | numeric | PASS |
| T024 | Electromagnetism | `F = q(E + v x B)` | `q * (E + v * B)` | `14` | numeric - scalar collinear form | PASS |
| T025 | Thermodynamics | `P V = n R T` | `n * R * T / V` | `100.0` | numeric | PASS |
| T026 | Statistical mechanics | `p_i ~ exp(-E_i / kT)` | `exp(-(E1 - E2) / kT)` | `2.718281828459045` | numeric - Boltzmann ratio | PASS |
| T027 | Special/general relativity | `gamma = 1 / sqrt(1 - v^2/c^2)` | `1 / sqrt(1 - (v / c)**2)` | `1.25` | numeric | PASS |
| T028 | Quantum mechanics | `E = hbar omega` | `hbar * omega` | `2` | numeric | PASS |
| T029 | Quantum field theory | `Z[J] = int Dphi exp(iS + i int J phi)` | `sqrt(pi / a)` | `1.7724538509055159` | numeric - Gaussian path-integral normalization | PASS |
| T030 | Condensed matter | `E_g = h c / lambda` | `h * c / lam` | `1.9878e-19` | numeric | PASS |
| T031 | Particle physics/Standard Model | `E^2 = p^2 c^2 + m^2 c^4` | `sqrt(E**2 - p**2 * c**2) / c**2` | `4` | numeric | PASS |
| T032 | Optics | `n1 sin(theta1) = n2 sin(theta2)` | `n1 * sin(theta1)` | `0.5` | numeric | PASS |
| T033 | Fluid dynamics | `P + 0.5 rho v^2 = const` | `P1 + 0.5 * rho * v1**2 == P2 + 0.5 * rho * v2**2` | `True` | identity - Bernoulli along a streamline | PASS |
| T034 | Nuclear physics | `E = dm c^2` | `dm * c**2` | `90000000000000.0` | numeric | PASS |
| T035 | Astronomy | `T^2 / a^3 = const` | `T**2 / a**3` | `1` | identity - Kepler III | PASS |
| T036 | Astrophysics | `L = 4 pi R^2 sigma T^4` | `4 * pi * R**2 * sigma * T**4` | `12.566370614359172` | numeric | PASS |
| T037 | Cosmology | `v = H0 d` | `H0 * d` | `7000` | numeric | PASS |

</details>
<details>
<summary><strong>Chemistry</strong> — 8 topics, 8/8 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T038 | General chemistry | `n = m / M` | `m / M` | `5` | numeric | PASS |
| T039 | Organic chemistry | `DoU = (2C + 2 + N - H - X) / 2` | `(2 * C + 2 + N - H - X) / 2` | `4` | numeric | PASS |
| T040 | Inorganic chemistry | `sum(oxidation states) = charge` | `2 * x + 3 * (-2)` | `0` | identity - charge balance | PASS |
| T041 | Physical chemistry | `k = A exp(-Ea / RT)` | `A * exp(-Ea / (R * T))` | `1` | numeric | PASS |
| T042 | Analytical chemistry | `A = epsilon b c` | `epsilon * b * c` | `24` | numeric | PASS |
| T043 | Biochemistry | `v = Vmax [S] / (Km + [S])` | `Vmax * S / (Km + S)` | `5` | numeric | PASS |
| T044 | Electrochemistry | `E = E0 - (RT/nF) ln Q` | `E0 - 0.0592 / n * log10(Q)` | `1.9408` | numeric | PASS |
| T045 | Polymer chemistry | `Mn = sum(Ni Mi) / sum(Ni)` | `sum(Ni[i] * Mi[i] for i in range(len(Ni))) / sum(Ni)` | `16.666666666666668` | numeric | PASS |

</details>
<details>
<summary><strong>Biology & Life Sciences</strong> — 13 topics, 13/13 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T046 | Genetics | `p^2 + 2pq + q^2 = 1` | `p**2 + 2 * p * q + q**2` | `1.0` | identity - Hardy-Weinberg | PASS |
| T047 | Molecular biology | `4^3 = 64 codons` | `4**3` | `64` | numeric | PASS |
| T048 | Cell biology | `J = -D dC/dx` | `D * dC / dx` | `1` | numeric - magnitude | PASS |
| T049 | Evolutionary biology | `p' = p + s p (1-p)` | `p + s * p * (1 - p)` | `0.525` | numeric | PASS |
| T050 | Ecology | `dN/dt = rN(1 - N/K)` | `r * N * (1 - N / K)` | `25` | numeric | PASS |
| T051 | Physiology | `CO = HR x SV` | `HR * SV` | `4900` | numeric | PASS |
| T052 | Neuroscience | `E = 61.5 log10([K]out/[K]in)` | `61.5 * log10(Kout / Kin)` | `61.5` | numeric | PASS |
| T053 | Immunology | `Kd = [A][B] / [AB]` | `A * B / AB` | `1` | numeric | PASS |
| T054 | Microbiology | `N = N0 2^(t/g)` | `N0 * 2**(t / g)` | `8` | numeric | PASS |
| T055 | Developmental biology | `C(x) = C0 exp(-x/lambda)` | `C0 * exp(-x / lam)` | `0.36787944117144233` | numeric | PASS |
| T056 | Systems biology | `f(S) = S^n / (K^n + S^n)` | `S**n / (K**n + S**n)` | `0.5` | numeric | PASS |
| T057 | Botany | `6 CO2 + 6 H2O -> C6H12O6 + 6 O2` | `C_in == C_out and H_in == H_out and O_in == O_out` | `True` | identity - atom balance | PASS |
| T058 | Zoology | `Y = a M^b` | `a * M**b` | `31.622776601683793` | numeric | PASS |

</details>
<details>
<summary><strong>Earth & Environmental Sciences</strong> — 7 topics, 7/7 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T059 | Geology | `N = N0 exp(-lambda t)` | `N0 * exp(-lam * t)` | `0.36787944117144233` | numeric | PASS |
| T060 | Meteorology | `T = T0 - Gamma h` | `T0 - Gamma * h` | `7` | numeric | PASS |
| T061 | Oceanography | `c = sqrt(g H)` | `sqrt(g * H)` | `31.32091952673165` | numeric | PASS |
| T062 | Planetary science | `T^2 / a^3 = const` | `T**2 / a**3` | `1` | identity - Kepler III | PASS |
| T063 | Climatology | `F = sigma T^4` | `sigma * T**4` | `16` | numeric | PASS |
| T064 | Environmental science | `C1 V1 = C2 V2` | `C1 * V1 / V2` | `1` | numeric | PASS |
| T065 | Hydrology | `Q = (1/n) A R^(2/3) S^(1/2)` | `(1 / n) * A * R**(2 / 3) * S**(1 / 2)` | `1` | numeric | PASS |

</details>
<details>
<summary><strong>Social Sciences</strong> — 13 topics, 13/13 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T066 | Micro/macroeconomics | `Y = C + I + G + NX` | `C + I + G + NX` | `170` | numeric | PASS |
| T067 | Econometrics | `beta = Cov(x,y) / Var(x)` | `cov_xy / var_x` | `2` | numeric | PASS |
| T068 | Political science | `turnout = voters / population` | `voters / population` | `0.6` | numeric | PASS |
| T069 | Sociology | `C_D(v) = deg(v) / (n - 1)` | `deg / (n - 1)` | `0.75` | numeric | PASS |
| T070 | Anthropology | `N = N0 exp(r t)` | `N0 * exp(r * t)` | `110.51709180756477` | numeric | PASS |
| T071 | Cognitive/social/developmental/clinical psychology | `Delta I / I = k` | `dI / I` | `0.2` | numeric - Weber fraction | PASS |
| T072 | Linguistics (syntax, semantics, phonology, pragmatics) | `f(r) ~ 1 / r^s` | `1 / r**s` | `0.5` | numeric - Zipf law | PASS |
| T073 | Human geography | `T = G Pi Pj / d^2` | `G * Pi * Pj / d**2` | `1.5` | numeric | PASS |
| T074 | Criminology | `rate = incidents / population x 100000` | `incidents / population * 100000` | `50` | numeric | PASS |
| T075 | Demography | `Td = 70 / r` | `70 / r` | `35` | numeric | PASS |
| T076 | Education | `d = (M1 - M2) / SD` | `(M1 - M2) / SD` | `1` | numeric | PASS |
| T077 | International relations | `power index = GDP x military` | `GDP * military` | `6` | numeric | PASS |
| T078 | Game theory | `EU = sum p_i u_i` | `p[0] * u[0] + p[1] * u[1]` | `5` | numeric | PASS |

</details>
<details>
<summary><strong>Law & Governance</strong> — 5 topics, 5/5 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T079 | Constitutional law | `proportionality = fit & necessity & balancing` | `fit and necessity and balancing` | `True` | logic | PASS |
| T080 | Criminal law | `crime = actus reus & mens rea` | `actus and mens` | `True` | logic | PASS |
| T081 | Civil & contract law | `contract = offer & acceptance & consideration` | `offer and acceptance and consideration` | `True` | logic | PASS |
| T082 | International law | `ratification = 2/3 Senate` | `votes / senate >= 2 / 3` | `True` | logic | PASS |
| T083 | Administrative law | `review = not arbitrary & capricious` | `not arbitrary` | `True` | logic | PASS |

</details>
<details>
<summary><strong>Humanities</strong> — 10 topics, 10/10 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T084 | Epistemology | `K = J & T & B` | `J and T and B` | `True` | logic - JTB skeleton; Gettier caveat | PASS |
| T085 | Ethics | `U = sum u_i` | `u[0] + u[1] + u[2]` | `4` | numeric | PASS |
| T086 | Metaphysics | `a = a` | `a == a` | `True` | logic - identity | PASS |
| T087 | History | `elapsed = end - start` | `end - start` | `237` | numeric | PASS |
| T088 | Literary theory | `meaning = author intent + reader response` | `intent + response` | `1.0` | numeric - formal decomposition | PASS |
| T089 | Religious studies | `N = N0 exp(-lambda t)` | `N0 * exp(-lam * t)` | `0.36787944117144233` | numeric - radiocarbon dating | PASS |
| T090 | Art history | `phi = (1 + sqrt(5)) / 2` | `(1 + sqrt(5)) / 2` | `1.618033988749895` | numeric | PASS |
| T091 | Music theory | `f2 / f1 = 2^(n/12)` | `2**(n / 12)` | `2.0` | numeric | PASS |
| T092 | Classics | `translation loss = 1 - similarity` | `1 - similarity` | `0.2` | numeric | PASS |
| T093 | Archaeology | `N = N0 exp(-lambda t)` | `N0 * exp(-lam * t)` | `0.36787944117144233` | numeric - radiocarbon dating | PASS |

</details>
<details>
<summary><strong>Computer Science</strong> — 15 topics, 15/15 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T094 | Algorithms | `T(n) = O(n log n)` | `n * log2(n)` | `24` | numeric | PASS |
| T095 | Data structures | `T(n) = T(n/2) + 1` | `log2(n)` | `3` | numeric | PASS |
| T096 | Programming languages & semantics | `(lambda x. x+1) 2 -> 3` | `(lambda x: x + 1)(2)` | `3` | numeric - beta reduction | PASS |
| T097 | Operating systems | `L = lambda W` | `lam * W` | `6` | numeric - Little's law | PASS |
| T098 | Networks | `C = B log2(1 + SNR)` | `B * log2(1 + SNR)` | `2` | numeric | PASS |
| T099 | Databases | `\|R join S\| = \|{(r,s) in R x S : r.key = s.key}\|` | `len([(r, s) for r in R for s in S if r[0] == s[0]])` | `2` | numeric - equi-join cardinality | PASS |
| T100 | Cryptography | `e d = 1 (mod phi(n))` | `(e * d) % phi` | `1` | numeric | PASS |
| T101 | Security | `risk = threat x vulnerability x impact` | `threat * vulnerability * impact` | `24` | numeric | PASS |
| T102 | Distributed systems | `C + A + P <= 2` | `c + a + p <= 2` | `False` | logic - CAP impossibility | PASS |
| T103 | Machine learning | `L = -sum y log p` | `-(y[0] * log(p[0]) + y[1] * log(p[1]))` | `0.22314355131420976` | numeric | PASS |
| T104 | AI | `P(A\|B) = P(B\|A) P(A) / P(B)` | `pba * pa / pb` | `0.45` | numeric | PASS |
| T105 | Graphics | `x' = f x / z` | `f * x / z` | `1` | numeric | PASS |
| T106 | Compilers | `L = {a^n b^n}` | `2 * n` | `6` | numeric - string length | PASS |
| T107 | HCI | `T = a + b log2(2D/W)` | `a + b * log2(2 * D / W)` | `4` | numeric - Fitts law | PASS |
| T108 | Software engineering | `D = defects / KLOC` | `defects / KLOC` | `0.5` | numeric | PASS |

</details>
<details>
<summary><strong>Engineering</strong> — 9 topics, 9/9 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T109 | Mechanical | `sigma = F / A` | `F / A` | `50` | numeric | PASS |
| T110 | Electrical | `V = I R` | `I * R` | `6` | numeric | PASS |
| T111 | Civil | `delta = F L^3 / (48 E I)` | `F * L**3 / (48 * E * I)` | `0.16666666666666666` | numeric | PASS |
| T112 | Chemical | `V = F (A0 - A) / (-rA)` | `F * (A0 - A) / rA` | `1` | numeric | PASS |
| T113 | Aerospace | `L = 0.5 rho v^2 S CL` | `0.5 * rho * v**2 * S * CL` | `24` | numeric | PASS |
| T114 | Materials science | `sigma = E epsilon` | `E * epsilon` | `0.2` | numeric | PASS |
| T115 | Control theory | `T = G / (1 + G H)` | `G / (1 + G * H)` | `0.6666666666666666` | numeric | PASS |
| T116 | Robotics | `x = l cos(theta)` | `l * cos(theta)` | `2` | numeric | PASS |
| T117 | Biomedical engineering | `J = -D dC/dx` | `D * dC / dx` | `0.5` | numeric - magnitude | PASS |

</details>
<details>
<summary><strong>Medicine & Health</strong> — 9 topics, 9/9 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T118 | Anatomy | `BMI = kg / m^2` | `kg / m**2` | `22.857142857142858` | numeric | PASS |
| T119 | Pathology | `sensitivity = TP / (TP + FN)` | `TP / (TP + FN)` | `0.9` | numeric | PASS |
| T120 | Pharmacology | `C = C0 (1/2)^(t/t_half)` | `C0 * 0.5**(t / thalf)` | `25` | numeric | PASS |
| T121 | Internal medicine | `CrCl = (140-age) weight / (72 Scr)` | `(140 - age) * weight / (72 * Scr)` | `97.22222222222223` | numeric | PASS |
| T122 | Surgery | `mortality = deaths / cases` | `deaths / cases` | `0.05` | numeric | PASS |
| T123 | Epidemiology | `OR = (a/b) / (c/d)` | `(a / b) / (c / d)` | `3` | numeric | PASS |
| T124 | Public health | `H = 1 - 1/R0` | `1 - 1 / R0` | `0.75` | numeric | PASS |
| T125 | Diagnostics & clinical reasoning | `P(D\|T) = P(T\|D)P(D) / P(T)` | `pTD * pD / (pTD * pD + pTnotD * pnotD)` | `0.15384615384615385` | numeric | PASS |
| T126 | Psychiatry | `PHQ-9 = sum items` | `items[0] + items[1] + items[2]` | `6` | numeric | PASS |

</details>
<details>
<summary><strong>Business & Management</strong> — 8 topics, 8/8 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T127 | Accounting | `A = L + E` | `L + E` | `100` | identity | PASS |
| T128 | Finance | `NPV = sum CF_t / (1+r)^t` | `CF[0] / (1 + r)**1` | `100` | numeric | PASS |
| T129 | Marketing | `CLV = ARPU x retention / (1 + discount - retention)` | `ARPU * retention / (1 + discount - retention)` | `26.666666666666668` | numeric | PASS |
| T130 | Management & organizational behavior | `productivity = output / input` | `output / input` | `20` | numeric | PASS |
| T131 | Operations research | `EOQ = sqrt(2 D S / H)` | `sqrt(2 * D * S / H)` | `100` | numeric | PASS |
| T132 | Actuarial science | `premium = q x` | `q * x` | `1000` | numeric | PASS |
| T133 | Entrepreneurship | `runway = cash / burn` | `cash / burn` | `20` | numeric | PASS |
| T134 | Supply chain | `inventory = throughput x flow time` | `throughput * flow_time` | `6` | numeric - Little's law | PASS |

</details>
<details>
<summary><strong>Arts & Design</strong> — 12 topics, 12/12 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T135 | Visual arts/painting | `C = (C1 + C2) / 2` | `(r1 + r2) / 2` | `127.5` | numeric - red-channel blend | PASS |
| T136 | Sculpture | `V ~ s^3` | `s**3` | `8` | numeric | PASS |
| T137 | Architecture | `phi = (1 + sqrt(5)) / 2` | `(1 + sqrt(5)) / 2` | `1.618033988749895` | numeric | PASS |
| T138 | Music composition | `f2 / f1 = 2^(n/12)` | `2**(n / 12)` | `1.4983070768766815` | numeric | PASS |
| T139 | Theater | `A = w h` | `w * h` | `50` | numeric | PASS |
| T140 | Dance | `beats = tempo x time / 60` | `tempo * time / 60` | `120` | numeric | PASS |
| T141 | Film/cinema studies | `AR = w / h` | `w / h` | `1.7777777777777777` | numeric | PASS |
| T142 | Photography | `EV = log2(N^2 / t)` | `log2(N**2 / t)` | `10.965784284662087` | numeric | PASS |
| T143 | Graphic design | `content = columns x gutter` | `columns * gutter` | `240` | numeric | PASS |
| T144 | UX design | `T = a + b log2(2D/W)` | `a + b * log2(2 * D / W)` | `4` | numeric - Fitts law | PASS |
| T145 | Fashion | `new size = base size x scale` | `base * scale` | `1.5` | numeric | PASS |
| T146 | Culinary arts | `new yield = old yield x factor` | `old * factor` | `6` | numeric | PASS |

</details>
<details>
<summary><strong>Interdisciplinary</strong> — 10 topics, 10/10 passed</summary>

| ID | Topic | Formula | Check | Expected | Basis | Result |
|---|---|---|---|---|---|---|
| T147 | Complexity science | `P(x) ~ x^(-alpha)` | `x**(-alpha)` | `0.25` | numeric | PASS |
| T148 | Systems theory/cybernetics | `y = G / (1 + G H)` | `G / (1 + G * H)` | `0.6666666666666666` | numeric | PASS |
| T149 | Cognitive science | `P(A\|B) = P(B\|A)P(A)/P(B)` | `pba * pa / pb` | `0.45` | numeric | PASS |
| T150 | Network science | `C = 2E / (k(k-1))` | `2 * E / (k * (k - 1))` | `1` | numeric | PASS |
| T151 | Bioinformatics | `score = matches - mismatches` | `matches - mismatches` | `8` | numeric | PASS |
| T152 | Quantum information | `\|alpha\|^2 + \|beta\|^2 = 1` | `alpha**2 + beta**2` | `1.0` | identity | PASS |
| T153 | Data ethics | `epsilon_total = sum epsilon_i` | `e1 + e2` | `0.3` | numeric - privacy-budget composition | PASS |
| T154 | Sustainability | `I = P A T` | `P * A * T` | `24` | numeric | PASS |
| T155 | Nanotechnology | `SA/V = 3 / r` | `3 / r` | `1.5` | numeric | PASS |
| T156 | Science & technology studies | `C = deg / (n - 1)` | `deg / (n - 1)` | `0.75` | numeric | PASS |

</details>

</details>

---

#### What the recall numbers do and do not show

There are two different measurements here and they should not be read as one:

- **The frozen similarity gate** (`n=12`, top-1 1.000 · recall@3 1.000 · MRR 1.000) is reproducible from this project's harness and runs in **0.00 s**. It measures the retrieval *substrate* — normalize → vector → cosine — against a fixed golden fixture. It is small, it is saturated, and **it cannot register improvement**: a ceiling of 1.000 on 12 probes tells you the substrate is not broken, not that it is excellent.
- **The 500-fact / 100-query run** (1.1 queries/s, p50 876 ms) is a historical end-to-end figure from a harness that is **not in the current tree**. 876 ms per query is slow for 500 facts, and this document does not have a measurement that explains where the time goes. The honest statement is: **the number is reported, the breakdown is not available, and it is a known open question rather than a solved one.**

### 🧪 Test posture

| Suite | Result |
|---|---|
| **Full suite** | **1,708 passed · 0 failed · 1 deselected** in 638.15 s (1,709 collected) |
| Test functions written | **1,445** |
| Lines of test code | **27,462** |
| Module self-check receipts | **167 internal assertions, all green** |
| Doctrine guard | memory ceiling pinned at 320 MB; heavy imports banned from runtime paths; single-promoter rule enforced |

> [!NOTE]
> One deselected test requires a live network endpoint and is excluded from offline runs. It is listed rather than hidden. This project's rule is: **a test report that hides a known failure is marketing, not evidence.**

---

## 🌀 The mathematics substrate

The Hive's taxonomy is built on real structure, computed by the system and re-verified on every run — not quoted from a page.

| Claim | Status |
|---|---|
| **E8 has exactly 240 roots**, constructed as D₈ ∪ the half-spin coset | ✅ recomputed: **240 / 240**, all unit norm |
| **Cartan determinant of E8 = 1** | ✅ computed from the Cartan matrix |
| **Order of the Weyl group W(E₈)** = 2¹⁴·3⁵·5²·7 | ✅ **696,729,600** |
| **Moonshine**: first nontrivial graded dimension **196,884 = 1 + 196,883** | ✅ verified as a decomposition |
| **Leech lattice kissing number 196,560 = 819 × 240** | ✅ verified — the E8 shell and the Leech lattice meet |
| **432 = 2⁴·3³** (a {2,3}-smooth tuning basis) vs **440 = 2³·5·11** | ✅ factorization computed; 432 sits in the subgroup the design uses |
| The **mod-9 doubling hexad [1, 2, 4, 8, 7, 5]** and its cycle length | ✅ computed. Its length is 6 — the multiplicative order of 2 mod 9. The base-dependence is measured the same way: order of 2 mod 11 = 10 for base 12, order of 2 mod 15 = 4 for base 16. The modulus is base − 1, since 2 is not invertible modulo an even base |
| Second shell per sphere = **240**, matching the E8 kissing number and the Eisenstein E₄ coefficient | ✅ two independent routes agree |
| Off-lattice assignments are **refused with a named reason** | ✅ pinned |

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-e8-roots.gif" width="1180" alt="The 240 roots of E8 projected onto the Coxeter plane: 112 gold points from D8 and 128 purple points from the half-spin coset, arranged in eight concentric orbits of thirty">
</p>

<p align="center"><sub>
Gold = the 112 D₈ roots, purple = the 128 half-shift roots, so **112 + 128 = 240** is
visible rather than asserted. The animation rocks the projection by exactly 12° and back:
that is the Coxeter element of order 30 mapping the root set onto itself, measured at a
maximum point displacement of 1.2 × 10⁻¹⁵. Every number in the panel is read from
`core/lattice.py` at render time.
</sub></p>

<details>
<summary><b>Static version of the root projection</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-e8-roots.png" width="1180" alt="Static projection of the 240 E8 roots with the receipts panel">
</p>

</details>

**Where the nine spheres come from.** They are the owner's design, stated as design. The lattice is E8; the axes are a lattice of spheres over topics and subjects; each sphere is mapped through the **enneagram spine** built from that topic's subject matter. Nine is therefore not something the system inferred from the root count and it does not need to be - it is the structure the taxonomy was designed on, the same way a coordinate system is chosen rather than discovered. What the system *does* do is measure how well that structure performs: sphere occupancy, the share held by the most crowded sphere, entropy against the log₂(9) ceiling, how many distinct signatures actually exist, effective sphere count — and it **refuses a mapping that has gone degenerate, naming the reason**. A chosen structure that is audited against its own quality metrics is a stronger claim than an unmeasured one, and it is the claim being made here.

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-spine.gif" width="1180" alt="Nine-point spine: gold edges trace the mod-9 doubling hexad 1-2-4-8-7-5, teal edges trace the 3-6-9 triangle, and each node's area is the number of live topics mapped to that sphere">
</p>

<p align="center"><sub>
The nine points are the design's; **the edges are arithmetic**. Gold = the doubling hexad
`1→2→4→8→7→5` (mod 9), teal = the fixed-point triangle `3-6-9`. Node area is live topic
occupancy from `taxonomy.json`. The identity the module verifies —
`9 spheres × 26 root contacts + 6 hexad residue = 240` — is why the hexad is a ring of
gates rather than a tenth sphere.
</sub></p>

<details>
<summary><b>Static version of the spine</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-spine.png" width="1180" alt="Static nine-point spine with the doubling hexad, the 3-6-9 triangle, shell packing and measured occupancy">
</p>

</details>

### The ascent: 240 spines, one ceiling

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-ascent.gif" width="1180" alt="Two hundred and forty curves, one for each root of E8, each rising monotonically and all landing on the same ceiling line at 29; on the right, the longest walk drawn as a braid of crossings over eight gate lanes">
</p>

**What this one shows that the fold does not.** The fold shows *where* the positions go.
The ascent shows *why they must get there*. Each curve plots ⟨v, ρ⟩ — the inner product with
the Weyl vector ρ — against step number, for one of the 240 roots. Measured over all 240
walks:

| | measured |
|---|---|
| ⟨v, ρ⟩ strictly increases at every step | **true on all 240 walks**, minimum increment **1.0** |
| where all 240 end | **29.0**, and 29 = **h − 1** for Coxeter number h = 30 |
| starting values | −29 … +29 |
| path lengths | 0 … 57 steps |
| greedy length vs the wall lower bound | **equal on every one of the 240 roots** |

A bounded quantity that rises by at least 1 on every step cannot run forever. That is the
termination guarantee, drawn as 240 curves that all reach the same line — and the right-hand
panel is the longest of them read as a sequence of wall crossings, which is the gate traffic
the spine actually generates.

The second fact in the table is the one worth pausing on. Minimality was measured, not
assumed: the simple rule "reflect in the lowest-index negative wall" produced a path exactly
as short as the lower bound on **all 240** roots, with a maximum of 57 crossings against a
bound that could have reached 120. A cheap deterministic rule, performing at the theoretical
optimum on the entire root system, is a result rather than a design claim.

<details>
<summary><b>Static version of the ascent</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-ascent.png" width="1180" alt="Static version of the 240-spine ascent figure with the wall-crossing braid">
</p>

</details>

---

## ⚛️ The quantum substrate

The Hive models claim states with real quantum machinery — density operators, von Neumann entropy, purity, fidelity, Kraus channels, partial trace, mutual information, and Lindblad open-system evolution.

**What the table below certifies.** Every row is a correctness check on the machinery itself: the operations are implemented properly, invariants hold, and invalid channels are refused. That is the level of claim this section makes — a malformed quantum operation is caught exactly the way a malformed claim is. The comparison against a classical representation is a scheduled measurement in the coherence work (Φ over a minimum partition, with the emergence test `Φ(whole) > ΣΦ(parts)`), not a claim being asserted here.

Verified properties, recomputed each run:

| Property | Result |
|---|---|
| Two independent routes to **Uhlmann fidelity** agree | ✅ |
| **Lindblad evolution matches analytic dephasing** | ✅ |
| Trace preserved under channel evolution | ✅ |
| Positivity preserved | ✅ |
| Coherence decays under dephasing; entropy increases | ✅ |
| **Broken Kraus set detected** · **bad POVM detected** · **bad trace detected** | ✅ all three refused |
| Fuchs–van de Graaf relation holds | ✅ |
| Bures distance self-zero residual | 2.66 × 10⁻¹⁵ |
| Concurrence: Bell pair **1.0**, product state **0** | ✅ |

The point is that the system **checks its own channels and refuses invalid ones**: a malformed quantum operation is caught the same way a malformed claim is, and the representation is held to arithmetic rather than to taste.

---

## 🧩 The mind: four cognitive faculties

The queen is being given a mind, not a script. Four faculties are built, each with its own self-check receipts and its own published limitations.

| Faculty | What it does | Receipts |
|---|---|---|
| **Global workspace** (`core/workspace.py`) | Coalition formation, capacity from the participation ratio **N_eff = 1/Σp²**, excitation/inhibition competition on a Wilson–Cowan dynamic with eigenvalue stability checks, impasse detection, and subgoal escalation | **16 / 16** |
| **Discrimination** (`core/mind_discrimination.py`) | Signal detection: **d′ = z(H) − z(F)**, criterion **c = −½(z(H)+z(F))**, likelihood-ratio **β = exp(c·d′ + d′²/2)** — separating *how well it tells* from *how timid it is* | **32 / 32** |
| **Provenance** (`core/provenance.py`) | Recorded lineage, source tiers with **authority separated from investigative value**, independence as **N_eff over distinct source roots**, and circular-citation cluster detection | **31 / 31** |
| **Epistemics + justification** (`core/epistemics.py`, `core/justification.py`) | Data / Model / Policy / Protocol classification, out-of-sample validation against the ledger, and a **log-likelihood-ratio posterior** decided against a **derived** threshold instead of a hard-coded count | **40 / 40** and **34 / 34** |

**The consensus rule is being replaced by arithmetic.** Where the old gate asked *"are there at least two pointers?"*, the new calculus computes:

```
e_i ∈ [0,1]        0.5 means THIS FACTOR CARRIES NO INFORMATION
contribution_i = w_i · ln( e_i / (1 − e_i) )

logit P(true) = prior
              + provenance   (independent source roots, tier-weighted)
              + category     (measurement > validated model > projection > policy)
              + checkable    (can it be verified by computation?)
              + agreement    − conflict
              + redundancy   + authority
              − narrative risk

accept when logit ≥ β*,  β* = ln( (C_fa / C_miss) · ((1 − π) / π) )
```

`β*` is **computed from the system's own error asymmetry and base rate** — so the threshold moves as the hive learns. The constant 2 never moved and never depended on anything.

> [!IMPORTANT]
> **Absence of evidence is scored as neutral, never as disproof.** A claim with one witness is not false: it is accepted as **`active_unsourced`** — held as knowledge, its provenance gap stated plainly, and corroboration work queued against it. A request, an imperative, and a question are rejected, because they cannot be true.

---

## 🛰️ How it evaluates sources and narratives

The Hive carries a **bias-resistant evaluation protocol** for external information: a 20-indicator narrative-manipulation (PSYOP) scoring system, a zero-bias source hierarchy, and a pre-audit addendum for systemic bias.

Before any claim is scored, it assesses:

1. **Enforcement structure** — who benefits operationally, and what enforces acceptance.
2. **Intentionality triad** — one-directional bias, coordinated action, institutional self-preservation.
3. **Epistemic category** — **raw data vs. model vs. policy**, never conflated. A model is downgraded unless validated out-of-sample. A policy is never presented as a scientific conclusion.
4. **Lived-experience clusters** — independent first-hand reports are treated as **investigative leads**, not noise.
5. **Funding and gatekeeping** — peer review is a filter for institutional acceptability, not a guarantee of accuracy.

**Source tiers, as implemented:**

| Tier | Class | Authority | Counts as independent sourcing |
|---|---|---:|---:|
| 1 | Raw primary: file reads, executed computations, unredacted records | **1.00** | ✅ |
| 2 | Direct witness / owner authority | 0.85 | ✅ |
| 3 | Preprint or dataset with methodology reachable | 0.60 | ✅ |
| 4 | Reporting that links to a retrievable primary | 0.45 | ✅ |
| 5 | News summary with no primary link | 0.15 | ❌ |
| **6** | **Encyclopedias and fact-checking aggregators** | **0.00** | ❌ |
| 7 | Peer-reviewed without accessible data or funding disclosure | 0.00 | ❌ |
| 8 | Partisan / advocacy (derived from citation behavior, never a list) | 0.00 | ❌ |
| 9 | AI-generated summary — **including the Hive's own** | **0.00** | ❌ |

> [!CAUTION]
> **A Wikipedia article or a fact-check never counts as corroboration.** They are *investigative* — useful for finding primary sources and for revealing how a claim is being framed — and they carry **zero authority** in the truth calculus. Chain enough aggregators together and the system reports *no authoritative source*, not "many sources agree." The Hive's own generated text is tier 9: **it is structurally forbidden from corroborating itself.**

Aggregation is continuous, not banded: risk combines by noisy-OR over measurable signals, confidence adjusts in log-odds, and **every score is reported with its coverage** — the fraction of criteria that could actually be assessed. A low risk score computed from 3 of 20 criteria is never presented as a clean bill of health.

> This protocol layer is the youngest part of the system. It is implemented and measured in part; the parts that cannot be computed from available data are **declared as gaps** rather than approximated with guesses.

---

## 🔍 The Hive audits itself, and publishes the bad news

This is the part most projects do not do.

The Hive was asked to measure its own knowledge base, and it reported what it found:

| Finding | Measurement |
|---|---|
| Promotions that were **records incapable of being true or false** | **1,651 of 2,325 (71.0%)** at that audit pass — flagged append-only, never deleted |
| Facts with **no authoritative source in the store** | **1,899 of 3,075 (61.8%)** at that audit pass |
| Facts resting on exactly one ground | 1,173 (38.1%) |
| Consensus promotions where **two "independent" anchors traced to one source** | **273 of 706 (38.7%)** |
| Consensus promotions with **no recoverable lineage at all** | 304 of 706 (43.1%) |
| Past decisions that **would change** under the new calculus | **236 of 360 sampled (65.6%)** |
| Its own primary-source intake was mostly **file headers**, not content | **9,745 of 9,766 (99.8%)** |
| Claims the system has ever **retracted** | **0** — which is why self-evaluation had to be built before it could be measured |
| Held claims ever **promoted after re-examination** | **None in the live store.** 67 of 8,916 queue decisions have been re-examined once (last on 2026-11-07); all 67 are still `verified`, none promoted. No quarantine row has ever been re-examined — `recheck_count = 0` on all 112,695. **The mechanism does close in a controlled pass:** on a scratch copy of the live corpus, one cold-case review pass claimed 120 candidates and resolved them — **2 promoted, 32 marked dead, 86 held**, with quarantine statuses actually changing (`bridged 15 · dead 32 · held 13`) |

> [!CAUTION]
> **The obvious challenge, answered directly:** is the 1-in-100 cold-window promotion rate *conservatism* or a *stuck gate*? Today we cannot prove it is conservatism, because **the re-examination path that would promote a held claim once evidence arrives has not yet changed a verdict.** The mechanism exists, is tested in isolation, and is wired into the queen's cold-case review — on the live store it has re-examined 67 decisions and promoted none of them. Held claims are currently held indefinitely. That is a real limitation of the present system, not a hypothetical one, and it is the reason the recheck loop is next on the roadmap rather than optional.

> [!IMPORTANT]
> These numbers are not a weakness of the report. They are the point. A knowledge system that cannot tell you how much of its knowledge is ungrounded is not conservative — it is **blind**. The Hive measures its own epistemic debt, writes it down, flags it in the store, and uses it to decide what to investigate next. Every one of these findings was produced by the system's own test harness, and every correction is recorded in an append-only history rather than quietly edited.

---

## 📦 Live state

Read directly from the running store at measurement time. These describe **state**, not capacity.

<details>
<summary><b>Show live-state counts (census 2026-12-06)</b></summary>

> **How these were taken.** Every number is a `COUNT(*)` against the live stores opened
> read-only, by `test-results/viz-snapshot.py` and `test-results/viz-distributions.py`.
> The promotion loop was last active on **2026-12-06** (last promoted row
> `2026-12-06`, 1,506 ledger rows written that day), so this is a running store,
> not an archived one.

| Store | Count |
|---|---:|
| Facts | 3,083 |
| Queue rows | 8,916 |
| — promoted | 2,333 |
| — verified | 4,710 |
| — rejected | 1,873 |
| **Ledger entries (hash-chained)** | **105,803** |
| Quarantine rows | 112,695 |
| — machine-held | 112,694 |
| — human-held | 1 |
| Correlations | 2,637 |
| Correlation observations (append-only) | 4,775 |
| Duplicate links | 1,986 |
| Fact flags (non-claims, contentless) | 2,210 |
| **Source roots recorded** | 2,787 |
| **Claim provenance rows** | 4,062 |
| **Recorded lineage rows** | 12,992 |
| Citation edges | 2,418 |
| Epistemic classifications | 3,093 |
| Claim index rows | 7,922 |
| Oracle hypothesis queue | 250,333 |
| Oracle receipts | 355 |

</details>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-gate-decisions.gif" width="1180" alt="Donut of 8,916 queue dispositions: 52.83% verified, 26.17% promoted, 21.01% rejected">
</p>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-memory-scale.png" width="1180" alt="Bars on a log axis: 112,695 held in quarantine, 8,916 reached the gate, 3,083 durable facts">
</p>

<details>
<summary><b>Static version of the gate dispositions</b></summary>

<p align="center">
  <img src="https://github.com/AncientMystic/TheHive/blob/main/images/thehive-gate-decisions.png" width="1180" alt="Static donut of 8,916 queue dispositions">
</p>

</details>

The large quarantine counts are not failures. They are the **visible cost of keeping unverified material out of durable memory** — 112,695 quarantined against 3,083 admitted, which is 36.6 held rows for every fact. Every queue row carries a terminal status, and 67 of 8,916 have been re-examined once. No throughput claim is made from a snapshot.

**Footprint** (measured against a pinned 320 MB ceiling enforced by a test):

| Workload | Peak RSS | Wall time |
|---|---:|---:|
| Bare import | 14.4 MB | 0.05 s |
| Serve (56 recall rows) | 32.1 MB | 7.23 s |
| Queen drain cycle | 41.6 MB | 0.42 s |
| Mind cycles (200) | 36.1 MB | 0.11 s |

Plainly: the serve workload **peaks at 32.1 MB** and took **7.23 s for 56 recall rows — about 129 ms per row at that peak** — on a laptop, with no cloud call in the reasoning path. (The same pair is also expressed as a single cost figure, 4.14 MB-seconds per row, where a combined metric is useful; the two underlying numbers are what matter.)

---

## 📐 Scope

Measured from the working tree:

- **1,445 test functions** · **27,462 lines of test code**
- **72,549 lines of Python** across **249 Python files**
- **63 core modules** · **17 swarm modules** · **3 GUI modules**
- **30 JavaScript files** · **2 HTML files** · **1 CSS file**
- **70 runtime configuration keys**, of which **40 are boolean features** — each registered with a default and an environment kill switch
- Of those 40, **three are on**: two record lineage and classification at ingest, one computes and logs a justification verdict. **None of the switches that change what the queen admits has been A/B-tested against the frozen gates yet**, and that is stated rather than glossed.

The core source remains private during preview. This README is the public description of behavior and evidence, not a build guide or a source dump.

---

## 🧭 Design principles

1. **Verify before remember.** A claim that cannot be checked does not become durable memory.
2. **Proposal is cheap; commitment is expensive.** Models generate candidates. Gates decide what survives.
3. **Local, private, transparent.** The opposite of a black box.
4. **Every action is logged; every move is reversible; every consequence is measured; every detail is traceable.**
5. **No content limits; no forgiveness into fact.** The hive may explore anything. What it may *remember* is gated by proof.
6. **Every mistake is corrected; every error becomes a lesson.** Repair is a lane, not a promise.
7. **Report the failure count.** A test report that hides a known failure is marketing, not evidence.
8. **Never replace a working design with a convenient one.** When a first attempt fails, the fix is to make the representation match the theory — not to drop the theory.
9. **No fixed top-k, no hard-coded limits.** Conclusions come from formulas over many measured factors, with every constant disclosed.
10. **Absence of evidence is not evidence of absence.** Unmeasured means unmeasured.

---

## 🗺️ Roadmap

| Now | Next |
|---|---|
| Verification lanes, gates, ledger, dedupe, recall | **Primary-source intake** — the store needs grounds, not more pointers |
| Provenance and epistemic classification recorded **at ingest** | **Narrative-risk scoring** fully implemented with falsification tests |
| Justification calculus computed and logged on every promotion | **Authority transfer** once measured against the frozen gates |
| Four cognitive faculties with 167 internal receipts | **Self-knowledge and coherence** faculties |
| Owner authority held as *active but unsourced* | **Verification-goal generation** — the queen dispatches work to substantiate what the owner asserts |
| Entity/funding relations designed | **Ingested organizational knowledge** so power analysis becomes measurable instead of rhetorical |

---

## 🎯 The ambition

The image says it plainly: **The Hive is the future. Making datacenters obsolete.**

The measured claim is smaller and harder: **a local system that peaks at 41.6 MB across its heaviest measured workload — against a 320 MB ceiling enforced by a test — can verify, remember, repair, and improve itself, and can tell you exactly how much of what it knows is still unproven.**

The point is not a brighter demo. It is a smarter tomorrow that can show its work.

**TheHive is early. The gates are real. The numbers above are measured.**

---

<p align="center">
  <sub>🐝 TheHive · local-first sovereign intelligence · every claim traceable to the check that admitted it</sub>
</p>
