<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/plexus-wordmark-dark.svg">
    <img src="assets/plexus-wordmark-light.svg" alt="Plexus" width="420">
  </picture>
</p>

# Projects that feed each other while they run.

Change one project, and an agent in another wakes up and responds. Plexus does this with OpenUSD, the scene format used in film.

<br>

<a href="#01-try-it"><img src="assets/readme/run-the-first-test.svg" alt="Run the first test" height="64"></a>

<sub>0.1.0-alpha.13 · Needs Python 3.11 or newer, and Rust. Windows is the main test system.</sub>

<br>

> [!NOTE]
> **This is an early build, not a finished tool.** The core works and is tested. The safety layer isn't built yet. [What's missing](#03-status)

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Try it](#01-try-it)** | Build it and see it work |
| **[02 The idea](#02-the-idea)** | Understand the idea |
| **[03 Status](#03-status)** | See what is built and what isn't |
| **[04 Build harness](#04-build-harness)** | Run the build harness |
| **[05 Reference](#05-reference)** | Read the design and the license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 5" width="100%" height="80">

## 01 Try it

You need [Rust](https://rustup.rs/) and Python.

**1. Get it and build the core**

```bash
git clone https://github.com/JosephOIbrahim/Plexus.git
cd Plexus
python -m venv .venv
source .venv/bin/activate
pip install usd-core==26.5 pytest
python harness/plexus_loop/build_core.py
```

<br>

On Windows, the activate line is `.venv\Scripts\activate`.

<br>

**2. Run the first tests**

```bash
python -m pytest tests/acceptance/phase1 -q
```

You should see `30 passed`. They start real processes that share live changes.

<img src="assets/readme/section-2.svg" alt="Section 2 of 5" width="100%" height="80">

## 02 The idea

```mermaid
flowchart TD
    accTitle: How one project wakes an agent in another
    accDescr: You change project A. Plexus notices, checks whether an agent's condition is true and its budget allows it, and the agent writes its result. Project B sees it.
    A["You change<br/>project A"] --> B["Change<br/>noticed"]
    B --> C["Condition<br/>checked"]
    C --> D["Neuron<br/>wakes"]
    D --> E["Result<br/>saved"]
    E --> F["Project B<br/>sees it"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D,E software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Plexus. Gray is your projects.</sub>

<br>

| Rule | What it means |
|:---|:---|
| **The stage is the truth** | Every project is a USD layer. USD settles conflicts, so there is nothing to merge |
| **Wake only when needed** | An agent, called a neuron, stays dormant until its condition comes true. A budget limits how often it can wake |
| **Engines are organs** | ComfyUI or another engine plugs in behind one contract, so it can be swapped |

<img src="assets/readme/section-3.svg" alt="Section 3 of 5" width="100%" height="80">

## 03 Status

| Part | State |
|:---|:---|
| **Phase 1, the core** | Done. 30 of 30 tests pass |
| **Phase 2, the first organ** | Its tests pass: 270 on Windows, and 3 more on Linux. Projection and the second composer aren't built |
| **Phase 3, safety** | Next |
| **Phases 4 and 5** | Not started |

<br>

**Most ComfyUI tests use a stand-in.** The live test, with a real job, last passed before alpha.8 and hasn't run since.

**There is no installer.** Releases are markers for testing.

<img src="assets/readme/section-4.svg" alt="Section 4 of 5" width="100%" height="80">

## 04 Build harness

Plexus is built by a loop. Claude plans and reviews, a local model makes the attempts, and Joe decides what is kept.

| Command | What it does |
|:---|:---|
| **`python -m harness.plexus_loop check MISSION`** | Checks the mission file, and picks CPU or GPU |
| **`python -m harness.plexus_loop run MISSION`** | Works until the tests pass or the budget ends |
| **`python -m harness.plexus_loop stop`** | Stops after the current attempt |

<br>

`MISSION` is a file in `harness/plexus_loop/missions/`, such as `organ.toml`. A run needs [Ollama](https://ollama.com/) with `qwen3-coder:30b`.

**[Read the harness guide](harness/plexus_loop/README.md)**

<img src="assets/readme/section-5.svg" alt="Section 5 of 5" width="100%" height="80">

## 05 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every test, rule and folder |
| **[Diagrams](docs/plexus/DIAGRAMS.md)** | The whole system in pictures |
| **[Blueprint](docs/plexus/PLEXUS_BLUEPRINT_v5.md)** | The architecture and its decisions |
| **[Spec](PLEXUS_SPEC.md)** | What gets tested, exactly |
| **[Words](docs/plexus/VOICE.md)** | What each Plexus word means |
| **[Where work stopped](harness/CAPSULE.md)** | The latest state |

<br>

### License

[MIT](LICENSE). Comfy-Cozy's MIT notice is kept.

### Credits

Plexus began as a clone of Comfy-Cozy, and was then built again from the ground up. The [Comfy-Cozy README](README.cozy.md) is kept here.
