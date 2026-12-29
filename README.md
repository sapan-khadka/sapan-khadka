<p align="center">
  <img src="assets/profile-banner.svg" alt="Sapan Khadka — Engineering Intelligent Systems" width="100%" />
</p>

<p align="center">
  <a href="https://sapankhadka.dev"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&amp;logo=vercel&amp;logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/sapan-khadka55/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="https://github.com/sapan-khadka"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&amp;logo=github&amp;logoColor=white" /></a>
</p>

**Computer and Information Science Senior | Software Engineering & Artificial Intelligence**

I build practical, testable software systems with interests in backend engineering, AI, software architecture, and technology entrepreneurship. My projects span independent development, academic experimentation, and collaborative engineering.

## Engineering Focus

![Software Engineering](https://img.shields.io/badge/Software%20Engineering-DBEAFE?style=flat-square&color=DBEAFE&labelColor=DBEAFE) ![Artificial Intelligence](https://img.shields.io/badge/Artificial%20Intelligence-EDE9FE?style=flat-square&color=EDE9FE&labelColor=EDE9FE) ![Research Interests](https://img.shields.io/badge/Research%20Interests-CFFAFE?style=flat-square&color=CFFAFE&labelColor=CFFAFE) ![Entrepreneurship](https://img.shields.io/badge/Entrepreneurship-D1FAE5?style=flat-square&color=D1FAE5&labelColor=D1FAE5)

## Open-Source Contributions

### [Tortoise ORM — Merged Contribution](https://github.com/tortoise/tortoise-orm/pull/2468)

![Merged](https://img.shields.io/badge/PR%20%232468-Merged-8250DF?style=flat-square)
![Python](https://img.shields.io/badge/Python-E2E8F0?style=flat-square)
![Testing](https://img.shields.io/badge/2283%20tests%20passed-E0E7FF?style=flat-square)

- Implemented RunSQL serialization support in MigrationWriter.
- Preserved forward and reverse SQL, parameterized statements, operation ordering, and transaction settings.
- Added regression and round-trip tests.
- Validated changes against 2,283 passing local tests.
- Reviewed, approved, and merged upstream in December 2026.

[View merged pull request #2468](https://github.com/tortoise/tortoise-orm/pull/2468)

## Engineering Experience & Current Initiatives

### NSA-Connect — Full-Stack AI-Assisted Organization Management

**Software Developer & NSA Vice President (Volunteer) · Deployed · ~70–80 members, including 7 board members**

Built and deployed a platform for the Nepalese Students' Association at Southeast Missouri State University to replace fragmented spreadsheets, messaging threads and manual recordkeeping with a shared operational workspace.

- Membership registration and approvals, event planning, task assignment, attendance, treasury records and PDF reporting.
- Role-aware AI assistant combining Claude, pgvector semantic search, OpenAI embeddings and permission-scoped organizational data tools; AI-generated checklists and meeting minutes remain reviewable before use.
- Implemented role-based access, receipt capture and secure Cloudinary receipt storage; Redis/Celery supports background notification workflows.
- Deployed the React/FastAPI application with PostgreSQL on Railway, with automated CI checks covering dependencies, migrations, tests and builds.

**Stack:** Python, FastAPI, React, TypeScript, PostgreSQL, SQLAlchemy, Alembic, Redis, Celery, pgvector, Docker, Railway, Anthropic and OpenAI APIs.

[Try the interactive demo](https://sapankhadka.dev/nsa-connect) · [Engineering case study](https://sapankhadka.dev/work/nsa-connect) · Deployed for one association; public demo uses fictional data and simulated AI responses.

---

### Migrato — AI-Assisted Database Migration Engine

**Independent software engineering project · Validated local MVP · 10,000 records independently verified**

Built an extensible AI-assisted migration engine for incompatible database schemas, separating AI-assisted planning from deterministic execution and independent verification. The initial MySQL-to-PostgreSQL implementation is validated on synthetic parking-management data; other domains require new business rules and verification.

- Structured LLM proposals and strict Pydantic compilation into seven allowlisted transformations, including stable UUIDv5, exact integer-cent conversion and related-payment aggregation.
- Digest-bound preflight, destination identity checks and short-lived one-time approval gate execution; serializable PostgreSQL transactions, advisory locks and pre-commit rollback safeguard destination writes.
- Independently matched 10,000 persisted records and 63,000 fields with zero verification errors and zero-cent financial differences; demonstrated rollback, replay rejection and read-only verification after API restart.
- Recorded 616 passing Python tests (1 skipped) and 69 passing frontend regression tests; built reproducible offline benchmarks and a comparative planning evaluation protocol.

**Stack:** Python, FastAPI, Pydantic, SQLAlchemy, React, TypeScript, Vite, MySQL, PostgreSQL, PyMySQL, Psycopg, Docker Compose, OpenAI structured outputs, pytest, Hypothesis and Node.js test runner.

[Try the interactive demo](https://sapankhadka.dev/demos/migrato/index.html) · [Engineering case study](https://sapankhadka.dev/work/migrato) · Browser-local fictional retail demo; separately validated synthetic parking MVP; comparative human-effort evaluation pending.

---

### UnifyOS — Multi-Organization Operations Platform

**Founder & Project Lead · Locally validated MVP · University pitch competition winner (Border Vision)**

I built NSA-Connect after experiencing fragmented membership records, event planning and leadership handovers as vice president of SEMO's Nepalese Students' Association. Once it was deployed for our chapter, I asked why other clubs could not use the same infrastructure while retaining their own records and permissions. That question led to UnifyOS: first a multi-organization workspace, with the broader vision of a campus-wide ecosystem and eventually multiple universities. I won a university pitch competition presenting that vision as Border Vision (UnifyOS).

- Built founder-controlled organization provisioning, status management and administrator assignment/revocation, alongside organization-scoped project and task workflows.
- Implemented persisted membership checks, composite foreign keys, transactional locking, realtime authority revalidation and human-approved structured AI proposals.
- Recorded 75 passing focused SQLite regression tests and 20 passing PostgreSQL/Redis tests, plus frontend build, synthetic browser verification and independent QA.
- Established an independent private repository, separate from the deployed NSA-Connect application; all seven post-merge CI checks passed for the documented MVP baseline.

**Stack:** Python, FastAPI, React, TypeScript, PostgreSQL, SQLAlchemy, Pydantic, Redis, Celery, WebSockets, Docker, pytest, Vitest, Playwright.

[Try the interactive demo](https://sapankhadka.dev/unifyos) · [Engineering case study](https://sapankhadka.dev/work/unifyos) · [Where it started: NSA-Connect](https://sapankhadka.dev/work/nsa-connect) · Browser-local sandbox with synthetic organizations and simulated AI; independently maintained MVP validated locally, live AI disabled by default, and multi-university rollout remains a future direction.

---

### AEO — Autonomous Engineering Orchestration

**Creator & Project Lead · Validated local human-supervised workspace v0.1.1**

Built an engineering orchestration workspace that binds AI coding assignments, authorized file scope, pinned Git baselines, versioned handoffs and evidence-bound review decisions.

- Git-based candidate review checks changes against a pinned baseline and allowed paths, separating observed code evidence from operator-reported test results and resource usage.
- Transactional SQLite persistence supports immutable handoff history, scoped assignments and durable recovery; experimental controller includes dependency-aware scheduling and cycle detection.
- Recorded 20/20 passing synthetic execution-supervision scenarios in implementation and independent verification; separate offline accounting verification passed 31/31 tests.
- A human-coordinated synthetic review identified 5/5 seeded defects with zero false positives; demonstrated the V0.1 workflow on one real engineering assignment within AEO itself.

**Stack:** Python, SQLite, Git, versioned structured contracts, dependency graphs, content hashing, Codex handoffs.

[Explore the interactive control room](https://sapankhadka.dev/work/aeo) · Human-operated local prototype; autonomous authenticated execution and production readiness are not established.

## Featured Engineering Projects

**5 public projects · 11 portfolio projects · 18 optimization experiments**

### [Automated A/B Tester](https://github.com/sapan-khadka/Automated-A-B-tester)

![76 automated tests](https://img.shields.io/badge/76%20automated%20tests-E0E7FF?style=flat-square&color=E0E7FF&labelColor=E0E7FF) ![CI](https://img.shields.io/badge/CI-CFFAFE?style=flat-square&color=CFFAFE&labelColor=CFFAFE)

Independent developer. Built a Streamlit dashboard and FastAPI API for statistical testing, Bayesian inference, and sample-size planning; 76 automated tests and CI.

![Python](https://img.shields.io/badge/Python-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![FastAPI](https://img.shields.io/badge/FastAPI-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![Streamlit](https://img.shields.io/badge/Streamlit-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0)

---

### [Optimization and Neural Networks](https://github.com/sapan-khadka/optimization-and-neural-networks)

![18 experiments](https://img.shields.io/badge/18%20experiments-E0E7FF?style=flat-square&color=E0E7FF&labelColor=E0E7FF) ![17 tests](https://img.shields.io/badge/17%20tests-CFFAFE?style=flat-square&color=CFFAFE&labelColor=CFFAFE) ![98.84% held-out accuracy](https://img.shields.io/badge/98.84%25%20held--out%20accuracy-EDE9FE?style=flat-square&color=EDE9FE&labelColor=EDE9FE)

Undergraduate ML project: 18 optimization experiments, 17 automated tests, CI, and reproducible results. TensorFlow classifier achieved 98.84% on a held-out test set; educational use only.

![Python](https://img.shields.io/badge/Python-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![TensorFlow](https://img.shields.io/badge/TensorFlow-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![NumPy](https://img.shields.io/badge/NumPy-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0)

---

### [SINS Programming Language](https://github.com/sapan-khadka/CS390-SINS-Language-Project)

![4-member team](https://img.shields.io/badge/4--member%20team-E0E7FF?style=flat-square&color=E0E7FF&labelColor=E0E7FF) ![Project lead](https://img.shields.io/badge/Project%20lead-CFFAFE?style=flat-square&color=CFFAFE&labelColor=CFFAFE)

Project lead and development coordinator for a four-member team. Contributed to language design, specifications, UML, documentation, and integration; coordinated GitHub workflows.

![Python](https://img.shields.io/badge/Python-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![Interpreter design](https://img.shields.io/badge/Interpreter%20design-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![Team leadership](https://img.shields.io/badge/Team%20leadership-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0)

---

### [TechCart Database](https://github.com/sapan-khadka/TechCart-Database)

![7 tables](https://img.shields.io/badge/7%20tables-E0E7FF?style=flat-square&color=E0E7FF&labelColor=E0E7FF) ![3 SQL test scripts](https://img.shields.io/badge/3%20SQL%20test%20scripts-CFFAFE?style=flat-square&color=CFFAFE&labelColor=CFFAFE)

Database and data virtualization developer. Designed a seven-table PostgreSQL schema, transactional checkout, and Python catalog integration; verified three SQL test scripts.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![Python](https://img.shields.io/badge/Python-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![Transactions](https://img.shields.io/badge/Transactions-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0)

---

### [xv6-strace](https://github.com/sapan-khadka/xv6-strace)

![QEMU regression tests passed](https://img.shields.io/badge/QEMU%20regression%20tests%20passed-E0E7FF?style=flat-square&color=E0E7FF&labelColor=E0E7FF)

Collaborative systems project extending MIT xv6 with selective syscall tracing and fork inheritance; passed local QEMU regression tests. Team: Sapan Khadka, Swopnil Dahal, Nazha Hossain.

![C](https://img.shields.io/badge/C-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![RISC-V](https://img.shields.io/badge/RISC--V-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0) ![QEMU](https://img.shields.io/badge/QEMU-E2E8F0?style=flat-square&color=E2E8F0&labelColor=E2E8F0)


## Additional Academic Projects

- **FamilyFlow** — Offline-first budgeting and deadline-aware purchase scheduling prototype using Python and Flask, requirements-driven development, UML, and 10 automated tests.
- **Minimum Cash Flow Debt Simplifier** — Collaborative Java project using weighted graphs, priority queues, and BigDecimal. Reduced six debt edges to three settlements in the sample scenario. Contributed to architecture explanation, technical presentation, and team coordination.

## Research Experience

**Quantifying the Governance–Autonomy Trade-off in AI Coding Agents**

Undergraduate research under the supervision of Dr. Junaid Shuja at Southeast Missouri State University.

![Research direction comparing oversight levels and measuring productivity, reliability and cost](assets/research-direction.svg)

- Investigating how mandatory automated verification affects AI coding-agent reliability, productivity and cost-efficiency.
- Designing controlled experiments using identical coding tasks, hidden test suites, execution time and token consumption.
- Status: Ongoing research — literature review and experimental design.

## Technical Skills

### Programming Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

![C](https://img.shields.io/badge/C-334155?style=flat-square&logo=c&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### Artificial Intelligence and Data

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=black)

### Development and Databases

![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0F766E?style=flat-square&logo=fastapi&logoColor=white)

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

### DevOps, Testing and Engineering Tools

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![PlantUML](https://img.shields.io/badge/PlantUML-64748B?style=flat-square)
![QEMU](https://img.shields.io/badge/QEMU-FF6600?style=flat-square&logo=qemu&logoColor=white)
![GNU Make](https://img.shields.io/badge/GNU%20Make-334155?style=flat-square)

Additional project experience: OpenAI structured outputs, PyMySQL and Psycopg, schema mapping and independent data reconciliation, transaction isolation and rollback, digest-bound evidence, containerized development, REST APIs, database migrations (Alembic), pytest/Hypothesis and Node.js regression testing, continuous integration, and UML modeling.

## Leadership & Achievements

- Vice President, Nepalese Students' Association.
- Founder and project lead, UnifyOS.
- Led a four-member SINS programming language development team.
- University pitch competition winner for Border Vision (UnifyOS), extending the vision of NSA-Connect.
- President's List — 4 times.
- Dean's List — 3 times.

**Education:** B.S. Computer and Information Science, Southeast Missouri State University — Expected May 2027.

## Connect

[LinkedIn](https://www.linkedin.com/in/sapan-khadka55/) · [GitHub](https://github.com/sapan-khadka)
