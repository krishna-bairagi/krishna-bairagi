# Krishna Bairagi

**AI/ML Engineer — RL Environments, Multi-Agent Systems & GPU-Accelerated LLM Pipelines**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Krishna%20Bairagi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krishna-bairagi-bb1b11178/)
[![Email](https://img.shields.io/badge/Email-krishnabairagi2001%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:krishnabairagi2001@gmail.com)
[![Location](https://img.shields.io/badge/Location-Gurugram%2C%20India-1F2937?style=flat)](#)

AI/ML Engineer at **Ethara.AI** building production-grade Reinforcement Learning (RL) training environments, deterministic verifiers, multi-agent systems, and GPU-accelerated LLM inference & training pipelines.

---

### Core Focus

- **RL Training Environments & Agent Evaluation:** Authoring Harbor-format tasks, deterministic verifiers, rubrics, and multi-turn interaction protocols for long-horizon coding and multimodal agents (100–300 turns, 4M–8M token trajectories), calibrated with pass@k target bands and trajectory QC pipelines.
- **Rollout Infrastructure & Distributed GPU Training:** Running large-scale parallel rollouts across sandbox providers (Daytona, Modal, Blaxel, Novita, LangSmith) integrated with `prime-rl`, alongside distributed fine-tuning (DeepSpeed ZeRO-3, FSDP, LoRA/QLoRA) and high-throughput serving (vLLM, TensorRT) on A100/H100 clusters.
- **Multi-Agent, Voice AI & Production ML Systems:** Architecting stateful LangGraph workflows, hybrid RAG pipelines (OpenSearch, Qdrant, CLIP), real-time WebRTC voice agents (LiveKit, ElevenLabs, Amazon Connect), and computer vision systems (Grounding DINO, SAM, YOLO).

---

### Selected Engineering Work

| System | Scope & Impact | Stack |
|---|---|---|
| **Coding Agent RL Environment** | End-to-end Harbor-format taxonomy (Greenfield, Terminal, Code Security, Migration, DevOps) with difficulty stratification (Trivial → Expert), pass@8 calibration, and automated P50/P75/P90 trajectory QC | Harbor, Verifiers, `prime-rl`, vLLM, Daytona, Modal, Blaxel |
| **Infinity — GPU RL Environment** | Sandboxed multi-GPU tasks covering CUDA kernel optimization, custom op fusion, distributed-training debugging, and memory profiling with deterministic speedup & correctness verifiers | CUDA, NCCL, PyTorch, DeepSpeed, Harbor, A100/H100 |
| **Finthesis — RL Loan Underwriting** | Multi-agent RL orchestration for creditworthiness, fraud detection, and OCR document verification; LoRA/QLoRA fine-tuning of FinBERT and Llama models (-40% manual intervention) | TensorFlow, FinBERT, Llama, LoRA/QLoRA, A100 |
| **Multi-Agent E-Commerce & ERP AI** | 9-agent LangGraph StateGraph chatbot with Gemini + CLIP hybrid search and multi-layer guardrails; ensemble ERP forecasting (XGBoost, LightGBM, Prophet, ARIMA) across 100+ SKUs | LangGraph, FastAPI, OpenSearch, Qdrant, Gemini, PostgreSQL |
| **Autonomous Voice & Interview Agents** | Real-time ASR → LLM → TTS screening & outbound voice pipelines over WebRTC and WebSockets (saving 25 hrs/week in screening and -35% agent workload) | LiveKit, ElevenLabs, WebRTC, Amazon Connect, LangGraph |

---

### Featured Open Repositories

- **[Medical-Appointment-Scheduling-Agent](https://github.com/krishna-bairagi/Medical-Appointment-Scheduling-Agent)** — Conversational medical scheduling agent with FastAPI backend, React UI, Calendly-style slot recommendation, and TF-IDF RAG clinic FAQ retrieval.
- **[model-compression](https://github.com/krishna-bairagi/model-compression)** — End-to-end BERT → DistilBERT knowledge distillation pipeline for phishing site classification (teacher fine-tuning + compressed student distillation in PyTorch & Hugging Face).
- **[Agents](https://github.com/krishna-bairagi/Agents)** — Multimodal visual product quality inspection agent built with CrewAI and local Ollama vision models (`gemma3n`).

---

### Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Go, C++, SQL, Bash |
| **RL & Agent Environments** | Harbor, Verifiers, `prime-rl`, Terminal-Bench, PPO, DPO, GRPO, RLHF/RLAIF, Reward Modeling, Pass@k |
| **GPU & Distributed ML** | CUDA, NCCL, PyTorch (DDP, FSDP), DeepSpeed (ZeRO-3), vLLM, TensorRT, ONNX, LoRA/QLoRA, A100/H100 |
| **Sandboxes & Evals** | Daytona, Modal, Blaxel, Novita Sandbox, Docker, LangSmith, LLM-as-a-Judge, Weights & Biases, HF Hub |
| **LLM & Agents** | LangGraph, LangChain, CrewAI, AutoGen, OpenHands, Codex CLI, RAG, Gemini, Claude, GPT, Llama |
| **Voice, NLP & Vision** | LiveKit, ElevenLabs, WebRTC, Amazon Connect, Transformers, BERT/FinBERT, YOLO, Grounding DINO, SAM, CLIP |
| **Backend, Data & Cloud** | FastAPI, Next.js, React, PostgreSQL, OpenSearch, Qdrant, Redis, AWS (SageMaker, Lambda, EC2, Bedrock), GCP, Azure AI Foundry, Kubernetes |

---

### Background

- **AI/ML Engineer** — Ethara.AI *(Oct 2024 – Present)*
- **Software Engineer** — Ethara.AI *(Feb 2024 – Oct 2024)*
- **B.Tech in Computer Science** — Medicaps University, Indore *(2020 – 2024)*

Open to collaborating on **RL environments, deterministic verifiers, agent evaluation frameworks, and GPU/LLM inference tooling**.
