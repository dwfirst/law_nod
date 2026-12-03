# DOMAIN_CARTRIDGES.md — Domain-Agnostic Core & Hot-Swappable Cartridges

**Document Status:** Architecture & Extensibility Specification · TRL 1–2  
**Design Principle:** Zero hardcoded domain logic in the orchestration engine (`n8n`), inference servers (`GGUF`), or security bus.

---

## 1. White-Label Sovereign Core

The underlying infrastructure of **LAW-NOD** is strictly domain-agnostic. Developers are prohibited from hardcoding legal statutes, medical ontologies, or domain-specific regex parsers into the core runtime. Switching the cluster from a law firm to a psychiatric clinic or M&A audit desk requires **zero code recompilation**—only mounting a new **Domain Cartridge**.

---

## 2. Four-File Cartridge Specification

Every profession-specific deployment package is standardized as a self-contained directory (`/cartridges/<domain_id>/`) consisting of exactly four declarative artifacts:

| File / Artifact | Format | Functional Scope |
| :--- | :--- | :--- |
| **`01_qdrant_snapshot.tar`** | Qdrant Collection Snapshot | Pre-indexed dense + sparse (BM25) vector database containing authoritative statutes, clinical guidelines, or accounting standards. |
| **`02_trio_prompts.yaml`** | YAML Configuration | Role-specific system prompts, output schemas, and **Mandatory Omission Checklists** (structural silence rules) for **Tier 1 (Parser)**, **Tier 2 (Counter-Analyst)**, and **Tier 3 (Red-Team Inquisitor)**. |
| **`03_scout_whitelist.json`** | JSON Manifest | Strict allowlist of official domains, RSS/API endpoints, and cryptographic/schema signatures for nightly Airlock ingestion. |
| **`04_quarantine_rules.yaml`** | YAML Policy | Domain-specific validation rules used by Tier 2 Auditor to accept or reject incoming updates before promoting them to production Qdrant. |

---

## 3. Target Expansion Matrix (Single Core, Multiple High-Secrecy Verticals)

| Domain & Confidentiality Regime | Local Knowledge Base (`Node 01 Qdrant`) | Uncensored Trio Execution (`Nodes 02 & 03`) |
| :--- | :--- | :--- |
| **Law & Legal Advocacy** *(Reference Baseline — Attorney-Client Privilege)* | Criminal/civil codes, supreme court plenums, regulatory acts, vetted contract templates. | Detects internal clause collisions, evaluates criminal/tax liability exposure, and stress-tests contracts for hostile takeover loopholes. |
| **Psychiatry & Psychotherapy** *(Medical Secrecy)* | ICD-11 / DSM-5-TR clinical protocols, peer-reviewed trauma research, anonymized session logs. | Analyzes complex trauma, crisis ideation, and behavioral patterns without triggering consumer AI safety refusals. |
| **Clinical Medicine & Diagnostics** *(Medical Secrecy)* | National/WHO clinical guidelines, pharmacopeias, drug interaction matrices, anonymized EHRs. | Cross-checks differential diagnoses, flags rare contraindications, and provides an adversarial "second opinion." |
| **Financial Audit & M&A** *(Trade & Commercial Secrecy)* | IFRS / GAAP / local tax standards, regulatory filings, corporate charters, balance sheets. | Uncovers asset-stripping schemes, tax gaps, transfer-pricing anomalies, and hidden debt covenants prior to acquisition. |

---

## 4. Cartridge Hot-Swap Procedure (15-Minute Re-Provisioning)

1. Archive and unmount active client workspace encrypted volume.
2. Load target `/cartridges/<domain_id>/01_qdrant_snapshot.tar` into Qdrant.
3. Inject `02_trio_prompts.yaml` and `04_quarantine_rules.yaml` into `n8n` environment variables.
4. Apply `03_scout_whitelist.json` to the Airlock firewall ruleset and verify via `VERIFICATION.md` smoke tests.
