# AEGIX AI – Explainable AI-Driven Cyber Defense Platform

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg) ![FastAPI](https://img.shields.io/badge/FastAPI-0.109+-009688.svg) ![React](https://img.shields.io/badge/React-18.2+-61DAFB.svg) ![PyTorch](https://img.shields.io/badge/PyTorch-CPU%2FCUDA-EE4C2C.svg) ![License](https://img.shields.io/badge/License-MIT-green.svg)

**AEGIX AI** is a fully localized, privacy-preserving Autonomous Security Operations Center (SOC) platform. It eliminates manual alert triaging by ingesting endpoint telemetry, correlating multi-vector events, mapping behaviors to the MITRE ATT&CK framework, predicting attack paths, and generating evidence-based response recommendations using **100% local Large Language Models (LLMs)**.

> **Evaluation Note to Judges:** AEGIX AI relies entirely on deterministic algorithms, local ML models, and real telemetry. We do not use third-party cloud AI APIs, nor do we rely on simulated or hardcoded "fake" AI data. Every explanation, blast radius calculation, memory cluster, and report is generated dynamically from actual ingested logs.

---

## 👥 1. Project Title and Team Details

*   **Project Name:** AEGIX AI (Artificial General Enterprise Intelligence for Cybersecurity)
*   **Track:** Cybersecurity / Autonomous AI Agents
*   **Team Name:** Team Mavericks
*   **GitHub Repository:** [abishekaruchamy-oss/Team-Mavericks](https://github.com/abishekaruchamy-oss/Team-Mavericks)
*   **Team Members:**
    *   [Abishek A]    *
    *   [Pravin kumar C]
    *   [Ashvitha P]
    *   [Thibhiksha M]
---

## 🛑 2. Problem Statement and Solution

### The Specific Problem
Modern enterprise Security Operations Centers (SOCs) are failing under the weight of three critical operational bottlenecks, leading to dangerously high Mean Time to Detect (MTTD) and Mean Time to Respond (MTTR):
1.  **Contextual Blindness & Alert Fatigue:** Analysts are drowning in thousands of raw, disjointed telemetry events daily. Legacy SIEMs flag individual anomalies (e.g., a failed login, a dropped packet) but fail to correlate them into a cohesive attack narrative, forcing humans to piece together the puzzle manually.
2.  **The "Black Box" Trust Deficit:** AI is increasingly used in cybersecurity, but security analysts cannot blindly trust black-box algorithms that offer no forensic evidence or mathematical justification for their conclusions.
3.  **Data Sovereignty & Privacy Risks:** Offloading sensitive enterprise network topologies, vulnerability logs, and active attack telemetry to third-party cloud AI vendors (e.g., OpenAI, Anthropic) introduces unacceptable IP leakage and regulatory non-compliance.



### The Solution: The Four-Pillar Cyber Defense Framework
AEGIX AI solves this by bringing a localized, explainable AI directly to the data on bare metal. We engineered a **Four-Pillar Framework** that gives the SOC total temporal awareness over cyber incidents:

*   **Pillar 1: The Present (Detection & Context)**
    Real-time ingestion and deterministic parsing of Firewall, Sysmon, and Event logs. Telemetry is instantly correlated and mapped into a live Knowledge Graph to visualize active threat topologies.
*   **Pillar 2: The Past (Forensic Audit & Memory)**
    The *Cyber Black Box* provides an immutable, append-only chronological playback of exactly how the incident unfolded. Simultaneously, the *Adaptive Memory Engine* (using PyTorch embeddings) searches historical data to identify recurring threat actor campaigns over time.
*   **Pillar 3: The Future (Simulation & Prediction)**
    The *Simulation Engine* maps current behaviors against the MITRE ATT&CK kill-chain to predict the attacker's next move. It calculates exact blast radius exposure and evaluates three defensive trajectories (*No Response*, *Recommended Mitigation*, *Aggressive Containment*) before any action is taken.
*   **Pillar 4: The Response (Explainable AI & Autonomous Policy)**
    A strict, locally-hosted LLM (Gemma 3) delivers transparent reasoning backed by forensic evidence (Zero Hallucination). The *Autonomous Policy Engine* then weighs the security gain against business disruption to execute or recommend a 4-Tier containment strategy.

---

## 🚀 3. Core Features & Subsystems

*   **Cyber Black Box (Forensic Audit Engine):** An immutable, append-only forensic audit log. Every incident receives a globally unique `trace_id` (UUID4) for cryptographically sound evidence tracking and SHA-256 JSON report exporting.
*   **Adaptive Memory Engine:** Generates 128-dimensional embedding vectors for every completed incident. Uses exponential time decay ($decay = \max(0.2, 0.95^{days})$) and Jaccard/Cosine similarity matching to identify recurring campaigns.
*   **Simulation Engine (Attack Path & Blast Radius):** Predicts future attack steps based on MITRE ATT&CK kill-chain progression and quantifies asset exposure across host accounts, servers, and network services.
*   **Autonomous Policy Engine:** Evaluates containment actions across a 4-Level Policy Tier (Monitor → Notify → Analyst Approval → Auto-Containment).
*   **Incident Reporting Engine:** Generates comprehensive 22-section forensic reports exportable as binary PDF, responsive HTML, GitHub Markdown, or machine-readable JSON.
*   **Interactive SOC UI:** Dark-navy glassmorphism interface featuring a Live Attack Feed, Threat Gauge, Knowledge Graph, and a Cyber Black Box playback DVR player.

---

## 🛠️ 4. Complete Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend UI** | React 18, Tailwind CSS (Custom Dark SOC Theme), Vite, Lucide Icons |
| **Backend API** | Python 3.11+, FastAPI, Uvicorn, Pydantic v2 |
| **Database** | SQLite (Persistent Storage), SQLAlchemy ORM |
| **AI / ML Core** | Ollama (`gemma3:4b`), PyTorch (Embeddings & Cosine Similarity) |
| **Telemetry Parsing** | Custom Python Parsers for JSON Firewall, Linux Syslog, Windows Events |
| **Report Exporters** | ReportLab (PDF Binary), Jinja2 (HTML/MD Templates) |

---

## 🏗️ 5. System Architecture Diagram

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                             AEGIX AI                                                        │
│                  AI-Powered Autonomous Cyber Threat Correlation & Incident Intelligence Platform             │
└──────────────────────────────────────────────────────────────────────────────────────────────────────────────┘


                                            DATA SOURCES
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

        Firewall          Windows          Linux          IDS/IPS          EDR          Cloud Logs
            │                │               │               │               │               │
            └────────────────┴───────────────┴───────────────┴───────────────┴───────────────┘
                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                         LOG COLLECTOR LAYER
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

                          Collector API / Log Receiver / File Upload
                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                       FASTAPI BACKEND
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

                                      REST API Endpoints

    /health
    /api/logs
    /api/logs/firewall
    /api/logs/windows
    /api/logs/linux
    /api/logs/live

                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                   CYBER INTELLIGENCE PIPELINE
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 1. Parser Engine                                                                              │
│ • Parse firewall logs                                                                         │
│ • Parse Windows logs                                                                          │
│ • Parse Linux logs                                                                            │
│ • Validate input                                                                              │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 2. Normalization Engine                                                                       │
│ • Convert different log formats into one unified schema                                       │
│ • Standardize timestamps                                                                       │
│ • Standardize IPs, ports, protocols                                                            │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 3. Correlation Engine                                                                         │
│ • Group related events                                                                         │
│ • Detect attack chains                                                                         │
│ • Remove duplicate alerts                                                                      │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 4. AI Incident Analyzer                                                                       │
│ • AI attack classification                                                                     │
│ • Threat analysis                                                                              │
│ • Incident summarization                                                                       │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 5. MITRE ATT&CK Mapper                                                                        │
│ • Detect tactics                                                                               │
│ • Detect techniques                                                                            │
│ • Confidence scoring                                                                           │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 6. Threat Scoring Engine                                                                      │
│ • Calculate threat score                                                                       │
│ • Risk level                                                                                   │
│ • Severity classification                                                                      │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 7. AI Explainability Engine                                                                   │
│ • Why AI made this decision                                                                    │
│ • Evidence collection                                                                          │
│ • Confidence score                                                                             │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 8. IOC Intelligence Engine                                                                    │
│ • IP addresses                                                                                 │
│ • Domains                                                                                      │
│ • URLs                                                                                         │
│ • File hashes                                                                                  │
│ • Processes                                                                                    │
│ • User accounts                                                                                │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 9. Timeline Engine                                                                            │
│ • Build chronological attack timeline                                                          │
│ • Event sequencing                                                                             │
│ • Attack reconstruction                                                                        │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 10. Response Recommendation Engine                                                            │
│ • Suggested mitigation                                                                          │
│ • Containment steps                                                                             │
│ • Recovery recommendations                                                                      │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ 11. Autonomous Policy Engine                                                                  │
│ • Policy evaluation                                                                             │
│ • Automated response suggestions                                                                │
│ • Risk validation                                                                               │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                           DATABASE
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

                              SQLite (Current)
                                      │
                                      ▼
                 Incidents • Logs • Threat Scores • Timeline • IOC Data

                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                          REST API
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

                    JSON Responses for Frontend Dashboard

                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                         REACT FRONTEND
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════

Dashboard
│
├── Sidebar
├── Navbar
├── Overview
│     ├── Threat Score Card
│     ├── Incident Card
│     ├── Active Attack Card
│     └── System Status Card
│
├── Live Attack Feed
│
├── Live Attack Timeline
│
├── Knowledge Graph
│
├── MITRE ATT&CK Mapping
│
├── AI Explainability
│
├── Cyber Black Box
│
├── IOC Explorer
│
├── Attack Simulation
│
├── Incident Reports
│
└── Settings

                                              │
                                              ▼

══════════════════════════════════════════════════════════════════════════════════════════════════════════════════
                                       USER OUTPUT
══════════════════════════════════════════════════════════════════════════════════════════════════════════════════



SOC Analyst Dashboard

• Live Threat Monitoring
• AI Incident Summary
• MITRE Mapping
• Threat Score
• Explainable AI
• IOC Intelligence
• Attack Timeline
• Cyber Black Box Replay
• Response Recommendations
• Incident Report Export
• Attack Simulation




## 🔄 6. Detailed End-to-End Workflow

1. **Ingestion & Validation:** Raw JSON firewall/system logs arrive at `POST /api/logs/firewall`. The `json_parser.py` validates required keys and checks port ranges (0-65535).
2. **Normalization & Black Box Recording:** Log fields are stripped and normalized. The event is written to the append-only `blackbox_events` SQLite table under a unique `trace_id`.
3. **Correlation & Graph Mapping:** Related alerts are correlated by IP subnet and time window. Entities (IPs, Ports, Users, Processes) are linked into the Knowledge Graph topology.
4. **Local LLM Reasoning:** The normalized context is passed to the local Gemma 3:4B model with strict system prompting to output threat vectors, summary narratives, and confidence signals without hallucination.
5. **Memory Fingerprinting & Campaign Matching:** PyTorch generates a 128-dimensional embedding vector. Cosine and Jaccard similarity compare the vector against historical incidents to locate recurring campaigns.
6. **Simulation & Policy Evaluation:** The Simulation Engine estimates blast radius and evaluates 3 defensive trajectories. The Policy Engine scores security gain against business disruption to select an approval tier.
7. **Dashboard Visualization & Reporting:** The React frontend receives real-time updates via custom API hooks, populating the Live Attack Feed, Threat Gauge, and 22-section exportable Incident Reports.

---



## 📂 7. Folder Structure

```text
Team-Mavericks/
├── backend/
│   ├── app.py                      # FastAPI entry point, CORS middleware & routers
│   ├── config.py                   # Central settings via pydantic-settings (.env)
│   ├── database/                   # SQLite initialization & SQLAlchemy ORM models
│   ├── parser/                     # Deterministic Firewall, Windows, and Syslog parsers
│   ├── graph/                      # Knowledge Graph topology builder
│   ├── blackbox/                   # Cyber Black Box engine & append-only storage
│   ├── explainability/             # Explainability Engine & local Ollama LLM integration
│   ├── simulation/                 # Path prediction & PyTorch device auto-detection
│   ├── adaptive_memory/            # 128-dim fingerprint generator & time-decay memory store
│   ├── policy_engine/              # 4-tier policy store & business impact evaluator
│   └── incident_reporting/         # 22-section report engine (PDF, HTML, MD, JSON)
├── frontend/
│   ├── src/
│   │   ├── api/                    # Centralized API service layer
│   │   ├── components/             # Reusable UI (Sidebar, Navbar, ErrorBoundary)
│   │   ├── context/                # Global DashboardContext for unified state
│   │   ├── features/               # SOC Modules (LiveFeed, BlackBoxPlayer, Simulator)
│   │   ├── hooks/                  # Custom React hooks (useHealth, useDashboard)
│   │   ├── pages/                  # Dashboard, Timeline, KnowledgeGraph views
│   │   └── styles/                 # Theme tokens and Glassmorphism CSS
│   ├── package.json
│   └── vite.config.js
└── README.md

```



---

## ⚙️ 8. Installation and Usage Guide

### Prerequisites

* **Python:** 3.11+
* **Node.js:** 18+ (with `npm`)
* **Ollama:** Installed locally ([ollama.com](https://ollama.com/)) with the model pulled:
```bash
ollama pull gemma3:4b

```



### 1. Clone the Repository

```bash
git clone [https://github.com/abishekaruchamy-oss/Team-Mavericks.git](https://github.com/abishekaruchamy-oss/Team-Mavericks.git)
cd Team-Mavericks

```

### 2. Setup and Run Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000 --reload

```

### 3. Setup and Run Frontend

```bash
cd ../frontend
npm install
npm run dev

```

*Access the SOC Dashboard in your browser at `http://localhost:5173`.*

---

## 📖 9. API & Database Documentation

### Primary REST API Endpoints

| Category | Endpoint | Method | Description |
| --- | --- | --- | --- |
| **System** | `/health` | `GET` | Subsystem health probe and aggregate session stats |
| **Log Ingestion** | `/api/logs/firewall` | `POST` | Ingests, validates, and normalizes raw JSON firewall logs |
| **Cyber Black Box** | `/api/blackbox/trace/{trace_id}` | `GET` | Reconstructs complete forensic history by Trace ID |
| **Simulation** | `/api/simulation/{incident_id}` | `GET` | Fetches predicted attack steps and blast radius |
| **Adaptive Memory** | `/api/memory/{id}/similar` | `GET` | Top-K similarity match against historical campaigns |
| **Policy Engine** | `/api/policy/{id}/approval` | `GET` | Approval Decision payload (`AUTOMATIC` vs `REQUIRES_ANALYST`) |
| **Reporting** | `/api/report/{incident_id}/pdf` | `GET` | Downloads 22-section binary PDF incident document |

### Database Schema Overview (SQLite / SQLAlchemy)

* `blackbox_events`: Immutable, append-only table storing `trace_id`, `timestamp`, `action`, and JSON `state_snapshot`.
* `memory_records`: Persistent memory vectors containing `fingerprint_vector` (128-dim JSON list), `mitre_techniques`, and `decay_factor`.

---




## 🧠 10. AI/ML Workflow & Data Grounding

To guarantee zero LLM hallucination in enterprise security contexts, AEGIX AI enforces a strict prompt-limiting workflow:

```mermaid
sequenceDiagram
    autonumber
    participant Telemetry as Raw Telemetry
    participant Parser as JSON Parser
    participant Graph as Knowledge Graph
    participant LLM as Ollama (Gemma 3:4B Local)
    participant Memory as Adaptive Memory (PyTorch)
    participant Policy as Policy Engine

    Telemetry->>Parser: Ingest JSON Log Payload
    Parser->>Graph: Construct Topology Nodes
    Graph->>LLM: Formulate Context-Restricted Prompt
    Note over LLM: Grounded Reasoning strictly over<br/>ingested telemetry (Zero Hallucination)
    LLM-->>Graph: Return Threat Vectors & Confidence
    Graph->>Memory: Compute 128-Dim Vector & Similarity
    Memory-->>Policy: Pass Historical Campaign Match
    Policy-->>Telemetry: Issue 4-Tier Mitigation Policy Action

```

---



## 🛡️ 11. Security & Data Privacy Measures

1. **Zero External Data Leakage:** All inference runs on local hardware. No telemetry, hostnames, or payload details are ever sent to cloud providers.
2. **Immutable Forensic Integrity:** The Cyber Black Box engine enforces append-only SQLite storage. No `UPDATE` or `DELETE` SQL endpoints exist for event logs.
3. **Human-in-the-Loop Safeguards:** The Autonomous Policy Engine mandates explicit analyst approval (`REQUIRES_ANALYST`) for high-business-impact actions (Level 3).
4. **XSS & Payload Sanitization:** The React UI sanitizes all LLM markdown outputs and log string attributes before DOM injection, mitigating stored XSS attacks inside malicious log payloads.



---

## 🧪 12. Testing & Performance Validation

* **Hardware Fallback Testing:** Verified that both the Simulation Engine and Adaptive Memory Engine detect PyTorch CUDA GPU acceleration (`torch.cuda.is_available()`) and cleanly fallback to CPU execution if unavailable.
* **Parser Rigor:** Tested `parse_firewall_log()` against invalid JSON, missing mandatory fields (e.g., missing `src_ip`), out-of-range ports, and unknown actions. Invalid logs raise strict HTTP 422 standard API responses.
* **Resilient UI:** A custom React `ErrorBoundary` wraps the frontend tree, preventing white-screen crashes and presenting a recovery interface during unexpected state errors.



---

## 🚧 13. Challenges Faced & Future Scope

### Challenges Faced

* **Local LLM Inference Latency:** Balancing reasoning accuracy with speed on low-resource hardware required strict prompt optimization and context trimming for `gemma3:4b`.
* **Schema Normalization:** Standardizing disparate log keys across Linux syslogs, Firewall JSON, and Windows Event Logs into a unified internal model without dropping vital forensic metadata.

  

### Future Scope

* **Active Directory Integration:** Ingesting LDAP/Kerberos telemetry to track lateral movement paths within domain controllers.
* **Real-time WebSocket Streaming:** Upgrading current REST polling on the dashboard to native WebSockets for sub-millisecond alert streaming.
* **SOAR Script Execution:** Adding an automated script runner module for the Policy Engine to execute endpoint containment (e.g., isolating a host).

---




## 📚 14. References

1. **MITRE ATT&CK Framework:** [https://attack.mitre.org/](https://attack.mitre.org/)
2. **FastAPI Framework:** [https://fastapi.tiangolo.com/](https://fastapi.tiangolo.com/)
3. **Ollama Local LLM Runner:** [https://ollama.com/](https://ollama.com/)
4. **PyTorch Machine Learning Library:** [https://pytorch.org/](https://pytorch.org/)

---

*Built with ❤️ for the Hackathon by Team Mavericks.*

```

```3
