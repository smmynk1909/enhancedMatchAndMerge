# 5. Governance, Monitoring KPIs, Scalability

## 5.1 Governance

### Operating model

| Role | Accountability |
|------|----------------|
| **Data Product Owner (Customer Identity)** | Product roadmap, outbound contracts & SLOs, consumer onboarding, prioritisation |
| **Match Policy Owner** (business, e.g. Head of Customer Data) | Owns thresholds, band definitions, four-eyes policies; approves threshold changes |
| **Model Owner + Independent Validation** (SS1/23) | Tier-2 models and the ANN recall net: inventory entry, model cards, validation, drift monitoring, periodic review |
| **Data Stewards** | Review-queue decisions, split investigations, quality escalations |
| **Data Governance Lead / DPO** | Lawful basis for linkage, DSAR/erasure process, retention, purpose-based access |
| **Source System Owners** | Inbound contract compliance, DQ remediation at source |

### Change control — everything that changes a decision is a versioned artefact

Rules (Tier 0), standardisation mappings, blocking configurations, F-S parameters, calibration maps,
thresholds, survivorship rule sets, ML models, trust seeds: each has an ID + semantic version, an owner,
an approval record, effective dates, and shadow-run evidence attached to its release. Decision records
reference the exact versions used, making any historical decision reproducible.

**Release path for match-affecting changes:** develop → replay against the full estate in **shadow** →
diff report (links gained/lost, golden attributes changed, sample review by stewards) → approval by
Match Policy Owner (plus Model Validation for ML changes) → staged rollout → post-release KPI watch.

### Model risk management (PRA SS1/23 alignment)

- Tier-2 re-scorer, queue-ranking model and embedding models enter the **model inventory** with tiering
  proportionate to their authority (the design deliberately keeps that authority low).
- **Champion/challenger:** challengers run in shadow on live traffic; promotion needs documented
  outperformance on a temporally held-out label set *and* no precision regression at the auto-link band.
- **Drift monitoring:** input drift (population stats of comparison features), score drift, and
  label-feedback drift (steward disagreement rate with model suggestions rising ⇒ alert, potential
  auto-fallback to Tier-1-only operation — which is always a safe, complete fallback).

### Privacy & GDPR

- **Lawful basis documented** for cross-system linkage (legitimate interest / legal obligation for
  AML-KYC; recorded in RoPA). Purpose-based entitlements: not every consumer may see every golden
  attribute or probable links.
- **DSAR**: the identity graph makes DSAR *better* — one traversal finds all linked records, including
  probable links flagged for human confirmation before disclosure.
- **Erasure**: propagates through the graph with system-of-record awareness (AML retention obligations
  override erasure for specific attributes; the platform records the override basis).
- **Steward workbench** shows minimum-necessary PII; audit views apply field-level masking.

### Auditability guarantees (the platform's non-negotiables)

1. Every link/non-link/merge/split decision is an immutable event with its full evidence bundle.
2. Every golden attribute value carries lineage to a source record and a survivorship rule version.
3. Any golden profile can be reproduced as-of any historical date.
4. No ML component can create a merge that deterministic + probabilistic evidence does not support.

---

## 5.2 Monitoring KPIs and observability

### Identity quality

| KPI | Definition | Direction / target style |
|-----|------------|--------------------------|
| **Auto-link precision** | Sampled audit of auto-linked pairs judged correct | ≥ 99.9%; the primary guardrail SLO |
| **Overmatch incident rate** | Confirmed wrong merges per 1M parties per quarter (from splits, complaints, downstream corrections) | Drive toward zero; every incident gets RCA |
| **Estimated undermatch (duplicate rate)** | Duplicates found by (a) periodic clerical sampling, (b) late deterministic confirmations that earlier scoring missed, (c) challenger-model disagreement mining | Downward trend; the honest recall proxy |
| **Blocking recall** | Share of *known* true pairs (labelled/verified) whose blocking keys co-selected them as candidates | ≥ 99% — misses here are invisible to all later tiers |
| **Cluster health** | Distribution of cluster sizes; count of clusters over anomaly threshold; contradiction density inside clusters | No unexplained hairballs |
| **Golden attribute completeness/validity** | Per attribute: % populated, % passing validation, % verified-source-backed | Per-attribute targets in the outbound contract |

### Decisioning & operations

| KPI | Why it matters |
|-----|----------------|
| **Automation rate by tier** (T0 / T1 auto / T2-assisted / human) | The learning loop's headline outcome: human share should fall while precision holds |
| **Review queue depth, age, and SLA breach rate** | Steward capacity planning; ageing queues silently become undermatch |
| **Steward–machine agreement rate** (by band) | Calibration honesty check; divergence triggers recalibration |
| **Reversal rate** (decisions later overturned) | Split-after-merge and link-after-reject rates, by deciding tier and version |
| **Time-to-resolve** (source change → golden profile updated) | Event pipeline SLO; per consumer contract |
| **New-source onboarding lead time** | Proves the contract-driven onboarding claim (target: weeks → days) |

### Model & pipeline observability

- Score distribution by band per model/threshold version (population stability index alerts).
- Calibration curves refreshed with each label batch; miscalibration beyond tolerance ⇒ block auto-link
  band widening.
- Feature/input drift per source (a source changing its capture form shows up here first).
- Standard pipeline telemetry: contract violations quarantined, DQ gate failures, event lag, replay
  determinism checks (incremental vs full-recompute diff must be empty).
- **Feedback-loop health:** labels captured per week, label class balance, active-learning yield
  (model improvement per 1,000 labels).

---

## 5.3 Scalability considerations

**Data scale assumptions:** tens of millions of parties, 100M+ source records across 14+ systems,
millions of daily change events, candidate pairs in the low billions per full re-resolution.

1. **Blocking is the scalability keystone.** Multi-pass blocking bounds pair generation; each pass is a
   cheap equi-join on a precomputed key; union of passes gives recall. Skew handling for
   high-frequency keys (common surnames, shared branch addresses): frequency caps with escalation to
   ANN-based candidates instead of exploding joins.
2. **Incremental-first compute.** Steady state re-scores only changed records' neighbourhoods
   (event-driven, minutes-level). Full re-resolution is a scheduled/shadow operation on elastic compute.
   The two must agree — the diff check is a correctness KPI, not an aspiration.
3. **Storage layout:** immutable Bronze (append-only, replayable), canonical Silver keyed by
   (source, source_record_id, version) with temporal validity, edges and decisions as append-only Delta
   event tables, golden Gold as recomputable projection + point-in-time snapshots. All large joins
   partitioned/z-ordered on blocking keys.
4. **Graph at scale:** system of record for edges is the lakehouse (connected components via
   GraphFrames/label propagation on Spark scale linearly); the operational graph store holds only the
   *projection* needed for traversal/serving SLAs. This separates analytical scale from serving latency.
5. **Serving:** xref lookups and candidate-lookup API are backed by an OLTP/serving layer (not Spark);
   p99 targets: xref < 20 ms, candidate lookup < 150 ms including scoring of a bounded candidate set.
6. **Elasticity events:** source-system migrations and new-source backfills create 10–100× bursts;
   pipeline must be horizontally elastic and back-pressure-aware (contract gate throttles, never drops).
7. **Cost control:** tier ordering is also a cost design — the cheapest logic (T0) eliminates most pairs;
   F-S is vectorised SQL/Spark; ML inference touches only the grey band; embeddings/ANN run where
   deterministic recall is exhausted.
