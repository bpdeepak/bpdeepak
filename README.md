### Hi, I'm Deepak

Software engineer in Bengaluru. I build backend systems in Go and Python, and I keep ending up where distributed systems meet machine learning: event-sourced graphs, streaming pipelines, and agents that have to be honest about what they actually know.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

---

### Selected work

**[UIGS](https://github.com/bpdeepak/UIGS)** · Go · Neo4j · RabbitMQ  
A user-centric identity graph. Credentials arrive as W3C verifiable credentials, get decomposed into atomic claims, and land in a Neo4j knowledge graph the user can inspect and resolve conflicts in. Every write goes through a transactional outbox, so the graph is a projection that can be rebuilt from the audit log.

**[Adaptive Business Intelligence](https://github.com/bpdeepak/adaptive-business-intelligence)** · Go · Python · Redpanda · LightGBM  
Real-time, explainable BI over e-commerce data. Streaming metrics with online anomaly detection, four gradient-boosted models carrying SHAP explanations on every prediction, and a governed action queue where a human approves or rejects what the system proposes.

**[Athena](https://github.com/bpdeepak/Athena)** · Python · LangGraph · FastAPI  
Multi-agent program management. Agents ingest Jira and Azure DevOps events, keep a living Neo4j graph of the program, and surface risk in natural language before it turns into a blocker.

**[Ethical Sourcing & Provenance Platform](https://github.com/bpdeepak/Ethical-Sourcing-Provenance-Platform)** · Java · Spring Boot · Kafka · Kubernetes  
Microservices that trace a product from raw material to finished good: supplier trust scores that move only through events, a hash-chained provenance ledger, and an outbox-backed event flow. In progress.

---

### Elsewhere

The best way to reach me is an issue on any repository here.
[UIGS is running live](https://uigs.vercel.app) if you want to see the identity graph in action.
