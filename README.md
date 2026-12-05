# Maxim Kukhto · [@kukhtik](https://github.com/kukhtik)

**Python / AI-ML engineer** — agentic systems · offline RAG · tool-verification loops · numerical engineering.
Remote · Mogilev, Belarus · [linkedin.com/in/max-kukhto-517091337](https://www.linkedin.com/in/max-kukhto-517091337/) · maxkukhto@gmail.com

I build systems where an LLM's output has to survive a machine check — test oracles, checksum-pinned files, measured latency, spend caps. Every number below comes from a measured run; the full showcase with screenshots is [**Open_space**](https://github.com/kukhtik/Open_space).

## Selected work

- **Hybrid agent harness** ([in Open_space](https://github.com/kukhtik/Open_space)) — verification-first execution: a frozen task card with a hidden expected value, a model-free oracle that recomputes from the repository, a verifier that is never the executor's model, and fail-closed gates — **9 accepted cards, 7/7 independent passes, 8/8 oracle matches**, chosen against four earlier topologies measured on the same cards.
- **Agent harness — core/desktop stability & security** — 21 merged reform branches with CI + independent model review, plus the runbook for a multi-profile gateway (one bot, 13 agent profiles, DM-topic routing). The core is proprietary; the architecture and the measured numbers are in [**Open_space**](https://github.com/kukhtik/Open_space).
- **[engineer-companion](https://github.com/kukhtik/engineer-companion)** — offline RAG over linear-accelerator documentation: **21,214 facts** catalogued, **96/100** on a 100-case evidence benchmark, **p50 130 ms / p95 1,193 ms** on CPU (hybrid LanceDB + BM25, local embeddings + reranker).
- **[RIGGER](https://github.com/kukhtik/RIGGER)** — AI auto-rigging: 3D model or screenshots → VRM 1.0 (53-bone skeleton, RBF/Laplacian skin weights, 17 expressions, perceptual QA gates).
- **[cad](https://github.com/kukhtik/cad)** — field-sketch photo → DXF built on the firm's own template (444 named blocks, 8-step pipeline). The repo publishes a measured run, both verdicts included: 24 blocks placed, precision 0.833 / recall 0.909, internal acceptance **PASS**, reference-etalon control **FAIL** on 4 criticals.
- **[alfa-connectome-research](https://github.com/kukhtik/alfa-connectome-research)** — 60 days solo on a streaming order-book challenge: 104 submissions, **0.66038 public (282/5841)**, 86 closed research axes, every number reproducible from the artifacts.
- **[neuro-property-trade](https://github.com/kukhtik/neuro-property-trade)** — deterministic board-game engine (Godot 4): append-only event log, AI seats submit intents the engine validates — 428 headless tests green.
- **[Open_space](https://github.com/kukhtik/Open_space)** — the full portfolio: agent orchestration with machine acceptance, a commercial geodetic-calibration desktop product, CV abris → DWG pipeline, a live serverless Telegram product ([@PenaPivo_bot](https://t.me/PenaPivo_bot)), AI video pipeline with cost governance, systematic trading research — each with screenshots and measured results.

## Toolbox

Python · FastAPI · LanceDB / BM25 / SQLite / PostgreSQL · llama.cpp / GGUF / ONNX Runtime · PySide6 / PyQt6 / QML · React / TypeScript · Cloudflare Workers / D1 / R2 · Docker · Linux / WSL · pytest + CI quality gates · Java 21 · GDScript / Godot 4
