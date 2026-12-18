# Krishna Bairagi

**AI/ML Engineer — Multi-Agent Systems, Real-Time Voice AI, Computer Vision & Scalable ML Pipelines**

[![Portfolio](https://img.shields.io/badge/Portfolio-v0--krishna--bairagi.vercel.app-111827?style=flat&logo=vercel&logoColor=white)](https://v0-krishna-bairagi.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Krishna%20Bairagi-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/krishna-bairagi-bb1b11178)
[![Email](https://img.shields.io/badge/Email-krishnabairagi2001%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:krishnabairagi2001@gmail.com)
[![Location](https://img.shields.io/badge/Location-Gurugram%2C%20India-1F2937?style=flat)](#)

AI/ML Engineer at **Ethara.AI** architecting production-grade multi-agent systems, real-time voice AI pipelines, computer vision & NLP solutions, and cloud-native ML infrastructure across AWS, GCP, and Azure.

---

### Core Focus

- **Multi-Agent AI & LLM Orchestration:** Stateful LangGraph & LangChain workflows, RAG, hybrid multimodal search (Gemini + CLIP embeddings with OpenSearch & Qdrant), context summarization, multi-layer safety guardrails, and LoRA/QLoRA fine-tuning.
- **Real-Time Voice AI:** End-to-end streaming voice pipelines (`ASR → LLM → TTS`) using LiveKit, ElevenLabs, WebRTC, Amazon Connect, and WebSockets for autonomous screening, outbound calls, and customer support.
- **Applied ML, NLP & Computer Vision:** Ensemble time-series forecasting (XGBoost, LightGBM, Prophet, ARIMA, Holt-Winters), RL-driven decision systems (TensorFlow), transformer NLP (BERT, FinBERT, DistilBERT), and zero-shot/real-time CV (Grounding DINO, SAM, YOLO, OpenCV, VLLM, OCR).
- **Scalable Backend & Cloud Infrastructure:** High-throughput FastAPI & Next.js services, serverless AWS (SageMaker, Lambda, EC2, S3, Bedrock) & GCP deployments, Apache Kafka/Spark ETL pipelines, Docker, ONNX, and TensorRT.

---

### Selected Production Projects

| Project | Summary & Impact | Stack |
|---|---|---|
| **AI-Powered E-Commerce Chatbot** | Stateful 9+ agent LangGraph StateGraph pipeline (Router, Search, Image Gen, Comparison, Layout Analysis) with Gemini (768d) + CLIP (512d) hybrid OpenSearch retrieval, running summarization, and multi-layer guardrails | LangGraph, LangChain, Gemini, FastAPI, OpenSearch, CLIP, RAG |
| **ERP — AI Business Intelligence Platform** | Ensemble forecasting (XGBoost, LightGBM, Prophet, ARIMA, Holt-Winters) across 100+ SKUs, 5 Amazon FBM/FBA ML predictors, 3-agent Gemini 2.5 Flash payment reconciliation, and Gemini 2.0 Flash OCR + 3-way PO matching via Qdrant (3072d) | FastAPI, XGBoost, LightGBM, Prophet, Gemini, Qdrant, PostgreSQL |
| **AI Interview Agent** | Autonomous technical & behavioral screening agent over real-time WebRTC audio with dynamic question generation and LangGraph evaluation state machine (**saving 25 hrs/week**) | LiveKit, LangGraph, WebRTC, ASR, TTS, LLM |
| **Kuberha App — Retail Automation** | Mobile retail billing, cataloging & inventory automation fusing Grounding DINO zero-shot detection, SAM segmentation, image slicing, and VLLM function-calling over a vector DB | Grounding DINO, SAM, VLLM, Vector DB, FastAPI, OCR |
| **Finthesis — RL Loan Underwriting** | Multi-agent underwriting system combining TensorFlow RL decision optimization (**-40% manual intervention**), FinBERT/GPT/Llama benchmarking, and OCR document verification (**+30% workflow efficiency**) | TensorFlow, RL, FinBERT, OCR, NLP, Multi-Agent |
| **VoisSync — Voice Support Chatbot** | Real-time customer support voice assistant combining fine-tuned BERT/DistilBERT intent & entity extraction with sub-second ElevenLabs TTS synthesis | NLU, ElevenLabs, Transformers, BERT, TTS |

---

### Featured Open Repositories

- **[langgraph-multi-agent-rag](https://github.com/krishna-bairagi/langgraph-multi-agent-rag)** — Production-oriented stateful multi-agent RAG pipeline built with LangGraph `StateGraph`, hybrid lexical+dense retrieval, multi-layer safety guardrails, running conversation summarization, and FastAPI endpoints.
- **[livekit-voice-agent-starter](https://github.com/krishna-bairagi/livekit-voice-agent-starter)** — Real-time Voice AI starter (`ASR → LLM → TTS`) built around LiveKit, ElevenLabs, structured multi-turn dialogue state machines (screening & support workflows), barge-in handling, and turn-level latency telemetry.
- **[qdrant-hybrid-search-toolkit](https://github.com/krishna-bairagi/qdrant-hybrid-search-toolkit)** — Qdrant hybrid search & retrieval evaluation toolkit combining dense embeddings + stateful BM25 sparse vectors, RRF/DBSF fusion, progressive fallback, and `Recall@k` / `Precision@k` / `MRR@k` / `NDCG@k` benchmarking.
- **[Medical-Appointment-Scheduling-Agent](https://github.com/krishna-bairagi/Medical-Appointment-Scheduling-Agent)** — Conversational medical scheduling agent with FastAPI backend, React UI, Calendly-style slot recommendation, Gemini rewrite, and TF-IDF RAG clinic FAQ retrieval.
- **[model-compression](https://github.com/krishna-bairagi/model-compression)** — End-to-end BERT → DistilBERT knowledge distillation pipeline for phishing site classification (teacher fine-tuning + compressed student distillation in PyTorch & Hugging Face).
- **[Agents](https://github.com/krishna-bairagi/Agents)** — Multimodal visual product quality inspection agent built with CrewAI and local Ollama vision models (`gemma3n`).

---

### Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, C++, SQL |
| **AI / ML & Deep Learning** | TensorFlow, PyTorch, Keras, scikit-learn, XGBoost, LightGBM, Prophet, ARIMA, Holt-Winters, PySpark, NumPy, Pandas |
| **LLM & Agents** | LangGraph, LangChain, RAG, CrewAI, AutoGen, LoRA/QLoRA Fine-Tuning, Gemini, GPT, LangSmith |
| **NLP & Computer Vision** | BERT, FinBERT, DistilBERT, Transformers, YOLO, OpenCV, Grounding DINO, SAM, CLIP, VLLM, OCR, TF-IDF |
| **Voice AI & Real-Time** | LiveKit, ElevenLabs, ASR, TTS, WebRTC, Amazon Connect, WebSockets, Streaming Pipelines |
| **Cloud, Inference & DevOps** | AWS (SageMaker, Lambda, EC2, S3, Bedrock), GCP, Azure AI Foundry, FastAPI, Next.js, Docker, ONNX, TensorRT, Apache Kafka, Apache Spark, CI/CD |
| **Databases & Vector Search** | PostgreSQL, OpenSearch, Qdrant, MongoDB, Elasticsearch, Redis, Firebase |

---

### Experience & Education

- **AI/ML Engineer** — Ethara.AI, Gurugram *(Oct 2024 – Present)*
- **Software Engineer** — Ethara.AI, Gurugram *(Feb 2024 – Oct 2024)*
- **B.Tech in Computer Science** — Medicaps University, Indore *(2020 – 2024)*

Open to collaborating on **multi-agent frameworks (LangGraph/CrewAI), real-time voice AI (LiveKit), LLM inference & model compression, and applied ML systems**.
