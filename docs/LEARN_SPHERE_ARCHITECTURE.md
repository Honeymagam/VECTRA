# LearnSphere — AI-Based Personalized Learning and Intelligent Tutoring System

## System component architecture

The diagram follows the layered component style of the supplied reference and reflects the current VECTRA implementation.

![LearnSphere system component architecture](learnsphere-architecture.svg)

### Editable architecture source

The Mermaid source below is retained for maintainers who want to revise or regenerate the diagram.

```mermaid
flowchart LR
  subgraph client ["Presentation Layer — Learner and Educator Clients"]
    webApp["React + TypeScript Web App"]
    learnerPortal["Learner Portal"]
    tutorUi["AI Tutor Interface"]
    practiceUi["Practice and Mock Tests"]
    insightsUi["Insights Dashboard"]
    webApp --> learnerPortal
    webApp --> tutorUi
    webApp --> practiceUi
    webApp --> insightsUi
  end
  subgraph gateway ["API Layer — FastAPI"]
    api["REST API and JWT Authorization"]
    authApi["Auth and Profile Routes"]
    knowledgeApi["Knowledge and Search Routes"]
    tutorApi["Tutor Routes"]
    learningApi["Practice and Revision Routes"]
    assessmentApi["Mock Test Routes"]
    analyticsApi["Analytics and Readiness Routes"]
    api --> authApi
    api --> knowledgeApi
    api --> tutorApi
    api --> learningApi
    api --> assessmentApi
    api --> analyticsApi
  end
  subgraph service ["Application and Intelligence Services"]
    identity["Identity and Learner Profile Service"]
    ingestion["Document Ingestion and Chunking"]
    retrieval["Vector Retrieval Service"]
    tutor["Retrieval-Augmented Tutor"]
    reasoning["Rule-Based Reasoning Planner"]
    practice["Practice and Grading Service"]
    learnerState["Mastery and Mistake Analysis"]
    revision["Revision and Readiness Service"]
    worker["Celery Indexing Worker"]
  end
  subgraph datastore ["Persistence Layer — PostgreSQL and pgvector"]
    postgres["PostgreSQL 16 with pgvector"]
    users["Users, Roles and Profiles"]
    knowledge["Documents, Chunks and Embeddings"]
    learningData["Questions, Attempts and Sessions"]
    adaptation["Mistakes, Revision Plans and Readiness"]
    uploads["Persistent Upload Volume"]
    postgres --> users
    postgres --> knowledge
    postgres --> learningData
    postgres --> adaptation
  end
  subgraph async ["Asynchronous Processing"]
    redis["Redis Task Broker"]
  end
  subgraph external ["External AI Providers"]
    embedApi["Embedding API — NVIDIA-compatible"]
    llmApi["LLM API — Gemini-compatible"]
  end

  learnerPortal -->|"HTTPS / JSON"| api
  tutorUi -->|"Tutor requests"| api
  practiceUi -->|"Practice and assessment requests"| api
  insightsUi -->|"Analytics requests"| api
  authApi -->|"Authenticates and reads profiles"| identity
  knowledgeApi -->|"Uploads resources"| ingestion
  knowledgeApi -->|"Search queries"| retrieval
  tutorApi -->|"Tutor context and chat"| tutor
  learningApi -->|"Practice and revision actions"| practice
  learningApi -->|"Learner performance"| learnerState
  analyticsApi -->|"Metrics and recommendations"| revision
  assessmentApi -->|"Test attempts and grades"| practice
  ingestion -.->|"Queues indexing task"| redis
  redis -.->|"Consumes indexing task"| worker
  worker -->|"Reads uploaded files"| uploads
  worker -->|"Writes indexed chunks"| knowledge
  worker -.->|"Embedding requests"| embedApi
  retrieval -.->|"Query embeddings"| embedApi
  retrieval -->|"Reads ranked chunks"| knowledge
  retrieval -->|"Retrieved evidence"| tutor
  tutor -.->|"Generates grounded response"| llmApi
  reasoning -->|"Plans tutor guidance"| tutor
  tutor -->|"Uses learner context"| learnerState
  practice -->|"Stores attempts and grades"| learningData
  learnerState -->|"Updates mastery and mistakes"| adaptation
  revision -->|"Reads learner history"| learningData
  revision -->|"Stores plans and scores"| adaptation
  identity -->|"Reads and writes accounts"| users
```

## Layer responsibilities

| Layer | Components and responsibilities |
|---|---|
| Presentation | Learner portal, resource workspace, AI tutor, practice/mock tests, insights dashboard |
| API | FastAPI routes, Pydantic request/response validation, JWT authentication and role authorization |
| Application services | Identity, document ingestion, retrieval, tutoring, reasoning, practice, grading, learner-state updates, revision and readiness |
| Intelligence | Text extraction, chunking, embeddings, cosine-ranked retrieval, rule-based intent/proficiency planning, RAG responses, mastery and mistake calculations |
| Persistence | PostgreSQL/pgvector records for users, profiles, documents, chunks, concepts, questions, attempts, sessions, mistakes, revision plans and readiness |
| Async processing | Redis task broker and Celery worker for background document indexing |
| External providers | Configured NVIDIA-compatible embedding endpoint and Gemini-compatible LLM endpoint |

## Runtime and deployment

The Docker Compose stack runs the frontend (Nginx static build), FastAPI/Uvicorn backend, Celery worker, PostgreSQL 16 with pgvector, and Redis. PostgreSQL, uploads, and Redis use persistent volumes. The frontend can alternatively be hosted on Vercel; the API, database, Redis, worker, and upload storage must remain reachable on a separately hosted backend stack.

> Provider calls are configuration-dependent. The repository supports a deterministic embedding baseline; the language-model adapter is disabled when no compatible LLM provider is configured.
