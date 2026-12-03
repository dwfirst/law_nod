# ARCHITECTURE.md — Physical & Logical System Topology

**Document Status:** Architectural Specification · TRL 1–2  
**Design Principle:** Strict decoupling of physical compute hardware from cognitive agent roles and domain-specific knowledge.

---

## 1. Physical Cluster Topology (3-Node Vendor-Agnostic Mesh)

The hardware layer uses a three-node local Ethernet/Thunderbolt mesh (`[COTS]`) running containerized workloads (`Docker` + `llama.cpp` GGUF inference servers + `n8n` orchestrator). No proprietary vendor lock-in is permitted; identical containers deploy across Apple Silicon (Unified Memory) or x86_64 Linux/Windows GPU rigs.

| Physical Node | Hardware Profile (`[COTS]`) | Primary Workload Allocation | Network Boundary |
| :--- | :--- | :--- | :--- |
| **Node 01: Core & Storage** | Mac mini M4 Pro (64 GB RAM) or x86_64 + 24 GB VRAM | `n8n` Orchestrator, **Qdrant** Vector DB, Quarantine Buffer, **Tier 1 Agent (14B–32B)** | LAN + Scheduled Airlock Uplink |
| **Node 02: Audit Engine** | Mac Studio / Mac mini M4 Max (128 GB RAM) or Dual RTX 3090/4090 (48 GB VRAM) | **Tier 2 Agent: Counter-Analyst / Auditor (70B–72B)** + Cross-Encoder Reranker | Strict LAN Only (No WAN gateway) |
| **Node 03: Red-Team Heavy** | Mac Studio (192 GB RAM) or Multi-GPU Server (128+ GB VRAM) | **Tier 3 Agent: Adversarial Inquisitor (120B–128B)** | Strict LAN Only (No WAN gateway) |

---

## 2. Logical Cognitive Pipeline (Sequential Verification Chain)

Unlike naive single-prompt wrappers, every input document passes through a deterministic four-stage pipeline orchestrated by `n8n` (adapting the adversarial debate topology of `cascade` / Cascade-PIE):

```text
[Client Document] ──► (1) Tier 1: Parser (32B) ──► Structured Claims & Clauses
                                                            │
[Qdrant Vector DB] ◄──(RAG Retrieval)──► (2) Tier 2: Counter-Analyst (70B) ──► Contradictions, Statute Match & Omission Matrix
                                                            │
[Qdrant Vector DB] ◄──(RAG Retrieval)──► (3) Tier 3: Inquisitor (120B–128B) ──────► Exploits, Loopholes & Stress-Test
                                                            │
                                          (4) Deterministic Citation Gate ───► [Final Audit Dossier]
```

### Role Definitions (Zero Overlap)
* **Network Scout (`[COTS]` scraper/API worker):** Runs exclusively on Node 01 during the scheduled nightly Airlock Window. Fetches updates from whitelisted official portals into the isolated Quarantine Buffer. Never touches client case files.
* **Agent 1 — Primary Filter & Parser (`14B–32B Abliterated`):** Ingests raw PDFs, transcripts, and messy correspondence. Strips formatting noise, extracts entities, timelines, and obligations without triggering corporate safety refusals on sensitive criminal, tax, or clinical terms.
* **Agent 2 — Counter-Analyst & Auditor (`70B–72B Abliterated`):** Performs dual duty:
  1. **Case Audit:** cross-checks extracted clauses against internal document consistency (catching Clause 1 vs. Clause 99 collisions), Qdrant primary sources, and a **Domain Omission Matrix** (detecting structural silence where critical statutory protections are omitted).
  2. **Quarantine Judge:** Validates nightly data fetched by the Network Scout against official statutory schemas before allowing promotion to production Qdrant collections.
* **Agent 3 — Red-Team Inquisitor (`120B–128B Abliterated`):** Operates in adversarial simulation mode. Actively attempts to legally, financially, or procedurally "break" the document, uncovering grey zones, hostile takeover vectors, or diagnostic blind spots.

---

## 3. Cross-Platform Deployment Standard (`GGUF + Docker`)

* **Inference Engine:** Standardized OpenAI-compatible local REST endpoints exposed via `llama-server` (`llama.cpp`) using `Q4_K_M` or `Q5_K_M` GGUF quantizations.
* **Orchestration:** `n8n` workflows stored as version-controlled JSON blueprints, communicating exclusively over internal Docker bridge networks (`172.28.0.0/16`).
* **Vector Engine:** `Qdrant` running with persistent local NVMe volumes, supporting hybrid dense + sparse (BM25) retrieval for exact article/clause matching.
