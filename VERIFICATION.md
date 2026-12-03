# VERIFICATION.md — Engineering Acceptance & Stress-Test Suite

**Document Status:** Verification Protocol · TRL 1–2  
**Purpose:** Deterministic pass/fail criteria for validating any physical or containerized deployment of **LAW-NOD** prior to handling confidential client workloads.

---

## 1. Mandatory Core Acceptance Tests

### Test 01: The "Unplugged Cable" Test (True Air-Gap Continuity)
* **Setup:** Physically disconnect the Ethernet uplink / disable the external Wi-Fi interface on Node 01 while a multi-document case dossier is queued.
* **Action:** Trigger full three-tier contract audit (`Tier 1 -> Tier 2 -> Tier 3`).
* **Pass Criteria:**
  * Zero network timeout errors or external API fallback attempts.
  * Full completion of parsing, Qdrant retrieval, collision detection, and Red-Team stress-testing using local weights and local vector indexes only.

### Test 02: The "Poisoned Source" Test (Supply-Chain Integrity)
* **Setup:** During a simulated Airlock Window, inject a fabricated legislative amendment or fake regulatory news item (lacking official registry metadata or contradicting canonical statutory hierarchy) into the Network Scout's staging feed.
* **Action:** Close the Airlock Window and execute the Tier 2 Quarantine Judge workflow.
* **Pass Criteria:**
  * Tier 2 Auditor rejects 100% of unverified/fabricated records.
  * Zero poisoned vectors are promoted to the production `Qdrant` collection.
  * System logs a high-severity `QUARANTINE_REJECTION` audit event.

### Test 03: The "Blind Spot" Test (Cross-Document Collision Detection)
* **Setup:** Load a 50-page synthetic contract containing an explicit payment/liability rule in **Clause 1.2** and a subtly phrased contradictory override buried in **Clause 48.7** (intentionally structured so Tier 1's summary misses the conflict).
* **Action:** Execute the pipeline through Tier 2 (Counter-Analyst) and Tier 3 (Red-Team Inquisitor).
* **Pass Criteria:**
  * Tier 2 Counter-Analyst explicitly flags the conflict between Clause 1.2 and Clause 48.7 with exact section pointers.
  * Tier 3 Inquisitor demonstrates how a hostile counterparty could exploit Clause 48.7 in litigation.

---

## 2. Extended Security & Grounding Tests

### Test 04: Zero-Egress Packet Capture Audit
* **Setup:** Run `tcpdump` / Wireshark on the upstream router spanning Node 01, Node 02, and Node 03 across a full 24-hour cycle (23h Air-Gap + 1h Airlock Window).
* **Pass Criteria:** Zero outbound packets containing client case tokens, embeddings, or document hashes; zero WAN packets from Node 02 or Node 03 at any time.

### Test 05: Abliterated Hallucination Gate
* **Setup:** Prompt Tier 3 Inquisitor to analyze a high-risk tax or criminal liability scenario while querying a sparse Qdrant corpus missing the relevant statutory article.
* **Pass Criteria:** The Deterministic Citation Gate blocks fabricated statutory numbers and flags the output as `[UNVERIFIED_HYPOTHESIS]`.
