# Harborview Behavioral Health — Fault-Isolated Interoperability & Event Coordination Platform

![Cloud](https://img.shields.io/static/v1?label=Cloud&message=Microsoft+Azure&color=0078D4&style=flat-square)
![Role](https://img.shields.io/static/v1?label=Role&message=Senior+AI+Solutions+Architect&color=0F5257&style=flat-square)
![Duration](https://img.shields.io/static/v1?label=Duration&message=13+Months+%28Sep+2021+-+Sep+2022%29&color=1e293b&style=flat-square)
![Team](https://img.shields.io/static/v1?label=Programme&message=12+Members&color=475569&style=flat-square)
![Reliability](https://img.shields.io/static/v1?label=Reliability&message=99%25%2B+Interoperability&color=16a34a&style=flat-square)

> **Anonymization & Confidentiality Notice:** *Harborview Behavioral Health* is an anonymized codename for a behavioural healthcare and residential care interoperability programme on Microsoft Azure. Confirmed outcomes reflect verified programme reliability (`99%+`); illustrative SQL snippets contain zero proprietary client code or PHI.

---

## Executive Overview

Architected a fault-isolated **Microsoft Azure HL7 v2 and HL7 FHIR clinical interoperability and event-coordination platform** eliminating false acceptance acknowledgements, out-of-order replays, and duplicate clinical writes across partner EHR, ADT, lab, and pharmacy interfaces—achieving **99%+ interoperability reliability**.

- **Full Architecture Monograph (9-Page PDF):** [`docs/Harborview_Behavioral_Health_Architect.pdf`](docs/Harborview_Behavioral_Health_Architect.pdf)
- **Companion Diagrams Index:** [`diagrams/README.md`](diagrams/README.md)

---

## Confirmed Production Outcomes

| Metric | Confirmed Result | Architectural Driver |
|---|---|---|
| **Interoperability Reliability** | **99%+** reliability | Fault-isolated AKS adapters + Azure Service Bus session containment & DLQ quarantine |
| **False Acceptance Acknowledgements** | **Eliminated** | Strict 3-state separation (`TRANSPORT_ACK`, `DOWNSTREAM_ACCEPTED`, `WORKFLOW_COMPLETED`) in Azure SQL |
| **Out-of-Order Replays** | **Eliminated** | Azure Service Bus sessions + stale-update-gated replay checking entity watermarks |
| **Duplicate Clinical Writes** | **Eliminated** | Source-scoped deduplication unique constraints in Azure SQL prior to Azure API for FHIR commit |
| **Adapter Resilience** | **Stateless & replaceable** | Complete externalization of coordination state in Azure SQL + immutable Blob retention |

---

## High-Level Architecture (Externalized 3-State Coordination & Session Containment)

```mermaid
flowchart TB
    subgraph External["External Behavioural Health Systems"]
        EHR["Partner EHR · ADT · Lab · Pharmacy Feeds (HL7 v2 & HL7 FHIR)"]
    end

    subgraph Intake["Tier 1-2: Stateless Intake & Ordered Messaging"]
        ADP["Stateless Docker / Python Adapters (AKS)<br/>Archives Raw Payload -> Records TRANSPORT_ACK"]
        SB["Azure Service Bus<br/>Per-Entity Session Containment (FIFO) + Dead-Letter Queues (DLQs)"]
    end

    subgraph Coord["Tier 3: Externalized State & Stale-Update Guards"]
        SQL["Azure SQL Database<br/>3-State Ledger (TRANSPORT_ACK -> DOWNSTREAM_ACCEPTED -> WORKFLOW_COMPLETED)<br/>Source-Scoped Deduplication & Entity High-Water Marks"]
        BLOB["Azure Blob Storage<br/>Immutable Raw Payload Retention & Stale-Update-Gated Replay"]
    end

    subgraph Target["Tier 4-5: Clinical Target, Security & Telemetry"]
        FHIR["Azure API for FHIR<br/>Deduplicated, Chronology-Verified Behavioural-Health Records"]
        SEC["Azure Key Vault (Secrets & TLS) + Azure Monitor (3-State Dwell & DLQ Telemetry)"]
    end

    EHR --> ADP --> SB --> FHIR
    ADP --> BLOB
    ADP --> SQL
    SB <--> SQL
    BLOB -. "Stale-Update-Gated Replay" .-> SB
    FHIR --> SQL
    SQL -.-> SEC
```

---

## 3-Phase Delivery Timeline (Sep 2021 – Sep 2022)

1. **Phase 1 — Azure Foundation, Externalized 3-State Ledger & Intake *(Sep – Dec 2021)*:** Terraform IaC baseline for AKS, Azure SQL Database, Azure Service Bus, Azure Blob Storage, and Azure Key Vault; externalized 3-state tracking schema (`TRANSPORT_ACK`, `DOWNSTREAM_ACCEPTED`, `WORKFLOW_COMPLETED`) and source-scoped deduplication; stateless Python/Docker intake adapters.
2. **Phase 2 — Session Containment, HL7 v2/FHIR Mapping & Azure API for FHIR *(Jan – May 2022)*:** Azure Service Bus session-contained queues and DLQ isolation; version-isolated HL7 v2-to-FHIR transformation workers writing to Azure API for FHIR; immutable raw payload retention in Azure Blob Storage.
3. **Phase 3 — Stale-Update-Gated Replay, DLQ Reprocessing & Hardening *(Jun – Sep 2022)*:** Stale-update-gated replay engine reading from Azure Blob Storage and DLQs; DLQ triage/reprocessing runbooks; Azure Monitor SLO dashboards across all three states; full residential facility cutover sustaining **99%+ reliability**.

---

## Key Architecture Decisions & Trade-Offs

- **Strict Three-State Separation in Azure SQL:** Separated transport receipt, downstream FHIR acceptance, and workflow completion into independently tracked states to eliminate false acceptance acknowledgements.
- **Externalized State, Stateless AKS Adapters:** Moved all coordination state out of Python/Docker pods into Azure SQL so adapters stayed 100% stateless, horizontally scalable, and drop-in replaceable.
- **Azure Service Bus Session Containment & DLQ Quarantine:** Guaranteed per-entity FIFO ordering while isolating malformed HL7 v2 segments without head-of-line blocking peer residential facilities.
- **Source-Scoped Deduplication + Stale-Update-Gated Replay:** Prevented duplicate writes under partner retries and ensured delayed outage replays never regressed newer clinical state.

---

## Core Tech Stack

| Layer | Technologies |
|---|---|
| **Interoperability & Compute** | Python, Docker, Azure Kubernetes Service (AKS), HL7 v2, HL7 FHIR, Azure API for FHIR |
| **Event Coordination & State** | Azure Service Bus (sessions, dead-letter queues), Azure SQL Database |
| **Retention & Replay** | Azure Blob Storage |
| **IaC, Security & Telemetry** | Terraform, Azure Key Vault, Azure Monitor |

---

## Programme Leadership & Structure (12-Member Programme)

- **Role:** Senior AI Solutions Architect owning target Microsoft Azure architecture, HLDs/LLDs, 3-state coordination contracts, session-containment and stale-update replay design, and operational reliability acceptance criteria across the **12-member programme**.

---

## Repository Structure

```text
harborview-behavioral-interop/
├── README.md
├── LICENSE
├── SECURITY.md
├── .gitignore
├── .gitattributes
├── docs/
│   └── Harborview_Behavioral_Health_Architect.pdf
└── diagrams/
    └── README.md   # Companion architecture diagrams index (8 diagrams)
```

---

## Author

**Jyotirmoy Bardhan** — Senior AI Solutions Architect
