# Portfolio and Project Evidence

This file is a curated map of repositories inspected through the user's connected GitHub account on 2026-12-08. It distinguishes public portfolio evidence from private/internal work and from documentation or prototypes. Repository ownership does not, by itself, prove which parts the user personally implemented; confirm the user's exact contribution before making first-person claims in a proposal.

## Public portfolio candidates

### 1. WhatsApp AI Bot — strongest integration/backend candidate
- Repository: https://github.com/mohamedshhahat1/whatsapp-ai-bot
- Public status: Public.
- Evidence inspected: README, `app/main.py`, `app/services/handoff.py`, `app/channels/instagram.py`, `app/channels/facebook_comments.py`, `app/channels/instagram_comments.py`, `app/channels/outbound.py`, `app/routers/meta_webhook.py`, `app/services/webhook_processor.py`, `pyproject.toml`, and channel adapter tests.
- Stack: Python 3.12, FastAPI, PostgreSQL, pgvector, SQLAlchemy, Redis, Celery, OpenAI Responses API, React/TypeScript/Vite dashboard, Flutter operator app, Docker, Nginx, Prometheus/Grafana/Alertmanager.
- Implemented-code evidence includes WhatsApp and Messenger paths, an adapter-based Meta channel design, Instagram DM and Facebook/Instagram comment adapter modules, deterministic human handoff, RAG, operator audit records, retry/background processing, and channel-specific tests. The adapter registration hook imports WhatsApp, Messenger, Instagram DM, Facebook comments, and Instagram comments.
- Documentation warning: the README still says Instagram DM and comment adapters are not implemented, while the current source contains those adapters and registers them. Update the README to match the current default branch before using it as client-facing evidence.
- Proposal-safe positioning: AI customer-support backend, WhatsApp/Meta API integrations, webhooks, RAG, background jobs, live operator workflows. Do not claim live approval or production validation of every Meta surface without deployment evidence.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 2. Wasla — strongest multi-tenant SaaS architecture candidate
- Repository: https://github.com/mohamedshhahat1/wasla
- Public status: Public.
- Evidence inspected: README, TASKS.md, ARCHITECTURE.md, `pyproject.toml`, `app/main.py`, `app/agents/orchestrator.py`, `docs/SECURITY.md`, `docs/DEPLOYMENT.md`, and `.github/workflows/ci.yml`.
- Stack: Python 3.12, FastAPI, PostgreSQL 16 + pgvector, async SQLAlchemy 2.x, Alembic, Redis, Pydantic, pytest, Ruff, Black, MyPy, Docker, Nginx, GitHub Actions.
- Source/documentation evidence includes multi-tenancy, workspace RBAC, WhatsApp Cloud API webhooks, idempotency, conversations, AI-agent orchestration, tenant-scoped RAG, leads, follow-ups, media understanding, sentiment/handoff, campaigns, usage metering and entitlement checks.
- Explicit limitations in the repository: no real production-host deployment has been performed; a live payment provider is still planned; backups, alerting and zero-downtime release operations are listed as planned in README.
- Documentation conflicts: README claims Phases 0–15 complete, while TASKS.md says Phases 0–13 complete and Phase 14 is next. README also says there is no worker service yet, while TASKS.md and DEPLOYMENT.md describe a worker process/service as implemented. Reconcile this status before a client reads it.
- CI configuration includes Ruff, Black, MyPy, pytest with PostgreSQL/Redis services, migration round-trip, Alembic drift check, and Docker build. A configured workflow is not proof that the latest run passed; no green status should be claimed unless rechecked.
- Proposal-safe positioning: multi-tenant SaaS backend, FastAPI architecture, authorization, webhooks, RAG and AI-agent orchestration. Do not call it production-deployed.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 3. Ceramix AI ERP — strong business-software candidate
- Primary repository to feature: https://github.com/mohamedshhahat1/Ai-Project
- Related public repositories: https://github.com/mohamedshhahat1/ERP-PROJECT and https://github.com/mohamedshhahat1/myproject
- Related older public repository: https://github.com/mohamedshhahat1/-ERP-With-Arabic-AI-Assistant
- Stack described in README/source: Flutter, Python, FastAPI, PostgreSQL, SQLAlchemy, Redis, Celery, pgvector, Claude/Anthropic, WebSockets and SSE.
- Product areas described: sales/invoicing, inventory, accounting, purchases, manufacturing, CRM, HR/payroll, notifications, AI assistant, semantic search, insights, voice and WhatsApp.
- Source inspected: `Ai-Project/backend/app/main.py` and `backend/requirements.txt`. The main app registers numerous business routers. It also calls `Base.metadata.create_all(bind=engine)` during app startup; review the database migration strategy and avoid relying on automatic table creation at production startup if Alembic is the intended migration mechanism.
- Portfolio warning: the four public repositories appear to be overlapping versions/iterations of the same ceramic ERP product, not four independent client projects. Choose one canonical repository and explain the differences or archive/mark older versions.
- The older `-ERP-With-Arabic-AI-Assistant` repository tracks a `.env` file. During inspection it was byte-for-byte identical to `.env.example` and contained only a placeholder Anthropic key, so no real credential was identified. Still remove the tracked `.env`, add a suitable `.gitignore`, and keep only `.env.example`. Its README also documents a default `admin/admin123` quick-start account; make sure this can never be used as a production credential.
- Proposal-safe positioning: ERP/business applications, FastAPI APIs, Flutter clients, business workflows, integrations. Treat features not confirmed in current code/demo as planned or in progress.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 4. AI Traffic Cop System — distinctive computer-vision / realtime candidate
- Repository: https://github.com/mohamedshhahat1/AI-TRAFFIC-COP-SYSTEM
- Public status: Public.
- Stack described: Python, FastAPI, OpenCV, YOLOv8, DeepSORT, OCR/ANPR, React dashboard, Flutter app, WebSockets, SQLite/PostgreSQL, Gymnasium and Stable-Baselines3.
- README describes vehicle detection/tracking, speed estimation, violation detection, accident-risk analysis, license-plate recognition, multi-camera monitoring and reinforcement-learning traffic-signal control.
- Source inspected: `backend/app/main.py`, `requirements.txt`, and `tests/conftest.py`. Main app shows FastAPI routes, startup initialization, WebSocket connections and event-bus integration. It uses the older `@app.on_event("startup")` style and mutable module-level state such as a global request counter and connection list; modernize lifecycle/state handling and show meaningful tests before positioning it as production-grade.
- Treat sophisticated ML claims and model metrics as README-described until reproduced with documented datasets, evaluation scripts and a demo.
- Proposal-safe positioning: computer-vision prototypes, Python APIs, realtime monitoring dashboards and model integration. Avoid claiming certified traffic enforcement or validated accident prediction.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 5. Handwritten Digit & Text Recognition
- Repository: https://github.com/mohamedshhahat1/Handwritten-Digit-Recognition-CNN
- Public status: Public.
- Stack: Python, PyTorch, CNN, CRNN/BiLSTM/CTC, FastAPI, Docker, TensorBoard.
- README describes digit recognition and Arabic/English handwriting OCR, with a self-reported 99.36% MNIST accuracy badge, training/evaluation scripts, confusion matrices and web UI.
- Treat 99.36% as a repository-reported result, not independently reproduced by this Skill. When applying to ML/OCR jobs, include the evaluation method, dataset split and reproducible results.
- Proposal-safe positioning: ML inference APIs, OCR prototypes, image preprocessing and model evaluation.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 6. Smart AI Interior Designer with AR
- Repository: https://github.com/mohamedshhahat1/Smart-AI-Interior-Designer-with-AR
- Public status: Public.
- Stack described: Flutter, FastAPI, PostgreSQL, Redis, MinIO, YOLO/SAM, Stable Diffusion/ControlNet/FLUX, ARCore/ARKit and 3D model formats.
- README describes room scanning, object detection/segmentation, image generation, AR furniture placement, multi-room design and cost estimates. Recent commits include Flutter onboarding/navigation changes and room-image-preserving inpainting changes.
- This is a broad product project. Do not claim every feature is end-to-end production-ready without demonstrating the corresponding mobile, backend, model and AR flows.
- Proposal-safe positioning: Flutter product prototypes, AI image workflows, computer-vision integrations and backend/API components.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 7. Al Kayan company website
- Repository: https://github.com/mohamedshhahat1/AlKayan
- Public status: Public.
- Stack: Next.js App Router, Tailwind CSS, Supabase, SQL migrations, Arabic-first RTL UI.
- README describes dynamic content tables for projects, testimonials, services, bookings, FAQs, gallery, site settings and Supabase-backed content fallback.
- Good web-development example. Add screenshots/live URL and state the user's precise responsibilities and deployment status.
- Related repository `AlKayan_Website` is private; do not send clients a link to it unless intentionally sharing access.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 8. Pixel-Ghost — frontend / browser cryptography demo
- Repository: https://github.com/mohamedshhahat1/Pixel-Ghost
- Public status: Public.
- Stack: React, TypeScript, Vite, Tailwind, Zustand, Framer Motion, Web Crypto API.
- README describes AES-256-GCM, PBKDF2 and image steganography workflows. Treat security claims as implementation descriptions, not a third-party cryptographic audit.
- Related `Project` and `stegvault` repositories are private or overlapping variants; do not count them as additional public client projects.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 9. AI Assistant
- Repository: https://github.com/mohamedshhahat1/AI-Assistant
- Public status: Public.
- Stack: Python, FastAPI, scikit-learn, TF-IDF/Logistic Regression, local RAG, SQLite, streaming endpoints and browser chat UI.
- README describes an English/Egyptian Arabic assistant with intent classification, session/long-term memory, retrieval, tools and analytics.
- Good supporting example for Arabic NLP, retrieval and AI application workflows. Describe it as a local/classical-ML assistant rather than implying it is a frontier LLM.
- User contribution: [CONFIRM EXACT CONTRIBUTION].

### 10. Additional public projects — use selectively
- `University-Registration-Academic-Management-System`: FastAPI, PostgreSQL, SQLAlchemy, Alembic, JWT/RBAC and Flutter Web; README describes registration, finance and academic workflows. Confirm implementation status before claiming all modules are complete.
- `medical-ai-xray`: PyTorch, FastAPI and Flutter for X-ray classification and Grad-CAM. Its own disclaimer says educational/research only, not clinically validated or approved. Do not market it as clinical decision software.
- `wazly`: React/TypeScript/Vite/Tailwind front-end product demo. README explicitly says data is mock data and no backend is wired; use only for UI/frontend work.
- `omnichannel`: public FastAPI foundation and architecture documentation. CURRENT_STATE.md says Phase 1 foundation only; no database, queue, auth/RBAC or business functionality yet. Do not present it as a completed omnichannel SaaS.
- `ai-roadmap`: learning/reference document rather than a software delivery portfolio item.
- `readme` and `whatsapp-readness`: supporting documentation/audit artifacts for WhatsApp AI Bot, not separate software products. Their audit snapshots refer to older commits and should not be treated as current code truth.
- `Alataba.online`: public repository is empty; not a portfolio item until it contains a project.
- `kayan`: public repository has no README surfaced during this review; assess and document before featuring.

## Private repositories (not public portfolio links)
The linked account also exposes these private repositories: `HIDE-IT`, `HIDE`, `stegvault`, `realtime_chat_app`, `Project`, `graduation_projects`, `ceramix-ai`, `AlKayan_Website`, `salesmartly-platform`, `accountant`, and `ui_alataba`.

Do not use private repositories as public proof or share their content with a client unless the user explicitly decides to publish or grant access. Some are overlapping variants, templates, or unfinished product work. `salesmartly-platform` is documented as P1 of 36 phases, with CI evidence pending; it is not yet a completed portfolio product.

## Recommended public portfolio shortlist

For a general software-development profile, prefer a small, coherent set rather than all repositories:
1. `whatsapp-ai-bot` — backend integrations / AI customer support.
2. `wasla` — multi-tenant SaaS / FastAPI / RAG / AI agents.
3. `Ai-Project` — ERP / business workflows / Flutter + FastAPI.
4. `AlKayan` — Next.js business website / Supabase / RTL.
5. `AI-TRAFFIC-COP-SYSTEM` or `Handwritten-Digit-Recognition-CNN` — choose one based on whether targeting computer vision or OCR/ML work.
6. `Pixel-Ghost` — optional frontend/browser cryptography demo.

Only feature projects that the user can personally explain, run, demonstrate, and support. Add a short demo video, screenshots, setup instructions, project status, exact role and known limitations to each featured README.
