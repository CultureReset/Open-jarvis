# Open-jarvis (CultureReset copy of OpenJarvis)

**What it is:** a public, full-history copy of [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis). It is not a GitHub fork. OpenJarvis is Stanford Hazy Research's local-first personal AI framework: a Python package with a `jarvis` CLI, a FastAPI server, Rust extensions, a React/Tauri desktop frontend, agents, skills, channels, memory, evals and learning.
**What it does here:** nothing runs from this repo. `main` is upstream as of 2026-09-15 (last upstream commit `21b53bc`). The only additions are this README block, one CI guard and four dependency bumps.
**Status:** reference copy. The NODE "Jarvis" front door runs from a separate patched copy (`openjarvis-node`, which adds an MCP `token_env` patch; `openjarvis-src-hdd` is a duplicate of it). This repo is behind upstream.

## Where it fits

In A NEXT GENT, **Jarvis** (an OpenJarvis fork) is the front door to the box. This public repo is an older, mostly untouched snapshot kept for reference. The one piece of NODE-specific work in it is on the unmerged branch **`feat/real-sim-channel`** (2026-09-22). That branch adds:
- **the real-SIM SMS channel** that NODE's approval flow is built on: the box's own Android phone is driven over ADB by its screen only, with no SMS API and no Twilio;
- **the "shell" and TV screens** of the owner UI.

## How it works (upstream)

- `src/openjarvis/cli/` — the `jarvis` Click CLI (chat, `init --preset`, `serve`, `doctor`, `skill`, `connect`, `digest`, …).
- `src/openjarvis/server/` — FastAPI app (`app.py`) with routes for chat completions, agents, approvals, connectors, uploads, webhooks, digests and analytics, plus `auth_middleware.py`.
- `src/openjarvis/engine/` — model backends (Ollama, vLLM, MLX, cloud/OpenAI-compatible, Apple FM shim).
- `src/openjarvis/agents/` — built-in agents (`morning_digest`, `deep_research`, `orchestrator`, `native_react`, `operative`, `monitor_operative`, `native_openhands`, `simple`).
- Other packages under `src/openjarvis/`: `channels/` (Telegram, Twilio, SendBlue, WhatsApp, Signal, …), `connectors/`, `memory/`, `skills/`, `tools/`, `scheduler/`, `daemon/`, `security/`, `speech/`, `learning/`, `evals/`, `bench/`, `mcp/`, `a2a/`, `telemetry/`, `traces/`, `workflow/`.
- `rust/crates/` — Rust crates (core, agents, a2a, security, python bindings via maturin) used through `_rust_bridge.py`.
- `frontend/` — React + Vite web UI and Tauri desktop app (`frontend/src-tauri`).

## What's inside

| Path | Contents |
|---|---|
| `src/openjarvis/` | The Python package (948 files), sub-packages listed above. |
| `tests/` | Pytest suite (711 files). |
| `rust/` | Cargo workspace (`rust/crates/openjarvis-*`), `rust-toolchain.toml`. |
| `frontend/` | Web/desktop UI (React, TypeScript, Tauri). |
| `deploy/` | `docker/` (CPU, NVIDIA, ROCm and sandbox Dockerfiles; compose files), `systemd/openjarvis.service`, `launchd/` plist, `windows/` service scripts, `posthog/` prep script. |
| `configs/`, `examples/`, `docs/`, `mkdocs.yml` | Preset configs, examples, MkDocs site. |
| `scripts/`, `desktop/`, `assets/` | Install and helper scripts, desktop packaging, logos/demo media. |
| `.github/workflows/` | CI, docs, frontend, desktop, PyPI publish, installer tests, Claude issue/review bots, `track-clones.yml`. |
| `pyproject.toml`, `uv.lock`, `Makefile`, `render.yaml` | Package definition (Python 3.10–3.13), lockfile, `make setup/build/test/lint`, Render blueprint. |

Branch **`feat/real-sim-channel`** (5 commits on top of `21b53bc`, 49 files, about 8.6k lines; not merged):
- `src/openjarvis/phone/`:
  - `device.py`: `ScreenOnlyShell` allowlists screen verbs and refuses `service call isms`, `content://sms`, `pm grant`, `su`, and so on.
  - `uitree.py`: parses `uiautomator dump`.
  - `appmap.py` and `data/*.toml`: per-app selector maps, with a `validated` gate.
  - `messages.py`: the send/verify procedure and `InboxWatcher`, which never claims "sent" without an outgoing bubble on screen and never replays an old reply.
- `src/openjarvis/channels/android_sim.py`: `AndroidSimChannel`.
- `src/openjarvis/cli/phone_cmd.py`: `jarvis phone maps | screen | calibrate`.
- Frontend `Shell/`, `TvPage.tsx`, `PhonePage.tsx` and `PhonePanel.tsx`: the box's boot screen, TV layout and an on-screen phone with takeover-gated input.
- Tests against a fake phone in `tests/phone/fake_phone.py`.
- Env var names it adds: `NG_ANDROID_SERIAL`, `NG_AGENT_NUMBER`, `NG_MESSAGES_APP_MAP`, `NG_APPMAP_CALIBRATING`, `NG_SMS_POLL_SECONDS`.
- Its `google_messages.toml` map is deliberately `validated = false`.

## Run / deploy

As upstream (see below and `Makefile`): `uv sync --extra dev`, `make build` (maturin), `make test`, then `jarvis` / `jarvis serve`.

- Docker: `deploy/docker/docker-compose.yml`. Render: `render.yaml` (port 10000, `--engine cloud`).
- Env var names referenced in `render.yaml`: `PORT`, `OPENJARVIS_API_KEY`, `OPENAI_API_KEY`, `OPENJARVIS_HOME`.
- The CI clone-tracker workflow needs the secret `TRAFFIC_TOKEN` and now runs only when the repo variable `TRACK_CLONES` is `true`.

Tests were not run here; they need a full `uv sync` plus a Rust build.

## Last month

- 2026-11-11: this README block added.
- 2026-11-28: `track-clones.yml` gated behind `vars.TRACK_CLONES`, so it stops failing daily without `TRAFFIC_TOKEN` (#33).
- 2026-11-29: dependency updates merged as PRs #34–#37:
  - a combined minor/patch bump across CI actions, frontend npm, the Tauri and Rust Cargo locks, `rust-toolchain.toml` and `uv.lock`;
  - `datasets` 4.5.0 → 5.0.1;
  - `motion` 12 → 13;
  - Rust `rand` 0.9 → 0.10.

Many open `dependabot/*` and `cursor/*` branches remain on the remote.

## Gaps and risks

- About 2.5 months behind upstream, with no sync since 2026-09-15. Use upstream for anything current.
- It is not a GitHub fork, so GitHub can't show "ahead/behind" against upstream.
- The NODE-specific phone channel and shell live only on the unmerged `feat/real-sim-channel` branch. They are not in `openjarvis-node` (the copy NODE runs), so this branch is the only place that code exists among these OpenJarvis repos.
- The dependency bumps were merged without upstream's review; the CI result for them isn't recorded here.
- No committed secrets found. The `sk-…` strings in `rust/crates/openjarvis-security` and `tests/security` are fake test fixtures.

---

The upstream README follows unchanged.

---

<div align="center">
  <img alt="OpenJarvis" src="assets/OpenJarvis_Horizontal_Logo.png" width="400">

  <p><i>Personal AI, On Personal Devices.</i></p>

  <p>
    <a href="https://arxiv.org/abs/2605.17172"><img src="https://img.shields.io/badge/arXiv-2605.17172-b31b1b.svg" alt="arXiv"></a>
    <a href="https://openjarvis.stanford.edu/"><img src="https://img.shields.io/badge/project-OpenJarvis-blue" alt="Project"></a>
    <a href="https://open-jarvis.github.io/OpenJarvis/"><img src="https://img.shields.io/badge/docs-mkdocs-blue" alt="Docs"></a>
    <img src="https://img.shields.io/badge/python-%3E%3D3.10-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-Apache%202.0-green" alt="License">
    <a href="https://discord.gg/CMVBmDQ5Fj"><img src="https://img.shields.io/badge/discord-join-7289da?logo=discord&logoColor=white" alt="Discord"></a>
    <a href="https://x.com/OpenJarvisAI"><img src="https://img.shields.io/badge/X-@OpenJarvisAI-black?logo=x&logoColor=white" alt="X / Twitter"></a>
  </p>
</div>

---

<div align="center">
  <img alt="OpenJarvis demo reel" src="assets/openjarvis_demo_reel.webp" width="75%">
</div>

---

> **[Documentation](https://open-jarvis.github.io/OpenJarvis/)**
>
> **[Project Site](https://openjarvis.stanford.edu/)**
>
> **[Paper](https://arxiv.org/abs/2605.17172)**
>
> **[Leaderboard](https://open-jarvis.github.io/OpenJarvis/leaderboard/)**
>
> **[Roadmap](https://open-jarvis.github.io/OpenJarvis/development/roadmap/)**

## Why OpenJarvis?

Personal AI agents are exploding in popularity, but nearly all of them still route intelligence through cloud APIs. Your "personal" AI continues to depend on someone else's server. At the same time, our [Intelligence Per Watt](https://www.intelligence-per-watt.ai/) research showed that local language models already handle 88.7% of single-turn chat and reasoning queries, with intelligence efficiency improving 5.3× from 2023 to 2025. The models and hardware are increasingly ready. What has been missing is the software stack to make local-first personal AI practical.

OpenJarvis is that stack. It is a framework for local-first personal AI, built around three core ideas: shared primitives for building on-device agents; evaluations that treat energy, FLOPs, latency, and dollar cost as first-class constraints alongside accuracy; and a learning loop that improves models using local trace data. The goal is simple: make it possible to build personal AI agents that run locally by default, calling the cloud only when truly necessary. OpenJarvis aims to be both a research platform and a production foundation for local AI, in the spirit of PyTorch.

## Installation

Pick your platform and run one command. Each installer handles [uv](https://docs.astral.sh/uv/), the Python venv, Ollama, and a starter model — about 3 minutes on broadband.

| Platform | One-liner |
|---|---|
| **macOS · Linux · WSL2** | `curl -fsSL https://open-jarvis.github.io/OpenJarvis/install.sh \| bash` |
| **Native Windows** | `irm https://open-jarvis.github.io/OpenJarvis/install.ps1 \| iex` |
| **Desktop GUI** | Download `.exe` / `.dmg` / `.deb` / `.rpm` / `.AppImage` from the [latest release](https://github.com/open-jarvis/OpenJarvis/releases) |

Then `jarvis` to start. The Rust extension and larger models continue downloading in the background; `jarvis doctor` shows status.

Platform-specific notes (WSL2 setup, native-Windows scheduled-task service, desktop prerequisites, manual / contributor install): see the [installation docs](https://open-jarvis.github.io/OpenJarvis/getting-started/install/).

## Quick Start

```bash
jarvis                          # start chatting (default: chat-simple)
jarvis init --preset <name> --force  # replace config with a starter preset
```

> Prefix `jarvis ...` with `uv run`, or `source .venv/bin/activate` first.

| Preset | What it does |
|---|---|
| `morning-digest-mac` / `morning-digest-linux` / `morning-digest-minimal` | Spoken daily briefing from email, calendar, health, news |
| `deep-research` | Multi-hop research across indexed docs with citations |
| `code-assistant` | Agent with code execution, file I/O, and shell access |
| `scheduled-monitor` | Stateful agent on a schedule with memory |
| `chat-simple` | Lightweight conversation, no tools |

Example:

```bash
jarvis init --preset morning-digest-mac --force
jarvis connect gdrive          # one OAuth covers Gmail / Calendar / Tasks
jarvis digest --fresh          # generate and play your first briefing
```

Per-preset deep dives: [morning digest](https://open-jarvis.github.io/OpenJarvis/user-guide/morning-digest/) · [deep research](https://open-jarvis.github.io/OpenJarvis/user-guide/deep-research/) · [code assistant](https://open-jarvis.github.io/OpenJarvis/user-guide/code-assistant/) · [scheduled monitor](https://open-jarvis.github.io/OpenJarvis/user-guide/scheduled-monitor/) · [chat simple](https://open-jarvis.github.io/OpenJarvis/user-guide/chat-simple/) · or the full [quickstart guide](https://open-jarvis.github.io/OpenJarvis/getting-started/quickstart/).

### Skills

Skills teach agents how to better use tools and improve their reasoning. Every skill is a tool — agents discover them from a catalog and invoke them on demand.

```bash
# Install skills from public sources
jarvis skill install hermes:arxiv
jarvis skill sync hermes --category research

# Use skills with any agent
jarvis ask "Use the code-explainer skill to explain this Python code: for i in range(5): print(i*2)"

# Optimize skills from your trace history
jarvis optimize skills --policy dspy

# Benchmark the impact
jarvis bench skills --max-samples 5 --seeds 42
```

Import from [Hermes Agent](https://github.com/NousResearch/hermes-agent) (~150 skills), [OpenClaw](https://github.com/openclaw/skills) (~13,700 community skills), or any GitHub repo. Skills follow the [agentskills.io](https://agentskills.io/specification) open standard.

See the [Skills User Guide](https://open-jarvis.github.io/OpenJarvis/user-guide/skills/) and [Skills Tutorial](https://open-jarvis.github.io/OpenJarvis/tutorials/skills-workflow/) for details.

### Built-in Agents

OpenJarvis ships with eight built-in agents across three execution modes (on-demand, scheduled, continuous):

| Agent | Type | What it does |
|-------|------|-------------|
| `morning_digest` | Scheduled | Daily briefing from email, calendar, health, news — with TTS audio |
| `deep_research` | On-demand | Multi-hop research with citations across web and local docs |
| `monitor_operative` | Continuous | Long-horizon monitoring with memory, compression, and retrieval |
| `orchestrator` | On-demand | Multi-turn reasoning with automatic tool selection |
| `native_react` | On-demand | ReAct (Thought-Action-Observation) loop agent |
| `operative` | Continuous | Persistent autonomous agent with state management |
| `native_openhands` | On-demand | CodeAct — generates and executes Python code |
| `simple` | On-demand | Single-turn chat, no tools |

See the [User Guide](https://open-jarvis.github.io/OpenJarvis/user-guide/morning-digest/) and [Tutorials](https://open-jarvis.github.io/OpenJarvis/tutorials/) for detailed setup instructions.

Full documentation — including Docker deployment, cloud engines, development setup, and tutorials — at **[open-jarvis.github.io/OpenJarvis](https://open-jarvis.github.io/OpenJarvis/)**.

## Community

- **GitHub:** [github.com/open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis)
- **Discord:** [discord.gg/CMVBmDQ5Fj](https://discord.gg/CMVBmDQ5Fj)
- **X / Twitter:** [@OpenJarvisAI](https://x.com/OpenJarvisAI)
- **Docs:** [open-jarvis.github.io/OpenJarvis](https://open-jarvis.github.io/OpenJarvis/)

## Contributing

We welcome contributions! See the [Contributing Guide](CONTRIBUTING.md) for incentives, contribution types, and the PR process.

Quick start for contributors:

```bash
git clone https://github.com/open-jarvis/OpenJarvis.git
cd OpenJarvis
uv sync --extra dev
uv run pre-commit install
uv run pytest tests/ -v
```

Browse the [Roadmap](https://open-jarvis.github.io/OpenJarvis/development/roadmap/) for areas where help is needed. Comment **"take"** on any issue to get auto-assigned.

## About

OpenJarvis is part of [Intelligence Per Watt](https://www.intelligence-per-watt.ai/), a research initiative studying the intelligence efficiency of AI systems. The project is developed at [Hazy Research](https://hazyresearch.stanford.edu/) and the [Scaling Intelligence Lab](https://scalingintelligence.stanford.edu/) at [Stanford SAIL](https://ai.stanford.edu/).

## Sponsors

<p>
  <a href="https://www.laude.org/">Laude Institute</a> &bull;
  <a href="https://datascience.stanford.edu/marlowe">Stanford Marlowe</a> &bull;
  <a href="https://cloud.google.com/">Google Cloud Platform</a> &bull;
  <a href="https://lambda.ai/">Lambda Labs</a> &bull;
  <a href="https://ollama.com/">Ollama</a> &bull;
  <a href="https://research.ibm.com/">IBM Research</a> &bull;
  <a href="https://hai.stanford.edu/">Stanford HAI</a>
</p>

## Citation
```bibtex
@misc{saadfalcon2026openjarvispersonalaipersonal,
      title={OpenJarvis: Personal AI, On Personal Devices}, 
      author={Jon Saad-Falcon and Avanika Narayan and Robby Manihani and Tanvir Bhathal and Herumb Shandilya and Hakki Orhun Akengin and Gabriel Bo and Andrew Park and Matthew Hart and Caia Costello and Chuan Li and Christopher Ré and Azalia Mirhoseini},
      year={2026},
      eprint={2605.17172},
      archivePrefix={arXiv},
      primaryClass={cs.LG},
      url={https://arxiv.org/abs/2605.17172}, 
}
```

## License

[Apache 2.0](LICENSE)
