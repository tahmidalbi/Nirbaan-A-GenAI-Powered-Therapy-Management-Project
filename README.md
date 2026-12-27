# Nirbaan

Nirbaan is an open-source platform for research on therapist-supervised exposure and response prevention (ERP) for obsessive-compulsive disorder (OCD). It combines multi-agent AI and retrieval-augmented generation (RAG) with tools for planning sessions, recording between-session practice, and reviewing progress.

[Demo](https://nirbaan-frontend-6vu7.onrender.com) · [Installation](#installation) · [Evaluation](#evaluation) · [Citation](#citation) · [MIT license](LICENSE)

**Project originator and lead software developer** · [Md. Tahmid Islam](https://github.com/tahmidalbi)

> [!IMPORTANT]
> Nirbaan has been evaluated with synthetic patient data. It has not undergone clinical validation or an independent security audit. Use fictional records for demonstrations and testing. Do not rely on the platform for treatment decisions or emergency assistance.

## Platform overview

Therapists organise exposure exercises in a graded hierarchy known as a fear ladder. Patients record symptoms, complete assignments, and track distress using the Subjective Units of Distress Scale (SUDS). Designated emergency personnel receive alerts through a separate communication channel.

The platform supports text messaging, video sessions, live transcription, and session summaries. Therapists can review individual exercises alongside self-monitoring records, homework, and weekly progress.

### AI workflows

LangGraph coordinates the agents and maintains workflow state. When a therapist uploads a resource, a background worker extracts the text, divides it into passages, and indexes their embeddings in pgvector. The retrieval service filters passages by therapist identifier to keep searches within the appropriate workspace.

| Component | Function |
| --- | --- |
| [Patient assistant](backend/app/NirbaanAIPatient/) | Routes messages to psychoeducation, general support, or human escalation. For psychoeducation, the assistant can search the web if two searches of the therapist’s library yield insufficient evidence. |
| [ERP coach](backend/app/erp/ERPCoach/graph.py) | Maintains session state across 21 graph nodes. Seven live handlers respond to events such as changes in distress, requests for reassurance, and attempts to end a session. The coach also prepares the debrief and session report. |
| [Therapist assistant](backend/app/NirbaanAITherapist/) | Combines patient records with relevant material from the therapist's library and requests clarification when needed. |
| [Fear ladder review](backend/app/ai_ladder_review_v2/) | Compares recent self-monitoring entries with an OCD taxonomy. It presents potential gaps in the fear ladder with supporting entries for therapist review. |
| [Imaginal exposure scripts](backend/app/ERPScriptGenerator/graph.py) | Generates a draft using a local model. A PostgreSQL checkpoint preserves the draft while the therapist reviews, edits, or requests revisions. Patients can access only approved scripts. |
| [Education](backend/app/education/) | Generates educational material on OCD, fear ladders, exposure exercises, and relapse prevention. |

### Architecture

| Layer | Implementation |
| --- | --- |
| Web application | React 19, Vite, React Router, Zustand, Axios, and Recharts |
| API and access control | FastAPI, SQLAlchemy, JWT authentication, bcrypt, and role-based permissions |
| Retrieval and storage | PostgreSQL 16 with pgvector for embeddings, Cloudflare R2 for uploaded resources and media |
| AI services | LangGraph, LangChain, OpenAI models and embeddings, Ollama for local inference, and Piper for speech synthesis |
| Background processing | Celery workers and Redis handle resource ingestion and report generation. Celery Beat schedules ERP check-ins. |
| Real-time communication | WebSockets for messaging, signalling, and transcription, with WebRTC for video |

## Installation

Clone the repository and select either [Docker Compose](#docker-compose) or [local development](#local-development).

```bash
git clone https://github.com/tahmidalbi/Nirbaan-A-GenAI-Powered-Therapy-Management-Project.git
cd Nirbaan-A-GenAI-Powered-Therapy-Management-Project
```

Both installation methods require an OpenAI API key for the initial taxonomy embeddings. Initialisation and subsequent model requests may incur API charges. Keep credentials in local environment files and exclude them from version control.

### Docker Compose

Install Docker with Compose v2. The [Compose configuration](docker-compose.yml) runs the web application, API, PostgreSQL, Redis, a Celery worker, and Celery Beat.

**1. Configure the services**

Create `.env.docker` in the repository root. Replace each placeholder before starting the services. Use the database password configured for the `db` service in both PostgreSQL URLs. Encode any reserved characters in the password for use in a URL.

```dotenv
DATABASE_URL=postgresql://postgres:<db-password>@db:5432/nirbaan_db
PGVECTOR_CONNECTION=postgresql+psycopg://postgres:<db-password>@db:5432/nirbaan_db
CELERY_BROKER_URL=redis://redis:6379/0
CELERY_RESULT_BACKEND=redis://redis:6379/0
SECRET_KEY=<random-signing-key>
OPENAI_API_KEY=<openai-api-key>
FRONTEND_URL=http://localhost:5174
OLLAMA_BASE_URL=http://host.docker.internal:11434
OLLAMA_MODEL=nirbaan-erp-federated
PIPER_OUTPUT_DIR=media/imaginal_audio
```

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

Use Python 3.11, PostgreSQL 16 with pgvector, Redis 7, and Node.js 22.12 or later with npm. The [backend Dockerfile](backend/Dockerfile) lists system dependencies and voice model downloads.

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

The [Modelfile](FTSLM/Modelfile) identifies the model source. For Docker installations, the backend container must be able to reach the host service at `OLLAMA_BASE_URL`. The workflow also uses a hosted model to prepare and revise prompts.

### Verify the installation

| Endpoint | Expected result |
| --- | --- |
| [Web application](http://localhost:5174) | The sign-in and registration interface loads. |
| [API status](http://localhost:8000/) | The response includes `"status": "Backend running"`. |
| [API documentation](http://localhost:8000/docs) | The interactive FastAPI documentation lists the available routes. |
| [Celery status](http://localhost:8000/health/celery) | A worker responds and `tasks_registered` is `true`. |
| [Script workflow status](http://localhost:8000/health/imaginal-generator) | Both `graph_ready` and `checkpointer_ready` are `true`. This check covers graph initialisation only. |

For a functional check, select **Sign Up**, create a fictional therapist account, and add a synthetic patient record. Confirm that the record appears in the therapist dashboard.

## Evaluation

The [evaluation guide](evaluation/README.md) describes the benchmark scripts, separate evaluation database, test inputs, and recorded results. The [v1.2 archive](https://doi.org/10.5281/zenodo.24466067) provides a fixed reference for reproducing the experiments.

| Evaluation | Scope and results |
| --- | --- |
| [Backend tests](backend/tests/) | The v1.2 suite covers 70 cases, including workspace isolation, access to script audio, therapist approval, and escalation handling. |
| [Retrieval](evaluation/results/rag_results.json) | Across 60 questions and three workspaces, filtering by therapist retrieved the target passage in the top six for 53 questions. No filtered query returned another workspace's material. Without filtering, 46 queries did. |
| [Message routing](evaluation/results/latency_results.json) | The benchmark contains 20 messages per route. The same 20 requests for human assistance informed both rule design and testing, limiting conclusions about unfamiliar wording. |
| [Federated fine-tuning](evaluation/results/federated_results.json) | Four simulated clients trained QLoRA adapters on 797 synthetic examples over five rounds of federated averaging. The simulation uses neither secure aggregation nor differential privacy. |

To run the backend tests, activate the backend virtual environment and run the following commands from `backend/`.

```bash
python -m pip install pytest httpx
python -m pytest tests
```

The retrieval benchmark uses a third-party book that is excluded from the distribution. Substituting a different document changes the benchmark corpus and can affect the results. The benchmarks measure software behaviour. They do not assess the accuracy of generated answers or clinical outcomes.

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

Please cite the software version used in your research and the accompanying journal article.

**Software**

Adit Mugdha Das, Md. Tahmid Islam, and Abdullah Al Noman. *Nirbaan: A GenAI-Powered Therapy Management Platform* (v1.2). Zenodo, 2026. [doi:10.5281/zenodo.24466067](https://doi.org/10.5281/zenodo.24466067) · [Citation metadata](CITATION.cff)

**Journal article**

Adit Mugdha Das<sup>†</sup>, Md. Tahmid Islam<sup>†</sup>, and Abdullah Al Noman. [Nirbaan: A multi-agent retrieval-augmented platform for therapist-supervised OCD therapy](https://www.sciencedirect.com/science/article/pii/S235271102600837X). *SoftwareX* (2026), 103347. [doi:10.1016/j.softx.2026.103347](https://doi.org/10.1016/j.softx.2026.103347)

<sup>†</sup> Joint first authors.

## Contributing and support

Submit bug reports and feature requests through [GitHub Issues](https://github.com/tahmidalbi/Nirbaan-A-GenAI-Powered-Therapy-Management-Project/issues). Include the software version, environment, and steps to reproduce the issue using synthetic data. Remove credentials, tokens, and identifying information from logs and screenshots.

For code contributions, open a pull request describing the change and the tests performed. For research enquiries, contact [Adit Mugdha Das](mailto:das2107118@stud.kuet.ac.bd).

## License

Nirbaan is distributed under the [MIT License](LICENSE). Third-party models, datasets, and dependencies retain their respective licences.