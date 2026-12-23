# Full guide

[Back to the README](../README.md)

The complete reference. The README is the short version.

---

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/plexus-wordmark-dark.svg">
    <img src="../assets/plexus-wordmark-light.svg" alt="Plexus" width="600">
  </picture>
</p>

<p>
  <strong>Projects that compose into each other while they run.</strong>
</p>

<p>
  OpenUSD runtime &nbsp;·&nbsp; Rust core, Python around it &nbsp;·&nbsp; <code>plexus-0.1.0-alpha.13</code> &nbsp;·&nbsp; <a href="../LICENSE">MIT</a>
</p>

---

## The 30-second version

> **Every project is a USD layer, and composition is the only source of truth.**
> Agents, called **neurons**, stay **dormant** until a cheap, exact check on the stage comes true.
> Engines such as ComfyUI plug in as swappable **organs**, and their results land on the stage as assets.

| | |
|---|---|
| **Where it stands** | The latest release is `plexus-0.1.0-alpha.13`, on `mission/organ-spawn`. Phase 1 is done: **30 of 30** frozen tests pass on Windows. Phase 2's frozen tests pass: **270 of 270** on Windows, and its **3 POSIX-only** cases under WSL. L3 projection and the `openusd` shadow composer with its parity test, which the Blueprint also places in Phase 2, are not built yet. Organs sit on the stage, and Plexus can start, stop and measure a ComfyUI through comfy-cli. Given an instance folder, that ComfyUI keeps its own user folder, database, temp folder and output; on Windows its process tree is held in a Job Object, and the child is created inside that job from its first instruction. |
| **What's next** | Phase 3, Safety: the four contracts. The latest state is in [`harness/CAPSULE.md`](../harness/CAPSULE.md). |
| **Start here** | [01 · The idea](#01--the-idea) for why, [05 · Run it](#05--run-it) for how. One diagram of a round trip is in [03](#03--how-it-works); the rest is below that. |
| **The one number that matters** | **303 acceptance tests pass**: 30 in phase 1, 270 phase 2 cases on Windows and 3 POSIX-only cases under WSL. The full suite has no failures. Everything else here is how. |

*Plexus is a working title.*

---

## 01 · The idea

**Three rules carry the whole design.**

| | Rule | In practice |
|---|---|---|
| **1** | **The stage is the truth** | Every project is a USD layer. Composition settles conflicts. No locks, no merges, no hidden runtime state. |
| **2** | **Wake only when needed** | A neuron stays dormant until its predicate comes true, for example `delta(/Exchange/LookState.temperature) > 0.2`. A budget caps how often it can wake. |
| **3** | **Engines are organs** | ComfyUI, Houdini or anything else sits behind one organ contract, so it can be swapped. The core never learns an engine's words. |

---

## 02 · Where it stands

**Phase 1 done, Phase 2's frozen tests passing, three phases ahead.** The outlined box is the next one.

```mermaid
flowchart LR
    P0["Phase 0<br/>Seed + contracts<br/>partly done"]:::part
    P1["Phase 1<br/>The slice<br/>T0 – T6 · 30 of 30"]:::done
    P2["Phase 2<br/>The first organ<br/>T7 + T8 · 270 of 270 Windows<br/>3 of 3 POSIX under WSL<br/>projection + parity not built"]:::done
    P3["Phase 3<br/>Safety"]:::next
    P4["Phase 4<br/>Triage + foresight"]
    P5["Phase 5<br/>Simultaneity"]
    P0 --> P1 --> P2 --> P3 --> P4 --> P5
    classDef done stroke-width:2px
    classDef part stroke-dasharray:5 4
    classDef next stroke:#E8452C,stroke-width:3px
```

| Done | Not yet |
|---|---|
| **Phase 1:** schemas, propagation in under 250 ms, predicates, budgets, provenance, the publication gate, truth on disk | **The four contracts:** Safety, Memory, Ledger, Composer |
| **Phase 2, by its frozen tests (T7, T8 and the organ files):** the ComfyUI organ behind the organ contract, `ctx.author_asset`, organs on the stage (`publish_organ`, `publish_organ_state`), ComfyUI's lifecycle through comfy-cli (`CozyLifecycle`), an instance folder per ComfyUI, and a Job Object around its process tree that the child is created inside | **The rest of Phase 2:** L3 projection and the `openusd` shadow composer with its parity test (Blueprint §11). Neither is built; Blueprint v5.4, once applied, moves them to missions M7 and M9 |
| | **A real engine on every release:** the frozen tests run against a fake ComfyUI. The live job test (`tests/acceptance/live/`, 5 cases) last passed on the organ from mission `organ-live`, before alpha.8, and has not run since. `CozyLifecycle` ran by hand against the real comfy-cli most recently on Nov 15 on alpha.13's `5225d9e`, with an instance folder (11 of 11 checks) |
| **The build harness**, `harness/plexus_loop/`, with eight missions run: `acceptance`, `organ`, `organ-live`, `organ-registry`, `organ-lifecycle`, `organ-isolation`, `organ-hardening` and `organ-closeout` | **Packaging:** nothing is on `main` yet |

**Releases:** pre-releases only, tagged `plexus-*` on the mission branch. The latest is [`plexus-0.1.0-alpha.13`](https://github.com/JosephOIbrahim/Plexus/releases/tag/plexus-0.1.0-alpha.13). Where the last session stopped: [`harness/CAPSULE.md`](../harness/CAPSULE.md).

---

## 03 · How it works

**Each layer calls only the layer below it, or a contract.** Six of them, top to bottom: surfaces (MCP server, CLI), **organs** (ComfyUI and anything else behind the organ contract), projection (stage prims to organ intent), the **nervous system** (predicates and budgets in the Rust core, neurons in Python), four contracts (Safety, Memory, Ledger, Composer), and the substrate (the composed stage, writer sublayers, the exchange). Rust goes where code is hot, long-running or must be exact; Python stays where it must be flexible, or where what Plexus calls is Python-only — usd-core and the LLM SDKs. The two in bold are the ones with code today.

**One round trip, end to end.** This is what T7 checks.

```mermaid
sequenceDiagram
    participant A as Project A
    participant X as Exchange · USD
    participant N as Neuron
    participant O as ComfyUI organ
    participant E as Engine
    participant B as Project B
    A->>X: writes LookState.temperature
    X-->>N: change notice
    Note over N: in scope · predicate true · budget allows
    N->>O: submit(job)
    O->>E: POST /prompt, exactly once
    E-->>O: /history says done · the file is on disk
    O-->>N: AssetRecord: path, sha256, metadata
    N->>X: ctx.author_asset · a PlexusAssetAPI prim, saved as it lands
    X-->>B: B composes the asset, stamped with the layer it came from
```

**When something Plexus depends on is missing, the call says so.** It never reports success from a stub. Safety fails closed, memory narrows to the local stage, and the ledger keeps claims for later.

<details>
<summary><strong>The wake pipeline, check by check</strong></summary>

**A neuron runs only when every check on the way says yes.** The order is fixed (Spec §6).

```mermaid
flowchart TD
    E["Stage change<br/>coalesced over 50 ms"] --> S{"Inside the<br/>neuron's scope?"}
    S -->|no| Z["Nothing happens"]
    S -->|yes| P{"Predicate true?"}
    P -->|no| Z
    P -->|yes| G{"Budget allows<br/>another wake?"}
    G -->|no| T["Wake refused<br/>3 in a row: neuron muted, flagged"]
    G -->|yes| ACT["Act"]
    ACT --> PG{"Publication gate:<br/>path on the allowlist?"}
    PG -->|no| F["Write dropped<br/>plexus:flag on the neuron prim"]
    PG -->|yes| W["Lands in the neuron's own layer<br/>stamped and saved"]
    classDef here stroke:#E8452C,stroke-width:3px
    class W here
```

- **The delta cache updates only on a wake.** Small changes add up until they cross the threshold.
- **A mute is never silent.** It is an opinion on the neuron prim, with a flag beside it.
- **Every opinion is saved as it lands.** Reopening the files reproduces the whole session.

</details>

More pictures, including the Rust and Python notice path: **[docs/plexus/DIAGRAMS.md](plexus/DIAGRAMS.md)**.

---

## 04 · The tests that define done

**They live in `tests/acceptance/` and are frozen.** Only Joe places or changes them. Every phase 1 and phase 2 test passes today. The live file needs a running ComfyUI, so normal runs leave it out.

| Test | In plain words |
|---|---|
| **T0** · Schema gate | The four Plexus schemas register in USD, and every attribute survives a save and reload. |
| **T1** · Propagation | A's change shows up in B in under 250 ms, 95th percentile over 50 tries. |
| **T2** · Predicate precision | A 0.3 change wakes the neuron once, a 0.1 change never does, two 0.15 changes wake it once. |
| **T3** · Budget | Wakes over the budget are refused. Three refused in a row mute the neuron, and the stage says so. |
| **T4** · Provenance | The neuron's hint names the layer it came from, and B's property stack agrees. |
| **T5** · Gate | A write outside the neuron's allowlist is dropped and flagged. One inside lands. |
| **T6** · Truth | Kill both processes, reopen the files, and every value is still there. |
| **T7** · Round trip | A job goes through the ComfyUI organ and returns only once the engine's history really has it. The stage holds the file's path and hash, never its bytes. |
| **T8** · Blindness | No ComfyUI word appears anywhere in the core, outside the organ itself. |

<details>
<summary><strong>The frozen files beyond T0 to T8</strong></summary>

| File | Holds |
|---|---|
| `phase1/` | Five more files read what T0 to T6 leave open: budget order, the window burst, the mute's isolation, truth on disk, and a refused Save that stops no neuron. |
| `phase2/test_organ_surface.py` | 58 items: every clause of the organ contract that T7 and T8 don't read. |
| `phase2/test_asset_whole_or_nothing.py` | A value of the wrong type raises, and nothing of the asset lands in the file. |
| `phase2/test_organ_malformed.py` | 13 malformed engine replies, each ending in an `OrganError`. |
| `phase2/test_organ_registry.py` | 40 cases: `publish_organ` puts an organ's profile on the stage under `/Plexus/Organs`. |
| `phase2/test_organ_reply_shapes.py` | 51 more reply shapes the organ cannot read, each ending in an `OrganError`. |
| `phase2/test_organ_history_reads.py` | 8 cases: a null history status reads as done, and a broken `/history` reply fails at once. |
| `phase2/test_organ_state.py` | 15 cases: `publish_organ_state` puts an organ's lifecycle on its prim, and a neuron wakes on it. |
| `phase2/test_organ_lifecycle.py` | 19 cases: `CozyLifecycle` starts, stops and measures ComfyUI through a fake comfy-cli, and never touches port 8188. |
| `phase2/test_organ_isolation.py` | 20 cases: an instance folder keeps ComfyUI's user folder, database, temp folder and output out of the workspace, and on Windows nothing the lifecycle started outlives `stop()` or its host. |
| `phase2/test_organ_hardening.py` | 26 cases covering abbreviated folder flags, instance placement and ownership, and failed-start cleanup. Five spawn guards read the child's argv, cwd, stdin, environment and job membership when the probe starts. |
| `phase2/test_organ_hardening_posix.py` | 3 cases, on POSIX only: the root's group is signalled only while the root is unreaped, a refused kill is an `OrganError` that `stop()` can retry, and an engine that outlives its host keeps its instance. |
| `phase2/test_organ_closeout.py` | 9 cases: the UNC admin-share spelling of a not-yet-existing temp folder, the declared `workspace_temp` argument, and ComfyUI's own `comfyui.db.lock` probe. |
| `live/test_organ_live.py` | 5 cases against a real ComfyUI. Marked `integration`, so it runs only by hand. |
| `CONTRACT.md` | The Python surface every test calls. Everything below it is free. |

</details>

---

## 05 · Run it

**Claude plans and reviews. A local model makes the attempts. Joe decides what gets promoted.**

```mermaid
flowchart LR
    S["Step text<br/>written by Claude"] --> W["Worker attempt<br/>Ollama · qwen3-coder:30b"]
    W --> G{"Every harness gate,<br/>and at least one<br/>more test passing?"}
    G -->|no| D["Dropped"] --> W
    G -->|yes| K["Kept on the loop branch"]
    K --> R["Reviewer + adversary"] --> J["Joe merges, or doesn't"]
    classDef here stroke:#E8452C,stroke-width:3px
    class J here
```

**Step 1 of 3 · Check the mission.** Says whether the next attempt runs on the CPU or the GPU.

```
python -m harness.plexus_loop check harness/plexus_loop/missions/organ.toml
```

**Step 2 of 3 · Run it.** Works until the budget, eight drops in a row, or every target test passing ends it.

```
python -m harness.plexus_loop run harness/plexus_loop/missions/organ.toml
```

**Step 3 of 3 · Stop it early, if you need to.** The run halts after its current attempt. Delete `.plexus_loop/STOP` before the next run.

```
python -m harness.plexus_loop stop
```

<details>
<summary><strong>From Claude Code, and what you need installed</strong></summary>

| Command | What it does |
|---|---|
| `/doctor` | Checks Ollama and the model, Rust, usd-core, Houdini, and the harness. |
| `/mission <name>` | Setup, plan, stop for Joe, then run and review on his go. |
| `/report` | Writes the mission report and refreshes `harness/CAPSULE.md`. |

| Tool | Version | Why |
|---|---|---|
| Python | 3.11 or newer (3.14 is used today) | The host process |
| usd-core | 26.5 exactly: `pip install usd-core==26.5 pytest` | Composer of record; matches Houdini 22's USD 0.26.5 |
| Rust | stable, with cargo | Builds `plexus._core`; the `core` gate copies it into `plexus/` |
| Ollama | with `qwen3-coder:30b` pulled | The harness's worker |

**Houdini open, or can't tell? Then the CPU.** The harness checks this itself before every attempt.

</details>

---

<details>
<summary><strong>06 · Where things live</strong></summary>

| Path | What it is | Who may change it |
|---|---|---|
| `plexus/` | Plexus Python: the schema plugin, membrane, stagekit, axon, neurons, and `organs/` | The worker, through the harness |
| `crates/` | The Rust core, `plexus-core`: predicates and budgets, imported as `plexus._core` | The worker, through the harness |
| `tests/acceptance/` | The frozen judge, and `CONTRACT.md` | Joe only |
| `harness/plexus_loop/` | The build harness, its `program.md`, and the mission files | Joe, and Claude when Joe says so |
| `docs/plexus/` | Blueprint v5.4, diagrams, the voice guide | Joe |
| `PLEXUS_SPEC.md` | Engineering Spec v2.1 + Patch 01 | Joe |
| `agent/`, `cognitive/`, … | Archived on Nov 15: the seeded Comfy-Cozy code, its tests and its other parts are at the tag `cozy-seed-final` | Joe |

</details>

---

## 07 · Rules that don't bend

1. **Nothing from Synapse or Comfy-Cozy comes into `plexus/` or `crates/`.** Both are references only: no code, imports or shared contracts.
2. **Plexus runs without SALUS, Moneta and Hanish.** Each is optional, behind an adapter Plexus writes.
3. **Branches only.** Nothing pushes to `main` or merges into it. Main moves by pull request.
4. **The frozen tests define done.** Nothing edits, skips or re-marks them except Joe.
5. **Nothing merges by itself.** Every keep is reviewed, and Joe gives the word.

The hooks in `.claude/settings.json` enforce these. `CLAUDE.md` explains them.

---

<details>
<summary><strong>08 · Read next</strong></summary>

| If you want… | Read |
|---|---|
| The architecture and its decisions | [`docs/plexus/PLEXUS_BLUEPRINT_v5.md`](plexus/PLEXUS_BLUEPRINT_v5.md) |
| Exactly what gets tested | [`PLEXUS_SPEC.md`](../PLEXUS_SPEC.md) and [`tests/acceptance/CONTRACT.md`](../tests/acceptance/CONTRACT.md) |
| Every diagram in one place | [`docs/plexus/DIAGRAMS.md`](plexus/DIAGRAMS.md) |
| How the harness works | [`harness/plexus_loop/README.md`](../harness/plexus_loop/README.md) and [`program.md`](../harness/plexus_loop/program.md) |
| Where the last session stopped | [`harness/CAPSULE.md`](../harness/CAPSULE.md) |
| The words Plexus uses | [`docs/plexus/VOICE.md`](plexus/VOICE.md) |

---

</details>

---

## 09 · Lineage and license

**Plexus is the next generation of Comfy-Cozy, built from the ground up.** This repo began as a clone of Comfy-Cozy, so it still carries that history; the seeded `agent/` and `cognitive/` code was archived on Nov 15 and lives on at the tag `cozy-seed-final`. The Comfy-Cozy README moved to [`README.cozy.md`](../README.cozy.md), and its conventions to [`CLAUDE.cozy.md`](../CLAUDE.cozy.md).

**MIT.** See [`LICENSE`](../LICENSE). Comfy-Cozy's MIT notice is kept.
