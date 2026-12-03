# LIMITATIONS.md — Honest Hardware, Algorithmic & Legal Boundaries

**Document Status:** Engineering Constraints & Risk Disclosure · TRL 1–2  
**Principle:** A rigorous specification is defined as much by what it refuses to claim as by what it designs.

---

## 1. Hardware & Memory Envelope Constraints

* **VRAM / Unified Memory Floor:** Running a 123B parameter model (`Q4_K_M` quantization) alongside a 32k+ token context window requires **~96–112 GB of dedicated memory (including 32k+ KV-cache overhead; 128+ GB recommended for Q4_K_M)** on Node 03 alone. Consumer GPUs with 24 GB VRAM cannot host Tier 3 without aggressive tensor-parallel splitting over high-speed interconnects (`Thunderbolt 5` / `NVLink` / `10GbE+`).
* **Sequential Latency:** Because Tier 1, Tier 2, and Tier 3 execute sequentially with RAG retrieval steps, a 100-page contract audit takes **minutes, not seconds**. This architecture is designed for deep asynchronous auditing, not real-time conversational chat.

---

## 2. Algorithmic & Abliteration Risks

* **Reasoning Degradation in Poorly Abliterated Weights:** Naive refusal-vector removal can damage instruction-following precision or multi-hop logic. Operators must validate every model checkpoint against coding/logic benchmarks before deployment.
* **RAG Retrieval Misses:** Even with hybrid dense + sparse (`BM25`) search in Qdrant, poorly chunked statutory tables or scanned OCR noise can cause retrieval misses. The Deterministic Citation Gate mitigates false citations (`[UNVERIFIED_HYPOTHESIS]`), but cannot guarantee 100% recall.

---

## 3. Operational & Legal Boundaries

* **Airlock Attack Surface:** A software-scheduled firewall rule on Node 01 is weaker than a physical hardware data diode. High-threat deployments must use physical relay-switched Ethernet disconnects or dedicated hardware unidirectional gateways.
* **Not Autonomous Legal or Clinical Counsel:** **LAW-NOD** is a decision-support and adversarial stress-testing tool. Final responsibility for legal filings, medical diagnoses, or financial sign-offs remains strictly with the licensed human specialist.
