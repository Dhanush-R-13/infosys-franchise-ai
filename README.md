# FranchiseOps AI

**Infosys Springboard Internship 7.0 · Batch 4**  
**Project:** FranchiseOps AI — an intelligent, multi-agent franchise operations platform  

---

## Contents

- [1. Project overview](#1-project-overview)
- [2. Problem and proposed solution](#2-problem-and-proposed-solution)
- [3. Main features](#3-main-features)
- [4. AI agents and orchestration](#4-ai-agents-and-orchestration)
- [5. AI Copilot: SQL, agents, RAG and taught answers](#5-ai-copilot-sql-agents-rag-and-taught-answers)
- [6. Digital Twin and simulators](#6-digital-twin-and-simulators)
- [7. Architecture](#7-architecture)
- [8. Technology stack](#8-technology-stack)
- [9. Repository structure](#9-repository-structure)
- [10. Run in Google Colab](#10-run-in-google-colab)
- [11. Run with Docker](#11-run-with-docker)
- [12. Hardware profiles: FULL, LITE and OFF](#12-hardware-profiles-full-lite-and-off)
- [13. Roles and demo accounts](#13-roles-and-demo-accounts)
- [14. Knowledge base and Copilot teaching data](#14-knowledge-base-and-copilot-teaching-data)
- [15. Screenshot evidence](#15-screenshot-evidence)
- [16. Python dependencies](#16-python-dependencies)
- [17. What was built](#17-what-was-built)
- [18. Team and mentor](#18-team-and-mentor)
- [19. Problems faced and resolutions](#19-problems-faced-and-resolutions)
- [20. Limitations and future work](#20-limitations-and-future-work)
- [21. Licence](#22-licence)

---

## 1. Project overview

FranchiseOps AI is a decision-support and operations-management application for a franchise network. It brings together operational data, specialist AI agents, a policy-aware action workflow, an AI Copilot, a knowledge base and what-if simulators in one web dashboard.

The platform is designed to help franchise stakeholders identify outlet-level issues earlier, understand the evidence behind operational risks, decide what should happen next and retain an auditable record of actions and approvals.

**Project status:** The current deliverable is a working demonstration using seeded and simulated operational data, with data-feed endpoints and import facilities for external records. Unless a real point-of-sale, HR, inventory or other business integration has been configured, dashboard metrics should be described as demonstration data—not as verified live figures from an external franchise business.

## 2. Problem and proposed solution

### Problem

Franchise operations commonly spread information across separate sales, inventory, workforce, marketing, customer-feedback and compliance systems. This can make it difficult for a central operations team to:

- spot emerging risks across multiple outlets;
- distinguish isolated incidents from recurring operational problems;
- connect stock, staffing, sales, audit and customer-feedback signals;
- decide which proposed actions can be automated and which require approval;
- find the policy or procedure that supports a decision; and
- preserve accountability for approvals, changes and follow-up work.

### Solution

FranchiseOps AI combines operational monitoring and decision support in a single application:

1. **Collect and organise data** from the application database, seeded demonstration data, CSV/JSON imports and configured data feeds.
2. **Analyse the operation** with eight specialist agents and a coordinating Intelligence Engine.
3. **Prioritise findings** using outlet health scoring, risk levels and action recommendations.
4. **Govern actions** through role-based access, approval chains, policy controls and audit history.
5. **Answer questions** through a Copilot that can use read-only SQL, agent findings, retrieved knowledge and administrator-taught answers.
6. **Explore scenarios** using six what-if simulators in the Digital Twin without changing the live operational database.

---

## 3. Main features

| Area | What it provides |
|---|---|
| Command Center / Home | Network-level KPIs, outlet health, open actions, alerts, trends and a live operational map. |
| Outlet management | Outlet profiles, performance tiers, health drill-downs and outlet-level trends. |
| Inventory operations | Stock cover, demand signals, stockout risk, reorder recommendations and purchase-order workflow. |
| Workforce operations | Attendance, overtime, staffing risk and modelled attrition probability. |
| Marketing | Campaign performance, customer segments, conversion and ROI analysis. |
| Audit and compliance | Inspection records, audit scores, findings and corrective-action workflow. |
| Sentiment and feedback | Customer ratings, complaint themes, sentiment signals and service-recovery actions. |
| Live map | Geographic view of outlets, health status and open operational tickets. |
| Data Feed Center | Validated ingestion endpoints and import paths for supported business records. |
| Approvals and actions | Proposed actions, approval queues, policy gates, ownership, escalation and audit trail. |
| AI Copilot | Natural-language access to operational SQL answers, agent analysis, knowledge retrieval and taught Q&A. |
| Knowledge Base | Built-in sample SOP documents plus uploaded/imported knowledge passages. |
| Digital Twin | Six what-if simulators for inventory, workforce, outlet P&L, marketing, sentiment and audit. |
| Admin | Runtime/GPU diagnostics, user management, role access, Copilot teaching, Copilot insights, system checks and data governance. |
| Reports and notifications | On-demand reports and notification workflows; email or third-party channels require their integrations and credentials to be configured. |

The application also includes user registration, profile management, account locking, outlet-scoped access and a backend-enforced safeguard that prevents the final remaining Admin account from being demoted or deleted.

## 4. AI agents and orchestration

The Franchise domain registers **eight specialist agents**. The planner selects agents based on the question or scheduled cycle. Findings are aggregated by the Intelligence Engine; re-planning rules can invoke additional agents when the initial findings indicate elevated risk.

| Agent | Responsibility | Main method / evidence |
|---|---|---|
| **Outlet** | Evaluates outlet performance and groups outlets into performance tiers. | K-Means-based outlet segmentation and operational metrics. Contributes 30% of the configured health score. |
| **Inventory** | Identifies low stock cover, demand risk and replenishment needs. | Demand/coverage calculations, lead-time checks and reorder rules. Contributes 20% of the health score. |
| **Staff / Workforce** | Analyses workforce attendance, overtime and employee attrition risk. | Logistic Regression attrition model plus attendance and staffing rules. Contributes 20% of the health score. |
| **Marketing** | Reviews campaign performance and customer segments; suggests campaign or budget actions. | Campaign ROI calculations and K-Means customer segmentation. Contributes 15% of the health score. |
| **Audit** | Evaluates inspection results and flags compliance failures requiring remediation. | Threshold-based audit classification and corrective-action rules. Contributes 15% of the health score. |
| **Feedback** | Detects sentiment and recurring customer complaint themes. | VADER sentiment scoring and issue-category analysis. |
| **Anomaly** | Flags unusual operational patterns for review. | Isolation Forest and explicit threshold checks over available operational signals. |
| **Digest** | Consolidates operational findings into a management/weekly digest. | Agent-result aggregation and summary generation. |

### Orchestration and health score

The planner starts the relevant agents and can re-plan based on risk. For example, inventory risk can trigger Marketing analysis; a high audit risk can add Staff and Feedback analysis; and an outlet risk can add Inventory and Staff analysis.

The configured outlet health score is:

```text
Health Score = 0.30 × Outlet
            + 0.20 × Inventory
            + 0.20 × Staff
            + 0.15 × Marketing
            + 0.15 × Audit
```

Feedback, Anomaly and Digest add specialist findings, alerts or summaries; they are not additional weighted terms in this health-score formula.

### Action governance

Agent findings can create proposed or open actions. The policy layer determines whether a supported action may proceed automatically or must wait for human approval. Approval chains, four-eyes checks, ownership, SLAs, escalations and audit records are used for governed decisions. A proposal or ticket should not be described as a completed external action unless its execution handler actually ran successfully.

## 5. AI Copilot: SQL, agents, RAG and taught answers

The Copilot routes questions to the evidence source best suited to the request. It combines several distinct answer paths rather than treating every question as a document-search request.

### 5.1 Read-only SQL and operational data

- Uses the application database and whitelisted/read-only query logic to answer supported operational questions.
- Handles counts, rankings, comparisons, outlet-level values and other structured metrics.
- Can return a result table and automatically render a chart when the result is suitable.
- Numeric answers should be grounded in the returned database evidence, not generated from guesswork.

### 5.2 Agent-assisted analysis

- Routes questions that require explanation, prioritisation or recommendations through relevant agent findings.
- Uses the latest decision/agent-cycle evidence or triggers a new cycle when required by the runtime logic.
- Can provide an agent trace showing which specialist agents contributed to the answer.

### 5.3 RAG knowledge retrieval and citations

- Retrieves passages from the built-in knowledge pack and any imported/uploaded documents.
- Uses keyword retrieval (BM25), dense semantic retrieval, hybrid ranking/RRF and a cross-encoder reranker where the relevant models are available.
- Supplies retrieved passages as evidence for the Copilot's response and returns source citations when those passages support the answer.
- Supports user-owned uploaded knowledge with ownership/access checks.

The eight built-in Franchise documents are **illustrative sample SOP/policy content** stored in `app/kb_pack.py`. They are not a substitute for an organisation's approved policies or official legal/regulatory sources. Add and validate the actual documents required for a real deployment.

### 5.4 Taught answers

- Unanswered or weakly answered questions can be recorded in the Copilot backlog.
- An administrator can provide a reviewed answer and keywords through **Admin → Teach Copilot**.
- A taught answer is stored separately from uploaded RAG documents and can be matched to later questions or rephrased queries.
- Taught answers should be reviewed and grounded before being added; a taught answer is not an independent source of legal or regulatory authority.

### 5.5 Copilot Insights and answer-rate interpretation

The Admin → Copilot insights page reports total logged questions, answer routes, unanswered questions, feedback and an **Answered exactly (SQL)** percentage. The displayed exact-answer percentage is calculated from the `exact` and `exact+llm` route counts divided by the total logged questions.

## 6. Digital Twin and simulators

The Digital Twin exposes six Franchise what-if simulators. Each simulator evaluates a scenario against a private simulated snapshot and re-runs the related agent(s); it is intended to leave the live operational database unchanged.

| Simulator | What can be tested | Main outputs / agent connection |
|---|---|---|
| **Inventory** | Demand changes, supplier delays, demand volatility and outlet selection. | Simulates 100 30-day futures per SKU; analyses fill rate, lost sales, safety buffer and replenishment. Re-runs Inventory. |
| **Workforce** | Staff absence, overtime capacity and temporary-worker coverage. | Estimates staffing gaps, overtime/temp coverage and workforce consequences. Re-runs Staff. |
| **Outlet P&L** | Demand change, price change and cost inflation. | Compares profit/margin outcomes and loss-making outlets. Re-runs Outlet and Anomaly. |
| **Marketing budget** | Total budget changes and diminishing-return assumptions. | Compares conversion/ROI and channel-level budget allocation. Re-runs Marketing. |
| **Reviews and rating** | Negative review share and new review volume. | Estimates rating/CSAT movement, revenue risk and recovery needs. Re-runs Feedback. |
| **Audit readiness** | Stricter pass marks, additional violations, fine assumptions and remediation time. | Estimates next-audit failure risk, fine exposure and remediation workload. Re-runs Audit. |

**Simulator coverage note:** There are eight agents but six dedicated Franchise simulator tabs. Digest and Anomaly do not have separate simulator tabs in the current `SIMDEF` configuration; Anomaly is also re-run by the Outlet P&L simulator. Do not invent an individual Simulator tab for every agent in the evidence pack.

## 7. Architecture

```mermaid

flowchart TB

    %% =====================================================
    %% HOST MACHINE
    %% =====================================================
    subgraph HOST["HOST MACHINE"]
        direction LR
        USERS["Users<br/>Admin · Franchise Owner<br/>Store Manager · Staff · Customer"]
        OS["Windows 10 / 11<br/>Docker Desktop · WSL 2"]
        GPU["NVIDIA GPU<br/>RTX 4050 · 6 GB VRAM"]
    end

    %% =====================================================
    %% DOCKER IMAGE BUILD
    %% =====================================================
    subgraph BUILD["DOCKER IMAGE BUILD"]
        direction LR
        DF["Dockerfile<br/>CUDA 12.4.1 Runtime<br/>Python 3.10"]
        DEPS["Install Dependencies<br/>PyTorch 2.5.1 + cu124<br/>requirements.txt"]
        IMAGE["Docker Image<br/>franchiseops-ai:notebook"]
        DF --> DEPS --> IMAGE
    end

    %% =====================================================
    %% DOCKER COMPOSE DEPLOYMENT
    %% =====================================================
    subgraph DEPLOY["DOCKER COMPOSE DEPLOYMENT"]
        direction TB

        COMPOSE["docker-compose.yml<br/>Port Mapping: 8000:8000<br/>NVIDIA GPU Reservation<br/>Environment Variables<br/>Restart Policy · Health Check"]

        subgraph APP["SINGLE DOCKER CONTAINER: app"]
            direction TB

            ENTRY["Docker Entrypoint<br/>Directory Preparation<br/>Admin Synchronization"]

            subgraph PROCESSES["APPLICATION PROCESSES"]
                direction LR

                API["FastAPI Server<br/>Uvicorn · Single Worker<br/>Web UI · REST APIs"]

                WORKER["Background Worker<br/>worker.py<br/>Runtime · Scheduling<br/>Agent Cycles · Escalation<br/>Background Feed Tasks"]
            end

            ENTRY --> API
            API -->|"Starts subprocess"| WORKER

            %% Authentication and frontend
            subgraph ACCESS["WEB APPLICATION AND ACCESS CONTROL"]
                direction LR
                UI["Web Dashboard<br/>HTML · CSS · JavaScript"]
                AUTH["Authentication<br/>JWT Sessions"]
                RBAC["Role-Based Access Control<br/>Backend Permissions<br/>Role-Specific Navigation"]
                UI --> API
                API --> AUTH --> RBAC
            end

            %% GPU and models
            subgraph AI_MODELS["GPU MODEL MANAGER · gpu.py"]
                direction TB
                MODEL["AI Model Manager<br/>CUDA Detection · VRAM Monitoring"]
                QWEN["Qwen 2.5 Instruct<br/>LLM · Response Generation"]
                NLLB["NLLB-200<br/>Multilingual Translation"]
                EMBED["Sentence Transformer<br/>Multilingual Embeddings"]
                RERANK["Cross-Encoder<br/>Passage Reranking"]

                MODEL --> QWEN
                MODEL --> NLLB
                MODEL --> EMBED
                MODEL --> RERANK
            end

            API --> MODEL

            %% AI COPILOT
            subgraph COPILOT["AI COPILOT"]
                direction TB
                QUESTION["User Question"]
                LANG["Language Detection<br/>Optional Translation"]
                ROUTER["Copilot Query Processing<br/>Intent Routing"]

                SQL["Read-Only SQL Analyst<br/>Operational Data Queries"]
                AGENT_CONTEXT["Agent-Based Analysis<br/>Current Decisions · Findings"]
                TAUGHT["Taught Q&A Retrieval<br/>Previously Taught Answers"]

                subgraph RAG["HYBRID RAG PIPELINE"]
                    direction LR
                    BM25["BM25<br/>Keyword Retrieval"]
                    DENSE["Dense Retrieval<br/>Semantic Embeddings"]
                    FUSION["Reciprocal Rank Fusion<br/>Candidate Fusion"]
                    RERANK_STEP["Cross-Encoder<br/>Reranking"]
                    SOURCES["Retrieved Knowledge<br/>Chunks · Source Metadata"]

                    BM25 --> FUSION
                    DENSE --> FUSION
                    FUSION --> RERANK_STEP --> SOURCES
                end

                EVIDENCE["Grounded Evidence<br/>SQL · Agents · RAG · Taught Answers"]
                GENERATE["Response Generation<br/>Qwen LLM When Available"]
                OUTPUT["Copilot Response<br/>Citations · Sources<br/>Tables · Charts"]
                TRANSLATE["Optional NLLB Translation"]

                QUESTION --> LANG --> ROUTER

                ROUTER --> SQL
                ROUTER --> AGENT_CONTEXT
                ROUTER --> TAUGHT
                ROUTER --> BM25
                ROUTER --> DENSE

                SQL --> EVIDENCE
                AGENT_CONTEXT --> EVIDENCE
                TAUGHT --> EVIDENCE
                SOURCES --> EVIDENCE

                EVIDENCE --> GENERATE --> OUTPUT
                OUTPUT --> TRANSLATE
            end

            API --> QUESTION
            AGENT_CONTEXT -.-> ORCHESTRATOR
            QWEN -.-> GENERATE
            NLLB -.-> LANG
            NLLB -.-> TRANSLATE
            EMBED -.-> DENSE
            RERANK -.-> RERANK_STEP

            %% AGENT ORCHESTRATION
            subgraph MULTIAGENT["LANGGRAPH AGENT ORCHESTRATION"]
                direction TB

                TRIGGER["Cycle Trigger<br/>Scheduled · Event-Driven<br/>Manual · Copilot Request"]
                PLANNER["Planner<br/>Select Applicable Agents"]
                EXECUTOR["Agent Execution<br/>Run Next Queued Agent"]

                subgraph AGENTS["EIGHT SPECIALIST AGENTS"]
                    direction LR
                    OUTLET["Outlet Agent"]
                    INVENTORY["Inventory Agent"]
                    STAFF["Staff Agent"]
                    MARKETING["Marketing Agent"]
                    AUDIT["Audit Agent"]
                    FEEDBACK["Feedback Agent"]
                    ANOMALY["Anomaly Agent"]
                    DIGEST["Digest Agent"]
                end

                REPLAN{"Additional Agents<br/>Required?"}
                ENGINE["Intelligence Engine<br/>Aggregate Agent Findings<br/>Calculate Outlet Health<br/>Generate Decisions"]
                TRIGGER --> PLANNER --> EXECUTOR
                EXECUTOR --> AGENTS
                AGENTS --> REPLAN
                REPLAN -->|"Yes · Re-plan"| EXECUTOR
                REPLAN -->|"No"| ENGINE
            end

            WORKER --> TRIGGER
            API -->|"Manual cycle"| TRIGGER
            API -->|"Refresh stale analysis"| TRIGGER

            %% POLICY AND APPROVAL
            subgraph GOVERNANCE["POLICY AND ACTION GOVERNANCE"]
                direction TB
                POLICY["Policy Gate<br/>Autonomy Rules"]
                ROUTE_ACTION{"Action Mode?"}
                AUTO["Automatic Action<br/>Execute When Permitted"]
                HUMAN["Human Approval Chain<br/>Role-Based Sign-Off"]
                APPROVED["Approved Action<br/>Execute Action Handler"]
                AUDITLOG["Audit Log<br/>Decisions · Actions<br/>Approvals · User Activity"]

                ENGINE --> POLICY --> ROUTE_ACTION
                ROUTE_ACTION -->|"Auto"| AUTO
                ROUTE_ACTION -->|"Approval Required"| HUMAN
                HUMAN -->|"Approved"| APPROVED
                HUMAN -->|"Rejected"| AUDITLOG
                AUTO --> AUDITLOG
                APPROVED --> AUDITLOG
            end

            %% DIGITAL TWIN
            subgraph TWIN["DIGITAL TWIN AND SIX SIMULATORS"]
                direction TB
                SCENARIO["Scenario Input"]
                SNAPSHOT["Private Copy of Operational Data<br/>Live Database Remains Unchanged"]

                subgraph SIMULATORS["WHAT-IF SIMULATORS"]
                    direction LR
                    SIM_INV["Inventory"]
                    SIM_STAFF["Workforce"]
                    SIM_PNL["Outlet P&L"]
                    SIM_MKT["Marketing"]
                    SIM_SENT["Sentiment"]
                    SIM_AUDIT["Audit"]
                end

                RESULTS["Simulation Results<br/>Predicted Impact · Comparisons<br/>Uncertainty Ranges"]
                OPTIONAL["Optional Agent Re-Execution<br/>on the Private Scenario Copy"]
                PROPOSAL["Scenario Recommendation<br/>Optional Approval Request"]

                SCENARIO --> SNAPSHOT --> SIMULATORS
                SIMULATORS --> RESULTS
                RESULTS --> OPTIONAL
                RESULTS --> PROPOSAL
            end

            API --> SCENARIO
            OPTIONAL -.-> EXECUTOR
            PROPOSAL -.-> HUMAN

            %% DATA FEED CENTER
            subgraph FEEDS["DATA FEED CENTER"]
                direction TB
                INPUTS["External Data Inputs<br/>CSV · JSON · URL · API"]
                VALIDATE["Data Validation<br/>Quality Checks · Rejected Rows"]
                INGEST["Data Ingestion<br/>Feed History · Entity Mapping"]
                INPUTS --> VALIDATE --> INGEST
            end

            API --> INGEST
            WORKER -->|"Background feed tasks"| INGEST

            %% SHARED DATA ACCESS
            AGENTS --> DB
            ENGINE --> DB
            API --> DB
            WORKER --> DB
            RAG --> DB
            SQL --> DB
            TAUGHT --> DB
            INGEST --> DB
            RESULTS --> DB
            AUDITLOG --> DB

            %% STARTUP / HEALTH
            HEALTH["Docker Health Check<br/>GET /api/health"]
            API --> HEALTH
        end

        COMPOSE --> ENTRY
        IMAGE --> COMPOSE
    end

    %% =====================================================
    %% PERSISTENT VOLUMES
    %% =====================================================
    subgraph STORAGE["DOCKER PERSISTENT VOLUMES"]
        direction LR
        DB[("franchiseops_data<br/>/data<br/><br/>SQLite Database<br/>Users · Outlets · Sales<br/>Inventory · Staff<br/>Agent Runs · Decisions<br/>Approvals · Tickets<br/>Audit Log<br/>Knowledge Chunks<br/>Taught Answers · Embeddings")]
        CACHE[("franchiseops_hf_cache<br/>/models/huggingface<br/><br/>Downloaded Model Files<br/>Hugging Face Cache")]
    end

    APP -.->|"Mounted volume"| DB
    APP -.->|"Mounted volume"| CACHE

    %% =====================================================
    %% HOST CONNECTIONS
    %% =====================================================
    USERS -->|"Browser · HTTP"| UI
    OS --> COMPOSE
    GPU -.->|"NVIDIA GPU Passthrough"| MODEL

    %% =====================================================
    %% STYLING
    %% =====================================================
    classDef host fill:#25364b,stroke:#6485a8,color:#ffffff
    classDef docker fill:#163c35,stroke:#16a085,color:#ffffff
    classDef process fill:#203d60,stroke:#6ba5d7,color:#ffffff
    classDef ai fill:#423267,stroke:#a78bfa,color:#ffffff
    classDef agent fill:#244b3b,stroke:#65b98a,color:#ffffff
    classDef storage fill:#594521,stroke:#e0ad4b,color:#ffffff
    classDef governance fill:#59313a,stroke:#e58b9a,color:#ffffff
    classDef simulation fill:#274b58,stroke:#62b8c9,color:#ffffff

    class USERS,OS,GPU host
    class DF,DEPS,IMAGE,COMPOSE,ENTRY docker
    class API,WORKER,UI,AUTH,RBAC,HEALTH process
    class MODEL,QWEN,NLLB,EMBED,RERANK,QUESTION,LANG,ROUTER,SQL,AGENT_CONTEXT,TAUGHT,BM25,DENSE,FUSION,RERANK_STEP,SOURCES,EVIDENCE,GENERATE,OUTPUT,TRANSLATE ai
    class PLANNER,EXECUTOR,OUTLET,INVENTORY,STAFF,MARKETING,AUDIT,FEEDBACK,ANOMALY,DIGEST,ENGINE agent
    class DB,CACHE storage
    class POLICY,ROUTE_ACTION,AUTO,HUMAN,APPROVED,AUDITLOG governance
    class SCENARIO,SNAPSHOT,SIM_INV,SIM_STAFF,SIM_PNL,SIM_MKT,SIM_SENT,SIM_AUDIT,RESULTS,OPTIONAL,PROPOSAL simulation
```

### Request and operational flow

1. A user signs in and receives permissions from the backend role/capability checks.
2. The dashboard reads authorised operational data from the application API.
3. The worker updates simulated operational signals and schedules or triggers agent cycles.
4. The planner selects agents; the Intelligence Engine combines their findings and calculates the configured health score.
5. Policy rules generate automatic internal actions or proposals that wait for approval.
6. The Copilot routes a question to SQL, agent analysis, RAG or a taught answer and returns the evidence available for that route.
7. Actions, approvals and relevant account operations are recorded for auditability.

## 8. Technology stack

| Layer | Technology | Purpose in this project |
|---|---|---|
| Runtime / notebooks | Python, Google Colab | Notebook-based setup and execution environment. |
| Web API | FastAPI, Uvicorn | Serves the web application and JSON/API routes. |
| Frontend | HTML, CSS, JavaScript | Dashboard, forms, charts, tables and interactive pages. |
| Data store | SQLite | Stores users, operational records, agent runs, approvals, Copilot activity, taught answers and knowledge chunks. |
| Agent orchestration | LangGraph and Python agent modules | Coordinates agent selection, re-planning and decision flow. |
| Machine learning | scikit-learn, NumPy, pandas, SciPy | Outlet/customer clustering, attrition model, anomaly checks and data calculations. |
| Sentiment | VADER | Sentiment analysis for customer feedback. |
| Language model | Qwen 2.5 Instruct family | Generates evidence-grounded Copilot explanations when CUDA and the LLM are ready. |
| Translation | NLLB-200 distilled 600M | Translates supported multilingual Copilot inputs and outputs. |
| Retrieval | BM25, Sentence Transformers, hybrid ranking/RRF | Retrieves relevant knowledge-base passages. |
| Reranking | Cross-Encoder | Re-ranks candidate passages for relevance. |
| PDF and reporting | pdfplumber, ReportLab, Matplotlib | Reads uploaded PDFs and generates reports/charts. |
| Model hosting | Hugging Face Transformers / Hub | Downloads, caches and loads model weights and tokenizers. |
| Containerisation | Docker, Docker Compose, NVIDIA Container Toolkit support | Packages the app and its dependencies and exposes NVIDIA GPU resources to the container. |
| Persistence | Docker named volumes / Google Drive in Colab | Persists SQLite data, model cache and, in the Colab notebook configuration, selected Drive data. |

---

## 9. Repository structure

The repository is organised by internship milestone. The root README and screenshot evidence are maintained at the repository root; the Docker application is under `Milestone-4/`.

```text
infosys-franchise-ai/
├── README.md                         # This repository-wide guide
├── LICENSE                           # MIT licence
├── Milestone 1/                      # Earlier milestone submission
├── Milestone-2/                       # Milestone 2 notebook and evidence
├── Milestone-3/                       # RAG builder, app notebook and evidence
├── Milestone-4/                       # Current Docker application
│   ├── app/                           # FastAPI, agents, Copilot, UI and simulators
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── docker-entrypoint.sh
│   ├── requirements.txt
│   ├── .env.example
│   ├── .gitignore
│   ├── .dockerignore
│   ├── README.md                      # Milestone 4 Docker-specific instructions
│   └── taught_questions_expanded.csv  # 260 Q&A rows (import into the DB)
├── screenshots/                      # Final evaluation screenshots (add locally)
│   └── README.md                      # Screenshot inventory and naming guide
└── presentation/                     # Final presentation files (add locally)
    └── README.md                      # Required PPTX/PDF files and naming guide
```

The Docker database and Hugging Face cache are held in named volumes and are not part of the Git repository. The `taught_questions_expanded.csv` file is a teaching dataset, not a SQLite database and not proof that those records have already been imported into a particular deployment.

---

## 10. Run in Google Colab

The submitted application notebook contains the Colab launch path. Use the **final application notebook** from the project submission. If it is not yet present in the GitHub tree, add the final cleaned notebook under `Milestone-4/notebooks/` before evaluation and update the link below.

**Final application notebook:** `[ADD GITHUB LINK TO THE CLEANED FINAL NOTEBOOK]`

### 10.1 Open and configure the notebook

1. Open the final application notebook in Google Colab.
2. Select **Runtime → Change runtime type**.
3. Select a GPU runtime (T4 or better is recommended for the LLM path).
4. Open **Runtime → Run all** and allow the setup/install cells to finish.
5. When prompted, authorise Google Drive access. The notebook's launch configuration uses `PERSIST=True` and `USE_DRIVE=True` to mount Drive for persistence and the configured RAG corpus path.
6. Add any optional credentials through **Colab Secrets** rather than writing them into notebook cells.
7. Allow the FastAPI server to start and the model manager to initialise its models in the background.
8. Open the Colab proxy URL printed by the notebook's final application/link cell.

### 10.2 Colab secrets

Only configure integrations you intend to use. Secret names supported by the notebook/configuration include:

| Secret | Used for |
|---|---|
| `HF_TOKEN` | Optional Hugging Face authentication / model access. |
| `EMAIL_ID` | Optional Gmail sender for configured notifications. |
| `EMAIL_PASSWORD` | Gmail App Password for SMTP; never use a normal account password in notebook source. |
| `NGROK_AUTHTOKEN` | Optional public tunnel fallback if the Colab proxy is unavailable. |
| `SLACK_WEBHOOK_URL` | Optional Slack notification integration. |
| `TEAMS_WEBHOOK_URL` | Optional Microsoft Teams webhook integration. |
| `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_FROM` | Optional Twilio SMS integration. |
| `JWT_SECRET_KEY` | Optional explicit JWT signing secret. |

Do not print secret values and do not save them in notebook outputs.

### 10.3 Colab persistence and knowledge-base loading

The current notebook launch cell sets `PERSIST=True` and `USE_DRIVE=True`, mounts Google Drive and configures the persistent database directory. The application can import Drive-built knowledge chunks from its configured `FranchiseOps_AI/synthetic_kb` path. If a newer RAG corpus is generated, use the Admin knowledge-base import/reload function and verify the imported chunk count in the application.

### 10.4 First-start expectations

The UI may become available before every model has finished downloading and loading. Use **Admin → GPU & models** to see each model's state. Keep the Colab runtime active until downloads and initialisation finish; a runtime reset can interrupt model loading.

---

## 11. Run with Docker

The Docker deployment is the preferred repeatable local run path. The commands below use Windows PowerShell, Docker Desktop and the WSL 2 backend. Run Compose commands from `Milestone-4/`, where `docker-compose.yml` is located.

### 11.1 Prerequisites

- Git for Windows.
- Docker Desktop with the WSL 2 backend enabled.
- WSL 2 installed and updated.
- A current NVIDIA Windows driver and Docker Desktop GPU access configured for WSL 2.
- Internet access and several GB of free disk space for Python packages and model downloads.

Check the local tools:

```powershell
wsl --status
docker version
docker compose version
nvidia-smi
```

`docker version` must show both Client and Server information. `nvidia-smi` should identify the host NVIDIA GPU.

### 11.2 Clone the repository

```powershell
cd "$env:USERPROFILE\Desktop"
git clone https://github.com/Dhanush-R-13/infosys-franchise-ai.git
cd ".\infosys-franchise-ai\Milestone-4"
```

Confirm the Docker files exist:

```powershell
Get-ChildItem -Force
```

### 11.3 Create the local environment file

```powershell
Copy-Item .env.example .env
notepad .env
```

Set a private administrator password and check the local port. The example file contains defaults intended for a demonstration setup; replace them before using real user data or exposing the app outside localhost.

Important variables:

| Variable | Purpose |
|---|---|
| `APP_PORT` | Host port, default `8000`. |
| `DATA_VOLUME_NAME` | Optional exact name of an existing Docker database volume to reuse. Leave blank for the Compose default volume. |
| `DEMO_MODE` | Creates demo users on initial database setup when enabled. |
| `ADMIN_EMAIL_ID` | Email associated with the configured `admin` username. |
| `ADMIN_PASSWORD` | Password synchronised to the configured `admin` account if admin sync is enabled. |
| `SYNC_ADMIN_ACCOUNT` | When `1`, re-synchronises the admin account at container startup. |
| `HF_TOKEN` | Optional Hugging Face token. |
| `LLM_MODEL` | Optional override of the automatic model choice; use only when the GPU has sufficient memory. |
| `NLLB_MODEL` | Translation model identifier. |
| `JWT_SECRET_KEY` | Optional fixed signing secret; if blank, the application uses its persisted generated secret path. |
| `EMAIL_ID`, `EMAIL_PASSWORD` | Optional SMTP notification credentials. |
| `SLACK_WEBHOOK_URL`, `TEAMS_WEBHOOK_URL` | Optional messaging integration endpoints. |
| `TWILIO_SID`, `TWILIO_TOKEN`, `TWILIO_FROM` | Optional SMS integration settings. |

**Admin sync note:** With `SYNC_ADMIN_ACCOUNT=1`, the configured Admin email/password/role are applied each time the container starts. If an Admin changes their password in the UI, that UI change may be overwritten on the next container start. After initial setup, set `SYNC_ADMIN_ACCOUNT=0` if you want UI password changes to remain effective, then recreate the app container:

```powershell
docker compose up -d --force-recreate app
```

### 11.4 Build and launch

```powershell
docker compose config --quiet
docker compose up --build -d
docker compose ps
docker compose logs -f app
```

Press `Ctrl+C` to stop following logs; this does not stop the container. Open:

<http://localhost:8000>

If `APP_PORT` was changed, use `http://localhost:<APP_PORT>`.

### 11.5 Verify health and GPU access

```powershell
Invoke-RestMethod http://localhost:8000/api/health | ConvertTo-Json -Depth 8
```

Check PyTorch CUDA from inside the app container:

```powershell
docker compose exec app python -c "import torch; print('CUDA available:', torch.cuda.is_available()); print('GPU:', torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'No CUDA GPU')"
```

Check the NVIDIA device:

```powershell
docker compose exec app nvidia-smi
```

Check image and resource usage:

```powershell
docker images franchiseops-ai

docker stats --no-stream
```

Open **Admin → GPU & models** to inspect model states (`pending`, `downloading`, `loading`, `warming`, `ready` or `failed`). A working web page does not mean every AI model has finished loading.

### 11.6 Persistent data

The Compose project uses named volumes:

| Volume | Mount path | Contents |
|---|---|---|
| `franchiseops_ai_docker_franchiseops_data` (default explicit name) | `/data` | SQLite database and persisted runtime state/secrets. |
| Compose-managed `franchiseops_hf_cache` | `/models/huggingface` | Hugging Face model downloads and cache. |

Rebuilding the image, restarting the app or running `docker compose down` does not normally delete named volumes. **Do not run `docker compose down -v` unless you intentionally want to delete the stored database and model cache.**

If migrating from an earlier deployment, identify the existing `/data` volume first:

```powershell
docker ps -a
docker inspect franchiseops-ai-notebook --format '{{range .Mounts}}{{if eq .Destination "/data"}}{{.Name}}{{end}}{{end}}'
```

If the second command returns a volume name, put that exact name in `.env` as `DATA_VOLUME_NAME` before starting this Compose project. Verify that the expected accounts and data are visible before removing any old deployment.

### 11.7 Useful lifecycle commands

```powershell
# Start the existing deployment
docker compose up -d

# Stop containers and the Compose network without deleting named volumes
docker compose down

# Restart the app
docker compose restart app

# Rebuild after source changes
docker compose up -d --build

# Recreate after environment-variable changes
docker compose up -d --force-recreate app

# Show the last 100 log lines
docker compose logs --tail 100 app

# Open a shell in the container
docker compose exec app bash

# Show current services
docker compose ps
```

---

## 12. Hardware profiles: FULL, LITE and OFF

The current application selects its Qwen model automatically from the GPU VRAM reported by PyTorch in `app/gpu.py`. **FULL, LITE and OFF are documentation/evaluation profiles, not three environment-variable switches or a selectable mode field in the current runtime.** The current code does not define a `HARDWARE_MODE=FULL/LITE/OFF` setting.

| Evaluation profile | Hardware guidance | Model behaviour in the current code | Functional expectation |
|---|---|---|---|
| **FULL** | NVIDIA GPU with at least 22 GB VRAM recommended by the current model ladder. | Tries Qwen2.5-7B-Instruct and falls back to 3B if required. | Full GPU LLM path, subject to available memory and the other models loaded concurrently. |
| **LITE** | NVIDIA GPU with less than 22 GB VRAM. For the project's 6 GB RTX 4050, this is the intended profile. | 8–under 22 GB: tries 3B then 1.5B. Under 8 GB: tries 1.5B then 0.5B. | Reduced LLM size to fit smaller GPUs; performance depends on memory pressure and model load success. |
| **OFF** | No CUDA GPU available / CPU-only execution. | `_load_llm()` reports that there is no CUDA GPU and does not load the LLM. NLLB/embedding/reranking paths may use CPU where supported. | Web app, database and supported non-LLM functionality can still be inspected; GPU LLM generation is unavailable. This is not an equivalent full AI mode. |

### 12.1 FULL / LITE in Docker

The standard Compose file reserves NVIDIA GPU access and lets the application choose a model based on detected VRAM. For a machine with 6 GB VRAM, the current code selects the LITE model ladder (1.5B, with 0.5B fallback).

Do not force a larger model through `LLM_MODEL` unless the GPU has adequate memory. The LLM, translation model, embedder and reranker may all compete for GPU memory.

### 12.2 OFF / CPU-only Docker check

The current `docker-compose.yml` requests an NVIDIA GPU. To test a CPU-only runtime, edit `Milestone-4/docker-compose.yml` and remove or comment out this device reservation under the `app` service:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

Then recreate the deployment:

```powershell
docker compose up -d --build --force-recreate app
```

The app may run without CUDA, but the current LLM loader explicitly fails when no CUDA GPU is detected. Use OFF to validate the non-LLM portions only, not to claim that the LLM Copilot remains fully operational.

To restore GPU use, restore the device reservation and run `docker compose up -d --build --force-recreate app` again.

### 12.3 Hardware evidence to capture

For each profile that is actually demonstrated, capture the System Check and GPU & models page, plus `docker compose ps`, `docker images` and `docker stats`. If a FULL configuration is not available, mark FULL as **not tested / hardware unavailable** rather than using a simulated screenshot or claiming it was validated.

---

## 13. Roles and demo accounts

The current Franchise configuration defines five roles. Menu visibility is role-specific and server-side capability checks protect privileged APIs.

| Role | Typical access in the current application |
|---|---|
| **Admin** | Full application menu; user/role management, system/runtime checks, data governance, audit log, Copilot teaching and insights, autonomy/decision configuration. |
| **Franchise Owner** | Cross-outlet operational view, operations, approvals, reports, notifications, Digital Twin, Copilot and configured data-feed access; no unrestricted Admin-only controls. |
| **Store Manager** | Outlet-scoped operations including Workforce, Outlets, Inventory, Feedback, Audit, Approvals, Reports, Notifications, Digital Twin, Copilot and profile/command pages. |
| **Staff** | Limited Copilot, Approvals, Notifications, Profile and Command Center access, as allowed by assigned permissions. |
| **Customer** | Limited Copilot, Feedback/Sentiment and Profile access. |

### 13.1 Demo accounts

With `DEMO_MODE=1`, the current Franchise setup seeds these non-admin demonstration accounts on database initialisation:

| Demo username | Demo email | Role | Password handling |
|---|---|---|---|
| `owner` | `owner@infosys.com` | Franchise Owner | Demo-only password; obtain/reset locally. |
| `manager` | `manager@infosys.com` | Store Manager | Demo-only password; obtain/reset locally. |
| `staff` | `staff@infosys.com` | Staff | Demo-only password; obtain/reset locally. |
| `customer` | `customer@infosys.com` | Customer | Demo-only password; obtain/reset locally. |
| `admin` | Value of `ADMIN_EMAIL_ID` in `.env` | Admin | Password is configured only in the local `.env`; do not place it in GitHub. |

These are demo accounts only. They are not production credentials. Do not publish passwords, security answers, OTPs or real user details in the README, screenshots or notebook outputs. The `admin` account is synchronised from `.env` when `SYNC_ADMIN_ACCOUNT=1`.

**Last-admin safeguard:** The backend prevents the final remaining Admin account from being demoted or deleted. If an Admin must be removed, promote another authorised account first.

---

## 14. Knowledge base and Copilot teaching data

### 14.1 Knowledge base contents

The current code includes **8 built-in Franchise sample SOP/policy documents** in `Milestone-4/app/kb_pack.py`, covering:

1. Inventory and reorder policy
2. Staffing, overtime and attrition policy
3. Food safety and FSSAI compliance
4. Customer service and CSAT standard
5. Marketing campaign and discount guardrails
6. Outlet performance and health score
7. Incident escalation and approval matrix
8. Data privacy and employee records

These sample documents are illustrative project content. Additional PDFs or structured corpus exports can be added through the Knowledge Base interface or the supported import flow. The actual indexed document/chunk count depends on what has been loaded into the current deployment's database and should be captured from the Admin knowledge-base screen during evaluation.

### 14.2 260-row taught-question dataset

The repository includes:

`Milestone-4/taught_questions_expanded.csv`

The committed CSV currently contains **260 question/answer rows** (261 lines including its header). It has the columns `question`, `answer`, `keywords`, `added_by` and `when`.

**Important:** The CSV is not automatically part of a newly created SQLite database merely because it is present in GitHub. Import it through **Admin → Teach Copilot → Import CSV** after starting the application, then verify the count in the UI. The current UI's progress indicator uses a goal of **200**; therefore, the expected evaluation evidence can show `200 / 200` when at least 200 valid questions have been imported, while the source CSV contains 260 rows. Do not claim that a fresh database already contains 260 taught answers until the import has been completed and checked.

### 14.3 How to import the teaching CSV

1. Start the Docker application and sign in as Admin.
2. Open **Admin → Teach Copilot**.
3. Select **Import CSV**.
4. Choose `Milestone-4/taught_questions_expanded.csv` from the cloned repository.
5. Complete the import and inspect the success message.
6. Verify **Taught so far**, the taught-questions table and **Admin → Copilot insights**.
7. Re-ask a sample of imported questions to confirm that taught-answer matching works.

Use the exact supported headers required by the import endpoint. Keep a backup of the database before bulk changes. If the UI import is unavailable or errors, record the actual failure and use a tested migration path; do not edit SQLite files manually without a backup.

### 14.4 Report the answer rate honestly

Capture the live Admin → Copilot insights values immediately before evaluation. Report the exact SQL-route percentage using the dashboard's displayed label and also report the number of logged questions. Do not convert the taught-question count into an answer-accuracy percentage. A test-set answer rate must be measured by asking a fixed set of questions, grading the responses against verified expected answers and recording the denominator and result.

---

## 15. Screenshot evidence

Save every final screenshot under the repository-root `screenshots/` directory. Use the filenames below or update the image paths in this table to match your files. Each row places the screenshot on the left and its explanatory caption on the right.

**Evidence status:** The filenames below are an evidence checklist, not a claim that screenshots are already committed. Add the actual images before evaluation; otherwise GitHub will display missing-image placeholders.

### 15.1 Authentication and access control

<table>
  <tr><td width="48%"><img src="screenshots/01-login.png" alt="Login screen" width="420"></td><td><strong>01 — Login</strong><br>Shows the sign-in page and the entry point for authenticated, role-based access. Use a demo account and conceal passwords.</td></tr>
  <tr><td><img src="screenshots/02-register.png" alt="Registration screen" width="420"></td><td><strong>02 — Registration</strong><br>Shows self-registration and the restricted default role behaviour. Do not expose real personal details.</td></tr>
  <tr><td><img src="screenshots/03-profile.png" alt="User profile screen" width="420"></td><td><strong>03 — User profile</strong><br>Shows the signed-in user's profile and permitted account details.</td></tr>
  <tr><td><img src="screenshots/04-forbidden-403.png" alt="Forbidden 403 action" width="420"></td><td><strong>04 — Forbidden action (HTTP 403)</strong><br>Shows a lower-privileged role attempting a protected operation and being denied by the backend.</td></tr>
</table>

### 15.2 Home dashboard and every main menu page

<table>
  <tr><td width="48%"><img src="screenshots/05-command-center-home.png" alt="Command Center home dashboard" width="420"></td><td><strong>05 — Home / Command Center</strong><br>Shows network-level KPIs, outlet health, open tickets, alerts and operational summaries.</td></tr>
  <tr><td><img src="screenshots/06-copilot-menu.png" alt="AI Copilot page" width="420"></td><td><strong>06 — AI Copilot</strong><br>Shows the Copilot interface and its question/answer workflow.</td></tr>
  <tr><td><img src="screenshots/07-approvals.png" alt="Approvals page" width="420"></td><td><strong>07 — Approvals</strong><br>Shows queued proposals, approver actions and approval status.</td></tr>
  <tr><td><img src="screenshots/08-workforce-agent.png" alt="Workforce page" width="420"></td><td><strong>08 — Workforce / Agent 1</strong><br>Shows employee, attendance, overtime and attrition-risk analysis.</td></tr>
  <tr><td><img src="screenshots/09-outlets-agent.png" alt="Outlets page" width="420"></td><td><strong>09 — Outlets / Agent 2</strong><br>Shows outlet performance tiers, health metrics and outlet drill-down.</td></tr>
  <tr><td><img src="screenshots/10-inventory-agent.png" alt="Inventory page" width="420"></td><td><strong>10 — Inventory / Agent 3</strong><br>Shows stock levels, cover, replenishment risk and reorder signals.</td></tr>
  <tr><td><img src="screenshots/11-marketing-agent.png" alt="Marketing page" width="420"></td><td><strong>11 — Marketing / Agent 4</strong><br>Shows campaign performance, ROI and customer-segment views.</td></tr>
  <tr><td><img src="screenshots/12-feedback-agent.png" alt="Feedback page" width="420"></td><td><strong>12 — Sentiment / Feedback / Agent 5</strong><br>Shows ratings, sentiment and recurring customer-complaint themes.</td></tr>
  <tr><td><img src="screenshots/13-audit-agent.png" alt="Audit page" width="420"></td><td><strong>13 — Audit / Agent 6</strong><br>Shows inspection scores, compliance findings and corrective-action status.</td></tr>
  <tr><td><img src="screenshots/14-digital-twin.png" alt="Digital Twin page" width="420"></td><td><strong>14 — Digital Twin</strong><br>Shows the scenario-lab entry point and its available what-if simulations.</td></tr>
  <tr><td><img src="screenshots/15-reports.png" alt="Reports page" width="420"></td><td><strong>15 — Reports</strong><br>Shows report generation and available operational summaries.</td></tr>
  <tr><td><img src="screenshots/16-notifications.png" alt="Notifications page" width="420"></td><td><strong>16 — Notifications</strong><br>Shows in-app notification and alert history.</td></tr>
  <tr><td><img src="screenshots/17-live-map.png" alt="Live outlet map" width="420"></td><td><strong>17 — Live map</strong><br>Shows outlet locations, health indicators and map-based operational context.</td></tr>
  <tr><td><img src="screenshots/18-data-feed-center.png" alt="Data Feed Center" width="420"></td><td><strong>18 — Data Feed Center</strong><br>Shows the configured ingestion options and feed status. Do not include active API keys.</td></tr>
  <tr><td><img src="screenshots/19-admin-menu.png" alt="Admin page" width="420"></td><td><strong>19 — Admin</strong><br>Shows the administrator area and its runtime, access, knowledge and governance tabs.</td></tr>
</table>

### 15.3 Agent executions and simulator results

Capture at least one completed run/result for **each of the eight agents**. Capture the six simulator tabs separately; Digest and Anomaly do not have dedicated simulator tabs in the current build (see [Digital Twin and simulators](#6-digital-twin-and-simulators)).

<table>
  <tr><td width="48%"><img src="screenshots/20-outlet-agent-run.png" alt="Outlet agent run" width="420"></td><td><strong>20 — Outlet agent run</strong><br>Shows a successful outlet-agent execution and the resulting tier/health findings.</td></tr>
  <tr><td><img src="screenshots/21-inventory-agent-run.png" alt="Inventory agent run" width="420"></td><td><strong>21 — Inventory agent run</strong><br>Shows stock-cover/demand analysis and any replenishment recommendation produced.</td></tr>
  <tr><td><img src="screenshots/22-staff-agent-run.png" alt="Staff agent run" width="420"></td><td><strong>22 — Staff agent run</strong><br>Shows workforce risk, attendance or overtime findings.</td></tr>
  <tr><td><img src="screenshots/23-marketing-agent-run.png" alt="Marketing agent run" width="420"></td><td><strong>23 — Marketing agent run</strong><br>Shows campaign/segment analysis and recommendations.</td></tr>
  <tr><td><img src="screenshots/24-audit-agent-run.png" alt="Audit agent run" width="420"></td><td><strong>24 — Audit agent run</strong><br>Shows inspection classification and corrective-action findings.</td></tr>
  <tr><td><img src="screenshots/25-feedback-agent-run.png" alt="Feedback agent run" width="420"></td><td><strong>25 — Feedback agent run</strong><br>Shows sentiment and customer-issue analysis.</td></tr>
  <tr><td><img src="screenshots/26-anomaly-agent-run.png" alt="Anomaly agent run" width="420"></td><td><strong>26 — Anomaly agent run</strong><br>Shows the anomaly findings and the operational signals that were flagged.</td></tr>
  <tr><td><img src="screenshots/27-digest-agent-run.png" alt="Digest agent run" width="420"></td><td><strong>27 — Digest agent run</strong><br>Shows the generated management/weekly digest or corresponding digest event.</td></tr>
  <tr><td><img src="screenshots/28-inventory-simulator.png" alt="Inventory simulator" width="420"></td><td><strong>28 — Inventory simulator</strong><br>Shows demand/lead-time scenario inputs and simulated fill-rate, lost-sales or reorder outputs.</td></tr>
  <tr><td><img src="screenshots/29-workforce-simulator.png" alt="Workforce simulator" width="420"></td><td><strong>29 — Workforce simulator</strong><br>Shows absence/overtime/temp-cover scenario and workforce impact outputs.</td></tr>
  <tr><td><img src="screenshots/30-outlet-pnl-simulator.png" alt="Outlet P and L simulator" width="420"></td><td><strong>30 — Outlet P&amp;L simulator</strong><br>Shows demand, price and cost assumptions and simulated outlet profit/margin outcomes.</td></tr>
  <tr><td><img src="screenshots/31-marketing-simulator.png" alt="Marketing simulator" width="420"></td><td><strong>31 — Marketing budget simulator</strong><br>Shows diminishing-return settings and channel allocation/conversion results.</td></tr>
  <tr><td><img src="screenshots/32-sentiment-simulator.png" alt="Sentiment simulator" width="420"></td><td><strong>32 — Reviews and rating simulator</strong><br>Shows negative-review assumptions and projected rating/CSAT/recovery effects.</td></tr>
  <tr><td><img src="screenshots/33-audit-simulator.png" alt="Audit readiness simulator" width="420"></td><td><strong>33 — Audit readiness simulator</strong><br>Shows inspection-risk assumptions, expected fines and remediation estimates.</td></tr>
</table>

### 15.4 Actions, approvals and audit trail

<table>
  <tr><td width="48%"><img src="screenshots/34-agent-actions.png" alt="Agent actions" width="420"></td><td><strong>34 — Agent actions</strong><br>Shows the action/ticket queue generated from agent findings, including severity and status.</td></tr>
  <tr><td><img src="screenshots/35-approval-workflow.png" alt="Approval workflow" width="420"></td><td><strong>35 — Approval workflow</strong><br>Shows the approver, decision, policy gate and resulting action status.</td></tr>
  <tr><td><img src="screenshots/36-audit-log.png" alt="Audit log" width="420"></td><td><strong>36 — Audit log</strong><br>Shows auditable user/action events, actors, targets and timestamps.</td></tr>
</table>

### 15.5 Admin, Copilot and knowledge-base evidence

<table>
  <tr><td width="48%"><img src="screenshots/37-admin-dashboard.png" alt="Admin dashboard" width="420"></td><td><strong>37 — Admin dashboard</strong><br>Shows the administrator's operational and system-management area.</td></tr>
  <tr><td><img src="screenshots/38-system-check.png" alt="System check" width="420"></td><td><strong>38 — System check</strong><br>Shows the runtime, database, model and service diagnostics from the running deployment.</td></tr>
  <tr><td><img src="screenshots/39-users-access-roles.png" alt="Users and access" width="420"></td><td><strong>39 — Users &amp; access / roles</strong><br>Shows the table-first account-management view and role assignments. Conceal private email addresses where needed.</td></tr>
  <tr><td><img src="screenshots/40-teach-copilot-200-of-200.png" alt="Teach Copilot 200 of 200" width="420"></td><td><strong>40 — Teach Copilot (200 / 200)</strong><br>Shows the live database's teaching counter after importing and validating at least 200 valid entries.</td></tr>
  <tr><td><img src="screenshots/41-copilot-insights.png" alt="Copilot insights" width="420"></td><td><strong>41 — Copilot Insights</strong><br>Shows logged questions, exact SQL-route share, route distribution, unanswered backlog and feedback. State the denominator when reporting a percentage.</td></tr>
  <tr><td><img src="screenshots/42-copilot-sql-chart.png" alt="Copilot SQL answer with chart" width="420"></td><td><strong>42 — Copilot SQL answer with chart</strong><br>Shows a numeric answer grounded in live database data, its result and an automatically generated chart.</td></tr>
  <tr><td><img src="screenshots/43-copilot-rag-citations.png" alt="Copilot answer with cited sources" width="420"></td><td><strong>43 — Copilot answer with sources</strong><br>Shows a document-grounded answer and expanded citations whose source passages support the claims.</td></tr>
  <tr><td><img src="screenshots/44-copilot-taught-answer.png" alt="Copilot taught answer" width="420"></td><td><strong>44 — Copilot taught answer</strong><br>Shows a question being answered through the saved taught-answer store.</td></tr>
  <tr><td><img src="screenshots/45-copilot-unknown-answer.png" alt="Copilot I do not know" width="420"></td><td><strong>45 — Copilot does not know</strong><br>Shows the system declining to invent an answer when the available data and documents do not support one.</td></tr>
  <tr><td><img src="screenshots/46-copilot-translated-question.png" alt="Translated Copilot question" width="420"></td><td><strong>46 — Translated question</strong><br>Shows a non-English query being detected/translated and processed, with the final response language visible.</td></tr>
  <tr><td><img src="screenshots/47-knowledge-base-documents.png" alt="Knowledge base documents" width="420"></td><td><strong>47 — Knowledge Base documents</strong><br>Shows available knowledge documents, their source metadata and document-level organisation.</td></tr>
  <tr><td><img src="screenshots/48-knowledge-base-chunks.png" alt="Knowledge base chunks" width="420"></td><td><strong>48 — Knowledge Base chunks</strong><br>Shows indexed passages/chunks and source attribution. Include the actual count visible in the running database.</td></tr>
</table>

### 15.6 Docker deployment and evaluation artefacts

<table>
  <tr><td width="48%"><img src="screenshots/49-docker-compose-ps.png" alt="Docker compose ps" width="420"></td><td><strong>49 — Docker Compose services</strong><br>Shows `docker compose ps` and the application service running/healthy.</td></tr>
  <tr><td><img src="screenshots/50-docker-images.png" alt="Docker images" width="420"></td><td><strong>50 — Docker images</strong><br>Shows the built FranchiseOps AI image and its tag/size.</td></tr>
  <tr><td><img src="screenshots/51-system-check-full.png" alt="System check FULL profile" width="420"></td><td><strong>51 — FULL hardware profile</strong><br>Capture only on a machine that meets the FULL model-ladder requirements; otherwise mark it not tested.</td></tr>
  <tr><td><img src="screenshots/52-system-check-lite.png" alt="System check LITE profile" width="420"></td><td><strong>52 — LITE hardware profile</strong><br>Shows the GPU/VRAM and selected smaller Qwen model. The RTX 4050 6 GB setup uses this profile.</td></tr>
  <tr><td><img src="screenshots/53-system-check-off.png" alt="System check OFF profile" width="420"></td><td><strong>53 — OFF / CPU-only profile</strong><br>Shows CUDA unavailable and accurately reports that the LLM path is unavailable in this mode.</td></tr>
  <tr><td><img src="screenshots/54-docker-stats.png" alt="Docker stats" width="420"></td><td><strong>54 — Docker stats</strong><br>Shows container CPU, memory, network and block I/O usage during a representative run.</td></tr>
  <tr><td><img src="screenshots/55-github-repository.png" alt="GitHub repository" width="420"></td><td><strong>55 — GitHub repository</strong><br>Shows the public repository with the milestone folders, root README, licence and final screenshots.</td></tr>
  <tr><td><img src="screenshots/56-final-slides.png" alt="Final presentation slides" width="420"></td><td><strong>56 — Final slides</strong><br>Shows the final evaluation presentation title/overview slide. Also commit the complete PPTX and exported PDF under `presentation/`.</td></tr>
</table>

---

## 16. Python dependencies

The pinned packages are in [`Milestone-4/requirements.txt`](Milestone-4/requirements.txt). PyTorch is installed separately in the Dockerfile from the CUDA 12.4 wheel index; it is therefore not repeated in `requirements.txt`.

| Package | Purpose |
|---|---|
| `fastapi` | Defines the web application and HTTP API routes. |
| `uvicorn[standard]` | Runs FastAPI as an ASGI application. |
| `python-multipart` | Handles multipart form and file uploads. |
| `PyJWT` | Signs and verifies JWT-based authentication/session tokens. |
| `pandas` | Tabular data processing, aggregation and reporting. |
| `numpy` | Numerical arrays and vectorised calculations. |
| `scikit-learn` | Clustering, classification, anomaly detection and ML utilities. |
| `scipy` | Scientific/statistical calculations used by the application and models. |
| `vaderSentiment` | Lexicon-based sentiment analysis for customer feedback. |
| `pdfplumber` | Extracts text from uploaded PDF documents. |
| `reportlab` | Generates PDF reports. |
| `langgraph` | Supports graph-based agent orchestration/workflows. |
| `langdetect` | Detects language for multilingual question handling. |
| `requests` | Makes synchronous HTTP requests to configured services/feeds. |
| `httpx` | Makes asynchronous HTTP requests where required. |
| `transformers` | Loads tokenizers and transformer models including Qwen and NLLB. |
| `accelerate` | Supports model placement and efficient Hugging Face inference setup. |
| `bitsandbytes` | Provides optional low-bit model quantisation support where compatible. |
| `sentence-transformers` | Creates text embeddings and runs the cross-encoder reranker. |
| `sentencepiece` | Tokenisation dependency for supported multilingual models. |
| `hf_transfer` | Accelerates eligible Hugging Face model downloads. |
| `matplotlib` | Generates plots/charts used by analytics and reports. |
| `huggingface_hub` | Downloads and manages Hugging Face model files and caches. |
| `prophet` | Provides time-series forecasting functionality where used. |
| `Pillow` | Image loading and processing utility. |
| `tabulate` | Formats tabular output for readable text/console reports. |

**System-level dependencies:** The Dockerfile installs the CUDA runtime base and operating-system/build libraries required by Python packages. The Docker image also installs PyTorch 2.5.1 from the CUDA 12.4 wheel index. NVIDIA host drivers and Docker GPU passthrough are separate host prerequisites.

---

## 17. What was built

The project evolved through the internship milestones into the current application and deployment package.

- A franchise operations dashboard with role-aware pages for outlet, inventory, workforce, marketing, audit and customer feedback operations.
- Eight operational agents and an Intelligence Engine that combines findings, risk labels, outlet health and action proposals.
- A policy-aware action process with approval routing, role checks, escalation and audit history.
- A Copilot that routes questions across read-only SQL, agent analysis, RAG evidence and administrator-taught answers; it can return tables/charts and source citations where supported.
- A knowledge-base pipeline with built-in sample SOPs, document upload/import, hybrid retrieval and source-aware chunks.
- An administrator teaching workflow and a committed CSV containing 260 Q&A rows.
- Six Digital Twin simulators for operational what-if analysis.
- User registration, profiles, roles, account management and last-Admin protection.
- A Docker image and Compose deployment with CUDA/PyTorch support, GPU visibility, persistent SQLite data and Hugging Face model caching.
- A table-first Users & access interface and light-theme styling for account administration.
- Root-level documentation and evaluation screenshot inventory.

## 18. Team and mentor

The following contribution summary reflects the milestone contribution notes and the work recorded during project development. Confirm spelling, official titles and individual ownership with the team before final submission.

| Team member | Role / focus | Contribution |
|---|---|---|
| **Dhanush R** | RAG sources, Docker deployment and platform documentation | Added/organised RAG source coverage; worked on Docker packaging, CUDA/GPU deployment, persistent storage, Admin safeguards, and deployment documentation. |
| **Ajay D** | AI Copilot | Worked on Copilot tuning and answer behaviour | Users & access UI refinement. |
| **Nishanth** | Agent simulation and integration | Improved agent simulations and integrated the Milestone-2 work into the combined application. |
| **Mogitha B** | Copilot teaching and domain Q&A | Prepared and taught 200+ questions that the Copilot had previously been unable to answer. | 
| **Nuthi Sathwika** | UI Enhancement & Presentation |

| **Mentor** | `Mohamed Sipli M`

## 19. Problems faced and resolutions

| Problem encountered | Engineering response / current handling |
|---|---|
| Notebook runtimes are temporary and can reset. | Colab uses Google Drive persistence for configured database and knowledge data; Docker uses named volumes for `/data` and the Hugging Face cache. |
| AI model downloads make first startup slow. | Model downloads and loading occur in the background; model states are exposed in Admin → GPU & models. The Hugging Face cache is persistent in Docker. |
| GPU VRAM varies between development machines. | `gpu.py` selects a Qwen model ladder from detected VRAM and has smaller fallbacks. The 6 GB RTX 4050 uses the 1.5B/0.5B fallback path. |
| Operational questions can require different evidence sources. | The Copilot separates read-only SQL, agent analysis, document retrieval and taught-answer matching. |
| Generated language-model responses can be unsupported. | Copilot responses are constrained by database/agent/document evidence and can respond that the answer is not available when evidence is missing. Verify citations against their source passages. |
| Operational actions can have financial or customer impact. | Actions can be routed through policy gates and human approval; audit history records relevant decisions. |
| Accidental demotion or deletion of the only Admin could lock out administration. | Server-side last-Admin protections prevent demoting/deleting the final Admin. |
| Local Docker data can be lost if volumes are removed. | Database and model cache are stored in named volumes; normal stop/rebuild commands are documented separately from destructive volume deletion. |

## 20. Limitations and future work

### Current limitations

- Default operational records are seeded or simulated. Production POS, HR, inventory and marketing data require real feed configuration and validation.
- The eight built-in Franchise knowledge documents are illustrative sample SOPs. They should be replaced or supplemented with organisation-approved policies before real use.
- The 260-row teaching CSV must be imported into each target database; GitHub does not store the live taught-answer database.
- The exact SQL percentage in Copilot Insights is not an overall answer-quality metric. A separately graded, versioned test set is required for accuracy claims.
- FULL/LITE/OFF are documentation profiles at present. The application selects its model from VRAM; it does not expose a configurable three-mode selector. CPU-only mode does not load the LLM.
- Eight agents are implemented, while the current Digital Twin has six dedicated simulator tabs; Digest and Anomaly do not each have their own simulator page.
- GPU memory is shared by the LLM, translation, embedding and reranking models; successful startup depends on model size, concurrent workload and available VRAM.
- Email, Slack, Teams and SMS notifications require external credentials/integrations and are not automatically active in a fresh clone.

### Future work

1. Add an explicit, tested hardware-mode selector and status panel for FULL, LITE and OFF, including clear capability warnings in CPU-only mode.
2. Build a repeatable Copilot evaluation harness covering SQL correctness, retrieval recall, citation faithfulness, taught-answer matching and refusal behaviour.
3. Expand integration adapters for real POS, HR, stock, CRM and accounting systems with schema mapping, validation, idempotency and error recovery.
4. Expand the knowledge corpus with approved documents, source/version metadata, refresh scheduling and an evaluation set independent of the corpus.
5. Add separate simulator coverage for Digest/Anomaly only if those scenarios are genuinely implemented and validated.
6. Evaluate a managed relational database and external vector store for multi-user and larger-scale deployments.
7. Add automated tests, CI workflows, structured monitoring, backup/restore exercises and production security reviews.


## 21. Licence

This project is distributed under the **MIT License**. See the repository's [`LICENSE`](LICENSE) file for the full licence text. Third-party model weights, datasets, source documents and bundled assets may have their own licences and usage conditions; review those separately before redistribution or production use.

---
**Deployment instructions:** [Milestone-4/README.md](Milestone-4/README.md)  
**Teaching data:** [Milestone-4/taught_questions_expanded.csv](Milestone-4/taught_questions_expanded.csv)
