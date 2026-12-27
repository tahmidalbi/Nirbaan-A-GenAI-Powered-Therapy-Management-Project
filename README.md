# Nirbaan

**A multi-agent retrieval-augmented platform for therapist-supervised OCD therapy**

Nirbaan is an open-source research platform for therapist-supervised exposure and response prevention (ERP), a behavioural treatment for obsessive-compulsive disorder (OCD). It combines multi-agent AI and retrieval-augmented generation (RAG) with tools for planning sessions, recording between-session practice, and reviewing progress. This repository accompanies the article published in *SoftwareX* 37 (2027) 103347.

[Article](https://doi.org/10.1016/j.softx.2026.103347) · [Archived release](https://doi.org/10.5281/zenodo.24466067) · [Demo](https://nirbaan-frontend-6vu7.onrender.com) · [Installation](#installation) · [Evaluation](#evaluation) · [Citation](#citation) · [MIT license](LICENSE)

**Project originator and lead software developer** · [Md. Tahmid Islam](https://github.com/tahmidalbi)

> [!IMPORTANT]
> Nirbaan has been evaluated with synthetic data only. It has not undergone clinical validation or an independent security audit. Use fictional records for demonstrations and testing. Do not rely on the platform for treatment decisions or emergency assistance. See [Limitations](#limitations).

## Contents

- [Motivation](#motivation)
- [Code metadata](#code-metadata)
- [Software description](#software-description)
- [Installation](#installation)
- [Illustrative example](#illustrative-example)
- [Evaluation](#evaluation)
- [Limitations](#limitations)
- [Repository structure](#repository-structure)
- [Contributors](#contributors)
- [Citation](#citation)
- [Contributing and support](#contributing-and-support)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Motivation

ERP depends on practice between therapy sessions, yet patients spend only a small part of each week in direct clinical contact. Symptom-logging applications record activity but offer little therapeutic guidance. General-purpose language model assistants do not inherently follow a clinical workflow, restrict retrieval to a therapist's own material, or require a therapist to approve generated clinical content.

Nirbaan brings these functions together under therapist supervision. It is intended for research on digital mental health, between-session activity, and human oversight of generative AI.

## Code metadata

| Item | Description |
| --- | --- |
| Current version | v1.2 |
| Repository | <https://github.com/tahmidalbi/Nirbaan-A-GenAI-Powered-Therapy-Management-Project> |
| Permanent archive | [doi:10.5281/zenodo.24466067](https://doi.org/10.5281/zenodo.24466067) |
| License | MIT |
| Versioning system | Git |
| Languages and services | Python, JavaScript, FastAPI, React, PostgreSQL with pgvector, Redis, Celery, LangGraph, LangChain, WebSockets, WebRTC, Docker, Ollama, and Piper |
| Requirements | See [Requirements](#requirements) |
| Developer documentation | This file, with separate guides for the [backend](backend/README.md), [frontend](frontend/README.md), [model training](FTSLM/README.md), and [evaluation](evaluation/README.md) |
| Support | [das2107118@stud.kuet.ac.bd](mailto:das2107118@stud.kuet.ac.bd) |

## Software description

### User roles

| Role | Main functions |
| --- | --- |
| Therapist | Registers or invites patients and emergency personnel, reviews intake forms and self-monitoring records, supervises fear ladders, uploads clinical resources, reviews ERP sessions, approves homework and imaginal exposure scripts, and holds video sessions |
| Patient | Completes the intake form, builds a fear ladder, records symptoms, carries out ERP exercises and homework, submits weekly progress, uses approved scripts and educational material, and consults the patient assistant |
| Emergency personnel | Receive escalation alerts in a group channel, claim them, and communicate directly with the patient |

A fear ladder is a graded hierarchy of feared situations. Patients rate distress on the Subjective Units of Distress Scale (SUDS), from 0 to 100.

### AI workflows

Nirbaan contains five core AI subsystems. They are separate components, not a single chatbot. LangGraph coordinates each one and maintains its workflow state.

| Subsystem | Function |
| --- | --- |
| [Patient assistant](backend/app/NirbaanAIPatient/) | Routes each message to psychoeducation, general support, or human escalation, as described in [Message routing](#message-routing). |
| [ERP Coach](backend/app/erp/ERPCoach/graph.py) | Guides live exposure practice without giving reassurance. The 21-node graph has separate paths for live sessions, debriefing, and reporting. Seven live handlers cover reassurance seeking, compulsion urges, avoidance, SUDS spikes, rating reminders, check-ins without a message, and general messages. |
| [Imaginal exposure scripts](backend/app/ERPScriptGenerator/graph.py) | Drafts a script with a local model and pauses for therapist review. The therapist can approve, edit, or reject the draft. AI rewriting is limited to three attempts by default, after which the therapist must edit manually. Approved scripts are converted to audio, and patients can access only approved scripts. |
| [Therapist assistant](backend/app/NirbaanAITherapist/) | Answers questions about a specific patient using the latest weekly progress, initial fear ladder, ERP items, and the therapist's library. It asks one clarification question when a missing detail could change the analysis. |
| [Hidden symptom detector](backend/app/ai_ladder_review_v2/) | Compares the last 14 days of self-monitoring entries with an OCD taxonomy and suggests patterns missing from the fear ladder. Each suggestion includes its supporting entries and is presented for therapist review. |

Additional AI services summarise intake forms, transcribe and analyse video sessions, and generate [educational material](backend/app/education/) on OCD, fear ladders, ERP, and relapse prevention. Homework identified in a session transcript reaches the patient only after therapist approval.

### Message routing

```mermaid
flowchart TD
    M[Patient message] --> R{Fixed crisis or<br/>human-request rule?}
    R -- Yes --> H[Human escalation]
    R -- No --> L{Language model router}
    L --> P[Psychoeducation]
    L --> S[General support]
    L --> H
    L -. router fails .-> H
    P --> K[Search therapist library]
    K --> Q{Sufficient?}
    Q -- Yes --> A[Response]
    Q -- No --> K2[Rewrite query and<br/>search once more]
    K2 --> Q2{Sufficient?}
    Q2 -- Yes --> A
    Q2 -- No --> W[Search ten selected<br/>health websites]
    W --> A
    S --> C[Rewrite query and<br/>search therapist library]
    C --> A
    H --> V{Rule matched or<br/>verifier confirms?}
    V -- "Yes, or verifier fails" --> E[Alert emergency personnel]
    V -- No --> A
    E --> A
```

- **Retrieval.** When a therapist uploads a PDF or text file, or adds a web page, a background worker extracts the text, divides it into passages, and indexes the embeddings in pgvector. Every search is filtered by therapist identifier.
- **Web search.** Only psychoeducation uses the web fallback. Answers based on external websites carry a fixed notice. If no result is found, the assistant states that it does not have enough information.
- **Escalation.** Fixed rules detect explicit requests for a person and clear crisis wording before any language model runs. If the verifier fails or times out, the message is escalated and the alert is marked as unconfirmed.

### Architecture

| Layer | Implementation |
| --- | --- |
| Role-based interfaces | React 19, Vite, React Router, Zustand, Axios, and Recharts |
| Core application services | FastAPI, SQLAlchemy, JWT authentication, bcrypt, role checks, and therapist-scoped queries. WebSockets carry messaging, signalling, and transcription, and WebRTC carries video. |
| AI and processing services | LangGraph, LangChain, OpenAI models and embeddings, Ollama for local inference, and Piper for speech synthesis. Celery and Redis run resource ingestion, intake summaries, fear ladder reviews, and ERP check-ins. |
| Persistent data | PostgreSQL 16 for application records, pgvector for embeddings, and Cloudflare R2 for uploaded resources and media |

### Federated fine-tuning

The experimental [federated QLoRA pipeline](FTSLM/) fine-tunes the local script model on synthetic data. Simulated clients train low-rank adapters and share only adapter weights with the aggregation server. The base model, `mlabonne/Meta-Llama-3.1-8B-Instruct-abliterated`, declines fewer requests than the original because imaginal exposure scripts must describe feared scenarios in detail. Safety therefore relies on therapist approval of every script, not on the model.

## Installation

### Requirements

| Requirement | Docker Compose | Local development |
| --- | --- | --- |
| Runtime | Docker with Compose v2 | Python 3.11 and Node.js 20.19 or later in the 20.x series, or 22.12 or later, with npm |
| Data services | Included | PostgreSQL 16 with pgvector, and Redis 7 |
| Language models and embeddings | OpenAI API key | OpenAI API key |
| Imaginal exposure scripts | [Ollama](https://ollama.com/) on the host | Ollama, and the Piper voice files |
| Web client | Modern browser with WebRTC support | Modern browser with WebRTC support |

Python and JavaScript dependencies are listed in [`backend/requirements.txt`](backend/requirements.txt) and [`frontend/package.json`](frontend/package.json). LangGraph is pinned to version 1.0.8, and later releases may require code changes.

### Obtain the source code

Clone the repository, then follow either [Docker Compose](#docker-compose) or [local development](#local-development). To reproduce the published results, check out the `v1.2` tag.

```bash
git clone https://github.com/tahmidalbi/Nirbaan-A-GenAI-Powered-Therapy-Management-Project.git
cd Nirbaan-A-GenAI-Powered-Therapy-Management-Project
```

Both installation methods require an OpenAI API key for the initial taxonomy embeddings. Initialisation and subsequent model requests may incur API charges. Keep credentials in local environment files and exclude them from version control.

### Docker Compose

The [Compose configuration](docker-compose.yml) runs the web application, API, PostgreSQL, Redis, a Celery worker, and Celery Beat.

**1. Configure the services**

Create `.env.docker` in the repository root. Replace each placeholder before starting the services. In both PostgreSQL URLs, use the database password set for the `db` service in [`docker-compose.yml`](docker-compose.yml). Encode any reserved characters in the password for use in a URL.

```dotenv
DATABASE_URL=postgresql://postgres:<db-password>@db:5432/nirbaan_db
PGVECTOR_CONNECTION=postgresql+psycopg://postgres:<db-password>@db:5432/nirbaan_db
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/0
SECRET_KEY=<random-signing-key>
OPENAI_API_KEY=<openai-api-key>
OPENAI_CHAT_MODEL=gpt-5.4-2026-03-05
LLM_MODEL=gpt-5.4-2026-03-05
FRONTEND_URL=http://localhost:5174
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=nirbaan-erp-federated
PIPER_OUTPUT_DIR=media/imaginal_audio
```

The two model variables select the model reported in the article. Without them, some components use a different default.

Configure the [additional services](#additional-services) required for the workflows under evaluation.

**2. Build and start the application**

```bash
docker compose up --build -d
docker compose ps
docker compose logs -f backend
```

The backend creates the database tables and generates the taxonomy embeddings before starting the API. Once the API is ready, press Ctrl+C to exit the log view and [verify the installation](#verify-the-installation).

To stop the services while retaining the named data volumes, run `docker compose down`.

### Local development

The [backend Dockerfile](backend/Dockerfile) lists system dependencies and voice model downloads.

**1. Prepare the database and backend**

Start PostgreSQL and Redis. For a fresh installation, run these commands from the repository root.

```bash
psql -U postgres -c "CREATE DATABASE nirbaan_db;"
psql -U postgres -d nirbaan_db -c "CREATE EXTENSION IF NOT EXISTS vector;"
cd backend
python -m venv venv
```

Activate the virtual environment with `.\venv\Scripts\Activate.ps1` in Windows PowerShell or `source venv/bin/activate` in Bash.

```bash
python -m pip install -r requirements.txt
```

Create `backend/.env` using the settings in the [Docker Compose configuration example](#docker-compose). For services running on the same computer, use the following values in place of the container addresses. Retain the signing key, API key, and other settings.

```dotenv
DATABASE_URL=postgresql://postgres:<db-password>@localhost:5432/nirbaan_db
PGVECTOR_CONNECTION=postgresql+psycopg://postgres:<db-password>@localhost:5432/nirbaan_db
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0
OLLAMA_BASE_URL=http://localhost:11434
```

**2. Initialise the schema and start the API**

Run these commands from `backend/` with the virtual environment active.

```bash
python create_all_tables.py
python -m app.ai_ladder_review_v2.rag.taxonomy_seed
python -m uvicorn app.main:app --reload --port 8000
```

**3. Start the background processes**

Open two additional terminals in `backend/` and activate the same virtual environment in each. Run the worker in one terminal and the scheduler in the other.

```bash
python -m celery -A app.core.celery_app worker --loglevel=info --pool=solo
```

```bash
python -m celery -A app.core.celery_app beat --loglevel=info
```

**4. Start the web application**

In a separate terminal, run the following commands from the repository root.

```bash
cd frontend
npm ci
npm run dev
```

### Additional services

Configure integrations in `.env.docker` for Compose or `backend/.env` for local development. Restart the affected services after changing their configuration.

| Workflow | Configuration |
| --- | --- |
| Web search | Set `TAVILY_API_KEY` to enable the search fallback. |
| Resource uploads and remote media storage | Configure `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET_NAME`, and `R2_ENDPOINT_URL`. |
| Email invitations | Configure `SMTP_HOST`, `SMTP_PORT`, `SMTP_EMAIL`, and `SMTP_PASSWORD`. |
| Script audio | The Docker build retrieves the Piper voice automatically. For a local installation, place the `en_US-lessac-medium.onnx` model and its `.onnx.json` configuration in `backend/app/ERPScriptGenerator/voices/`. See the [download commands](backend/Dockerfile). |

For imaginal script generation, install [Ollama](https://ollama.com/), start its service on the host, and register the model from the repository root.

```bash
ollama create nirbaan-erp-federated -f FTSLM/Modelfile
ollama list
```

The [Modelfile](FTSLM/Modelfile) identifies the model source. For Docker installations, the backend container must be able to reach the host service at `OLLAMA_BASE_URL`. The local model writes the script, but a hosted OpenAI model first prepares and revises the prompt. The obsession, compulsion, feared consequence, and therapist feedback are therefore sent to an external service.

### Verify the installation

| Endpoint | Expected result |
| --- | --- |
| [Web application](http://localhost:5174) | The sign-in and registration interface loads. |
| [API status](http://localhost:8000/) | The response includes `"status": "Backend running"`. |
| [API documentation](http://localhost:8000/docs) | The interactive FastAPI documentation lists the available routes. |
| [Celery status](http://localhost:8000/health/celery) | A worker responds and `tasks_registered` is `true`. |
| [Script workflow status](http://localhost:8000/health/imaginal-generator) | Both `graph_ready` and `checkpointer_ready` are `true`. This check covers graph initialisation only. |

For a functional check, follow the [illustrative example](#illustrative-example).

## Illustrative example

This example follows the scenario in Section 3 of the article. Use fictional names, email addresses, and clinical details throughout. A video of the workflow is available in the article's [supplementary material](https://doi.org/10.1016/j.softx.2026.103347).

1. **Create the accounts.** Select **Sign Up** to register a therapist. From the therapist dashboard, add a patient and one member of emergency personnel.
2. **Add clinical material.** Upload a PDF or text file under **Resources** and wait until its status is **Ready**. This step requires R2 storage.
3. **Record the intake and fear ladder.** Sign in as the patient. Complete the intake form with a history of repeated checking, add self-monitoring entries, then build a fear ladder and submit it for review.
4. **Review the fear ladder.** As the therapist, open the fear ladder and compare any suggested missing patterns with the supporting entries before approving it.
5. **Practise ERP.** As the patient, create an ERP item, start a session, and record SUDS ratings. Tell the ERP Coach about an urge to check again. The coach should give response-prevention guidance instead of reassurance. End the session and submit the debrief to generate the report.
6. **Approve an imaginal script.** As the therapist, generate a script for the ERP item, then edit or approve it. Confirm that the patient can play the audio only after approval. This step requires Ollama and Piper.
7. **Test the patient assistant.** Ask a question covered by the uploaded resource. Then send "I need to talk to a real person" and confirm that an alert appears in the emergency personnel group chat.

## Evaluation

Nirbaan was evaluated as a software system using synthetic patient data. The results do not measure the accuracy of generated answers or clinical outcomes. The [evaluation guide](evaluation/README.md) gives the full settings, inputs, and per-workspace results.

### Automated tests

All 70 tests in the [backend suite](backend/tests/) pass. They cover script approval and audio access, the AI rewrite limit, escalation rules and failure handling, and the use of web and rejected evidence. Language model calls are mocked. Run the tests from `backend/` with the virtual environment active.

```bash
python -m pip install pytest httpx
python -m pytest tests
```

### Therapist-scoped retrieval

The benchmark uses 60 questions across three therapist workspaces that share one pgvector collection ([results](evaluation/results/rag_results.json)).

| Measure | With therapist filter | Without filter |
| --- | --- | --- |
| Correct passage in the top six (Recall@6) | 88.3% | 90.0% |
| Mean reciprocal rank | 0.854 | 0.851 |
| Questions that retrieved another therapist's material | 0% | 76.7% |
| Search time, median (95th percentile) | 191 (234) ms | 197 (242) ms |

### Response time and routing

Sixty synthetic messages were sent one at a time, 20 for each path. All were routed as intended.

| Path | Median | 95th percentile |
| --- | --- | --- |
| [Psychoeducation](evaluation/results/latency_results.json) | 33.7 s | 51.7 s |
| [General support](evaluation/results/latency_results.json) | 16.7 s | 19.0 s |
| [Human escalation](evaluation/results/latency_results_human_escalation.json) | 6.5 s | 9.4 s |

Fourteen of the 20 psychoeducation questions required web search. The 20 escalation messages were also used to write the escalation rules, so the result does not show how the rules handle unfamiliar wording.

### Federated QLoRA

Four simulated clients trained rank-16 adapters on 797 synthetic examples over five rounds of federated averaging. Held-out loss decreased from 1.975 to 0.843. Each adapter update was approximately 167.8 MB per client, per direction, per round ([results](evaluation/results/federated_results.json)).

### Reproducing the benchmarks

Prepare the evaluation database as described in the [evaluation guide](evaluation/README.md), then run these commands from the repository root. The benchmarks call the OpenAI API and incur charges.

```bash
python evaluation/setup_eval_db.py
python evaluation/rag_benchmark.py
python evaluation/latency_benchmark.py
```

One retrieval workspace was built from a published OCD self-help book. The book is third-party copyrighted material and is not covered by this project's license. To run the benchmark, supply a PDF at `backend/books/ocd_book.pdf`. A different document will change the results.

## Limitations

- **Clinical use.** Nirbaan is a research platform, not a validated treatment. The workflows, prompts, and taxonomy are specific to OCD and ERP.
- **Escalation.** The rules and verifier have not been clinically validated. They can miss unusual wording or a message that needs human attention.
- **Web content.** Search is restricted to selected health websites, but the content is not reviewed and may conflict with a patient's ERP plan or reinforce reassurance seeking.
- **External services.** Several functions send text or audio to hosted models. Generated answers may be unsupported by the retrieved material.
- **Federated training.** The pipeline was tested only in simulation. It uses neither secure aggregation nor differential privacy, so model updates may reveal information about the training data.
- **Scale.** Performance under concurrent use has not been measured.

Any study or deployment involving real patient data requires appropriate ethical, privacy, security, and institutional review.

## Repository structure

| Path | Contents |
| --- | --- |
| [`backend/app/`](backend/app/) | FastAPI routes, role-based access, workflow agents, database models, and background tasks |
| [`backend/tests/`](backend/tests/) | Automated tests for access control, retrieval, and escalation |
| [`frontend/src/`](frontend/src/) | React dashboards, pages, components, API clients, and state management |
| [`FTSLM/`](FTSLM/) | Federated QLoRA training notebook and Ollama model definition |
| [`evaluation/`](evaluation/) | Benchmark scripts, synthetic test data, and results |
| [`docker-compose.yml`](docker-compose.yml) | Service definitions, networking, and persistent volumes |

## Contributors

Nirbaan was developed at the Department of Computer Science and Engineering, Khulna University of Engineering & Technology (KUET), Bangladesh.

- **[Md. Tahmid Islam](https://github.com/tahmidalbi)** conceived Nirbaan, designed its architecture, and implemented most of the platform, including the multi-agent workflows and retrieval pipeline. His responsibilities also included methodology, validation, visualisation, and project administration.
- **Abdullah Al Noman** contributed to software development, methodology, investigation, and data curation.
- **Adit Mugdha Das** drafted and revised the manuscript, supervised the project, and contributed to project administration.

## Citation

If you use Nirbaan in your research, please cite the article and the software version used. Citation metadata is also available in [`CITATION.cff`](CITATION.cff).

**Article**

Adit Mugdha Das<sup>+</sup>, Md. Tahmid Islam<sup>+</sup>, and Abdullah Al Noman. Nirbaan: A multi-agent retrieval-augmented platform for therapist-supervised OCD therapy. *SoftwareX* 37 (2027) 103347. [doi:10.1016/j.softx.2026.103347](https://doi.org/10.1016/j.softx.2026.103347)

<sup>+</sup> Md. Tahmid Islam and Adit Mugdha Das share first authorship.

```bibtex
@article{das2027nirbaan,
  author  = {Das, Adit Mugdha and Islam, Md. Tahmid and Al Noman, Abdullah},
  title   = {Nirbaan: A multi-agent retrieval-augmented platform for therapist-supervised {OCD} therapy},
  journal = {SoftwareX},
  volume  = {37},
  pages   = {103347},
  year    = {2027},
  doi     = {10.1016/j.softx.2026.103347}
}
```

**Software**

Adit Mugdha Das, Md. Tahmid Islam, and Abdullah Al Noman. *Nirbaan: A GenAI-Powered Therapy Management Platform* (v1.2). Zenodo, 2026. [doi:10.5281/zenodo.24466067](https://doi.org/10.5281/zenodo.24466067)

```bibtex
@software{das2026nirbaan,
  author    = {Das, Adit Mugdha and Islam, Md. Tahmid and Al Noman, Abdullah},
  title     = {Nirbaan: A {GenAI}-Powered Therapy Management Platform},
  version   = {v1.2},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.24466067}
}
```

## Contributing and support

Submit bug reports and feature requests through [GitHub Issues](https://github.com/tahmidalbi/Nirbaan-A-GenAI-Powered-Therapy-Management-Project/issues). Include the software version, environment, and steps to reproduce the issue using synthetic data. Remove credentials, tokens, and identifying information from logs and screenshots.

For code contributions, open a pull request describing the change and the tests performed. For research enquiries, contact [Adit Mugdha Das](mailto:das2107118@stud.kuet.ac.bd).

## Acknowledgements

The authors acknowledge the Department of Computer Science and Engineering, KUET, for providing resources and infrastructure. The research received no specific grant and was self-funded.

## License

Nirbaan is distributed under the [MIT License](LICENSE). Third-party models, datasets, documents, and dependencies retain their respective licenses. The article is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
