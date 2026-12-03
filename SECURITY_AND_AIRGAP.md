# SECURITY_AND_AIRGAP.md — Isolation, Data Diode & Uncensored Grounding

**Document Status:** Security Architecture Specification · TRL 1–2  
**Threat Model:** Client privilege exfiltration (attorney-client / medical secrecy), supply-chain data poisoning, and uncensored LLM hallucination.

---

## 1. The Air-Gap vs. Update Paradox (Airlock Window Protocol)

A static offline database decays as statutes and clinical guidelines change, yet an always-online AI cluster risks silent data exfiltration. **LAW-NOD** resolves this through temporal and architectural separation:

1. **Physical/Hardware Air-Gap Mode (Default State — 23 hours/day):**
   * Node 02 (70B) and Node 03 (123B) have **no default gateway** and no physical or virtual route to WAN interfaces.
   * Node 01's external NIC is disabled at the OS/switch level (`[COTS]` managed VLAN or physical relay) during all client document processing.
2. **Scheduled Airlock Window (02:00–03:00 Local Time):**
   * Client ingestion queues are locked and encrypted at rest (`LUKS` / `FileVault`).
   * A disposable, stateless **Firecracker MicroVM** on Node 01 spins up with zero mounted client volumes and is granted egress to a strict DNS/IP whitelist (e.g., official government legal gazettes, WHO/clinical registries).
   * **Zero Client Context Exposure:** Outbound requests contain only static feed URLs or document hashes—never search queries derived from client files.

---

## 2. Quarantine Buffer & Anti-Poisoning Pipeline

All external documents fetched during the Airlock Window land in an isolated **Quarantine Buffer** (`Qdrant` staging namespace), never directly in the production knowledge base.

```text
[Whitelisted Portal] ──► [Network Scout] ──► [Quarantine Staging DB]
                                                     │
                                     (Airlock Closes / WAN Cut)
                                                     │
                                                     ▼
                                     [Tier 2 Auditor (70B)]
                                      ├─ Cryptographic/Source Hash Check
                                      ├─ Schema & Effective-Date Validation
                                      └─ Cross-Check vs. Existing Corpus
                                                     │
                             ┌───────────────────────┴───────────────────────┐
                             ▼                                               ▼
                 [REJECT & LOG ALERT]                            [UNIDIRECTIONAL DIODE PROMOTION TO PROD QDRANT]
```

* **Poisoned Source Defense:** If an external feed injects a fabricated amendment or unverified news article lacking official registry metadata or structural consistency, Tier 2 Auditor rejects the batch and flags an integrity alert.

---

## 3. Controlled Abliteration & Mandatory RAG Grounding

### Why Abliteration (Refusal-Vector Orthogonalization)
Standard RLHF safety layers optimize for consumer chat safety, causing severe **false-positive refusals** when professionals analyze criminal defense evidence, tax optimization structures, hostile M&A takeovers, or psychiatric trauma records.
* **Engineering Rule:** Models must undergo surgical **orthogonalized abliteration** (removing only the refusal direction in residual stream activations) rather than crude fine-tuning that degrades reasoning benchmarks.
* **Reasoning Regression Gate & Approved Model Classes: Every abliterated checkpoint must pass a deterministic logic/coding regression benchmark against its base weights (<=1.5% variance) prior to deployment.**
  * Tier 1: `Qwen 2.5 / 3 32B Instruct-Abliterated`
  * Tier 2: `Llama 3.3 70B / Qwen 72B Instruct-Abliterated`
  * Tier 3: `Mistral Large 123B Instruct-Abliterated`

### Hard Anti-Hallucination Constraint (Deterministic Citation Gate)
Removing refusal filters does **not** grant creative license. Every vulnerability, legal loophole, or clinical risk flagged by Tier 2 or Tier 3 must pass the **Deterministic Citation Gate**:
1. Output must include an exact `chunk_id` and verbatim quote from the local **Qdrant** corpus.
2. Any claim lacking a verifiable local source pointer is automatically stripped or tagged `[UNVERIFIED_HYPOTHESIS — DO NOT RELY]` before reaching the operator.
