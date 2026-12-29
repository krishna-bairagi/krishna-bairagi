# Krishna Bairagi

**AI/ML Research Engineer — LLM Post-Training, Inference Optimization, Multi-Agent Systems, Hybrid Retrieval & Real-Time Voice AI**

[![Portfolio](https://img.shields.io/badge/Portfolio-krishna--bairagi--portfolio.vercel.app-111827?style=flat&logo=vercel&logoColor=white)](https://krishna-bairagi-portfolio.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Krishna%20Bairagi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krishna-bairagi/)
[![Email](https://img.shields.io/badge/Email-krishnabairagi2001%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:krishnabairagi2001@gmail.com)
[![Location](https://img.shields.io/badge/Location-Gurugram%2C%20India-1F2937?style=flat)](#)

AI/ML Research Engineer at **Ethara.AI** building production LLM post-training & inference pipelines (LoRA/QLoRA, DPO, GRPO/RLVR, speculative decoding), stateful multi-agent & hybrid RAG systems, and low-latency streaming voice AI across AWS, GCP, and Azure.

---

### Core Focus

- **LLM Post-Training & Inference:** LoRA/QLoRA fine-tuning, DPO/SimPO/GRPO (RLVR) with deterministic verifiers, speculative decoding, knowledge distillation, and INT8/INT4 quantization.
- **Multi-Agent Orchestration & Hybrid RAG:** Stateful LangGraph workflows, MCP tool routing with circuit breakers & guardrails, and dense + BM25 hybrid retrieval (Qdrant, OpenSearch).
- **Real-Time Voice AI:** End-to-end streaming voice pipelines (`ASR → LLM → TTS`) with LiveKit, WebRTC, ElevenLabs, barge-in handling, and sub-second latency telemetry.
- **Applied ML & MLOps:** Ensemble forecasting, RL-driven decision systems, computer vision pipelines, and streaming feature/drift monitoring.

### Featured Repositories

| Repository | Focus | Highlights | Stack |
|---|---|---|---|
| **[grpo-dpo-post-training-lab](https://github.com/krishna-bairagi/grpo-dpo-post-training-lab)** | LLM Post-Training | From-scratch PyTorch GRPO (RLVR), DPO, and SimPO trainers with deterministic verifiers, unbiased `pass@k`, and multi-GPU TRL recipes | PyTorch, GRPO, DPO, RLVR, TRL |
| **[llm-speculative-decoding-lab](https://github.com/krishna-bairagi/llm-speculative-decoding-lab)** | Inference Optimization | Lossless Leviathan/Chen rejection sampling, Medusa/SpecInfer tree verification, prefix-sharing paged KV-cache rollback, and adaptive `γ` control | PyTorch, NumPy, KV-Cache, LLM Inference |
| **[mcp-agent-orchestrator-sdk](https://github.com/krishna-bairagi/mcp-agent-orchestrator-sdk)** | Agent Infrastructure | Zero-dependency async MCP tool orchestration SDK with BM25 tool discovery, strict JSON Schema validation, injection guardrails, circuit breakers, and OTLP tracing | MCP, JSON-RPC 2.0, BM25, OpenTelemetry |
| **[langgraph-multi-agent-rag](https://github.com/krishna-bairagi/langgraph-multi-agent-rag)** | Multi-Agent RAG | Stateful LangGraph `StateGraph` pipeline with input/output guardrails, document grading, query-rewrite fallback, and running context summarization | LangGraph, FastAPI, Hybrid RAG |
| **[livekit-voice-agent-starter](https://github.com/krishna-bairagi/livekit-voice-agent-starter)** | Real-Time Voice AI | Streaming `ASR → LLM → TTS` starter with LiveKit, ElevenLabs, structured multi-turn dialogue state, barge-in recovery, and turn latency telemetry | LiveKit, WebRTC, ElevenLabs, Asyncio |
| **[qdrant-hybrid-search-toolkit](https://github.com/krishna-bairagi/qdrant-hybrid-search-toolkit)** | Hybrid Retrieval | Qdrant dense + stateful BM25 sparse search (`RRF` / `DBSF`), progressive fallback, and IR evaluator (`Recall@k`, `Precision@k`, `AP@k`, `MRR@k`, `NDCG@k`) | Qdrant, BM25, RRF, DBSF, NumPy |
| **[llm-post-training-studio-app](https://github.com/krishna-bairagi/llm-post-training-studio-app)** | Live Studio ([Demo](https://llm-post-training-studio-app.vercel.app)) | Interactive GRPO/DPO/SimPO alignment curves, 8B–70B LoRA/QLoRA GPU VRAM planner, and INT8/INT4 quantization SQNR & outlier lab | FastAPI, React, TypeScript, Vercel |
| **[langgraph-agent-studio-app](https://github.com/krishna-bairagi/langgraph-agent-studio-app)** | Live Studio ([Demo](https://langgraph-agent-studio-app.vercel.app)) | Interactive cyclic `StateGraph` debugger with checkpoint time-travel, state forking, HITL interrupts, and 10-scenario guardrail benchmark | FastAPI, React, TypeScript, Vercel |

> More projects & interactive demos: [Live Portfolio](https://krishna-bairagi-portfolio.vercel.app) · [All Repositories](https://github.com/krishna-bairagi?tab=repositories)

### Merged Open-Source Contributions
- **[agent0ai/agent-zero#2161](https://github.com/agent0ai/agent-zero/pull/2161)** — Gated `§§include(path)` file-read expansion across execution and response streaming on `text_editor:read` tool access permissions.
- **[coleam00/Archon#8480](https://github.com/coleam00/Archon/pull/8480)** & **[NanmiCoder/cc-haha#2282](https://github.com/NanmiCoder/cc-haha/pull/2282)** — Added `checkout_handoff.branch` forge merge observation & degraded-safe handoff launch-failure visibility in Archon, plus dual-stack IPv4/IPv6 loopback OAuth listening in `AuthCodeListener`.
- **[rohitg00/agentmemory#2093](https://github.com/rohitg00/agentmemory/pull/2093)** — Normalized `nameIndexKey` with backward-compatible legacy owner reconciliation, rejected self-loop edges across extraction & persistence, and parsed body-form `<relationship>` XML.
- **[LibreChat-AI/LibreChat#21590](https://github.com/LibreChat-AI/LibreChat/pull/21590)** — Replaced throwing getters on contextified jsdom globals (`caches`/`localStorage`) with data-property/spy mocks so Node `v26.9+` cannot swallow `SecurityError` assertions.
- **[heygen-com/hyperframes#10974](https://github.com/heygen-com/hyperframes/pull/10974)** — Rebuilt repeated-selector handling in `upsertCssRule` on comment/string/`@media`-aware parsing so non-null edits target the last top-level rule and `null` removals clear all matches cleanly.
- **[cheaper-inference/OmniRoute#24289](https://github.com/cheaper-inference/OmniRoute/pull/24289)** & **[#24209](https://github.com/cheaper-inference/OmniRoute/pull/24209)** — Added opt-in Codex plaintext collaboration rewrite across HTTP SSE/JSON & WebSocket paths, and guarded `closeDbIfOpen()` with `getExistingDbInstance()` to prevent eager DB path freezing in tests.
- **[CherryHQ/cherry-studio#30520](https://github.com/CherryHQ/cherry-studio/pull/30520)** & **[#30324](https://github.com/CherryHQ/cherry-studio/pull/30324)** — Added abort-safe CDN `404` retry in `downloadImageAsBase64` for generated images, plus `safeJsonText<T>()` SQLite decoding and fail-closed `json_valid()` + NUL activation guards for malformed MCP server rows.
- **[jxxghp/MoviePilot#8136](https://github.com/jxxghp/MoviePilot/pull/8136)**, **[#8130](https://github.com/jxxghp/MoviePilot/pull/8130)**, **[#8128](https://github.com/jxxghp/MoviePilot/pull/8128)**, **[#8125](https://github.com/jxxghp/MoviePilot/pull/8125)**, **[#8117](https://github.com/jxxghp/MoviePilot/pull/8117)** & **[#8112](https://github.com/jxxghp/MoviePilot/pull/8112)** — Restored domain `MetaBase` before `AddDownloadAction` recognition, prioritized official TMDB `zh-CN`/`zh-SG` & Simplified Chinese titles, merged manual single recordings into `MetaMusic`, migrated StageAbove to `/bff/web/`, hardened `isolate_config_dir()` fail-closed checks, and rejected older PostgreSQL restore clients.
- **[espnet/espnet#7228](https://github.com/espnet/espnet/pull/7228)** — Reconstructed dataclasses via `fields()` instead of `astuple()` in `to_device`, preserving `init=False`, `kw_only`, and custom `Tuple` subclass fields.
- **[apache/superset#48669](https://github.com/apache/superset/pull/48669)** — Fixed `fDuration` in `superset-ui-core` so elapsed durations >= 24h no longer wrap modulo 24, preserving custom formats, escaped literals, and negative/fractional durations.
- **[kornia/kornia#7090](https://github.com/kornia/kornia/pull/7090)** — Aligned batched `BrownConradyTransform` camera parameters across higher-rank `(B, H, W, 2)` and unbatched `(2,)` inputs (48 CPU + CUDA tests).
- **[py-why/causal-learn#291](https://github.com/py-why/causal-learn/pull/291)** — Aligned node names in `mec_check`, fixed `BackgroundKnowledge` tier updates, and guarded non-extendable PDAGs in `pdag2dag`.
- **[decoderesearch/SAELens#856](https://github.com/decoderesearch/SAELens/pull/856)** — Applied `reshape_fn_out` in `MatryoshkaBatchTopKTrainingSAE` (`_iterable_decode` & `calculate_matryoshka_aux_loss`) for `hook_z` parity.
- **[obss/sahi#1571](https://github.com/obss/sahi/pull/1571)** & **[feast-dev/feast#7404](https://github.com/feast-dev/feast/pull/7404)** — Skipped empty/degenerate clipped polygons in `Coco.get_coco_with_clipped_bboxes()`, and returned CLIP projection dimension with empty-input handling in `MultiModalEmbedder`.
- **[mlfoundations/open_clip#1322](https://github.com/mlfoundations/open_clip/pull/1322)** & **[Neywa-Labs/mlx-audio#1344](https://github.com/Neywa-Labs/mlx-audio/pull/1344)** — Fixed per-sample `LogMelFrontend` `top_db` clamping & empty-waveform handling, and aligned `ISTFTCache` trimming/padding with `istft` and `compute_deltas_kaldi`.
- **[mistralai/mistral-common#594](https://github.com/mistralai/mistral-common/pull/594)** — Fixed `seed`/`random_seed` handling and voice dict validation in `from_openai` audio transcription/chat requests.
- **[huggingface/sentence-transformers#4644](https://github.com/huggingface/sentence-transformers/pull/4644)** — Fixed `NaN` / zero-division loss component logging in `BaseTrainer` when only scalar losses ran.
- **[ModelCloud/GPTQModel#10646](https://github.com/ModelCloud/GPTQModel/pull/10646)**, **[#10638](https://github.com/ModelCloud/GPTQModel/pull/10638)**, **[#10576](https://github.com/ModelCloud/GPTQModel/pull/10576)**, **[#10544](https://github.com/ModelCloud/GPTQModel/pull/10544)**, **[#10478](https://github.com/ModelCloud/GPTQModel/pull/10478)** & **[#10396](https://github.com/ModelCloud/GPTQModel/pull/10396)** — Preserved cumulative Macaq Hessian state & locking across repeated materialization/adoption, added BLT `cross_attn_layers` canonical checkpoint resolution, aligned AWQ GEMV_FAST oracle with FP64 quotient rounding, rejected non-exact FP32 bias narrowing in FTQ/FITQ `pack`, fixed monotonic NVFP4 E4M3 scale saturation, and preserved integer dtypes in GAR quantization.
- **[pyro-ppl/numpyro#2507](https://github.com/pyro-ppl/numpyro/pull/2507)** & **[Lightning-AI/litData#1017](https://github.com/Lightning-AI/litData/pull/1017)** — Propagated `NaN` to both HPDI bounds in `hpdi`/`summary`, and prevented crashes/dtype coercion in `default_collate` for mixed metadata, 64-bit IDs, and `np.bool_`.
- **[modelscope/FunASR#4150](https://github.com/modelscope/FunASR/pull/4150)** — Fixed EOS-only, zero-sum alpha, excess-fire, and in-place mutation edge cases in `ts_prediction_lfr6_standard`.
- **[neuml/txtai#1966](https://github.com/neuml/txtai/pull/1966)** — Run workflow finalizers on early exit/errors and handle mapping and empty-task workflows cleanly.
- **[QwenAudio/SenseVoice#380](https://github.com/QwenAudio/SenseVoice/pull/380)** — Fixed device placement and empty-input edge cases in `ctc_forced_align`.
- **[ludwig-ai/ludwig#4227](https://github.com/ludwig-ai/ludwig/pull/4227)** — Fixed gradient flow (`old_log_probs.detach()`), singleton-group `NaN` standard deviation, and the Schulman unbiased KL estimator in `grpo_loss` (`ludwig/modules/preference_loss.py`).
- **[wenet-e2e/wenet#2843](https://github.com/wenet-e2e/wenet/pull/2843)** & **[embeddings-benchmark/mteb#6431](https://github.com/embeddings-benchmark/mteb/pull/6431)** — Guarded `torch.randint` bounds in `add_optional_chunk_mask` on short streaming ASR chunks, and handled `None` document titles cleanly in `_corpus_to_dict`.
