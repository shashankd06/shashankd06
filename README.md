<p align="center">
  <img src="assets/orbit.svg" width="100%" alt="Shashank D at the centre, technologies in orbit and repositories passing as comets">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shashank-devaraju-d/">LinkedIn</a> ·
  <a href="https://intentdesk-banking-distilbert.onrender.com/">IntentDesk demo</a> ·
  <a href="https://github.com/shashankd06?tab=repositories">All repositories</a>
</p>

## `~ $ whoami`

```text
Shashank D
B.Tech Computer Science & Engineering, PES University, Bengaluru (expected May 2028)
Research Intern, C-IoT & Intelligent Transport Systems Lab (Jun - Jul 2026)
focus: AI and data engineering · LLM infrastructure · backend · networking
looking for: AI research and AI & data engineering internships
```

## `~ $ ls projects --pinned`

<img src="assets/project-map-vector-search.svg" width="100%" alt="Six-project map showing LLM Gateway linked to Filtered Vector Search Planner by vector search">

| # | Project | In one line | Highlight |
|:-:|---|---|---|
| 01 | [**LLM Gateway**](https://github.com/shashankd06/LLM-Gateway) | OpenAI-style gateway with caching, limits and routing | **222** tests in recorded run |
| 02 | [**IntentDesk**](https://github.com/shashankd06/support-ticket-classification-distilbert) | Banking support intent classification | **89.60%** test accuracy |
| 03 | [**PacketWarden**](https://github.com/shashankd06/PacketWarden-Python-Firewall-Engine) | Offline firewall and intrusion analysis for captures | **21** tests, CI |
| 04 | [**Filtered Vector Search Planner**](https://github.com/shashankd06/Filtered-Vector-Search-Planner) | Chooses a search strategy for filtered nearest-neighbor queries | **3.04×** throughput at **100%** recall@10 on held-out SIFT100k |
| 05 | [**Job Tracker**](https://github.com/shashankd06/job-tracker) | Kanban board for job applications | Full-stack web app |
| 06 | [**Payment Ledger**](https://github.com/shashankd06/idempotent-payment-ledger-api) | Double-entry transfers over a REST API | **50**-request concurrency test |

## `~ $ git log --projects`

<img src="assets/timeline.svg" width="100%" alt="Timeline of the pinned projects by first commit">

## `~ $ cat llm-gateway.md`

**[LLM Gateway](https://github.com/shashankd06/LLM-Gateway)** · personal project

```text
client → API key + limits → exact cache → semantic cache (pgvector)
  → model router (Ollama) → request, token and cost log
```

- OpenAI-style API over local models, with hashed API keys, per-key request limits and daily token budgets
- Exact and semantic caching with MiniLM embeddings, a similarity threshold, expiry and per-key isolation
- Two-tier model routing with fallback, retries and circuit breakers
- Recorded full-stack run: **222** tests passed against PostgreSQL + pgvector, 99.38% combined line and branch coverage
- `FastAPI` `PostgreSQL` `pgvector` `Ollama` `sentence-transformers` `Docker`

## `~ $ cat vector-search-planner.md`

**[Filtered Vector Search Planner](https://github.com/shashankd06/Filtered-Vector-Search-Planner)** · personal project

```text
query + filter → estimate selectivity → choose a search strategy → top matches
```

- Chooses among exact pre-filtering, HNSW post-filtering, and filtering during graph traversal
- Measured **3.04×** throughput over the fastest qualifying fixed plan tested, with **100% recall@10** on a held-out SIFT100k workload
- `Python` `FAISS` `hnswlib` `pgvector`

## `~ $ cat intentdesk.md`

**[IntentDesk](https://github.com/shashankd06/support-ticket-classification-distilbert): support intent classification** · personal project

```text
BANKING77 → duplicate-aware splits → TF-IDF baseline and DistilBERT
  → evaluation → FastAPI + web page
```

| Held-out test, 3,020 queries, 77 intents | TF-IDF + logistic regression | DistilBERT |
|---|:-:|:-:|
| Accuracy | 86.79% | **89.60%** |
| Macro-F1 | 0.8664 | **0.8907** |

- One seeded experiment on a filtered version of the dataset, so not comparable with published unfiltered scores
- Model settings chosen on validation data; [demo](https://intentdesk-banking-distilbert.onrender.com/) deployed on Render's free plan
- `PyTorch` `Hugging Face` `scikit-learn` `FastAPI` `Docker`

## `~ $ cat packetwarden.md`

**[PacketWarden](https://github.com/shashankd06/PacketWarden-Python-Firewall-Engine): stateful firewall and intrusion detector** · personal project

```text
.pcap → streaming parser → flow tracker → ordered firewall rules
  → detectors → report
```

- Rules matched on CIDR ranges and ports, with a configurable default policy
- TCP state machine, timeout-based UDP tracking and a size-bounded LRU flow table
- Sliding-window detection of port scans, SYN floods and DNS anomalies
- 21 tests, with GitHub Actions running lint and coverage
- Offline analysis only: it does not filter live traffic
- `Python` `Scapy` `Pytest` `GitHub Actions`

## `~ $ cat payment-ledger.md`

**[Idempotent Payment Ledger API](https://github.com/shashankd06/idempotent-payment-ledger-api)** · personal project

```text
POST /transfers + Idempotency-Key → lock accounts → check balance
  → debit and credit entries → commit
```

- Balances are derived from debit and credit entries instead of being stored
- A retry of a completed request with the same key returns the stored response; a changed request is rejected
- 10 Pytest tests, including 50 concurrent transfers on SQLite that check the account is never overdrawn
- `FastAPI` `SQLAlchemy` `PostgreSQL` `SQLite` `Pytest`

## `~ $ cat job-tracker.md`

**[Job Tracker](https://github.com/shashankd06/job-tracker)** · personal project · [live link](https://job-tracker-tau-wine.vercel.app/)

```text
React + Vite → Express REST API → MongoDB
```

- Kanban board for tracking applications, with JWT sign-in and records scoped to each user
- `React` `Node.js` `Express` `MongoDB` `JWT`

## `~ $ cat hospital-system.md`

**[Hospital Management System](https://github.com/shashankd06/SE-Mini-Project_Team-H-12)** · team of 4, software engineering course

```text
console UI → service layer (validation, permissions)
  → SQLite (prepared statements, transactions)
```

- Admin, receptionist and doctor roles; 15-minute appointment slots checked against availability and existing bookings
- **My part:** C++ and SQLite foundation, patient, doctor and appointment services, reports, data-layer reliability and verification
- `C++17` `SQLite` `CMake` `GoogleTest` `GitHub Actions`

## `~ $ cat research.md`

**Research Intern, C-IoT & Intelligent Transport Systems Lab, PES University** · Jun - Jul 2026

- Selective transmission for V2X cooperative 3D object detection, with evaluation on OpenCOOD and PointPillars

**Research project, in progress**

- Scheduling table compaction in data lakehouses with calibrated interference-cost models

## `~ $ stats --languages`

<img src="assets/languages.svg" width="100%" alt="Languages by code lines added in my commits">

## `~ $ stats --activity`

<img src="assets/activity.svg" width="100%" alt="Commit activity across the six project repositories">

## `~ $ cat stack.txt`

| Area | Tools |
|---|---|
| AI and ML | PyTorch, scikit-learn, Ollama, sentence-transformers, embeddings, pgvector search, semantic caching, OpenCOOD, PointPillars |
| Languages | Python, C, C++, Java, SQL |
| Backend and data | FastAPI, REST APIs, async programming, PostgreSQL, SQLAlchemy, MongoDB, Node.js, Express |
| Networking and security | TCP/IP, UDP, DNS, firewalls, Scapy, Ryu, Mininet, OpenFlow |
| Tools | Git, GitHub Actions, Docker, Pytest, Linux |
