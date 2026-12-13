# Systems Engineering Projects

Hands-on projects by Rebecca Clarke, an AI engineer building Python systems around LLMs: retrieval with citations, agent workflows, evaluation, and the infrastructure to deploy and monitor them. Each repo's README covers the architecture, key decisions, and how to run it.

## Projects

| Project | Focus | Stack |
|----------|-------|-------|
| [**RAG Document Analysis**](https://github.com/systems-engineering-projects/rag-document-analysis-backend) | Semantic document search with grounded citations | FastAPI, PostgreSQL, pgvector |
| [**Ledgerly**](https://github.com/systems-engineering-projects/ledgerly) | AI-assisted bookkeeping and document processing platform | FastAPI, PostgreSQL, pgvector, Ollama |
| [**Study Pod**](https://github.com/systems-engineering-projects/study-pod) | PDF-to-podcast learning tool; interactive Q&A and teacher attribution planned. | Python, xAI Grok, xAI text-to-speech, pydub, FFmpeg. |
| [**tokenyield**](https://github.com/systems-engineering-projects/tokenyield) | Measures LLM tokens that can be cut without lowering answer quality. Built with a Claude Code workflow: failing tests first, then code, then independent review, with hooks and CI. | Python, pytest, Claude Code, GitHub Actions |
| [**Research Drafting Agent**](https://github.com/systems-engineering-projects/research-drafting-agent) | Multi-step AI research and drafting workflows | Python, LangGraph |
| [**News Sentiment Analyzer**](https://github.com/systems-engineering-projects/news-sentiment-analyzer) | NLP pipeline with monitoring and deployment | FastAPI, MongoDB, Prometheus |
| [**Phonemenal**](https://github.com/systems-engineering-projects/phonemenal) | Phonetic word-hiding search with heuristic pun ranking | FastAPI, Pydantic, CMUdict, wordfreq |
| [**Automation Preflight Validation**](https://github.com/systems-engineering-projects/automation-preflight-validation-system) | Validate environments before automation runs | Python |
| [**Automation Failure Simulator**](https://github.com/systems-engineering-projects/automation-failure-simulator) | Retry, backoff, and reliability testing | Python |
| [**Go Monitoring Service**](https://github.com/systems-engineering-projects/go-monitor-service) | Metrics collection and observability | Go, Prometheus |
| [**Infrastructure Automation**](https://github.com/systems-engineering-projects/infrastructure-automation-with-ansible) | Infrastructure as Code with Ansible | Ansible |
| [**Docker & Kubernetes Demo**](https://github.com/systems-engineering-projects/docker-kubernetes-demo) | Containerization and orchestration | Docker, Kubernetes |
| [**NYC Taxi Zones API**](https://github.com/systems-engineering-projects/nyc-zones-postgis-api) | Geospatial REST API | FastAPI, PostGIS |

## Topics Covered

- AI service deployment and retrieval pipelines
- Agentic workflows and orchestration
- Retrieval-Augmented Generation (RAG)
- Backend API architecture
- Data engineering and storage systems
- Infrastructure automation
- Observability and monitoring
- Reliability engineering and failure testing
- Containerization and orchestration
- Cloud deployment practices
- Geospatial data systems
- Production operations and system design

## Getting Started

Each repository contains its own README with architecture diagrams, implementation details, setup instructions, and deployment notes. Explore the projects individually to see different approaches to AI integration, backend engineering, automation, reliability, and infrastructure management.
