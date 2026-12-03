# FranchiseOps AI — Milestone 4

**Infosys Springboard Internship 7.0 · Batch 4**  
**Milestone:** Docker, Question Feeding, Copilot Tuning, Presentation and README  
**Application:** FranchiseOps AI  

---

## 1. Project overview

FranchiseOps AI is an operational decision-support application for multi-outlet franchise operations. It brings outlet, workforce, inventory, marketing, customer-feedback and audit information into one application. Its agents analyse operational data, raise findings and proposed actions, and route actions through approval workflows. Managers can use the AI Copilot to ask questions about operational data and policy knowledge, while the Digital Twin and simulators support what-if analysis without changing the live database.

The application is built as a locally hosted web application. FastAPI serves the frontend and API, SQLite stores application and operational data, and background workers run the operational cycle. The data included for demonstration is seeded/simulated data; it must not be described as a live connection to a production franchise network unless such a connection has actually been configured.

### Problem statement

Franchise operators need to monitor multiple outlets and make timely decisions across sales, stock availability, staffing, marketing performance, customer experience and compliance. When the information is spread across different operational records, managers may identify problems late, miss relationships between issues, or struggle to understand which actions should be prioritised.

### Proposed solution

FranchiseOps AI combines:

- Operational agents that review outlet and business data and produce findings, risk scores and proposed actions.
- An AI Copilot that handles taught questions, operational questions grounded in database queries, retrieved knowledge and model-assisted explanations when the language model is available.
- Human approval workflows for actions that require authorisation.
- A knowledge base for policy and process documents.
- A Digital Twin and simulators for testing scenarios on a private copy of the database.
- Dashboards, reports, notifications and a data-feed area for operational monitoring.

## 2. Main features

| Feature | Description |
|---|---|
| Operations dashboard and Command Center | Summarises outlet health, operational findings, open actions and current risk areas. |
| Role-based access control | Presents different pages and capabilities according to the signed-in role and, where configured, outlet scope. |
| Agent cycle | Runs the franchise agents against operational data and consolidates their results into an intelligence/decision layer. |
| Action and approval workflow | Stores proposed actions, approval steps, decisions and audit events. Actions requiring approval are not treated as approved until the required human step is completed. |
| AI Copilot | Handles small talk, spelling correction, follow-up context, taught answers, structured data questions, agent findings and knowledge retrieval. |
| Knowledge Base | Supports knowledge documents and retrieval over stored chunks. The app includes a built-in policy knowledge pack and document-management functions. |
| Data Feed Center | Supports ingestion workflows exposed by the application. Only describe a connector as live if it has been configured and tested. |
| Digital Twin | Runs scenarios against a temporary/private copy of the database and compares the results with the baseline. The live operational database is not changed by the what-if copy. |
| Simulators | Provides operational scenario controls and risk/distribution views for franchise processes. |
| Reports and notifications | Provides operational reporting, audit information and notification/digest functions where configured. |

### 2.1 AI agents

The Franchise domain source defines eight agents. Their outputs are consolidated by the franchise intelligence engine.

| Agent | Primary responsibility |
|---|---|
| Workforce / Staff | Reviews staffing, attendance, overtime and workforce/attrition signals. |
| Outlet | Reviews outlet performance and outlet-level health indicators. |
| Inventory | Reviews stock levels, demand, reorder exposure and inventory risks. |
| Marketing | Reviews campaigns, promotions and marketing performance/ROI signals. |
| Sentiment / Feedback | Reviews customer feedback, ratings, complaints and sentiment trends. |
| Audit | Reviews audit scores, compliance findings and corrective-action exposure. |
| Anomaly | Flags unusual patterns that may require investigation. |
| Digest | Produces summary/digest information from the operational findings. |

**Evidence to add:** Capture one completed run for each of the eight agents. Use the filenames in [Section 21 — Screenshot evidence](#12-screenshot-evidence-and-how-to-capture-it).

### 2.2 Franchise simulators

The Franchise configuration contains six simulator types:

| Simulator | What it explores |
|---|---|
| Inventory simulator | Demand changes, supplier lead-time delays, stock cover, fill rate, lost sales and safety-buffer decisions. |
| Workforce simulator | Staff absence, overtime, temporary cover and revenue/staffing exposure. |
| Outlet P&L simulator | Demand, pricing and cost changes and their impact on outlet profitability and margins. |
| Marketing budget simulator | Budget changes, channel allocation, conversions and diminishing returns. |
| Reviews and rating simulator | The effect of negative reviews on outlet ratings and the recovery needed. |
| Audit readiness simulator | Inspection pass/fail exposure, violations, remediation effort and estimated financial impact. |

The simulators use stated assumptions and scenario inputs. Treat their outputs as modelled scenarios, not as guaranteed forecasts. Record the assumptions shown in the UI when presenting simulator results.

### 2.3 AI Copilot and knowledge retrieval

The Copilot combines several routes rather than relying on a language model for every question:

1. **Input handling:** small talk, spelling correction, and follow-up/context handling.
2. **Taught-answer matching:** checks administrator-taught question/answer pairs, including supported rephrasings.
3. **Structured data answer:** uses application intents and read-only SQL/query logic for operational figures and entity-specific questions.
4. **Agent context:** selects relevant agents and uses their latest findings for analytical or recommendation-style questions.
5. **Knowledge retrieval:** searches the knowledge base using BM25 and dense multilingual embeddings, combines rankings, and can use a cross-encoder reranker.
6. **Model-assisted explanation:** when the language model is ready, it can produce an explanation grounded in the retrieved operational evidence. When unavailable, the application can still return supported SQL, taught-answer and knowledge-based paths, depending on the question and loaded components.
7. **Sources and trace:** the UI can display retrieved sources, agent trace information and the SQL route used for data questions.

**Implementation note:** The notebook's `rag.py` describes a custom BM25 + dense-embedding retrieval flow with Reciprocal Rank Fusion and cross-encoder reranking. Do not claim FAISS is used unless the final code has a FAISS dependency and imports/uses it. The milestone brief mentions “FAISS + BM25”; the implementation description in this README should match the code actually submitted.

**Evidence to add:** Include separate screenshots of (a) an SQL answer with a chart, (b) an answer with knowledge sources, (c) a taught answer, (d) an “I do not know” response, and (e) a translated question.

## 3. System architecture

The following diagram describes the main application flow. Update it if the final repository changes the services or processing order.

![alt text](FranchiseOps_AI_Architecture_LR_PNG-1.png)

The notebook's live engine uses LangGraph when it is installed and includes a plain-loop fallback. State the exact orchestration mode used by the submitted container after checking its installed packages and logs.

### 3.1 Core data and processing flow

- The FastAPI application authenticates the user and builds a role/scope context for each request.
- The background worker runs the operational cycle and periodic jobs.
- The franchise agents inspect operational tables and produce findings/actions.
- The intelligence engine consolidates agent results and calculates outlet-health/action information.
- Approval workflows record human decisions and audit events.
- The Copilot routes numerical questions through structured query logic and uses the knowledge base for policy/definition questions.
- The Digital Twin copies the database to a temporary file before applying a scenario and running the selected agents against that copy.

## 4. Technology stack

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Browser interface and interactive application pages. |
| Backend | Python, FastAPI, Uvicorn | API endpoints, authentication, server-rendered application blocks and streaming responses. |
| Database | SQLite | Users, operational records, chats, taught questions, actions, approvals and knowledge chunks. |
| Agent orchestration | LangGraph (with fallback logic in the application) | Coordinates agent execution and the operational cycle. |
| Data processing | pandas, NumPy, scikit-learn | Data handling, analysis and model/statistical utilities. |
| Copilot | Application intents, analyst/SQL layer and taught-answer matcher | Grounds numerical answers in application data and returns administrator-taught responses. |
| RAG | BM25, sentence-transformers embeddings, rank fusion and cross-encoder reranking | Retrieves relevant knowledge passages and supports source-backed responses. |
| Language model | Qwen2.5 through Transformers | Generates grounded explanations when loaded and enabled. Record the exact model variant used in the final System Check. |
| Translation | NLLB-200 through Transformers | Supports multilingual question/response translation when the translation model is ready. |
| Document processing | pdfplumber, reportlab | Reads supported PDF content and generates PDF reports. |
| Deployment | Docker, Docker Compose | Packages and runs the application and persistent services locally. |
| GPU | NVIDIA CUDA-enabled PyTorch and container GPU access | Accelerates supported AI workloads on compatible NVIDIA hardware. |

## 5. Repository structure

The Milestone 4 folder should contain the deployment files, application source, question set, presentation files and screenshot evidence. Adjust the tree below if your final project uses a different source layout.

```text
Milestone4/
├── Dockerfile
├── docker-compose.yml
├── docker-compose.gpu.yml
├── entrypoint.sh
├── .dockerignore
├── .env.example
├── .env                       # local only; 
├── requirements.txt
├── README.md
├── taught_questions.csv
├── Presentation.pptx
├── Presentation.pdf
├── app/
│   ├── server.py
│   ├── config.py
│   ├── db.py
│   ├── gpu.py
│   ├── copilot_pro.py
│   ├── qa.py
│   ├── analyst.py
│   ├── rag.py
│   ├── intent_router.py
│   ├── domain_franchise.py
│   ├── live_engine.py
│   ├── worker.py
│   ├── views_core.py
│   ├── views_franchise.py
│   ├── views_misc.py
│   └── static/
└── screenshots/               # screenshot files listed in Section 21
```

Do not commit `.env`, access tokens, passwords, JWT secrets, database files (`*.db`, `*.sqlite*`), Hugging Face model caches, private user data or unnecessary notebook outputs.

## 6. Prerequisites

### 6.1 Software

- Windows 11 with Docker Desktop and WSL2 enabled, or a supported Linux environment.
- Docker Compose v2.
- NVIDIA driver and Docker Desktop/WSL2 GPU support for NVIDIA acceleration.
- Git for repository version control.
- A modern browser.

### 6.2 Hardware modes defined by the Milestone 4 brief

| Mode | Target hardware | Expected behaviour |
|---|---|---|
| FULL | NVIDIA GPU with 12 GB or more VRAM | Qwen language model and NLLB translation model in 16-bit precision on GPU, sized to fit the available card. |
| LITE | NVIDIA GPU with 4–8 GB VRAM, or CPU-only with 16 GB RAM as described in the brief | Reduced/quantized model configuration. The brief specifies a 4-bit GPU route and a GGUF/llama.cpp CPU route. |
| OFF | No suitable GPU and less than 16 GB RAM, or hardware too slow for the larger model | Neural language and translation models are disabled; the application should still provide supported SQL, knowledge-base and taught-answer functionality. |

**Developer machine used for the local Docker run:** NVIDIA GeForce RTX 4050 Laptop GPU, 6 GB VRAM, Docker Desktop with CUDA available. According to the supplied brief, this machine belongs to the **LITE** hardware category. FULL-mode testing must be performed on a separate compatible machine or cloud GPU; do not force FULL on this 6 GB card.

### 6.3 First-run network requirement

The first build may need network access to install dependencies and download model weights. Model weights are stored in the configured persistent Hugging Face cache. A later run can be offline only after the Docker image, Python dependencies and all required model snapshots have been downloaded and cached. A fully air-gapped first start requires those assets to be preloaded.

## 7. Configuration

Create the local environment file from the example:

```powershell
Copy-Item .env.example .env
```

Review `.env` and configure the values needed by the deployment. Common settings include:

| Variable | Purpose |
|---|---|
| `APP_KIND` | Selects the application domain. Use `Franchise` for this milestone's franchise operations demonstration unless another mode is intentionally being demonstrated. |
| `AI_MODE` | Requested hardware mode: `auto`, `full`, `lite` or `off`, if the Docker deployment adapter in the final build implements this setting. |
| `ADMIN_EMAIL_ID` | Local administrator email. |
| `ADMIN_PASSWORD` | Local administrator password. Keep it out of Git. |
| `DEMO_MODE` | Controls creation of the built-in demo role accounts, according to the application configuration. |
| `HF_TOKEN` | Optional Hugging Face token for downloads where required. Keep it private. |
| `LLM_MODEL` | Optional explicit language-model override. Leave blank for the application's default selection if that is the intended configuration. |
| `NLLB_MODEL` | Translation model identifier. |
| Email/chat/SMS variables | Optional integrations. Leave unset when the corresponding service is not configured. |

Never commit `.env`. Commit `.env.example` with blank secrets and non-sensitive example values only.

### Important mode-implementation check

The Milestone 4 brief requires the Docker deployment to implement `AI_MODE=auto/full/lite/off` and show the selected mode in Admin → System Check. The uploaded notebook's original `gpu.py` performs CUDA detection and model selection, but the notebook code by itself should not be assumed to provide all four explicit Docker mode switches. The final Docker wrapper/entrypoint must pass the selected mode to the model layer.

Before claiming FULL/LITE/OFF support, confirm that:

- `.env` has the selected `AI_MODE` value.
- The Docker Compose configuration passes it into the container.
- The entrypoint/model layer applies the requested mode.
- `/api/health` or Admin → System Check displays the actual mode, model and device.
- OFF really disables the neural language and translation models while keeping the supported non-LLM answer paths working.

If the System Check does not display the mode, record this as a remaining implementation item rather than claiming that the mode has passed.

## 8. Run the application with Docker

Run the commands from the folder containing `docker-compose.yml`.

### 8.1 Start Docker Desktop

```powershell
Start-Process "$env:LOCALAPPDATA\Programs\DockerDesktop\Docker Desktop.exe"
```

Wait for the Docker engine to become ready, then select the Linux context:

```powershell
docker context use desktop-linux
docker version
```

### 8.2 Validate the Compose configuration

```powershell
docker compose -f docker-compose.yml -f docker-compose.gpu.yml config
```

### 8.3 Start on an NVIDIA GPU (LITE on the developer's 6 GB RTX 4050)

Set `AI_MODE=lite` in `.env` if the final Docker adapter supports the mode variable, then run:

```powershell
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build
```

### 8.4 Start FULL mode (compatible GPU required)

On a machine with at least 12 GB GPU VRAM, set `AI_MODE=full` in `.env`, then run:

```powershell
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build --force-recreate
```

Do not run this mode on the developer laptop's 6 GB RTX 4050 and do not record it as tested there.

### 8.5 Start OFF mode

Set `AI_MODE=off` in `.env`. Use the base Compose file without the NVIDIA override unless the final Compose setup explicitly requires otherwise:

```powershell
docker compose -f docker-compose.yml up -d --build --force-recreate
```

### 8.6 Check status and health

```powershell
docker compose ps
Invoke-RestMethod http://localhost:8000/api/health | ConvertTo-Json -Depth 12
```

Open the application at:

```text
http://localhost:8000
```

### 8.7 Logs and resource usage

```powershell
# Application logs
 docker compose logs -f app

# One-time CPU, RAM and network snapshot
 docker stats --no-stream

# Running images
 docker image ls
```

Use `Ctrl+C` to stop following logs; it does not stop the application.

### 8.8 Stop and restart

```powershell
# Stop and remove containers/networks while preserving named volumes
 docker compose down

# Start again
 docker compose up -d
```

**Warning:** `docker compose down --volumes` removes named volumes. Do not use it unless you intentionally want to delete the persistent application database and model cache.

## 9. AI mode validation procedure

Run the same 20-question evaluation set in each mode. Keep the question wording, data snapshot and evaluation method consistent across runs.

| Mode | Where to test | Required evidence | Current test status |
|---|---|---|---|
| FULL | Compatible machine with at least 12 GB GPU VRAM | System Check, model/device, load time, memory, response time and 20 answers | `[FILL IN: tested / not tested; machine/GPU]` |
| LITE | Developer laptop: RTX 4050 6 GB | System Check, model/device, load time, memory, response time and 20 answers | `[FILL IN: verify and attach evidence]` |
| OFF | Developer laptop or CPU-only environment | Both neural model states disabled; SQL/RAG/taught-answer paths still return supported answers | `[FILL IN: verify and attach evidence]` |

### Evidence commands

```powershell
# Container and status
 docker compose ps

# Images
 docker image ls

# Resource usage
 docker stats --no-stream

# Health and model status
 Invoke-RestMethod http://localhost:8000/api/health | ConvertTo-Json -Depth 12
```

Capture the **System Check** screen in each mode as well as the terminal output. A health-check response alone does not prove the 20-question functional test.

## 10. Teaching 200+ questions

### 10.1 Required topic coverage

The supplied Milestone 4 brief lists the following topic minimums. The first nine topic minimums total 200; the additional 20 live-data questions are to be tested and fixed through SQL intents/synonyms rather than stored as static answers.

| Topic | Minimum in brief | Current distinct-intent estimate | Position against minimum |
|---|---:|---:|---|
| Franchise agreements and fees | 25 | 28 | Meets target (preliminary classification). |
| Staffing and labour rules | 25 | 35 | Meets target (preliminary classification). |
| Food safety (FSSAI, HACCP) | 25 | 27 | Meets target (preliminary classification). |
| Customer service | 20 | 23 | Meets target (preliminary classification). |
| Inventory and supply chain | 25 | 30 | Meets target (preliminary classification). |
| Marketing and ROI | 20 | 13 | **Short by at least 7 distinct marketing questions.** |
| Outlet audits | 20 | 25 | Meets target (preliminary classification). |
| Finance and GST | 20 | 21 | Meets target (preliminary classification). |
| App and KPI definitions | 20 | 27 | Meets target (preliminary classification). |
| Why, what-if and compare (live data) | 20 | 20 in separate test CSV | Test through Copilot/SQL intents; do not teach fixed numeric answers. |
| **Total topic minimums** | **220** | **229 taught-intent estimate + 20 live-data tests** | Marketing coverage still needs at least 7 additional distinct questions. |

**How these figures were derived:** The expanded teaching CSV contains 260 rows: 200 teammate-provided rows plus 60 suggested additions. A content-based review grouped 38 policy-question phrasings into 7 underlying intents, so those variations are not counted repeatedly; this gives an estimated 229 distinct taught intents. The current topic counts are a preliminary manual classification because the CSV does not contain a `topic` field. Finalise the topic tags with the team before submission and retain the separate 20-question live-data test file. The marketing category is currently below the required minimum, so add at least seven genuinely different marketing/ROI questions and retest them before claiming the topic quota is complete.

### 10.2 Question CSV format

The application's import endpoint accepts a CSV with these columns:

```csv
question,answer,keywords
```

The export format may additionally contain `added_by` and `when`. The import logic uses `question` (or `q`), `answer` (or `a`) and `keywords`; additional columns are ignored by the importer.

The working question files prepared during Milestone 4 work are:

- `taught_questions.csv` — the final reviewed teaching set to keep in this folder.
- `live_data_test_questions_not_for_teaching.csv` — separate live-data questions for probing and SQL/intent tuning; do not import these as fixed answers.

The expanded teaching CSV prepared for review contains 260 rows (200 teammate-provided rows plus 60 suggested additions). Before submission, classify the final questions by topic and collapse rephrased versions into one intent when calculating the distinct-question count. The CSV does not currently contain a native `topic` field, so topic totals must be validated separately rather than inferred from the raw row count.

### 10.3 Import through the application

1. Sign in with an administrator account.
2. Open **Admin → Teach Copilot**.
3. Select the CSV import option.
4. Upload `taught_questions.csv`.
5. Check the import result for rows taught and rows skipped.
6. Confirm the total taught count shown by the page.
7. Open AI Copilot and ask representative questions from each topic.
8. Confirm answers are appropriate and that taught answers show their source/provenance where displayed.
9. Export the taught question set from the application and save it as `taught_questions.csv` in the repository.

The import route processes up to 500 rows per upload and calls the application's teaching function for accepted rows. That teaching function stores/updates the taught answer and attempts to add the question/answer to the knowledge base. Import through the UI rather than inserting rows directly into SQLite.

### 10.4 Find unanswered questions

In **Admin → Teach Copilot**, use **Test them now**. The UI accepts up to 25 questions per probe submission, so a 200-question evaluation needs at least eight batches of 25. For 220 questions, use nine batches (the last batch may contain fewer than 25).

- Record questions that are unanswered.
- Review `Weak match` outputs and thumbs-down feedback.
- Add missing policy/definition answers through Teach Copilot.
- Add supporting documents for broader topics.
- For live numerical questions, improve the intent/synonym/SQL route instead of adding a fixed answer.

### 10.5 Counter and export

The Milestone 4 brief asks for the `GOAL` value in `views_misc.py` to be set to `200` and the label changed from `goal: 50+` to the new goal. Confirm the final UI shows the required goal progress, then export the taught questions and keep the CSV in the repository.

**Final taught count shown by the running application:** `[FILL IN from Admin → Teach Copilot]`  
**Distinct question intents after deduplication:** `[FILL IN after topic review]`  
**Knowledge-base documents/chunks shown by the application:** `[FILL IN from Admin → Knowledge Base]`

## 11. Copilot evaluation and tuning

### 11.1 Before-tuning baseline

Before changing answers, keywords, intents or retrieval settings:

1. Run the agreed question set through **Test them now** in consistent batches.
2. Open **Admin → Copilot insights**.
3. Save the number tested, answered, unanswered and weak matches.
4. Record the baseline answer rate.

| Baseline metric | Value |
|---|---:|
| Distinct questions in the evaluation set | `[FILL IN]` |
| Answered correctly after review | `[FILL IN]` |
| Weak match | `[FILL IN]` |
| Unanswered | `[FILL IN]` |
| Probe errors (exclude from the valid denominator; investigate separately) | `[FILL IN]` |
| Baseline answer rate | `[FILL IN]%` |

Use a consistent formula:

`Answer rate = correctly answered questions / valid questions tested × 100`

Do not count an unrelated or weak answer as correct merely because the Copilot returned text. Keep probe errors separate and rerun failed requests.

### 11.2 Changes made during tuning

Use the following table as the tuning log. Add one row for every meaningful correction and retest.

| Question or topic | What went wrong | Change made | Retest result/evidence |
|---|---|---|---|
| `[FILL IN]` | `[FILL IN]` | `[FILL IN: answer / keyword / document / intent / synonym / retrieval change]` | `[FILL IN]` |
| `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |

The supplied brief recommends correcting the largest group of failures first, improving taught answers/keywords, adding missing documents, adding intents in `copilot_pro.py`, or adding synonyms in `qa.py`.

### 11.3 After-tuning results

| After-tuning metric | Value |
|---|---:|
| Distinct questions tested | `[FILL IN]` |
| Correct answers after review | `[FILL IN]` |
| Weak matches | `[FILL IN]` |
| Unanswered | `[FILL IN]` |
| Probe errors | `[FILL IN]` |
| After-tuning answer rate | `[FILL IN]%` |
| Required target | **90% or more** |

**Do not fill this table from estimates.** Use the actual Copilot insights/probe results, then manually review correctness for the evaluation set.

### 11.4 Feature demonstration checklist

| Feature | Test procedure | Result |
|---|---|---|
| Typo repair | Submit a question with a deliberate spelling mistake. | `[FILL IN]` |
| Follow-up context | Ask a question, then ask a contextual follow-up such as “and last week?”. | `[FILL IN]` |
| Chart on request/structured answer | Ask a supported numerical question and request a chart. | `[FILL IN]` |
| Small talk | Test greeting, thanks and “what can you do?”. | `[FILL IN]` |
| Translation | Ask in Hindi or another supported language and confirm translation/answer behaviour. | `[FILL IN]` |
| Taught-answer source | Ask a question that exists in the taught set. | `[FILL IN]` |
| Unknown response | Ask a question outside the database and knowledge-base coverage. | `[FILL IN]` |

## 12. Performance results

Record measurements from the final Docker build. Take measurements after the model states have settled; do not use the first few seconds of startup as the final load time.

#### 21.1 Model load and device measurements

| Mode | Model/component | Model name/version shown by System Check | Device | Load time (s) | VRAM used/reserved (GB) | RAM used (GB) |
|---|---|---|---|---:|---:|---:|
| FULL | Qwen language model | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| FULL | NLLB translation | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| LITE | Qwen language model | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| LITE | NLLB translation | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| OFF | Language/translation models | Disabled state shown in System Check | N/A | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |

#### 21.2 Response performance

Use the same 20-question benchmark and comparable application data in each mode.

| Metric | FULL | LITE | OFF |
|---|---:|---:|---:|
| Questions tested | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| Average seconds per answer | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| Median seconds per answer | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| Tokens per second (where an LLM is active) | `[FILL IN]` | `[FILL IN]` | N/A |
| Correct answers | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |
| Weak/unanswered | `[FILL IN]` | `[FILL IN]` | `[FILL IN]` |

#### 21.3 How to collect evidence

- Model names, states, device and model load times: **Admin → System Check** and `/api/health`.
- Container RAM and CPU: `docker stats --no-stream`.
- NVIDIA VRAM: `nvidia-smi` on the host and the GPU/VRAM fields in the application's health response.
- Response time: Copilot answer trace/log or a timed, repeatable benchmark using the same question set.
- Tokens per second: the Copilot response trace/health statistics when the LLM is active.

## 13. Presentation and live demonstration

The Milestone 4 presentation must be provided as both PowerPoint (`.pptx`) and PDF (`.pdf`). Use 16:9 slides, at least 24 pt text, no more than six lines of primary text per slide, and one relevant image/diagram per slide.

| Slide | Required content | Evidence image to use |
|---:|---|---|
| 1. Title | Project name, team members, batch, mentor and date. | Project logo or a clean application/dashboard image. |
| 2. Problem statement | Multi-outlet franchise problem and one measured figure from the project's data. | Dashboard/operational issue screenshot; cite the specific metric. |
| 3. Our solution | Agents monitor outlets, Copilot answers questions, people approve actions; include architecture. | Architecture diagram. |
| 4. Tech stack | FastAPI, SQLite, LangGraph, RAG, Qwen, NLLB and Docker; explain each briefly and accurately. | Architecture/technology diagram. Do not list FAISS unless it is actually used. |
| 5. AI Copilot | Answer layers, taught questions, before/after rate and one Copilot example. | Teach Copilot count, Copilot insights and a sourced/taught answer. |
| 6. AI agents | What each agent monitors; one run and one simulator example. | Agent run and simulator screenshot. |
| 7. Challenges and future implementation | Three problems with cause/fix and three future steps. | Small evidence collage or architecture roadmap. |
| 8. Thank you | Team, mentor, GitHub link and “Questions?”. | Team/project closing slide. |

### Live demo sequence

1. Start Docker on the local machine in the tested mode.
2. Show Docker status and Admin → System Check.
3. Sign in using two roles.
4. Demonstrate an action denied by role permissions (HTTP 403) using a non-admin account.
5. Run an agent and show the resulting finding/action.
6. Run a simulator and explain its assumptions and outputs.
7. Ask the Copilot one SQL-backed question.
8. Ask a knowledge-base question and show its sources.
9. Ask a taught question.
10. Ask a question for which the application should say it cannot compute/does not know.

Start Docker at least 15 minutes before the evaluation slot and record a two-minute backup demo video.

## 14. User roles and demo accounts

For the Franchise configuration, the application source defines these roles:

| Role | Typical access in the application |
|---|---|
| Admin | Administration, user/role controls, system/knowledge-base tools, data feeds and the full application menu. |
| Franchise Owner | Broad operational access, approvals and data-feed functionality; no Admin-only administration page. |
| Store Manager | Operational pages such as workforce, outlets, inventory, sentiment, audit, approvals, reports and notifications, subject to outlet scope and permission checks. |
| Staff | Limited access to Copilot, approvals/notifications, profile and the Command Center according to configured permissions. |
| Customer | Limited access to Copilot, sentiment/customer-facing pages and profile. |

Built-in demo email identities in the Franchise configuration (when demo-user creation is enabled):

- `admin@infosys.com` — Admin (administrator email is configurable).
- `owner@infosys.com` — Franchise Owner.
- `manager@infosys.com` — Store Manager.
- `staff@infosys.com` — Staff.
- `customer@infosys.com` — Customer.

Passwords are intentionally not printed here. Use local demo-only credentials configured for the evaluation and never commit passwords to GitHub. Change any default credentials before exposing the application beyond the local demo machine.

## 15. Problems faced and fixes

Record issues actually encountered in the project. The rows below are examples/templates; replace or edit them to match the final build.

| Problem | Cause | Fix / action | Verification |
|---|---|---|---|
| Docker could not connect to the Linux engine | Docker Desktop engine/context was not ready. | Start Docker Desktop, select `desktop-linux`, and verify `docker version` shows Client and Server. | `[FILL IN: screenshot/log]` |
| GPU not visible inside container | Docker GPU passthrough or GPU Compose override was not active. | Verify NVIDIA driver/Docker Desktop WSL2 GPU support and run the GPU Compose configuration. | `[FILL IN: nvidia-smi / health output]` |
| Qwen startup reported `AutoTokenizer` import failure | Model-loader startup/import issue in the running application process. A separate Python process later imported `AutoTokenizer` and `AutoModelForCausalLM` successfully. | Restarted the application and rechecked model health; record the final resolved state and evidence. | `[FILL IN: final health screenshot]` |
| Initial model downloads took time | Model weights were not yet present in the persistent cache. | Allowed the initial download to complete and retained the Hugging Face cache volume. | `[FILL IN: model ready / cache evidence]` |
| Weak or unanswered Copilot response | Missing taught answer, keywords, source document or structured intent. | Improve the taught answer/keywords, add a knowledge document, or update an intent/synonym and retest. | `[FILL IN: before/after evidence]` |
| FULL mode unavailable on the developer laptop | RTX 4050 Laptop GPU has 6 GB VRAM, below the 12 GB FULL requirement in the brief. | Test FULL on a compatible teammate/mentor/cloud GPU; use LITE on the developer laptop. | `[FILL IN: remote machine evidence or mark not tested]` |

## 16. Requirements and dependency management

The repository must include a `requirements.txt` with exact package versions from the environment used to build/test the final application. Generate the initial freeze from the running container, then remove packages that are not used and retain every direct dependency needed to reproduce the build.

Example PowerShell command (run from this folder):

```powershell
docker compose exec -T app python -m pip freeze | Set-Content -Encoding ascii .\requirements-freeze.txt
```

Review `requirements-freeze.txt`, compare it to imports/build files, and maintain the curated, exact-version `requirements.txt` in the repository. Do not copy version numbers from another machine or an unrelated Docker image. Preserve the PyTorch/CUDA compatibility of the image used for GPU builds.

### Dependency groups to document

| Group | Packages specified by the Milestone 4 brief | Purpose |
|---|---|---|
| Web and security | `fastapi`, `uvicorn`, `PyJWT`, `python-multipart`, `requests` | API server, ASGI runtime, authentication tokens, file upload and HTTP clients. |
| Data and ML | `pandas`, `numpy`, `scipy`, `scikit-learn`, `vaderSentiment`; optional `prophet` | Data processing, numerical methods, ML/statistical utilities and sentiment analysis. |
| Agents | `langgraph` | Agent/state-graph orchestration (the application also has a fallback path). |
| AI models and RAG | `torch`, `transformers`, `accelerate`, `sentence-transformers`, `sentencepiece`, `huggingface_hub`, `langdetect` | Language model, translation, embeddings, model downloads and language detection. BM25 is implemented in the application. Add `faiss-cpu` only if the final source actually uses FAISS. |
| GPU and CPU quantisation | `bitsandbytes` for supported GPU 4-bit use; `llama-cpp-python` for a CPU GGUF path; optional `optimum[openvino]` | Hardware-specific inference acceleration/quantisation. Include only the paths actually implemented and tested. |
| Documents and charts | `pdfplumber`, `reportlab`, `matplotlib` | PDF extraction, PDF report generation and visualisation. |

**Dependency evidence:** `[FILL IN: Python version, pip freeze date, requirements.txt commit]`

## 17. GitHub submission checklist

Before pushing:

- [ ] `Dockerfile`, `docker-compose.yml`, `docker-compose.gpu.yml`, `entrypoint.sh`, `.env.example`, `.dockerignore` and `requirements.txt` are present.
- [ ] `.env`, passwords, API tokens, JWT secrets, model caches and database files are excluded from Git.
- [ ] `taught_questions.csv` is the final reviewed/exported teaching set.
- [ ] The question-topic table reflects distinct question intents, not raw rephrasing count.
- [ ] Baseline and after-tuning answer-rate values come from measured Copilot runs.
- [ ] FULL/LITE/OFF claims are supported by System Check and functional evidence; FULL is tested on eligible hardware.
- [ ] Model load time, RAM/VRAM and response-time tables are filled from measurements.
- [ ] The 20-answer quality check is completed.
- [ ] Every required screenshot listed below is saved and embedded with a caption.
- [ ] The eight-slide PPTX and PDF are included.
- [ ] Team members, roles, contributions and mentor name are filled in.
- [ ] Notebook output cells are cleared before a notebook is committed, if the notebook is included.
- [ ] `README.md` and all links/screenshots render correctly in GitHub.

Suggested `.gitignore` entries:

```gitignore
.env
*.db
*.sqlite
*.sqlite3
__pycache__/
*.py[cod]
.venv/
venv/
.hf_cache/
hf_cache/
models/
secrets/
*.log
```

## 18. Team and mentor

Fill this section using the official team information. Do not invent roles or contributions.

| Team member | Role | Contribution to FranchiseOps AI / Milestone 4 |
|---|---|---|
| `[NAME 1]` | `[ROLE]` | `[WHAT THEY BUILT / TESTED]` |
| `[NAME 2]` | `[ROLE]` | `[WHAT THEY BUILT / TESTED]` |
| `[NAME 3]` | `[ROLE]` | `[WHAT THEY BUILT / TESTED]` |

_Add or remove rows to match the actual team size._

**Mentor:** `[MENTOR NAME]`

## 19. Future work

List only realistic next steps that are not already implemented and tested. Possible directions include:

- Connect authorised production data feeds and implement connector monitoring/retry policies.
- Calibrate agent thresholds and simulator assumptions against verified franchise operating history.
- Expand the policy knowledge base with approved, version-controlled documents.
- Improve question coverage and Copilot evaluation with a maintained regression benchmark.
- Improve inference efficiency and validate model deployment across more GPU/CPU configurations.
- Add deployment observability, backup/restore procedures and stronger production security controls.

## 20. Licence

`[FILL IN: licence name and link, or state “No licence has been assigned yet.”]`

Do not add a licence unless the project owner/team has agreed to that licence.

---

## 21. Screenshot evidence and how to capture it

Create the folder if it does not exist:

```powershell
New-Item -ItemType Directory -Force .\screenshots | Out-Null
```

For each screenshot below:

1. Open the named page or run the named command.
2. Set up the state being demonstrated (for example, a successful agent run or a pending approval).
3. Use **Win + Shift + S** on Windows to open Snipping Tool.
4. Capture the application area or readable terminal output. Keep the page title and important result visible.
5. Save the image using the exact filename shown in the table, under `screenshots/` (or the listed subfolder).
6. Do not include passwords, access tokens, email app passwords, private customer data or `.env` content.
7. Keep the image readable; avoid tiny full-desktop captures when a focused crop is clearer.

The image links below are placeholders. They will display after you save the corresponding image files in the repository.

### 21.1 Authentication and user access

| Filename | What to show and how to get it |
|---|---|
| `01-login.png` | Sign out and capture the login screen before entering credentials. Do not show a password. |
| `02-register.png` | Open the Register flow and capture the form with no personal information entered. |
| `03-profile.png` | Sign in with a demo user, open **My Profile**, and capture the profile/settings page. Hide personal data if any. |
| `04-role-denied-403.png` | Sign in as a restricted role (for example Staff), attempt a known Admin-only action, and capture the visible 403/permission-denied result. Do not use the Admin account for this test. |

<!-- Capture the four authentication/access screens above and save them using the listed filenames. -->

![Login screen](screenshots/01-login.png)

*Figure 1. FranchiseOps AI login screen.*

![Registration screen](screenshots/02-register.png)

*Figure 2. User registration screen.*

![Profile screen](screenshots/03-profile.png)

*Figure 3. Signed-in user's profile and preferences.*

![403 permission denied](screenshots/04-role-denied-403.png)

*Figure 4. Restricted user denied an Admin-only operation.*

### 21.2 Home dashboard and every Franchise menu page

Capture one screenshot of each page after it has fully loaded. Use a representative populated view, not a loading state.

| Filename | Where to navigate |
|---|---|
| `05-home-dashboard.png` | Home/landing dashboard after sign-in. |
| `06-command-center.png` | **Command Center**. Show agent/operational overview and open actions where available. |
| `07-ai-copilot-page.png` | **AI Copilot** landing/chat page. |
| `08-approvals-page.png` | **Approvals** page, preferably with a pending item and its approval steps. |
| `09-workforce-page.png` | **Agent 1 · Workforce** page. |
| `10-outlets-page.png` | **Agent 2 · Outlets** page. |
| `11-inventory-page.png` | **Agent 3 · Inventory** page. |
| `12-marketing-page.png` | **Agent 4 · Marketing** page. |
| `13-sentiment-page.png` | **Agent 5 · Sentiment** page. |
| `14-audit-page.png` | **Agent 6 · Audit** page. |
| `15-digital-twin-page.png` | **Digital Twin** page. |
| `16-reports-page.png` | **Reports** page. |
| `17-notifications-page.png` | **Notifications** page. |
| `18-data-feed-center.png` | **Data Feed Center** page. |
| `19-admin-dashboard.png` | **Admin** dashboard. |

![Home dashboard](screenshots/05-home-dashboard.png)

*Figure 5. FranchiseOps AI home dashboard.*

![Command Center](screenshots/06-command-center.png)

*Figure 6. Command Center with the operational and agent overview.*

![AI Copilot page](screenshots/07-ai-copilot-page.png)

*Figure 7. AI Copilot interface.*

![Approvals page](screenshots/08-approvals-page.png)

*Figure 8. Approval queue and approval workflow.*

![Workforce page](screenshots/09-workforce-page.png)

*Figure 9. Workforce agent page.*

![Outlets page](screenshots/10-outlets-page.png)

*Figure 10. Outlet performance agent page.*

![Inventory page](screenshots/11-inventory-page.png)

*Figure 11. Inventory agent page.*

![Marketing page](screenshots/12-marketing-page.png)

*Figure 12. Marketing agent page.*

![Sentiment page](screenshots/13-sentiment-page.png)

*Figure 13. Sentiment and customer-feedback page.*

![Audit page](screenshots/14-audit-page.png)

*Figure 14. Audit agent page.*

![Digital Twin page](screenshots/15-digital-twin-page.png)

*Figure 15. Digital Twin scenario workspace.*

![Reports page](screenshots/16-reports-page.png)

*Figure 16. Reports page.*

![Notifications page](screenshots/17-notifications-page.png)

*Figure 17. Notifications page.*

![Data Feed Center](screenshots/18-data-feed-center.png)

*Figure 18. Data Feed Center.*

![Admin dashboard](screenshots/19-admin-dashboard.png)

*Figure 19. Admin dashboard.*

### 21.3 Each agent: one run

Run each agent from its page or the Command Center, wait for the result, and capture the findings/score/action. For Anomaly and Digest, use the relevant Command Center/agent output area if they do not have a separate menu page.

| Filename | Agent run to show |
|---|---|
| `20-agent-workforce-run.png` | Staff/workforce agent completed run and its finding. |
| `21-agent-outlet-run.png` | Outlet agent completed run and its finding. |
| `22-agent-inventory-run.png` | Inventory agent completed run and its finding. |
| `23-agent-marketing-run.png` | Marketing agent completed run and its finding. |
| `24-agent-sentiment-run.png` | Feedback/sentiment agent completed run and its finding. |
| `25-agent-audit-run.png` | Audit agent completed run and its finding. |
| `26-agent-anomaly-run.png` | Anomaly agent completed run and its finding. |
| `27-agent-digest-run.png` | Digest agent output or generated digest. |

![Workforce agent run](screenshots/20-agent-workforce-run.png)

*Figure 20. Workforce agent result.*

![Outlet agent run](screenshots/21-agent-outlet-run.png)

*Figure 21. Outlet agent result.*

![Inventory agent run](screenshots/22-agent-inventory-run.png)

*Figure 22. Inventory agent result.*

![Marketing agent run](screenshots/23-agent-marketing-run.png)

*Figure 23. Marketing agent result.*

![Sentiment agent run](screenshots/24-agent-sentiment-run.png)

*Figure 24. Sentiment/feedback agent result.*

![Audit agent run](screenshots/25-agent-audit-run.png)

*Figure 25. Audit agent result.*

![Anomaly agent run](screenshots/26-agent-anomaly-run.png)

*Figure 26. Anomaly agent result.*

![Digest agent run](screenshots/27-agent-digest-run.png)

*Figure 27. Digest output.*

### 21.4 Simulator tabs

Open the **Simulator** tab for each available Franchise simulator, enter a scenario, run it and capture the outputs including assumptions.

| Filename | Simulator view |
|---|---|
| `28-sim-inventory.png` | Inventory simulator. |
| `29-sim-workforce.png` | Workforce simulator. |
| `30-sim-outlet-pnl.png` | Outlet P&L simulator. |
| `31-sim-marketing.png` | Marketing budget simulator. |
| `32-sim-sentiment.png` | Reviews and rating simulator. |
| `33-sim-audit.png` | Audit readiness simulator. |

![Inventory simulator](screenshots/28-sim-inventory.png)

*Figure 28. Inventory scenario and projected stock outcomes.*

![Workforce simulator](screenshots/29-sim-workforce.png)

*Figure 29. Workforce scenario and staffing exposure.*

![Outlet P&L simulator](screenshots/30-sim-outlet-pnl.png)

*Figure 30. Outlet P&L scenario.*

![Marketing simulator](screenshots/31-sim-marketing.png)

*Figure 31. Marketing budget scenario.*

![Sentiment simulator](screenshots/32-sim-sentiment.png)

*Figure 32. Review and rating scenario.*

![Audit simulator](screenshots/33-sim-audit.png)

*Figure 33. Audit readiness scenario.*

### 21.5 Actions, approvals and audit log

| Filename | What to show and how to get it |
|---|---|
| `34-actions-list.png` | Open the Command Center/action list and capture proposed/open actions raised by agents. |
| `35-approval-step.png` | Open an action awaiting human approval and show its approval chain/current step. |
| `36-approved-or-rejected-action.png` | Complete a permitted approval/rejection using an authorised role and capture the resulting status. |
| `37-audit-log.png` | Open Admin/Audit Log and show the corresponding event. Mask sensitive user data. |

![Actions list](screenshots/34-actions-list.png)

*Figure 34. Agent-generated actions.*

![Approval step](screenshots/35-approval-step.png)

*Figure 35. Human approval step for a proposed action.*

![Approval result](screenshots/36-approved-or-rejected-action.png)

*Figure 36. Resulting approval decision and status.*

![Audit log](screenshots/37-audit-log.png)

*Figure 37. Audit trail for the action.*

### 21.6 Admin, System Check, roles and access

| Filename | What to show and how to get it |
|---|---|
| `38-admin-system-check-lite.png` | Sign in as Admin and capture System Check on the developer's LITE machine, including selected mode, model and device if displayed. |
| `39-admin-roles-access.png` | Open the Admin roles/users/access section and capture role names and scope controls; do not reveal passwords. |
| `40-admin-knowledge-base-documents.png` | Open Admin → Knowledge Base and show the document list. |
| `41-admin-knowledge-base-chunks.png` | Show the chunks/search/preview section and a representative retrieved chunk. |

![System Check — LITE](screenshots/38-admin-system-check-lite.png)

*Figure 38. System Check on the developer's 6 GB RTX 4050 laptop (expected hardware category: LITE).* 

![Roles and access](screenshots/39-admin-roles-access.png)

*Figure 39. Application roles and access controls.*

![Knowledge Base documents](screenshots/40-admin-knowledge-base-documents.png)

*Figure 40. Knowledge Base document inventory.*

![Knowledge Base chunks](screenshots/41-admin-knowledge-base-chunks.png)

*Figure 41. Knowledge Base chunks/retrieval evidence.*

### 21.7 Teach Copilot and Copilot insights

| Filename | What to show and how to get it |
|---|---|
| `42-teach-copilot-count.png` | Admin → Teach Copilot. Show the final taught count and goal progress. The requirement is 200/200 or more according to the final configured goal. |
| `43-copilot-insights-before.png` | Capture the initial insights after the baseline question probe and before tuning. |
| `44-copilot-insights-after.png` | Capture the final insights after tuning, with the final answer rate. |

![Teach Copilot count](screenshots/42-teach-copilot-count.png)

*Figure 42. Teach Copilot showing the final taught-question count.*

![Copilot insights before tuning](screenshots/43-copilot-insights-before.png)

*Figure 43. Copilot baseline metrics before tuning.*

![Copilot insights after tuning](screenshots/44-copilot-insights-after.png)

*Figure 44. Copilot metrics after tuning.*

### 21.8 Copilot answer examples

Use real questions and capture the returned result. Avoid showing a fabricated or manually edited answer.

| Filename | Question/test to perform |
|---|---|
| `45-copilot-sql-chart.png` | Ask a supported data question that returns structured SQL data and a chart. Keep the question and chart visible. |
| `46-copilot-answer-sources.png` | Ask a policy/definition question supported by a Knowledge Base document; show answer citations and Sources. |
| `47-copilot-taught-answer.png` | Ask one exact or rephrased taught question; show the answer and taught-answer source. |
| `48-copilot-unknown.png` | Ask a question that is not in the database, taught set or knowledge base; show the explicit unknown/cannot-compute response. |
| `49-copilot-translated-question.png` | Ask a question in Hindi or another supported language; show language detection/translation and the final answer. |

![SQL answer with chart](screenshots/45-copilot-sql-chart.png)

*Figure 45. SQL-backed Copilot response with a chart.*

![Answer with sources](screenshots/46-copilot-answer-sources.png)

*Figure 46. Knowledge-grounded Copilot answer with source references.*

![Taught answer](screenshots/47-copilot-taught-answer.png)

*Figure 47. Copilot response retrieved from a taught question.*

![Unknown answer](screenshots/48-copilot-unknown.png)

*Figure 48. Safe “I do not know/cannot compute” response when evidence is insufficient.*

![Translated question](screenshots/49-copilot-translated-question.png)

*Figure 49. Multilingual Copilot question and translated response.*

### 21.9 Docker evidence

Capture terminal output in a readable PowerShell window. Run the commands from the folder containing the Compose files.

| Filename | Command/action |
|---|---|
| `50-docker-compose-ps.png` | Run `docker compose ps` and capture service/container status. |
| `51-docker-images.png` | Run `docker image ls` and capture the submitted image/tag. |
| `52-docker-stats.png` | Run `docker stats --no-stream` and capture CPU/RAM usage. |
| `53-system-check-full.png` | On a compatible 12 GB+ GPU system, capture Admin → System Check in FULL. |
| `54-system-check-lite.png` | Capture Admin → System Check in LITE on the RTX 4050 6 GB laptop. |
| `55-system-check-off.png` | Set OFF, recreate the container and capture System Check showing neural models disabled. |

![Docker Compose status](screenshots/50-docker-compose-ps.png)

*Figure 50. Docker Compose service status.*

![Docker images](screenshots/51-docker-images.png)

*Figure 51. Docker image inventory.*

![Docker stats](screenshots/52-docker-stats.png)

*Figure 52. Docker container resource usage.*

![System Check — FULL](screenshots/53-system-check-full.png)

*Figure 53. System Check in FULL mode on compatible hardware.*

![System Check — LITE](screenshots/54-system-check-lite.png)

*Figure 54. System Check in LITE mode on the developer laptop.*

![System Check — OFF](screenshots/55-system-check-off.png)

*Figure 55. System Check in OFF mode.*


## References

- Infosys Springboard Internship 7.0, Batch 4 — Milestone 4 instructions supplied for this project.
- Uploaded FranchiseOps AI final application notebook: `FranchiseOps_AI_Final_Code_Fixed_Startup`.
- Application source modules including `server.py`, `gpu.py`, `copilot_pro.py`, `rag.py`, `domain_franchise.py`, `live_engine.py`, `sim_fr.py`, `mc_sims.py`, `views_franchise.py` and `views_misc.py`.

