# Open-jarvis (CultureReset copy of OpenJarvis, plus a phone branch)

In plain words: a public copy of OpenJarvis, an open-source personal AI assistant, kept as a reference. The only CultureReset-specific work is on an unmerged branch (`feat/real-sim-channel`) that lets the assistant send and read text messages by tapping the screen of the box's Android phone.

**What it is:** a public, full-history copy (not a GitHub fork) of [open-jarvis/OpenJarvis](https://github.com/open-jarvis/OpenJarvis) at upstream commit `21b53bc` (2026-09-15), plus two kinds of CultureReset change: on `main`, one CI guard and dependency bumps; on the unmerged branch `feat/real-sim-channel`, the NODE phone, SMS and shell code described below.
**What it does here:** nothing runs from `main`. The box's Jarvis runs from `openjarvis-node`. The branch is the only place in this family of repos that holds the "real SIM" SMS channel: it drives the box's Android phone over ADB using only screen actions.
**Status:** `main` is a reference copy (behind upstream). `feat/real-sim-channel` is working code with mock-device tests (198 pass), an App Map that is deliberately marked unvalidated, and no physical-phone acceptance test. Its own `deploy/ghost/README.md` sibling in `nextgent-openjarvis` says this work is "good code in the wrong place" and should move into `nextgent-platform`.

## Where it fits

In A NEXT GENT the box owns a dedicated Android phone with its own SIM, and that phone sends the approval SMS (the owner replies YES, YES plus PIN, or a passkey). This repo's branch is an early implementation of the phone side: `AndroidSimChannel` sends and reads SMS by opening Google Messages, tapping and typing through `adb`, and reading the screen via `uiautomator dump`. There is no Twilio, no SMS database read and no send API in that code, and it is enforced by an allowlist. The branch has no approval tiers, PIN or passkey logic, no approval gateway client and no receipt chain; those are elsewhere. The jarvis-side policy decision is outside this repo.

## How it works

### `main` (upstream OpenJarvis)

`jarvis serve` (`src/openjarvis/cli/serve.py`): `load_config()` reads `~/.openjarvis/config.toml`; `get_engine()` picks the engine; `InstrumentedEngine` wraps it for telemetry; MCP and tool lists are resolved; `create_app()` (`server/app.py`) mounts the routers with CORS and API-key middleware; `check_bind_safety` refuses a non-loopback bind without `OPENJARVIS_API_KEY`; uvicorn serves it. Defaults: `127.0.0.1:8000`, agent `orchestrator` (`ServerConfig` in `core/config.py`).

### Branch `feat/real-sim-channel` (not merged)

Five commits on top of `21b53bc`, all 2026-09-22 (`1b22956`, `bef408b`, `50a7489`, `fe08a50`, `dee3e62`), 49 files, +8,577 / -25 lines. Verified by reading `src/openjarvis/phone/`, `channels/android_sim.py`, `cli/phone_cmd.py` and the route changes.

1. **`phone/device.py`.** `ScreenOnlyShell` runs `adb -s <serial> shell <command>` only if the command fully matches one regex in `PERMITTED_COMMANDS`; otherwise it raises `ForbiddenDeviceCommand`. Allowed: `input tap/swipe/keyevent KEYCODE_*/text '...'`, `uiautomator dump`, `cat` and `rm -f` of one fixed dump path, `am start -W -a MAIN -c LAUNCHER -n pkg/activity`, `am force-stop`, `getprop` of three properties, `dumpsys package <pkg>`, `wm size`, `echo ok`, `pm list packages -3`, and `cmd package resolve-activity --brief -c LAUNCHER <pkg>`. So `service call isms`, `content://sms`, `sms:` intents, `pm grant`, `su` and `settings put` cannot be issued (tests exist for each). `PhoneDevice` holds a re-entrant lock and offers wake/home/back/tap/swipe/type/screen/look_for. Typing uses `encode_typing` (spaces to `%s`, quotes pressed as a key, 180-character chunks).
2. **`phone/uitree.py`.** Parses `uiautomator dump` XML into `UiNode`s with bounds, and `Selector`s (resource id, text, content description, class) used to find and tap elements.
3. **`phone/appmap.py` and `phone/data/google_messages.toml`.** An App Map is a TOML file that names elements (`conversation_list_anchor`, `start_new_conversation`, `conversation_row`, `recipient_field`, `compose_field`, `send_button`, `message_bubble`, ...) as ordered selector fallbacks, for package `com.google.android.apps.messaging`. `load_app_map` raises `UnvalidatedAppMap` unless `validated = true` or the caller says it is calibrating. The shipped map has `validated = false` and an empty `validated_on`.
4. **`phone/messages.py`.** `MessagesProcedure.send(to, body)`: requires an E.164 number and a non-empty body; opens Messages, starts a new conversation, types the number, types the body and reads the compose field back (one clear-and-retype on mismatch, then it gives up and sends nothing), taps send, then looks at the thread. It returns `sent` only if the compose field is empty and the same text is visible in an outgoing bubble with no failure marker; otherwise `uncertain` (never success), or `not_sent`. Every outcome carries evidence lines. `InboxWatcher` notices changed rows in the conversation list, opens those threads, reads bubbles, and aligns against the previous read (`align_new`) so an old reply is not re-emitted; if alignment fails it emits nothing. (It reads the screen's outgoing bubble; it does not open the Sent folder.)
5. **`phone/apps.py` and `data/app_labels.toml`.** Lists launchable apps on the phone (`pm list packages -3` plus `resolve-activity`) with display-name hints; names guessed from the package are flagged `name_is_derived`.
6. **`channels/android_sim.py`.** `AndroidSimChannel` registered as channel `android_sim`. `connect()` refuses if no serial or no E.164 own number is configured, if the App Map is unvalidated (unless calibrating), if `adb` is missing, if the configured serial is not attached (a different phone is refused even if it is the only one), or if the SIM is not ready. After connecting it records a baseline of the inbox and starts polling. `send` returns True only on screen evidence. Polls every 20 s by default.
7. **`cli/phone_cmd.py`.** `jarvis phone maps | screen | calibrate --map <id>`; calibrate checks three screens (conversation list, new conversation, open thread) for missing named elements.
8. **Server.** `agent_manager_routes.py` adds `GET /v1/channels/android_sim/health` (live device state, or configuration-only answer with `bridge_wired: false`) and `GET /v1/channels/android_sim/apps` (installed apps, or an empty list with a reason); `api_routes.py` includes the new router.
9. **Frontend.** New routes `/shell` (`ShellPage`), `/tv` (`TvPage`) and `/phone` (`PhonePage`, with `PhonePanel`); the shell and TV pages render outside the normal layout and hide update prompts, toasts and the command palette. `Shell/` components: `AgentDrawer`, `AppGrid`, `AskBar`, `GlanceCard`, `Greeting`, `LongBar`, `RailRow`, `ShellHeader`, plus `shell.ts`, `tv.ts` and CSS. `PhonePanel` shows the phone via ws-scrcpy (base URL `VITE_WS_SCRCPY_URL`) with input blocked unless the owner confirms a timed takeover. `fetchPhoneApps()` in `lib/api.ts`; `ownerName` in the store (empty by default). Env names read by the frontend additions: `VITE_ANDROID_SERIAL`, `VITE_WS_SCRCPY_URL`, `VITE_OPENJARVIS_NO_UPDATER`.
10. **Tests.** `tests/phone/` (with `fake_phone.py`, a simulator that renders `uiautomator` XML and applies taps), `tests/channels/test_android_sim.py`, `tests/cli/test_phone_cmd.py`, and frontend `Shell.test.tsx`, `Tv.test.tsx`, `PhonePanel.test.tsx`. Every command the fake phone receives still passes through `is_screen_verb`.

Env var names the branch adds: `NG_ANDROID_SERIAL` (adb serial, required), `NG_AGENT_NUMBER` (the phone's own number), `NG_MESSAGES_APP_MAP` (default `google_messages`), `NG_APPMAP_CALIBRATING` (`1`/`true`/`yes`), `NG_SMS_POLL_SECONDS` (default 20).

## What's inside

**How this README was verified.** The repo has about 2,100 tracked files, most of them unmodified upstream code. I did not read every upstream line. I listed every tracked file, read the module docstring of every Python file by script, collected every registry decorator, CLI registration, FastAPI route decorator and environment-variable read by script, read the manifests (`pyproject.toml`, `Cargo.toml`, `frontend/package.json`, `Makefile`, `render.yaml`, deploy files, workflows) and read in full every file that differs from upstream. Where a statement below is not from one of those, it says "not verified".

### Top level

| Path | Tracked files | Contents |
| --- | --- | --- |
| `src` | 948 | Python package `openjarvis` (see next table). |
| `tests` | 711 | Pytest suite, one folder per package, plus `tests/install/` installer tests. |
| `rust` | 146 | Cargo workspace (17 crates), `Cargo.lock`, `rust-toolchain.toml`. |
| `frontend` | 117 | React/Vite web UI and Tauri desktop shell. |
| `docs` | 98 | MkDocs site sources. |
| `examples` | 30 | Runnable example scripts and configs. |
| `.github` | 22 | Workflows, Dependabot config, issue templates, clone-traffic stats. |
| `scripts` | 16 | Install, quickstart, OAuth, mining and smoke-test scripts. |
| `deploy` | 14 | Docker, systemd, launchd, Windows service and PostHog prep files. |
| `configs` | 12 | Preset `config.toml` files and persona prompts. |
| `assets` | 4 | Logos and demo reel. |
| `desktop` | 2 | Tauri overlay HTML (and, upstream, an Ollama sidecar binary). |
| `.gitignore` | 1 | Ignore rules. |
| `.pre-commit-config.yaml` | 1 | Pre-commit hooks. |
| `CHANGELOG.md` | 1 | Upstream changelog. |
| `CODE_OF_CONDUCT.md` | 1 | Upstream. |
| `CONTRIBUTING.md` | 1 | Upstream contributor guide. |
| `LICENSE` | 1 | Apache-2.0. |
| `Makefile` | 1 | `setup`, `build`, `test`, `lint`, `format` targets. |
| `README.md` | 1 | This file. |
| `REVIEW.md` | 1 | Upstream review notes. |
| `mkdocs.yml` | 1 | Docs site config. |
| `pyproject.toml` | 1 | Package definition. |
| `render.yaml` | 1 | Render blueprint. |
| `uv.lock` | 1 | Python lockfile. |

### Python package `src/openjarvis/`

| Package under `src/openjarvis/` | Files | What it holds |
| --- | --- | --- |
| `a2a/` | 5 | Google Agent-to-Agent protocol: types (`protocol.py`), client, server (`/.well-known/agent.json`, `/a2a/tasks` descriptors), `A2AAgentTool`. |
| `agents/` | 73 | Agent implementations and the managed-agent runtime (`executor.py`, `manager.py`, `scheduler.py`, `loop_guard.py`, `tool_resolver.py`), `hybrid/` local+cloud paradigms, `templates/*.toml`, `claude_code_runner/` (Node bridge). |
| `analytics/` | 7 | Anonymous PostHog usage analytics: client, identity, redaction, event registry, event-bus bridge. |
| `bench/` | 6 | Inference benchmarks: latency, throughput, energy. |
| `channels/` | 38 | Messaging adapters on one `BaseChannel` contract; `whatsapp_baileys_bridge/` is a Node/TypeScript bridge. |
| `cli/` | 56 | The Click-based `jarvis` command and its sub-commands (one `*_cmd.py` per group). |
| `connectors/` | 41 | Data-source connectors (Gmail, Drive, Calendar, Notion, Slack, iMessage, Apple apps, Oura, Strava, ...) plus the ingestion pipeline: `store.py` (SQLite/FTS5 KnowledgeStore), `chunker.py`, `embeddings.py`, `hybrid_search.py`, `retriever.py`, `sync_engine.py`, `scheduler.py`, `oauth.py`. |
| `core/` | 8 | Config loading and hardware detection (`config.py`), registries (`registry.py`), event bus (`events.py`), shared types, credentials, home-directory paths, utilities. |
| `daemon/` | 4 | Gateway, service and session-expiry helpers for `jarvis start|stop|status`. |
| `engine/` | 18 | Inference-engine backends behind `EngineRegistry`: Ollama, cloud (OpenAI/Anthropic/Google/OpenRouter style), LiteLLM, NIM, gemma.cpp, Apple FM, a multi-engine router, and a data-driven set of OpenAI-compatible engines. |
| `evals/` | 319 | Evaluation framework: `datasets/`, `scorers/`, `backends/`, `execution/`, `trackers/`, `environments/`, and `configs/` (TOML run configs). Entry point `openjarvis-eval`. |
| `intelligence/` | 2 | Built-in model catalog (`model_catalog.py`). |
| `learning/` | 83 | Routing policies (`routing/`), trace-driven optimisation (`optimize/`), spec search (`spec_search/`), LoRA training (`training/`), orchestrator learning (`intelligence/orchestrator/`). |
| `mcp/` | 6 | Model Context Protocol layer: JSON-RPC protocol types, client, server, transports and `loader.py` (load MCP servers from `[tools.mcp]` config). |
| `memory/` | 4 | Persistent long-term memory: extractor, service, store. |
| `mining/` | 16 | Pearl mining subsystem (CPU, vLLM and experimental Apple-MPS providers, Docker orchestration, telemetry). |
| `operators/` | 8 | Persistent scheduled operators: manifest loader, manager, `data/*.toml`. |
| `prompt/` | 2 | System-prompt builder. |
| `recipes/` | 23 | Composable TOML recipes and operator manifests (`data/`). |
| `sandbox/` | 4 | Container and WASM (Wasmtime) sandboxes for isolated agent execution. |
| `scheduler/` | 4 | Cron/interval/once task scheduler with SQLite persistence and MCP tools. |
| `security/` | 20 | Guardrails: secret/PII scanners, prompt-injection scanner, SSRF guard, file-sensitivity policy, taint tracking, RBAC capabilities, rate limiter, Merkle-chained audit log, Ed25519 manifest signing, subprocess sandbox, boundary guard. |
| `server/` | 26 | FastAPI app (`app.py`), OpenAI-compatible routes (`routes.py`), extended API routes, auth and security middleware, webhooks, channel bridge, SSE/WebSocket bridges, connectors, digest, upload and research routers. |
| `sessions/` | 3 | Cross-channel persistent sessions and compression. |
| `skills/` | 38 | Skill system: TOML skills (`data/`), loader/parser/executor/manager, importers for Hermes, OpenClaw and GitHub sources, trust tiers. |
| `speech/` | 11 | Speech-to-text (faster-whisper, OpenAI Whisper, Deepgram) and text-to-speech (Kokoro, OpenAI, Cartesia) backends. |
| `system/` | 7 | `JarvisSystem` and the config-driven `SystemBuilder` that wires engine, agents, tools, MCP, channels and memory together. |
| `telemetry/` | 19 | SQLite telemetry store, instrumented engine wrapper, GPU/CPU energy monitors (NVIDIA, AMD, Apple, RAPL), FLOPs/MFU and latency metrics. |
| `templates/` | 18 | Pre-configured agent manifests (`data/*.toml`). |
| `tools/` | 66 | Built-in tools behind `ToolRegistry` plus `storage/` memory backends (BM25, dense, FAISS, ColBERT, hybrid, SQLite/FTS5, knowledge graph) and TOML tool templates. |
| `traces/` | 4 | Interaction-level trace collection, SQLite store and analysis. |
| `workflow/` | 6 | DAG workflow graph, builder, loader and engine. |
| `sdk.py`, `_rust_bridge.py`, `__init__.py` | 3 | High-level Python SDK; the single bridge to the Rust extension `openjarvis_rust`. |

### Registered components

Registered by decorator in `src/openjarvis` (collected by script from `*Registry.register("...")` calls):

- **Agents (22):** `advisors`, `archon`, `baseline_cloud`, `baseline_local`, `claude_code`, `conductor`, `deep_research`, `mini_swe_agent`, `minions`, `monitor_operative`, `morning_digest`, `native_openhands`, `native_react`, `opencode`, `openhands`, `operative`, `orchestrator`, `proactive`, `rlm`, `simple`, `skillorchestra`, `toolorchestra`
- **Channels (30):** `bluebubbles`, `discord`, `email`, `feishu`, `gmail`, `google_chat`, `irc`, `line`, `mastodon`, `matrix`, `mattermost`, `messenger`, `nostr`, `reddit`, `rocketchat`, `sendblue`, `signal`, `slack`, `teams`, `telegram`, `twilio`, `twitch`, `twitter`, `viber`, `webchat`, `webhook`, `whatsapp`, `whatsapp_baileys`, `xmpp`, `zulip`
- **Inference engines (16):** `afm`, `apple_fm`, `cloud`, `exo`, `gemma_cpp`, `lemonade`, `litellm`, `llamacpp`, `lmstudio`, `mlx`, `nexa`, `nim`, `ollama`, `sglang`, `uzu`, `vllm` (the OpenAI-compatible ones, `vllm`, `sglang`, `llamacpp`, `mlx`, `lmstudio`, `exo`, `nexa`, `uzu`, `apple_fm`, `lemonade`, come from the table in `engine/openai_compat_engines.py`)
- **Memory backends (8):** `bm25`, `colbert`, `dense`, `faiss`, `hybrid`, `knowledge`, `knowledge_graph`, `sqlite`
- **Tools (64):** `agent_kill`, `agent_list`, `agent_send`, `agent_spawn`, `apply_patch`, `audio_transcribe`, `browser_axtree`, `browser_click`, `browser_extract`, `browser_navigate`, `browser_screenshot`, `browser_type`, `calculator`, `calendar_search`, `calendar_upcoming`, `cancel_scheduled_task`, `channel_list`, `channel_send`, `channel_status`, `check_permission`, `code_interpreter`, `code_interpreter_docker`, `db_query`, `digest_collect`, `docker_shell_exec`, `execute_pending_actions`, `file_read`, `file_write`, `get_pending_actions`, `get_weather`, `git_commit`, `git_diff`, `git_log`, `git_status`, `http_request`, `image_generate`, `kg_add_entity`, `kg_add_relation`, `kg_neighbors`, `kg_query`, `knowledge_search`, `knowledge_sql`, `list_scheduled_tasks`, `llm`, `memory_index`, `memory_manage`, `memory_retrieve`, `memory_search`, `memory_store`, `pause_scheduled_task`, `pdf_extract`, `queue_action`, `record_decision`, `repl`, `resume_scheduled_task`, `retrieval`, `scan_chunks`, `schedule_task`, `shell_exec`, `skill_manage`, `text_to_speech`, `think`, `user_profile_manage`, `web_search`

### CLI commands

Registered in `src/openjarvis/cli/__init__.py` (entry point `jarvis`): `jarvis add`, `jarvis agents`, `jarvis ask`, `jarvis auth`, `jarvis bench`, `jarvis channel`, `jarvis channels`, `jarvis chat`, `jarvis compose`, `jarvis config`, `jarvis connect`, `jarvis deep-research-setup`, `jarvis digest`, `jarvis doctor`, `jarvis eval`, `jarvis feedback`, `jarvis gateway`, `jarvis host`, `jarvis init`, `jarvis memory`, `jarvis mine`, `jarvis model`, `jarvis operators`, `jarvis optimize`, `jarvis pearl`, `jarvis quickstart`, `jarvis registry`, `jarvis research`, `jarvis restart`, `jarvis scan`, `jarvis scheduler`, `jarvis self-update`, `jarvis serve`, `jarvis skill`, `jarvis start`, `jarvis status`, `jarvis stop`, `jarvis telemetry`, `jarvis tool`, `jarvis tunnel`, `jarvis vault`, `jarvis workflow`. `jarvis` with no argument starts chat (`chat-simple` agent by default, per the upstream README).

### HTTP surface

Collected by script from the FastAPI decorators in `src/openjarvis/server/*.py` (router prefixes resolved). `/v1/*`, `/api/*` and `/metrics` need `Authorization: Bearer <OPENJARVIS_API_KEY>` when a key is set (`server/auth_middleware.py`); `/health` and the UI stay open; webhooks use per-channel signature checks.

- `agent_manager_routes.py`: `GET /v1/managed-agents`; `POST /v1/managed-agents`; `GET /v1/managed-agents/{agent_id}`; `PATCH /v1/managed-agents/{agent_id}`; `DELETE /v1/managed-agents/{agent_id}`; `POST /v1/managed-agents/{agent_id}/pause`; `POST /v1/managed-agents/{agent_id}/resume`; `POST /v1/managed-agents/{agent_id}/run`; `POST /v1/managed-agents/{agent_id}/recover`; `GET /v1/managed-agents/{agent_id}/tasks`; `POST /v1/managed-agents/{agent_id}/tasks`; `GET /v1/managed-agents/{agent_id}/tasks/{task_id}`; `PATCH /v1/managed-agents/{agent_id}/tasks/{task_id}`; `DELETE /v1/managed-agents/{agent_id}/tasks/{task_id}`; `GET /v1/managed-agents/{agent_id}/channels`; `POST /v1/managed-agents/{agent_id}/channels`; `DELETE /v1/managed-agents/{agent_id}/channels/{binding_id}`; `GET /v1/managed-agents/{agent_id}/messages`; `POST /v1/managed-agents/{agent_id}/messages`; `GET /v1/managed-agents/{agent_id}/state`; `GET /v1/managed-agents/{agent_id}/learning`; `POST /v1/managed-agents/{agent_id}/learning/run`; `GET /v1/managed-agents/{agent_id}/traces`; `GET /v1/managed-agents/{agent_id}/traces/{trace_id}`; `GET /v1/templates`; `POST /v1/templates/{template_id}/instantiate`; `GET /v1/agents/errors`; `GET /v1/agents/health`; `GET /v1/recommended-model`; `GET /v1/tools`; `POST /v1/tools/{tool_name}/credentials`; `DELETE /v1/tools/{tool_name}/credentials/{key}`; `GET /v1/tools/{tool_name}/credentials/status`; `POST /v1/channels/sendblue/verify`; `POST /v1/channels/sendblue/register-webhook`; `POST /v1/channels/sendblue/test`; `GET /v1/channels/sendblue/health`
- `analytics_routes.py`: `GET /v1/analytics/identity`
- `api_routes.py`: `GET /v1/agents`; `POST /v1/agents`; `DELETE /v1/agents/{agent_id}`; `POST /v1/agents/{agent_id}/message`; `POST /v1/memory/store`; `POST /v1/memory/search`; `GET /v1/memory/stats`; `GET /v1/memory/config`; `POST /v1/memory/index`; `GET /v1/traces`; `GET /v1/traces/{trace_id}`; `GET /v1/telemetry/stats`; `GET /v1/telemetry/energy`; `GET /v1/skills`; `POST /v1/skills`; `DELETE /v1/skills/{skill_name}`; `GET /v1/sessions`; `GET /v1/sessions/{session_id}`; `GET /v1/budget`; `PUT /v1/budget/limits`; `GET /metrics`; `WEBSOCKET /v1/chat/stream`; `GET /v1/learning/stats`; `GET /v1/learning/policy`; `POST /v1/speech/transcribe`; `GET /v1/speech/health`; `POST /v1/feedback`; `GET /v1/feedback/stats`; `GET /v1/optimize/runs`; `GET /v1/optimize/runs/{run_id}`; `POST /v1/optimize/runs`
- `app.py`: `GET /{full_path:path}`
- `approval_routes.py`: `GET /v1/approvals/pending`; `POST /v1/approvals/{action_id}/approve`; `POST /v1/approvals/{action_id}/deny`
- `comparison.py`: `GET /comparison`
- `connectors_router.py`: `GET /v1/connectors`; `GET /v1/connectors/{connector_id}`; `POST /v1/connectors/{connector_id}/connect`; `POST /v1/connectors/{connector_id}/disconnect`; `GET /v1/connectors/{connector_id}/oauth/start`; `GET /v1/connectors/{connector_id}/oauth/callback`; `POST /v1/connectors/{connector_id}/sync`; `GET /v1/connectors/{connector_id}/sync`
- `dashboard.py`: `GET /dashboard`
- `digest_routes.py`: `GET /api/digest`; `GET /api/digest/audio`; `POST /api/digest/generate`; `GET /api/digest/history`; `GET /api/digest/schedule`; `POST /api/digest/schedule`
- `research_router.py`: `POST /api/research`
- `routes.py`: `POST /v1/chat/completions`; `GET /v1/models`; `POST /v1/models/pull`; `DELETE /v1/models/{model_name:path}`; `POST /v1/cloud/reload`; `GET /v1/savings`; `POST /v1/telemetry/reset`; `GET /v1/info`; `GET /health`; `GET /v1/channels`; `POST /v1/channels/send`; `GET /v1/channels/status`; `GET /v1/security/scan`
- `upload_router.py`: `POST /v1/connectors/upload/ingest`; `POST /v1/connectors/upload/ingest/files`
- `webhook_routes.py`: `POST /webhooks/twilio`; `POST /webhooks/bluebubbles`; `GET /webhooks/whatsapp`; `POST /webhooks/whatsapp`; `POST /webhooks/sendblue`
- `ws_bridge.py`: `WEBSOCKET /v1/agents/events`

### Rust workspace

`rust/` is a Cargo workspace of 17 crates (`rust/Cargo.toml`), exposed to Python as the `openjarvis_rust` module by `openjarvis-python` (PyO3, built with maturin). `src/openjarvis/_rust_bridge.py` is the single import point, and many modules require it: the one test I tried outside `tests/mcp` (`tests/core/test_rust_bridge.py`) fails without the compiled module.

| Crate | Source files | Doc line |
| --- | --- | --- |
| `openjarvis-core` | 8 | foundation types, registry, config, event bus |
| `openjarvis-engine` | 10 | inference engine primitive |
| `openjarvis-agents` | 10 | pluggable agent logic |
| `openjarvis-tools` | 21 | BaseTool trait, ToolExecutor, built-in tools, storage backends |
| `openjarvis-learning` | 23 | router policies, bandits, GRPO, trace-driven learning |
| `openjarvis-telemetry` | 9 | InstrumentedEngine, TelemetryStore, energy monitoring |
| `openjarvis-traces` | 4 | interaction-level recording and analysis |
| `openjarvis-security` | 11 | scanners, RBAC, taint tracking, audit, SSRF |
| `openjarvis-mcp` | 3 | MCP JSON-RPC server/client |
| `openjarvis-python` | 18 | PyO3 bridge (about 50 Rust classes to Python) |
| `openjarvis-sessions`, `-workflow`, `-skills`, `-recipes`, `-templates`, `-a2a`, `-scheduler` | 1 each | session, workflow DAG, skill manifests, recipes, templates, A2A types, scheduler |

### Frontend and desktop app

`frontend/` (package `openjarvis-chat`) is a React 19 + Vite + Tailwind single-page app that is also the Tauri desktop shell (`frontend/src-tauri/`: `src/lib.rs`, `src/main.rs`, `tauri.conf.json`, `capabilities/default.json`, icons, `scripts/download-ollama.sh`). Scripts in `frontend/package.json`: `dev` (vite), `build` (`tsc -b && vite build`), `build:tauri`, `preview`, `tauri`, `test` (vitest). `frontend/src/App.tsx` routes: `/` Chat, `/dashboard`, `/settings`, `/get-started`, `/data-sources`, `/agents`, `/logs` (pages in `src/pages/`). Components: `Chat/`, `Dashboard/`, `Desktop/`, `Sidebar/`, `setup/`, `ui/`, plus `ApprovalBell`, `CommandPalette`, `InferenceSourceSetup`, `Layout`, `OptInModal`, `SetupScreen`, `SystemPulse`. `src/lib/api.ts` is the HTTP client (SSE in `sse.ts`, agent events in `useAgentEvents.ts`). Env names read by the frontend: `VITE_API_URL`, `VITE_OPENJARVIS_API_KEY`, `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` (savings leaderboard; empty disables it). The build writes into `src/openjarvis/server/static` so the Python server serves the SPA (`GET /{full_path}` fallback in `server/app.py`).

### Deploy and scripts

- `deploy/docker/`: `Dockerfile` (multi-stage; pinned base images; builds the frontend, then the server), `Dockerfile.gpu`, `Dockerfile.gpu.rocm`, `Dockerfile.sandbox`, `docker-compose.yml`, NVIDIA and ROCm compose overrides, `.env.example`.
- `deploy/systemd/openjarvis.service`: runs `jarvis serve --host 0.0.0.0 --port 8000` as user `openjarvis`, with `EnvironmentFile=/etc/openjarvis/env` that must define `OPENJARVIS_API_KEY` (non-loopback binds need a key), plus sandboxing options.
- `deploy/launchd/com.openjarvis.plist` (macOS), `deploy/windows/` (`install.ps1`, `jarvis-service.ps1`, README), `deploy/posthog/posthog-hetzner-prep.sh`.
- `render.yaml`: Render blueprint, `serve --host 0.0.0.0 --port 10000 --engine cloud --model gpt-4o-mini`, health check `/health`, env `PORT`, `OPENJARVIS_API_KEY` (generated), `OPENAI_API_KEY`.
- `scripts/install/` (`install.sh`, `install-rust.sh`, `jarvis-wrapper.sh`, `jarvis-uninstall.sh`, `pull-model.sh`, `bg-orchestrator.sh`, `build-extension.sh`), `scripts/quickstart.sh`, `scripts/oauth_all.py`, `scripts/index_docs.py`, `scripts/setup-energy-monitor.sh`, `scripts/smoke_framework_comparison.sh`, `scripts/bump-desktop-version.sh`, `scripts/pearl/`, `scripts/mining/`.

### CI

`.github/workflows/`: `ci.yml` (CI), `frontend.yml`, `docs.yml` (MkDocs deploy), `desktop.yml` (Tauri build and release), `pypi-publish.yml`, `autotag.yml`, `bash-tests.yml` and `installer-integration.yml` (installer tests), `claude-issues.yml` and `claude-review.yml` (Claude issue-fix and PR-review bots), `take-assign.yml`, `track-clones.yml` (daily clone-traffic statistics into `.github/clone-stats/`, needs secret `TRAFFIC_TOKEN`). Also `.github/dependabot.yml`, `CODEOWNERS`, issue templates.

### Docs, examples, configs, tests

- `docs/` (98 to 99 Markdown files and assets for MkDocs: `architecture/`, `getting-started/`, `user-guide/` (26), `tutorials/`, `deployment/`, `design/`, `development/`, `showcase/`), `mkdocs.yml`.
- `examples/` (Python demos such as `browser_assistant`, `code_companion`, `daily_digest`, `deep_research`, `doc_qa`, `messaging_hub`, `multi_model_router`, `scheduled_ops`, `security_scanner`, `twitter_bot`).
- `configs/openjarvis/` (`config.toml`, `examples/*.toml` presets: `chat-simple`, `code-assistant`, `deep-research`, `full-system-access`, `morning-digest-{linux,mac,minimal}`, `scheduled-monitor`, `spec-search-quickstart`; `prompts/personas/{jarvis,neutral}.md`).
- `desktop/src-tauri/` (overlay HTML for the desktop app), `assets/` (logos, demo reel), `tests/` (pytest suite grouped by package, plus `tests/install/` bats-style installer tests), `CHANGELOG.md`, `REVIEW.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `LICENSE` (Apache-2.0), `.pre-commit-config.yaml`.

### Environment variable names read by the Python code

Collected by script from `os.environ.get`, `os.getenv` and `os.environ[...]` in `src/openjarvis` outside `evals/` (names only; most are optional provider or channel credentials):

```
ANTHROPIC_API_KEY ARCHON_SRC BLUEBUBBLES_PASSWORD BLUEBUBBLES_URL CARTESIA_API_KEY CARTESIA_LANGUAGE
CUDA_VISIBLE_DEVICES DEEPGRAM_API_KEY DEEPSEEK_API_KEY DISCORD_BOT_TOKEN EMAIL_PASSWORD EMAIL_USERNAME
FEISHU_APP_ID FEISHU_APP_SECRET GEMINI_API_KEY GEMMA_CPP_MODEL_PATH GEMMA_CPP_MODEL_TYPE GEMMA_CPP_NUM_THREADS
GEMMA_CPP_TOKENIZER_PATH GMAIL_CREDENTIALS_PATH GMAIL_TOKEN_PATH GOOGLE_API_KEY GOOGLE_CHAT_WEBHOOK_URL
IRC_NICK IRC_PASSWORD IRC_PORT IRC_SERVER JARVIS_BACKEND_API_KEY JARVIS_BACKEND_BASE_URL JARVIS_NUM_CTX
JARVIS_SKIP_MODEL_PICK JARVIS_SKIP_RUNTIME_PANEL LINE_CHANNEL_ACCESS_TOKEN LINE_CHANNEL_SECRET LLAMACPP_PATH
LLAMA_CPP_DIR LLM_API_KEY MASTODON_ACCESS_TOKEN MASTODON_API_BASE_URL MATRIX_ACCESS_TOKEN MATRIX_HOMESERVER
MATTERMOST_TOKEN MATTERMOST_URL MESSENGER_ACCESS_TOKEN MINIMAX_API_KEY NIM_API_KEY NIM_HOST NOSTR_PRIVATE_KEY
NOSTR_RELAYS OJ_CONDUCTOR_DISABLE_ANTHROPIC OJ_CONDUCTOR_DISABLE_GEMINI OJ_CONDUCTOR_DISABLE_OPENAI
OJ_CONDUCTOR_DISABLE_OPENROUTER OJ_OPENROUTER_MAX_CONCURRENT OJ_OPENROUTER_RPM OLLAMA_HOST OPENAI_API_KEY
OPENAI_CODEX_API_KEY OPENAI_CODEX_BASE_URL OPENCODE_SERVER_PASSWORD OPENJARVIS_API_KEY OPENJARVIS_CONFIG
OPENJARVIS_GAIA_JUDGE_MODEL OPENJARVIS_HOME OPENJARVIS_HYBRID_ENERGY OPENJARVIS_HYBRID_EXPERIMENTS_DIR
OPENJARVIS_HYBRID_REGISTRY_DIR OPENJARVIS_HYBRID_TASK_TIMEOUT_S OPENJARVIS_WEB_SEARCH_ENGINE
OPENJARVIS_WORKSPACE OPENROUTER_API_KEY PEARL_HOME REDDIT_CLIENT_ID REDDIT_CLIENT_SECRET REDDIT_PASSWORD
REDDIT_USERNAME REDDIT_USER_AGENT ROCKETCHAT_AUTH_TOKEN ROCKETCHAT_PASSWORD ROCKETCHAT_URL ROCKETCHAT_USER
ROCKETCHAT_USER_ID SENDBLUE_API_KEY_ID SENDBLUE_API_SECRET_KEY SENDBLUE_FROM_NUMBER SIGNAL_API_URL
SIGNAL_PHONE_NUMBER SLACK_APP_TOKEN SLACK_BOT_TOKEN SWEBENCH_TIMEOUT_S TAVILY_API_KEY TEAMS_APP_ID
TEAMS_APP_PASSWORD TEAMS_SERVICE_URL TELEGRAM_BOT_TOKEN TWILIO_ACCOUNT_SID TWILIO_AUTH_TOKEN
TWILIO_PHONE_NUMBER TWITCH_ACCESS_TOKEN TWITCH_CHANNELS TWITCH_CLIENT_ID TWITCH_NICK TWITTER_ACCESS_SECRET
TWITTER_ACCESS_TOKEN TWITTER_API_KEY TWITTER_API_SECRET TWITTER_BEARER_TOKEN TWITTER_BOT_USER_ID
VIBER_AUTH_TOKEN VIBER_BOT_AVATAR VIBER_BOT_NAME WHATSAPP_ACCESS_TOKEN WHATSAPP_APP_SECRET
WHATSAPP_PHONE_NUMBER_ID WHATSAPP_VERIFY_TOKEN XDG_DATA_HOME XMPP_JID XMPP_PASSWORD XMPP_PORT XMPP_SERVER
YOUDOTCOM_API_KEY ZULIP_API_KEY ZULIP_EMAIL ZULIP_RC ZULIP_SITE
```

The evaluation code (`src/openjarvis/evals/`) reads more, for benchmark setups: GITLAB, HERMES_AGENT_PATH, HUGGINGFACE_HUB_TOKEN, JARVIS_ALLOW_COMMIT_DRIFT, JUDGE_MODEL, MAP, OPENJARVIS_TAUBENCH_TRIALS, PINCHBENCH_KEEP_WORKSPACES, REDDIT, SECRET_KEY, SHOPPING, SHOPPING_ADMIN, SNOW_INSTANCE_URL, SWEBENCH_BACKEND, TBV21_REPO_DIR, WEBHOOK_SECRET, WIKIPEDIA.

## Run / test

Upstream's own commands (from `Makefile` and `pyproject.toml`):

```bash
make setup    # uv sync --extra dev --extra framework-comparison --extra server
make build    # uv run maturin develop --manifest-path rust/crates/openjarvis-python/Cargo.toml
make test     # build, then uv run pytest tests/ -n auto -q --tb=short -m "not live and not cloud and not hub"
make lint     # ruff check + ruff format --check on src/ and tests/
jarvis serve  # OpenAI-compatible API server; defaults to 127.0.0.1:8000 (ServerConfig in core/config.py)
```

`pyproject.toml`: package `OpenJarvis` (hatchling + hatch-vcs), Python `>=3.10,<3.14`, console scripts `jarvis = openjarvis.cli:main` and `openjarvis-eval = openjarvis.evals.cli:main`. There are optional extras (56 in `pyproject.toml`) (for example `server`, `dev`, `inference-cloud`, `inference-litellm`, `memory-faiss`, `speech`, `browser`, `sandbox-docker`, many `channel-*`).

For the branch: `export NG_ANDROID_SERIAL=<serial>`, then `jarvis phone maps`, `jarvis phone screen`, `jarvis phone calibrate --map google_messages`. Set `validated = true` and `validated_on` in the map only after a person has watched it work.

What I ran:
- `main`: `PYTHONPATH=src python -m pytest tests/mcp -q` gave 173 passed. The full suite needs the compiled Rust module and was not run; frontend tests were not run.
- `feat/real-sim-channel`: `PYTHONPATH=src python -m pytest tests/phone tests/channels/test_android_sim.py tests/cli/test_phone_cmd.py` gave 198 passed (after installing a few Python dependencies). These are mock-device tests; the branch's own `phone/README.md` says they satisfy no physical-device acceptance gate. The frontend tests of the branch were not run.

## Review on 2026-12-10

Read from the code on `main` (head 6bf2bc9 (2026-12-07)) and the GitHub history of every branch.

- **Last 24 hours (since 2026-12-09 12:40 UTC):** no commits on any branch and `main` did not move. One new branch appeared with a date inside the window: `backup/unpushed-20261210-fix-track-clones-needs-token (2026-11-29 commit 450058f)`. Its commit is older than the window and adds no new work; the GitHub API does not show who pushed it. No pull requests were opened or changed in the window.
- **Checks:** Spot checks against the code: `pyproject.toml` defines the `jarvis` and `openjarvis-eval` commands, the Makefile and workflows exist as listed, and 2,133 files are tracked. Correction to the Last month list below: the most recent README commit on `main` is #46 (2026-12-07, verified against the code), after #45. Dependabot opened and closed several update PRs on 2026-12-08 (outside the 24-hour window); PRs #38, #41, #43, #47, #48, #49 and #50 are still open.
- **Not run:** nothing was installed or started for this review; commands in this README come from files in the repo and are unverified unless stated.

## Last month

Commits on `main` since 2026-11-07:
- 2026-11-11: README added (`54b2c23`).
- 2026-11-28: `track-clones.yml` now runs only when the repository variable `TRACK_CLONES` is `true` (it needs the `TRAFFIC_TOKEN` secret) (#33).
- 2026-11-29: Dependabot-style bumps: a combined update (#34: GitHub Actions `setup-uv`, frontend packages, Tauri crates, `litellm` pin 1.98.0 to 1.110.2, Rust lock and Rust toolchain from 1.88 to 1.89), `datasets` 4.5.0 to 5.0.1 in `uv.lock` (#35), `motion` 12 to 13 (#36), `rand` 0.9 to 0.10 (#37).
- 2026-12-07: README rewritten (#45) and then verified against the code (#46).

Other branches (not reviewed in depth): `fix/track-clones-needs-token` (the CI guard), `claude/repo-code-analysis-y4n1k7` (README only), and about 12 `dependabot/*` and `cursor/*` update branches.

## Gaps and risks

- `main` is behind upstream; the phone work is only on a branch, so the box cannot get it from `main`.
- The Google Messages App Map is `validated = false` and the channel refuses it unless calibrating; nobody has recorded a calibration. Selector correctness, timing and carrier behaviour are not tested on hardware.
- The phone code belongs in `nextgent-platform` per the `deploy/ghost/README.md` of `nextgent-openjarvis`; two homes for the same idea.
- Reading replies by screen alignment is best-effort: when it cannot align it emits nothing, so a reply can be missed.
- The code does not implement YES, PIN or passkey approval; it only sends and reads text. No tiers exist in this repo.
- Not verified: the frontend Shell and TV pages in a running browser, ws-scrcpy wiring, and any behaviour on a real phone.
- `track-clones.yml` on branches other than `main` still has no guard.
- No secrets found by path. `.github/clone-stats/` holds traffic statistics from upstream's bot.
