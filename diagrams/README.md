# Harborview Behavioral Health — Companion Architecture Diagrams
## Enterprise Architecture Case Study
### Detailed Diagram Explanations

These diagrams accompany the Harborview Behavioral Health monograph and follow the dense, color-coded, icon-rich enterprise architecture standard. Each includes a bottom LEGEND row. All mechanisms and confirmed outcomes are drawn from the monograph (Sep 2021 – Sep 2022, 12-member programme). Raw peak message throughput and monthly Azure spend are marked Not established. Functional seat allocation is labeled Illustrative.

---

## 01. Enterprise System Context & 5-Tier Fault-Isolated Topology (C4 Level 1–2)
**Maps to Chapters 2 & 5**

Establishes the system boundary and internal platform shape of Harborview Behavioral Health as a fault-isolated Microsoft Azure HL7 v2 and HL7 FHIR clinical interoperability and event-coordination platform.

**External Sources**: HL7 v2 / FHIR EHR, ADT, lab, and pharmacy feeds from behavioural healthcare and residential care partners.

**5 Tiers**:
- T1 Protocol Intake & Capture: Stateless Python/Docker adapters on AKS + immutable raw payload capture to Azure Blob Storage
- T2 Ordered Event Bus: Azure Service Bus with session containment and dead-letter queues
- T3 Coordination State Store: Azure SQL Database externalized 3-state ledger + source-scoped deduplication + watermark guards
- T4 Clinical Target & Mapping: HL7 v2 → FHIR translation + Azure API for FHIR
- T5 Downstream Consumption: Clean, deduplicated FHIR clinical data feeds for residential operations and downstream AI/analytics

**Cross-cutting Planes**: Security/Secrets and Observability/Recovery.

**Legend** distinguishes primary clinical event flow, partner intake, and governance attestation. Confirmed outcome: 99%+ interoperability reliability.

---

## 02. Microsoft Azure Deployment, AKS & Key Vault Security Architecture
**Maps to Chapters 5.2 & 10**

Details the Terraform-provisioned Azure foundation and secret management.

**Components**:
- Stateless Python/Docker adapter pods on Azure Kubernetes Service (AKS)
- Azure Service Bus (sessions & DLQs)
- Azure SQL Database
- Azure API for FHIR
- Azure Blob Storage raw retention
- Azure Key Vault for TLS certificates, FHIR tokens, and SQL credentials
- Azure Monitor

**Legend** maps AKS compute, Service Bus messaging, Key Vault secrets, and encryption boundaries.

---

## 03. Three-State Clinical Event Sequence (TRANSPORT_ACK → DOWNSTREAM_ACCEPTED → WORKFLOW_COMPLETED)
**Maps to Chapters 6 & 7**

Traces an HL7 v2 / FHIR event end-to-end, demonstrating elimination of false acceptance acknowledgements.

**Sequence**:
1. Stateless AKS intake archives raw payload to Blob Storage, records TRANSPORT_ACK in Azure SQL, and enqueues onto session-enabled Service Bus
2. Downstream worker acquires Service Bus session lock, checks source-scoped deduplication and entity watermark
3. Transforms and commits to Azure API for FHIR → state transitions to DOWNSTREAM_ACCEPTED
4. Post-commit notifications finalize → WORKFLOW_COMPLETED
5. Unrecoverable errors route to DLQ without affecting peer sessions

**Legend** distinguishes the three lifecycle states and the fault-isolation path.

---

## 04. Externalized Three-State Lifecycle & Fault-Handling State Machine
**Maps to Chapters 1.2, 7 & 11**

Visualizes every valid state transition externalized in Azure SQL Database.

**States**:
- TRANSPORT_ACK → DOWNSTREAM_ACCEPTED → WORKFLOW_COMPLETED
- Fault states: DEAD_LETTERED, STALE_SKIPPED
- Source-scoped deduplication short-circuits duplicate commits
- Stale-update-gated transitions block regressions

**Legend** color-codes valid transitions and fault-handling states.

---

## 05. Azure Service Bus Session Containment & Poison-Pill DLQ Isolation
**Maps to Chapters 4.1 & 5.2**

Illustrates per-entity ordering and blast-radius containment.

**Behavior**:
- FIFO session ordering keyed by canonical patient/facility entity
- A malformed HL7 v2 payload from one residential facility quarantines into the dead-letter queue
- Peer facility sessions continue processing at 99%+ reliability with no head-of-line blocking

**Legend** maps session locks, DLQ quarantine, and peer isolation.

---

## 06. Stale-Update-Gated Replay & Outage Recovery Flow
**Maps to Chapters 4.1, 7 & 11**

Depicts controlled reprocessing that never regresses newer clinical state.

**Flow**:
- Controlled replay from Azure Service Bus DLQs and immutable Azure Blob Storage archives
- Comparison against entity high-water marks in Azure SQL
- A delayed ADT^A01 admission is parked/audited when source_event_ts < current_entity_watermark after a newer ADT^A03 discharge has completed
- No overwrite of residential census or care-plan state

**Legend** distinguishes watermark gate, safe replay path, and STALE_SKIPPED path.

---

## 07. Stateless Replaceable AKS Adapter Chaos & Rolling-Upgrade Resilience
**Maps to Chapters 4.1 & 9**

Demonstrates zero-loss continuity under pod disruption.

**Scenario**:
- AKS pod termination or autoscaling mid-flight during peak evening medication-order sync
- All coordination state externalized in Azure SQL
- Service Bus session locks allow clean drain and resume
- Zero lost coordination state and zero split-brain duplicate processing

**Legend** maps pod lifecycle, externalized state, and continuity guarantees.

---

## 08. Azure Monitor End-to-End Reliability & Three-State Dwell-Time Telemetry Map
**Maps to Chapter 11**

Sustains operational visibility for 99%+ interoperability reliability.

**Telemetry Domains**:
- Per-state transition dwell times (TRANSPORT_ACK → DOWNSTREAM_ACCEPTED → WORKFLOW_COMPLETED)
- Service Bus session-lock expirations
- DLQ depth
- Azure API for FHIR error rates

**Legend** maps each reliability signal to its Azure Monitor alert threshold and dashboard.

---

*All diagrams are grounded exclusively in confirmed outcomes and architectural decisions from the Harborview Behavioral Health monograph.*
