# AI-Assisted Enterprise Customer Identity Resolution Data Product
## Executive Summary

**Context.** A Tier-1 UK bank resolves customer identity across 14+ source systems with a deterministic
Match & Merge engine driven by a Source Trust Matrix, producing a Golden Record. It suffers duplicates,
missed links, inconsistent attributes, both under- and overmatching, growing manual review effort, and
slow onboarding of new sources. The operating philosophy — *a missed match is preferable to a wrong
merge* — is correct for a bank and is preserved throughout this design.

**Diagnosis (§1).** The core defects are structural, not tuning problems: matching, linkage and
survivorship are conflated into one destructive merge step; trust is scored per *source* when quality
varies per *attribute*; deterministic rules cannot weight evidence informativeness (hence simultaneous
under- and overmatching); steward decisions are discarded instead of captured as training labels; and
every new source is a rules project instead of a configuration exercise. Under- and overmatching are not
just data-quality issues — they are FSCS SCV, AML/sanctions, GDPR-DSAR and data-breach exposures.

**Recommendation (§2–§4).** A **tiered hybrid identity platform**:

1. **Deterministic foundation** — contract-gated ingestion, UK-aware standardisation (PAF/UPRN, E.164,
   document checksums, nickname/transliteration tables), verified-identifier auto-accepts and
   contradiction auto-rejects. Deterministic logic keeps final merge authority, always.
2. **Probabilistic backbone (Fellegi–Sunter / Splink-class)** — evidence weighted by informativeness
   and calibrated to real probabilities; per-field weight waterfalls give native explainability;
   works unsupervised from day one.
3. **Bounded AI** — a grey-zone ML re-scorer (trained on steward labels, monotonically constrained,
   SHAP-narrated) that can promote pairs to review or demote them but can never auto-merge alone;
   embedding-based ANN search as a recall-only candidate net; active-learning queue ranking.
   AI widens the funnel; deterministic logic keeps the gate.
4. **Identity graph, not destructive merges** — graded `SAME_AS` / `NOT_SAME_AS` edges, constrained
   clustering with anti-hairball QA, stable Enterprise Party IDs, MERGE/SPLIT as reversible events.
5. **Recomputable golden profile** — declarative, versioned, *attribute-level* survivorship over a
   trust function of source × attribute × verification × recency × measured historical accuracy.
6. **A real learning loop** — every steward and consumer decision becomes a label; rejects become
   permanent cannot-link constraints and hard negatives; recurring error patterns harden into new
   deterministic rules; thresholds and models are recalibrated under change control.
7. **A data product, not a table** — xref service, identity-change events, confidence-tiered views
   (precision tier for reporting, probable tier for fraud/AML investigation), point-in-time snapshots,
   an advisory real-time candidate-lookup API — all under versioned data contracts with SLOs.
8. **Governance built in** — immutable decision evidence bundles, versioned rules/models/thresholds,
   PRA SS1/23-aligned model lifecycle with champion/challenger, GDPR linkage basis and erasure
   propagation, four-eyes review for high-consequence merges.

**Delivery (§7).** Four evidence-gated phases: foundations + measured baseline → probabilistic core +
linkage graph + label capture (production value with zero ML) → event-driven scale-out and consumer
contracts → AI activation gated on label volume and model governance, then enterprise capabilities
(investigation graph, temporal identity, DSAR tooling).

**Document map**

| Doc | Content |
|-----|---------|
| [01](01-current-state-critique.md) | Expert-panel critique, weakness and risk registers, improvement levers |
| [02](02-candidate-architectures.md) | Four candidate architectures, trade-offs, panel disagreements and resolutions |
| [03](03-target-architecture.md) | Logical components, data flow, learning loop |
| [04](04-matching-scoring-survivorship-explainability.md) | Deterministic-vs-AI boundary, confidence scoring, survivorship, explainability |
| [05](05-governance-monitoring-scalability.md) | Governance, monitoring KPIs, scalability |
| [06](06-technology-mapping.md) | Technology choices mapped to the finalised architecture (incl. build-vs-buy) |
| [07](07-roadmap.md) | MVP-to-enterprise roadmap with phase gates and sequencing rationale |
