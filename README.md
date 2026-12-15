<img src="assets/header.svg" alt="Deepak B P" width="100%">

**Backend and AI systems engineer in Bengaluru.** I build services in Go and Python: event-driven graphs, streaming pipelines, and agents that have to explain what they know.

**[bpdeepak.github.io](https://bpdeepak.github.io)** · [LinkedIn](https://www.linkedin.com/in/bp-deepak) · [Email](mailto:deepakbp1817@gmail.com) · [Résumé](https://bpdeepak.github.io/resume.pdf)

---

### Selected work

**01 — [Unified Identity Graph System](https://github.com/bpdeepak/UIGS)** · `Go` `Next.js` `GraphQL` `Neo4j` `RabbitMQ` `Postgres` `Redis` · [live](https://uigs.vercel.app)
An identity graph built from W3C Verifiable Credentials. Every fact shows which issuer stands behind it, and where two credentials disagree the user decides. Writes go through a transactional outbox, so the graph can be rebuilt from the audit log. Phases 1–4 are done, including link scoring, an assistant and an eval suite.

**02 — [Adaptive Business Intelligence](https://github.com/bpdeepak/adaptive-business-intelligence)** · `Go` `Python` `dbt` `gRPC` `Redpanda` `Postgres` `LightGBM` `SHAP` · [paper](https://ieeexplore.ieee.org/document/11448870/)
Real-time analytics on e-commerce data: order history replayed onto Redpanda, one-minute metrics with online anomaly detection, and four gradient-boosted models that explain every prediction. A local LLM answers only from numbers it observed or derived, and whatever the system proposes waits for a person to approve.

**03 — [Athena](https://github.com/bpdeepak/Athena)** · `Python` `LangGraph` `FastAPI` `Neo4j` `Pinecone` `Next.js` · in development
LangGraph agents read Jira and Azure DevOps events, keep a living graph of a program beside a vector index, and draft risk alerts for someone to approve. A fault-injection simulator exercises them; Gemini while developing, a local Llama 3 for air-gapped demos.

**04 — [Ethical Sourcing & Provenance Platform](https://github.com/bpdeepak/Ethical-Sourcing-Provenance-Platform)** · `Java` `Spring Boot` `Kafka` `Keycloak` `Kubernetes` `React` · phase 2c of 8
Microservices that trace a product from raw material to finished good: supplier trust scores that move only through events, a hash-chained ledger on every write, and a trace that walks a garment back to the cotton.

---

### Experience

**Software Engineer, Nouveau Labs** (Bengaluru) — Aug 2026 to present, joined as an intern in Apr 2026.
Backend on a cloud contact-centre platform in Go and Python: closed cross-tenant data access across eight services, and fixed race conditions in live call state with Redis WATCH/MULTI transactions.

---

### Publication

**Adaptive Business Intelligence for Enhanced E-commerce Decision-Making in the Data Deluge Era** — 2025 2nd International Conference on Recent Trends in Electrical, Electronics and Computing Technologies (ICRTEECT), IEEE, 30 Oct 2025, pp. 1–6. With Darshan A. Naik, Aditya GS, Chandan HK and Gaurav Kumar.
[IEEE Xplore](https://ieeexplore.ieee.org/document/11448870/) · [doi:10.1109/ICRTEECT67512.2025.11448870](https://doi.org/10.1109/ICRTEECT67512.2025.11448870)

---

### Technical skills

- **Languages** — Go, Python, Java, TypeScript, Lua, SQL
- **Backend** — Gin, Flask, FastAPI, SQLAlchemy, Alembic, REST, Server-Sent Events, gRPC, GraphQL, JWT
- **Data & messaging** — Redis, MySQL, PostgreSQL, Neo4j, Pinecone, Kafka, Redpanda, RabbitMQ, dbt
- **AI / ML** — LangGraph, RAG, Ollama, Llama 3, Gemini, LLM evaluations, XGBoost, LightGBM, SHAP
- **Real-time communications** — SIP, XMPP, IVR, Jitsi (Jigasi, Prosody), FreeSWITCH
- **Tools & infrastructure** — Docker, Kubernetes (EKS debugging), AWS, Linux/systemd, GitHub Actions, React, Claude Code

### Education

**Ramaiah Institute of Technology**, Bengaluru — B.E. Computer Science and Engineering, 2022–2026. CGPA 8.73.

---

### How I build

- **State I can rebuild** — every write goes through an outbox, and the graph is a projection of the log.
- **A number without an explanation is a guess** — every prediction carries SHAP values, and the assistant refuses rather than fill a gap.
- **The machine proposes, a person decides** — approval queues with mandatory reasons and an audit trail.

<sub>Also on GitHub: [XSS Scanner](https://github.com/bpdeepak/XSS_Scanner) · [Classroom Attendance](https://github.com/bpdeepak/GenAI-Classroom-Attendance-System) · [System Health Monitor](https://github.com/bpdeepak/System-Health-Monitor) · [SecureMed](https://github.com/bpdeepak/SecureMed) · [Digital Twin](https://github.com/bpdeepak/Digital-Twin)</sub>
