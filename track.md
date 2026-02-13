# 5-Week Generative & Agentic AI Bootcamp
## Google Cloud Edition | For Experienced Software Engineers

**Audience**: Strong Python engineers, limited ML/AI background  
**Goal**: Production-ready AI engineers on GCP  
**Theme**: Context Engineering—prompting → RAG → agents

---

## Week 1: LLM Foundations & Prompt Engineering

**Objective**: Talk to AI effectively and safely

| Day | Topics | Lab |
|-----|--------|-----|
| 1 | Environment setup, `google-genai` SDK, model selection (Pro/Flash/Flash-Lite) | First Gemini API call |
| 2 | Prompt engineering: zero-shot → few-shot → chain-of-thought → structured output | Vertex AI Prompt Optimizer |
| 3 | Function calling, streaming, safety filters (4 harm categories) | Data extraction service |
| 4 | Multimodal: image, PDF, audio, video processing | Invoice/document processing |
| 5 | Cost management: `countTokens`, budget alerts, billing cutoff | Set up cost controls |

**Key Tools**: Gemini API, Vertex AI, Secret Manager  
**Assessment**: Build multimodal data extractor with safety filters and cost monitoring

---

## Week 2: RAG Pipelines & Grounding

**Objective**: Give AI your company's knowledge

| Day | Topics | Lab |
|-----|--------|-----|
| 1 | Embeddings (`gemini-embedding-001`), vector databases, AlloyDB + pgvector + ScaNN | Build vector store |
| 2 | Chunking strategies: fixed vs semantic vs layout-aware (critical for quality!) | Chunking comparison shootout |
| 3 | Grounding: Google Search, private data (Vertex AI Search), hybrid search | Research assistant with citations |
| 4 | RAG evaluation: RAGAS metrics (faithfulness, relevance, precision), Docker basics | Evaluation pipeline |
| 5 | RAG optimization challenge + Cloud Run deployment | Fix broken pipeline, deploy |

**Key Tools**: AlloyDB, Vertex AI Vector Search, RAGAS, Docker, Cloud Run  
**Assessment**: Achieve faithfulness >0.85, deploy to Cloud Run

---

## Week 3: Agentic AI with Google ADK

**Objective**: Give AI hands to take actions

| Day | Topics | Lab |
|-----|--------|-----|
| 1 | ADK fundamentals: `LlmAgent`, tools, `adk run`, `adk web` debugging | Weather agent |
| 2 | Multi-agent: `SequentialAgent`, `ParallelAgent`, `LoopAgent`, delegation | Proposal generator pipeline |
| 3 | Safety callbacks: `before_model_callback`, `before_tool_callback`, guardrails | **Red-team exercise**: attack partner's agent |
| 4 | Agentic RAG: agent decides when to retrieve, long-term memory (`VertexAiMemoryBankService`) | RAG-powered agent |
| 5 | CI/CD with Cloud Build, prompt regression testing, deployment | Deploy with evaluation gates |

**Key Tools**: Google ADK, Cloud Build, Cloud Run  
**Assessment**: Multi-agent system that passes red-team security review

---

## Week 4: Production Engineering & Hardening

**Objective**: Keep AI running reliably and securely

| Day | Topics | Lab |
|-----|--------|-----|
| 1 | Cloud Run deep-dive: timeout (3600s!), GPU (L4), cold starts, streaming | Configure production deployment |
| 2 | Observability: Cloud Trace, structured logging, metrics, dashboards | Build monitoring dashboard |
| 3 | Security: IAM least-privilege, Secret Manager, VPC Service Controls | **Red-team day**: find vulnerabilities |
| 4 | Evaluation: Vertex AI Evaluation Service, fine-tuning decision framework | Continuous eval pipeline |
| 5 | **Production Readiness Challenge**: Fix a broken prototype | Full hardening exercise |

**Key Tools**: Cloud Run, Cloud Monitoring/Logging/Trace, IAM, Secret Manager  
**Assessment**: Transform prototype into production-ready system

---

## Week 5: Capstone Project

**Objective**: Build a real team accelerator

### Capstone Options

| Project | Description | Business Value |
|---------|-------------|----------------|
| **Enterprise Knowledge Base** ⭐ | Search internal docs, proposals, case studies | Find past work in <30 sec vs 15+ min |
| **Support Escalation Agent** | Classify tickets, retrieve solutions, draft responses | 40% faster resolution |
| **Proposal Generator** | Research → outline → draft → review pipeline | First draft in 2 hrs vs 2 days |
| **Code Review Agent** | Security, style, docs, tests in parallel | 50% faster reviews |
| **Data Insights Agent** | Natural language → SQL → visualization → summary | Self-serve analytics |

### Capstone Week Structure

| Day | Focus |
|-----|-------|
| 1 | Team formation, project selection, architecture design, GCP setup |
| 2 | RAG pipeline + primary agent implementation |
| 3 | Multi-agent orchestration, safety callbacks, testing |
| 4 | Cloud Run deployment, CI/CD, observability, evaluation |
| 5 | Polish, documentation, **Demo Day presentations** |

### Evaluation Rubric (100 points)

| Category | Points | Key Criteria |
|----------|--------|--------------|
| Prompt & Agent Design | 20 | Clear prompts, elegant multi-agent decomposition |
| RAG Pipeline Quality | 20 | Semantic chunking, faithfulness >0.85 |
| Production Engineering | 20 | CI/CD, observability, proper configuration |
| Security & Responsible AI | 20 | Guardrails, passes red-team, least-privilege IAM |
| Business Value & Demo | 20 | Stakeholders want access immediately |

**Passing Score**: 70/100 (minimum 10 in each category)

---

## Key GCP Tools by Week

| Week | Primary Tools |
|------|---------------|
| 1 | Gemini API, Vertex AI, Secret Manager |
| 2 | AlloyDB + pgvector, Vertex AI Vector Search, Docker, Cloud Run |
| 3 | Google ADK, Cloud Build |
| 4 | Cloud Monitoring/Logging/Trace, IAM, VPC Service Controls |
| 5 | All of the above |

---

## Critical Success Factors

1. **"Tools are prompts"** — LLMs choose tools by name/description similarity
2. **Never use fixed-size chunking** — Up to 9% recall gap vs semantic chunking
3. **Set timeout to 3600s** — Default 300s kills AI workloads
4. **Safety callbacks everywhere** — Prompt injection is OWASP #1 for LLMs
5. **Evaluation in CI/CD** — Block deploys if quality scores drop
6. **Cost controls on Day 1** — GCP has no hard spending caps

---

## Program Outcomes

**Input**: Experienced software engineers curious about AI

**Output**: Production-ready AI engineers who can:
- Design RAG pipelines with proper chunking and evaluation
- Build multi-agent systems with ADK
- Deploy hardened AI services on Cloud Run
- Implement security guardrails and observability
- Create real business value with AI accelerators

---



