# Enterprise Customer Identity Resolution Data Product
## Detailed Architecture, Execution Model, and Solution Blueprint

## 1. Detailed Scope and Objectives

This document defines a production-grade architecture and execution model for enterprise customer identity resolution across heterogeneous banking systems. The design is intentionally conservative for overmatch prevention while enabling measurable quality improvement and downstream reuse.

### 1.1 Target Outcomes
- Establish a trusted, versioned Golden Customer Profile.
- Minimize overmatch risk while reducing undermatch progressively.
- Provide deterministic and model-based explainability per decision.
- Industrialize source onboarding through reusable contracts and templates.
- Enable enterprise consumption via APIs, streams, and curated marts.

---

## 2. Domain Model and Canonical Identity Constructs

### 2.1 Canonical Entities
- Party (person or organization)
- Party Identifier (internal/external IDs)
- Party Attribute Assertion (source-provided value with provenance)
- Party Relationship (household, beneficial owner, linked account holder)
- Golden Party Profile (resolved entity with confidence)
- Evidence Artifact (decision trace + reasoning packet)

### 2.2 Identity Timeline Modeling
- Maintain effective start/end timestamps per assertion.
- Preserve historical transitions (name change, address change, status transitions).
- Evaluate consistency over time to avoid brittle point-in-time merges.

```mermaid
classDiagram
    class Party {
      +party_key
      +party_type
      +profile_confidence
      +status
    }
    class Assertion {
      +assertion_id
      +attribute_name
      +attribute_value
      +source_system
      +attribute_confidence
      +effective_start
      +effective_end
    }
    class Identifier {
      +id_type
      +id_value
      +verified_flag
      +verification_date
    }
    class EvidencePacket {
      +decision_id
      +rule_hits
      +model_features
      +model_version
      +reason_codes
      +reviewer_trace
    }
    Party "1" --> "*" Assertion : has
    Party "1" --> "*" Identifier : has
    Party "1" --> "*" EvidencePacket : governed_by
```

---

## 3. Detailed Logical Architecture

```mermaid
flowchart TB
    subgraph A[Ingestion & Landing]
        A1[Batch Connectors]
        A2[CDC/Streaming Connectors]
        A3[Raw Immutable Zone]
        A4[Schema Registry]
    end

    subgraph B[Data Contracts & Quality]
        B1[Contract Validator]
        B2[Semantic Rule Validator]
        B3[DQ Scoring]
        B4[Quarantine Pipeline]
        B5[DQ Remediation Queue]
    end

    subgraph C[Standardization & Feature Engineering]
        C1[Canonical Mapper]
        C2[PII Normalization]
        C3[Address Standardizer]
        C4[Name Parsing + Transliteration]
        C5[Feature Generator]
        C6[Feature Store]
    end

    subgraph D[Resolution Engine]
        D1[Blocking/Indexing Engine]
        D2[Deterministic Rule Engine]
        D3[Probabilistic/ML Matcher]
        D4[Decision Policy Engine]
        D5[Case Routing]
    end

    subgraph E[Profile & Evidence]
        E1[Survivorship Engine]
        E2[Golden Profile Store]
        E3[Identity Graph Store]
        E4[Decision Evidence Store]
        E5[Version History Store]
    end

    subgraph F[Serving]
        F1[Profile API]
        F2[Event Publication]
        F3[Curated Data Products]
        F4[Consumer-Specific Views]
    end

    subgraph G[Control Plane]
        G1[Policy Registry]
        G2[Model Registry]
        G3[Observability]
        G4[Lineage + Audit]
        G5[Access Control + Privacy]
    end

    A --> B --> C --> D --> E --> F
    G --> B
    G --> C
    G --> D
    G --> E
    G --> F
```

---

## 4. Execution Flow (Detailed)

### 4.1 Ingestion and Validation Flow

```mermaid
sequenceDiagram
    participant SRC as Source System
    participant ING as Ingestion
    participant CT as Contract Validator
    participant DQ as Data Quality Engine
    participant STG as Standardization

    SRC->>ING: Record/Event
    ING->>CT: Schema + semantic validation
    alt Contract Pass
        CT->>DQ: Validated record
        DQ->>STG: Quality-scored record
    else Contract Fail
        CT->>DQ: Quarantine with reason
    end
```

### 4.2 Resolution and Decision Flow

```mermaid
sequenceDiagram
    participant FE as Feature Pipeline
    participant BL as Blocking Engine
    participant RE as Rule Engine
    participant ML as ML Matcher
    participant DE as Decision Engine
    participant RV as Review Workbench

    FE->>BL: Canonical record + index keys
    BL->>RE: Candidate set
    RE->>DE: Rule evidence (positive/negative/ambiguous)
    DE->>ML: Ambiguous candidates only
    ML->>DE: Match probability + explanation features
    DE->>DE: Apply risk policy thresholds
    alt Auto-Merge
        DE->>DE: Decision=MERGE
    else Auto-No-Merge
        DE->>DE: Decision=NO_MERGE
    else Gray Zone
        DE->>RV: Open case with evidence packet
        RV->>DE: Reviewer decision + rationale
    end
```

### 4.3 Survivorship and Publish Flow

```mermaid
sequenceDiagram
    participant DE as Decision Engine
    participant SV as Survivorship
    participant GP as Golden Profile Store
    participant EV as Evidence Store
    participant PUB as API/Event Publisher

    DE->>SV: Decision + candidate entity links
    SV->>GP: Recompute attribute winners + versions
    SV->>EV: Persist lineage and reasoning packet
    GP->>PUB: Emit profile update event
```

---

## 5. Detailed Matching Strategy

### 5.1 Candidate Blocking Strategy
- Deterministic keys: exact normalized DOB + surname prefix + postcode sector.
- Soft keys: phonetic name token + email domain + country + ID prefix.
- Dynamic fallback keys for sparse records.
- Purpose: keep candidate generation high-recall while limiting pair explosion.

```mermaid
flowchart LR
    A[Incoming Record] --> B[Generate Blocking Keys]
    B --> C[Exact Blocks]
    B --> D[Soft/Fuzzy Blocks]
    C --> E[Candidate Union]
    D --> E
    E --> F[Candidate Pruning]
    F --> G[Final Candidate Set]
```

### 5.2 Deterministic Rule Layers
1. **Hard Positive Rules**: verified ID equality, regulated legal entity cross-reference.
2. **Hard Negative Rules**: mutually exclusive identifiers, sanctioned conflict constraints.
3. **Soft Deterministic Rules**: high-confidence composite match combinations.

### 5.3 AI/Probabilistic Layer
- Model objective: estimate `P(same_entity | features, segment)`.
- Inputs:
  - similarity features (name/address/contacts/IDs),
  - temporal stability features,
  - quality/trust features,
  - graph adjacency features (optional phase).
- Output:
  - calibrated probability,
  - top feature contributions,
  - uncertainty score.

---

## 6. Confidence Scoring Framework (Detailed)

### 6.1 Multi-level Confidence
1. Pair Match Confidence (`CMC_pair`)
2. Decision Confidence (`CMC_decision`)
3. Attribute Confidence (`CMC_attr`)
4. Profile Confidence (`CMC_profile`)

### 6.2 Example Formula Components

- `rule_score`: deterministic evidence contribution
- `ml_prob_calibrated`: calibrated model probability
- `conflict_penalty`: business policy conflict deductions
- `quality_modifier`: source + attribute quality adjustments

`CMC_decision = f(rule_score, ml_prob_calibrated, quality_modifier) - conflict_penalty`

### 6.3 Confidence Bands (Illustrative)
- `>= 0.97`: auto-merge eligible (subject to no hard conflict)
- `<= 0.20`: auto-no-merge eligible
- `(0.20, 0.97)`: manual review or deferred evidence required

```mermaid
flowchart TD
    A[Rule Score] --> D[Combined Confidence Engine]
    B[Calibrated ML Probability] --> D
    C[Quality and Trust Modifiers] --> D
    D --> E[Decision Confidence]
    E --> F{Threshold + Policy}
    F -->|High| G[Auto Merge]
    F -->|Low| H[Auto No-Merge]
    F -->|Middle| I[Manual Review]
```

---

## 7. Survivorship Framework (Detailed)

### 7.1 Attribute Classes
- Core Identity: legal name, DOB, official IDs
- Contact: address, email, phone
- Compliance: risk flags, KYC status
- Contextual: occupation, relationship metadata

### 7.2 Rule Hierarchy per Attribute
1. Verification quality and authority tier.
2. Attribute trust score by acquisition path.
3. Source trust baseline.
4. Recency and effective-date validity.
5. Cross-attribute coherence checks.

### 7.3 Conflict Handling Modes
- Deterministic winner chosen.
- Split-value representation with confidence and active flag.
- Manual adjudication trigger.

```mermaid
flowchart TB
    A[Candidate Attribute Assertions] --> B[Filter Invalid/Stale]
    B --> C[Apply Verification Priority]
    C --> D[Apply Attribute Trust Weights]
    D --> E[Apply Source Trust + Recency]
    E --> F{Conflict Resolved?}
    F -->|Yes| G[Select Winner]
    F -->|No| H[Persist Multi-Assertion + Review Flag]
    G --> I[Update Golden Version]
    H --> I
```

---

## 8. Explainability and Audit Design

### 8.1 Evidence Packet Contents
- Candidate identifiers and canonical snapshots
- Rule outcomes (hit/miss and payload)
- Model output + calibrated confidence
- Top contributing features
- Policy checks and threshold version
- Reviewer actions and timestamps
- Final decision and lifecycle status

### 8.2 Audit Queryability
- Query by customer, decision, source, model version, policy version, reviewer.
- Replay decisions with frozen feature vectors and rule sets.

```mermaid
erDiagram
    DECISION ||--o{ EVIDENCE_PACKET : has
    EVIDENCE_PACKET ||--o{ RULE_EVIDENCE : contains
    EVIDENCE_PACKET ||--o{ MODEL_EVIDENCE : contains
    EVIDENCE_PACKET ||--o{ REVIEW_EVENT : contains
    DECISION {
      string decision_id
      string decision_type
      float decision_confidence
      string policy_version
      string model_version
      datetime decided_at
    }
```

---

## 9. Human-in-the-Loop Operating Design

### 9.1 Case Prioritization
- Rank by risk, potential impact, and model uncertainty.
- SLA queues by business criticality.

### 9.2 Reviewer Controls
- Mandatory rationale codes.
- Four-eye checks for high-impact merges.
- Escalation workflow to stewardship leads.

### 9.3 Reviewer Quality Assurance
- Inter-reviewer agreement metrics.
- Drift detection in reviewer behavior.
- Continuous training from disagreement cases.

```mermaid
flowchart LR
    A[Gray Zone Cases] --> B[Priority Scoring]
    B --> C[Reviewer Queue]
    C --> D[Decision + Rationale]
    D --> E[QA Sampling]
    E --> F[Approved Labels]
    F --> G[Learning Pipeline]
```

---

## 10. Learning Loop and MLOps

### 10.1 Label Sources
- Manual review decisions
- Merge reversals
- Downstream exception feedback
- Periodic gold-standard adjudication samples

### 10.2 Model Lifecycle
- Offline feature generation
- Training with temporal split
- Calibration and threshold optimization
- Champion/challenger evaluation
- Controlled rollout and rollback hooks

### 10.3 Drift and Retraining Triggers
- Feature drift thresholds
- Decision distribution drift
- KPI degradation
- Source onboarding with unseen patterns

```mermaid
flowchart TB
    A[Feedback and Labels] --> B[Training Dataset Builder]
    B --> C[Model Training]
    C --> D[Validation + Calibration]
    D --> E[Champion/Challenger]
    E --> F[Approval Workflow]
    F --> G[Production Deployment]
    G --> H[Monitoring]
    H --> A
```

---

## 11. Governance, Risk, and Compliance Controls

### 11.1 Data Governance
- Canonical data standards
- Contract-first source onboarding
- Data stewardship accountability

### 11.2 Model Governance
- Model card per model version
- Explainability and sensitivity tests
- Controlled release approvals

### 11.3 Policy Governance
- Rules as code in versioned repository
- Dual approval for high-risk policy changes
- Effective-date policy deployment

### 11.4 Security and Privacy
- Data minimization for consumer-specific views
- Purpose-based access policies
- Fine-grained masking/tokenization
- Immutable audit trail for access events

```mermaid
flowchart TD
    A[Policy Change Request] --> B[Impact Assessment]
    B --> C[Data Governance Review]
    B --> D[Model Risk Review]
    C --> E[Approval Board]
    D --> E
    E --> F[Versioned Release]
    F --> G[Post-Deployment Audit]
```

---

## 12. Observability and KPI Framework

### 12.1 Identity Quality KPIs
- Overmatch rate (critical risk)
- Undermatch rate
- Precision/recall proxy on adjudicated samples
- Profile confidence distribution
- Attribute conflict density

### 12.2 Operational KPIs
- End-to-end processing latency
- Throughput per source and per segment
- Manual review backlog and aging
- Cost per resolved profile
- Data contract violation rate

### 12.3 Reliability KPIs
- Pipeline success/failure by stage
- Reprocessing and replay success rate
- API/event SLA adherence

```mermaid
flowchart LR
    A[Data Quality Metrics] --> D[Unified Observability Layer]
    B[Resolution Decision Metrics] --> D
    C[Platform SRE Metrics] --> D
    D --> E[Operational Dashboards]
    D --> F[Risk Dashboards]
    D --> G[Alerting + Incident Response]
```

---

## 13. Scalability and Performance Design

### 13.1 Horizontal Scaling Considerations
- Partition by segment/region/time windows.
- Optimize blocking to reduce candidate cardinality.
- Incremental updates over full recompute.
- Tiered compute profiles by workload criticality.

### 13.2 Storage Strategy
- Raw immutable bronze zone.
- Standardized silver identity assertions.
- Resolved golden zone with versioning.
- Evidence/lineage retention tuned by regulation.

### 13.3 Resilience
- Idempotent jobs and deterministic replay.
- Checkpointed streaming.
- Multi-AZ deployment and failover.

```mermaid
flowchart TB
    A[Raw Bronze] --> B[Standardized Silver]
    B --> C[Resolution Compute]
    C --> D[Golden Store]
    C --> E[Evidence Store]
    D --> F[Serving APIs/Streams]
    E --> G[Audit/Replay Services]
```

---

## 14. Real-Time vs Batch Execution Model

### 14.1 Batch
- Full-domain reconciliations
- Historical backfills
- Bulk source onboarding

### 14.2 Real-Time
- Event-triggered profile updates
- High-priority case scoring
- Consumer notifications for material changes

### 14.3 Hybrid Governance
- Shared policy and confidence model for both modes
- Mode-specific SLAs and queueing controls

```mermaid
flowchart LR
    A[Source Events] --> B[Streaming Path]
    C[Daily/Weekly Loads] --> D[Batch Path]
    B --> E[Shared Resolution Core]
    D --> E
    E --> F[Golden Profile Updates]
```

---

## 15. Technology Mapping (After Architecture Finalization)

### 15.1 Suggested Platform Components
- Data processing: Spark + Structured Streaming
- Data platform: Databricks Lakehouse/Delta
- Rules engine: policy service (rules as code)
- ML stack: gradient boosting + calibrated probability models
- Feature store: managed feature registry
- Graph layer: graph database for relationship evidence
- API + events: service + Kafka
- Governance + lineage: catalog + lineage tooling
- Observability: metrics, logs, data quality observability stack

### 15.2 Technology Decision Criteria
- Explainability capability
- Native lineage and governance support
- Scalable incremental processing
- Integration with banking security controls

---

## 16. Detailed Implementation Roadmap

### Phase A: Foundation and Controls
- Canonical model and contract framework
- Data quality baseline and source scorecards
- Deterministic rule refactoring and policy registry
- Basic golden profile serving model

### Phase B: Hybrid Resolution MVP
- Candidate blocking and feature pipeline
- Ambiguity-focused ML matcher
- Decision orchestrator with confidence bands
- Manual review workbench and explanation packet v1

### Phase C: Industrialized Operations
- Active learning and calibration loop
- Segment-specific thresholding
- Full lineage replay and audit APIs
- Consumer-specific data product contracts

### Phase D: Graph and Intelligence Expansion
- Relationship-driven evidence graph
- Advanced anomaly and drift controls
- Enterprise scaling and regionalization

```mermaid
gantt
    title Identity Resolution Evolution (Capability Sequence)
    dateFormat  YYYY-MM-DD
    section Foundation
    Canonical model + contracts        :a1, 2026-01-01, 60d
    DQ baseline + trust refinement     :a2, after a1, 45d
    section Hybrid MVP
    Blocking + deterministic core      :b1, after a2, 50d
    AI ambiguity resolver + review UI  :b2, after b1, 60d
    section Industrialization
    Learning loop + calibration        :c1, after b2, 60d
    Audit replay + product APIs        :c2, after c1, 45d
    section Enterprise Expansion
    Graph evidence layer               :d1, after c2, 75d
    Regional scale + optimization      :d2, after d1, 60d
```

---

## 17. Detailed Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Overmatch in high-risk segments | Compliance/customer harm | Hard exclusion rules, high auto-merge thresholds, multi-step approvals |
| Label quality degradation | Model reliability drop | Reviewer QA, adjudication sampling, label governance |
| Source drift and schema changes | Silent accuracy decay | Contract enforcement, drift alerts, quarantine workflows |
| Candidate explosion | Cost and latency spikes | Better blocking, adaptive pruning, partition strategy |
| Governance bottlenecks | Slow releases | Policy-as-code automation with controlled approval gates |

---

## 18. Final Detailed Recommendation

Implement a hybrid architecture where deterministic controls remain first-class and AI is constrained to ambiguity resolution, prioritization, and quality acceleration. Build the platform as a reusable identity data product with explicit confidence, explainability, and lineage at every layer. This design minimizes overmatch risk while enabling sustainable quality improvement and scalable enterprise adoption.
