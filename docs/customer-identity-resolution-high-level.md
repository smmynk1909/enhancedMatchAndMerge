# Enterprise Customer Identity Resolution Data Product
## High-Level Architecture Document

## 1. Purpose and Scope
This document defines the high-level architecture for a hybrid, explainable, and auditable customer identity resolution data product for a Tier-1 UK bank. The architecture is optimized for:

- Low overmatch risk
- High enterprise reuse
- End-to-end traceability
- Regulatory compliance
- Continuous quality improvement

---

## 2. Architecture Principles

1. Deterministic first, AI-assisted where ambiguity remains.
2. Every decision must be explainable and reproducible.
3. Human-in-the-loop for risk-sensitive gray-zone decisions.
4. Versioned golden profile and full historical lineage.
5. Productized interfaces for AML, KYC, Fraud, CRM, Risk, and Reporting.
6. Continuous learning from accepted/rejected decisions.

---

## 3. Business Capability Map (High Level)

```mermaid
flowchart LR
    A[Source Onboarding] --> B[Data Quality & Contracts]
    B --> C[Identity Resolution]
    C --> D[Golden Profile Management]
    D --> E[Serving & Consumption]
    E --> F[Business Outcomes]
    C --> G[Human Review]
    G --> H[Learning Loop]
    H --> C
    H --> B
```

---

## 4. Overall Enterprise Context Diagram

```mermaid
flowchart TB
    subgraph Sources[Enterprise Source Systems]
        S1[CustDB]
        S2[Avaloq]
        S3[CRM]
        S4[KYC]
        S5[Core Banking]
        S6[Other Source Systems]
    end

    subgraph CIR[Customer Identity Resolution Data Product]
        I1[Ingestion + CDC]
        I2[Data Contracts + DQ]
        I3[Standardization + Enrichment]
        I4[Match Candidate Generation]
        I5[Deterministic Rules Engine]
        I6[AI/Probabilistic Scoring]
        I7[Decision Orchestrator]
        I8[Survivorship Engine]
        I9[Golden Profile Store]
        I10[Identity Evidence & Graph Store]
        I11[Review Workbench]
        I12[Monitoring + Governance]
    end

    subgraph Consumers[Downstream Consumers]
        C1[AML]
        C2[KYC Operations]
        C3[Fraud Analytics]
        C4[CRM]
        C5[Risk]
        C6[Regulatory Reporting]
        C7[Enterprise Analytics]
    end

    Sources --> I1 --> I2 --> I3 --> I4 --> I5 --> I7
    I4 --> I6 --> I7
    I7 --> I8 --> I9
    I7 --> I10
    I7 --> I11
    I11 --> I7
    I9 --> Consumers
    I10 --> Consumers
    I12 --> I2
    I12 --> I5
    I12 --> I6
    I12 --> I7
    I12 --> I8
```

---

## 5. High-Level Logical Layering

```mermaid
flowchart TB
    subgraph L1[Layer 1: Data Source & Ingestion]
        L1A[Batch Ingestion]
        L1B[Streaming/CDC Ingestion]
        L1C[Schema Registry]
    end

    subgraph L2[Layer 2: Trust, Contracts, and Quality]
        L2A[Data Contract Validation]
        L2B[Data Quality Rules]
        L2C[Quarantine & Exception Handling]
    end

    subgraph L3[Layer 3: Identity Resolution Core]
        L3A[Canonical Modeling]
        L3B[Normalization & Cleansing]
        L3C[Candidate Blocking]
        L3D[Deterministic Matching]
        L3E[AI Matching]
        L3F[Confidence & Policy Decisioning]
    end

    subgraph L4[Layer 4: Golden Profile & Evidence]
        L4A[Survivorship Engine]
        L4B[Golden Customer Profile]
        L4C[Evidence/Lineage Store]
        L4D[Identity Graph]
    end

    subgraph L5[Layer 5: Serving & Product Interfaces]
        L5A[API]
        L5B[Event Streams]
        L5C[Curated Analytical Views]
    end

    subgraph L6[Layer 6: Control Plane]
        L6A[Observability]
        L6B[Data Governance]
        L6C[Model Governance]
        L6D[Policy Versioning]
    end

    L1 --> L2 --> L3 --> L4 --> L5
    L6 --> L2
    L6 --> L3
    L6 --> L4
    L6 --> L5
```

---

## 6. Hybrid Decisioning Pattern (Deterministic + AI)

```mermaid
flowchart TD
    A[Candidate Pair/Cluster] --> B{Deterministic Rule Evaluation}
    B -->|Strong Positive + No Conflict| C[Auto Merge]
    B -->|Strong Negative/Exclusion Rule| D[Auto No-Merge]
    B -->|Ambiguous| E[AI/Probabilistic Scoring]
    E --> F{Policy Threshold Check}
    F -->|High Confidence| C
    F -->|Low Confidence| D
    F -->|Gray Zone| G[Manual Review]
    G --> H[Reviewer Decision]
    H --> C
    H --> D
```

---

## 7. End-to-End Data Flow (High Level)

```mermaid
sequenceDiagram
    participant SRC as Source System
    participant ING as Ingestion Layer
    participant DQ as Contract + DQ
    participant RES as Resolution Engine
    participant DEC as Decision Orchestrator
    participant SUR as Survivorship
    participant GOL as Golden Profile
    participant CON as Downstream Consumer

    SRC->>ING: Send create/update customer event
    ING->>DQ: Validate schema and quality constraints
    DQ->>RES: Pass standardized canonical record
    RES->>DEC: Provide deterministic + AI evidence
    DEC->>SUR: Merge/no-merge decision with reason codes
    SUR->>GOL: Update versioned golden profile
    GOL->>CON: Publish trusted profile update
```

---

## 8. High-Level Confidence Strategy

```mermaid
flowchart LR
    A[Rule Evidence] --> D[Match Confidence]
    B[AI Probability] --> D
    C[Policy Constraints] --> E[Decision Confidence]
    D --> E
    E --> F[Action: Merge / No-Merge / Review]
    F --> G[Attribute Confidence Updates]
    G --> H[Profile Confidence]
```

---

## 9. High-Level Survivorship Strategy

- Attribute-level survivorship, not source-level winner-takes-all.
- Inputs considered per attribute:
  - Source trust
  - Attribute trust
  - Verification status
  - Recency and effective date
  - Historical consistency
- Conflicting low-confidence attributes remain traceable with alternatives.

```mermaid
flowchart TD
    A[Conflicting Attribute Values] --> B[Trust + Verification Check]
    B --> C[Recency + Stability Check]
    C --> D{Policy Outcome}
    D -->|Clear Winner| E[Golden Attribute Update]
    D -->|Ambiguous| F[Keep Multi-Assertion + Flag]
    E --> G[Versioned Profile]
    F --> G
```

---

## 10. Learning Loop (High Level)

```mermaid
flowchart LR
    A[Auto + Manual Decisions] --> B[Feedback Capture]
    B --> C[Label Curation]
    C --> D[Model Re-Training]
    C --> E[Rule Optimization]
    D --> F[Threshold Recalibration]
    E --> F
    F --> G[Controlled Deployment]
    G --> H[Performance Monitoring]
    H --> B
```

---

## 11. Operating Model (RACI-Style Overview)

- Data Product Owner: backlog, priorities, adoption.
- MDM Architect: resolution and survivorship policy ownership.
- Data Governance Lead: standards, approvals, compliance.
- AI/ML Team: scoring models, calibration, monitoring.
- Platform Engineering: pipelines, reliability, scaling.
- Stewardship Operations: manual review and quality adjudication.

---

## 12. Non-Functional Requirements (High Level)

1. Availability and resilience for critical consumer feeds.
2. End-to-end lineage and immutable audit events.
3. Encryption in transit and at rest for PII.
4. Role-based access control and purpose-based access.
5. Scalable throughput for onboarding additional systems.
6. Replayability and reproducibility of historical decisions.

---

## 13. High-Level KPI Set

- Overmatch rate (primary risk KPI)
- Undermatch rate
- Auto-merge precision proxy
- Manual review queue aging
- Golden profile completeness
- Attribute conflict rate
- Decision explainability coverage
- Source onboarding lead effort

---

## 14. Summary

This architecture intentionally balances low-risk deterministic controls with AI-assisted disambiguation to reduce manual effort and increase linkage quality over time. It is designed as an enterprise data product with explicit governance, explainability, and continuous learning built into the platform rather than added later.
