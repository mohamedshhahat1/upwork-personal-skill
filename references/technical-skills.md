# Technical Skills and Capability Map

This map is based on files and READMEs inspected in the user's GitHub account on 2026-12-08. It is evidence that these technologies appear in the repositories, not automatic proof of professional mastery. Before a proposal makes a first-person expertise claim, confirm that the user personally implemented the relevant parts and can explain and maintain them.

## Strongest recurring project evidence

### Backend and APIs
- Python 3.11/3.12
- FastAPI, Uvicorn
- REST APIs, webhooks, WebSockets, Server-Sent Events
- Pydantic / Pydantic Settings
- SQLAlchemy 2.x, async database access
- Alembic migrations
- Authentication, JWT, RBAC and multi-tenant workspace patterns
- Provider adapters and third-party API integrations

Repositories with relevant evidence: `wasla`, `whatsapp-ai-bot`, `Ai-Project`, `University-Registration-Academic-Management-System`, `AI-TRAFFIC-COP-SYSTEM`.

### Databases, queues and infrastructure
- PostgreSQL, pgvector
- SQLite
- Redis
- Celery and background workers
- Docker / Docker Compose
- Nginx
- GitHub Actions CI workflows
- Health checks, structured logging, environment-based configuration
- Ruff, Black, MyPy, pytest, pytest-asyncio

Evidence is strongest in `wasla` and `whatsapp-ai-bot`. Some repositories configure CI and quality gates without a visible passing status for the latest commit; never state that the latest pipeline is green unless checked live.

### AI application development
- LLM integrations: OpenAI and Anthropic/Claude; Gemini appears in an AI Studio app
- Tool-calling / agent orchestration concepts
- Retrieval-Augmented Generation (RAG)
- Embeddings and pgvector retrieval
- Knowledge-base ingestion and context assembly
- Prompt-injection-aware handling of retrieved material
- Arabic/English conversational systems and intent classification
- Streaming responses, memory/context and application tools

Relevant repositories: `wasla`, `whatsapp-ai-bot`, `Ai-Project`, `AI-Assistant`.

### Machine learning and computer vision
- PyTorch
- CNN and CRNN/BiLSTM/CTC OCR concepts
- YOLOv8 / YOLO-family model integration
- DeepSORT tracking
- OpenCV and image preprocessing
- OCR / ANPR workflows
- Grad-CAM explainability
- Stable-Baselines3 / Gymnasium reinforcement-learning components
- Diffusion / ControlNet / segmentation integrations described in project documentation

Relevant repositories: `Handwritten-Digit-Recognition-CNN`, `AI-TRAFFIC-COP-SYSTEM`, `medical-ai-xray`, `Smart-AI-Interior-Designer-with-AR`.

### Frontend and web
- React
- TypeScript
- Next.js App Router
- Vite
- Tailwind CSS
- Zustand
- Framer Motion
- Supabase-backed dynamic content
- Arabic RTL and internationalization patterns

Relevant repositories: `wazly`, `Pixel-Ghost`, `AlKayan`, `whatsapp-ai-bot` dashboard, `salesmartly-platform` frontend foundation (private and incomplete).

### Mobile
- Flutter / Dart
- Riverpod and Cubit/Bloc patterns appear in project documentation
- Firebase Authentication, Firestore and FCM in the realtime chat project
- Mobile API integration and push-notification workflows
- ARCore / ARKit integration described in the interior-design project

Relevant repositories: `Ai-Project`, `whatsapp-ai-bot`, `Smart-AI-Interior-Designer-with-AR`, `University-Registration-Academic-Management-System`, `realtime_chat_app` (private).

## Capability labels to use in job matching

For every requirement, choose one label:
- **Source verified**: relevant source file/test was opened in a repository.
- **README-described**: only a README or documentation claim was observed.
- **User-confirmed**: the user personally confirms hands-on skill and ability to deliver.
- **Adjacent**: transferable experience, not direct evidence.
- **Gap / unknown**: not established.

Do not equate "Source verified" with independent quality assurance, commercial production experience, or a verified level of expertise.

## Known engineering/documentation follow-ups

- `wasla`: reconcile the mismatch between README phase claims and TASKS.md; remove the stale statement that no worker exists; clearly state that no real production-host deployment has occurred and that a live payment provider remains planned.
- `whatsapp-ai-bot`: update README channel-support statements to match the current source adapters and tests for Instagram DM and Facebook/Instagram comments.
- `Ai-Project`: review startup-time `Base.metadata.create_all()` against the intended Alembic migration workflow.
- `AI-TRAFFIC-COP-SYSTEM`: modernize startup lifecycle and module-global mutable state in the API entrypoint before describing it as production-hardened.
- `-ERP-With-Arabic-AI-Assistant`: remove tracked `.env` (currently identical to `.env.example` with a placeholder, not a real credential found in this review) and add a proper `.gitignore`.
- Do not call `omnichannel` or `salesmartly-platform` completed products: their status documents describe early foundations / P1 work, not full business functionality.

## Do not assume

- Years of professional experience or paid client work.
- That the user personally wrote every line in every repository.
- Live production deployment, active users, client outcomes, uptime, security certification or regulatory approval.
- That every README feature is implemented, tested, integrated or deployed.
- Independent validation of ML metrics, medical performance, cryptographic security or RL results.
- Advanced DevOps/SRE, Kubernetes, cloud certifications, native iOS/Android expertise, or production model-training expertise unless separately demonstrated.
