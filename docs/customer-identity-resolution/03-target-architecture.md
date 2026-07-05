# 3. Target Architecture: Logical Components, Data Flow, Learning Loop

## 3.1 End-to-end logical architecture

```
┌─────────────────────────────────────────────────────────────────────────────────────┐
│  SOURCE SYSTEMS (14+ : CustDB, Avaloq, CRM, KYC, Core Banking, ...)                  │
│  CDC streams / batch extracts — each behind an INBOUND DATA CONTRACT                 │
└──────────────┬──────────────────────────────────────────────────────────────────────┘
               ▼
┌───────────────────────────────┐
│ 1. INGESTION & CONTRACT GATE   │  schema validation, DQ gate, quarantine,
│    (Bronze)                    │  immutable raw history, replayable
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│ 2. STANDARDISATION &           │  name normalisation (case/diacritics/nicknames/
│    CLEANSING (Silver)          │  transliteration), PAF/UPRN addresses, E.164 phones,
│    + DQ scoring per attribute  │  email canonicalisation, DOB validation, NINO &
└──────────────┬────────────────┘  document checksums, junk-value detection
               ▼
┌───────────────────────────────┐
│ 3. FEATURE & COMPARISON LAYER  │  phonetic keys, tokenised names, similarity
│    (feature store + embeddings)│  functions, optional name/address embeddings
└──────────────┬────────────────┘
               ▼
┌───────────────────────────────┐
│ 4. CANDIDATE GENERATION        │  multi-pass deterministic blocking (union of keys)
│    (blocking + ANN recall net) │  + ANN vector search as recall safety net
└──────────────┬────────────────┘
               ▼
┌─────────────────────────────────────────────┐
│ 5. TIERED MATCH ENGINE                       │
│   T0 deterministic accept/reject             │
│   T1 probabilistic scoring (F-S, calibrated) │
│   T2 ML grey-zone re-scorer (bounded powers) │
│   → every pair: score + evidence bundle      │
└──────────────┬──────────────────────────────┘
               ▼
┌───────────────────────────────┐      ┌────────────────────────────────┐
│ 6. CLUSTERING & IDENTITY GRAPH │◄────►│ 7. HUMAN-IN-THE-LOOP STEWARD    │
│  constrained connected comps,  │      │    WORKBENCH                    │
│  cannot-link edges, cluster    │      │  ranked queue, evidence view,   │
│  QA, MERGE/SPLIT as events     │      │  4-eyes for high-risk, SLAs     │
└──────────────┬────────────────┘      └───────────────┬────────────────┘
               ▼                                        │ decisions = labels
┌───────────────────────────────┐      ┌───────────────▼────────────────┐
│ 8. SURVIVORSHIP ENGINE (Gold)  │      │ 9. LEARNING LOOP                │
│  attribute-level trust,        │      │  label store, retraining,       │
│  declarative versioned rules,  │      │  m/u & threshold recalibration, │
│  recomputable golden profile   │      │  champion/challenger, active    │
└──────────────┬────────────────┘      │  learning, governance gate      │
               ▼                        └────────────────────────────────┘
┌─────────────────────────────────────────────────────────────────────────────────────┐
│ 10. DATA PRODUCT INTERFACES (outbound data contracts)                                │
│   • Golden Profile views (confidence-tiered: confirmed / probable / possible)        │
│   • Xref service: source-ID ⇄ enterprise party ID (API + table)                      │
│   • Identity-change events: PARTY_MERGED / PARTY_SPLIT / GOLDEN_ATTR_CHANGED         │
│   • Point-in-time snapshots (regulatory reproducibility)                             │
│   • Synchronous candidate-lookup API (advisory, for onboarding journeys)             │
│   • Graph projection for investigation (fraud rings, households, UBO)                │
└──────────────────────────────┬──────────────────────────────────────────────────────┘
                               ▼
        AML • KYC • Fraud • CRM • Risk • Regulatory Reporting • Analytics

 CROSS-CUTTING: decision audit log • lineage • versioned rules/models/thresholds •
 observability & KPIs • access control / purpose-based entitlements • GDPR tooling
```

## 3.2 Component definitions

| # | Component | Responsibility | Key design decisions |
|---|-----------|----------------|----------------------|
| 1 | **Ingestion & Contract Gate** | Land CDC/batch data; enforce inbound contracts; quarantine violations; keep immutable raw history | Contracts make onboarding configuration-driven (schema, semantics, SLAs, DQ thresholds, trust seed). Raw history enables full re-resolution replay. |
| 2 | **Standardisation & Cleansing** | Deterministic normalisation into a canonical attribute model; per-attribute DQ scores; junk detection ("TEST TEST", 01/01/1900, branch addresses) | Runs *before* any matching — the highest-ROI deterministic investment. Canonical model decouples match logic from source schemas (kills W7). Junk values are flagged so they earn zero match weight rather than creating false agreement. |
| 3 | **Feature & Comparison Layer** | Precompute match features: phonetic keys (Double Metaphone), token sets, similarity-ready forms; optional embeddings for names/addresses | Centralised in a feature store so T1, T2, blocking, and the online lookup API all use identical definitions (no online/offline skew). |
| 4 | **Candidate Generation** | Reduce O(n²) to tractable candidate pairs with near-total recall | Multi-pass blocking (union of many cheap keys: normalised name+DOB-year, phonetic surname+postcode-sector, email, phone, document number, UPRN+DOB). ANN embedding search is a *recall net* for pairs all deterministic keys miss. Blocking recall is measured, not assumed (see §6 KPIs). |
| 5 | **Tiered Match Engine** | Score every candidate pair; emit score + machine-readable evidence bundle | Detail in §4. Deterministic where certain, probabilistic backbone, ML bounded to grey zone. |
| 6 | **Clustering & Identity Graph** | Turn pairwise decisions into party clusters; assign stable **Enterprise Party IDs**; maintain graded `SAME_AS` and `NOT_SAME_AS` (cannot-link) edges | Constrained clustering, not naïve connected components: cannot-link edges are hard constraints; clusters exceeding size/density anomaly thresholds are held for review (anti-hairball). MERGE/SPLIT are first-class *events*, never destructive writes. Party IDs are stable under recompute (survivor-ID rules on merge, deterministic new IDs on split). |
| 7 | **Steward Workbench** | Human review of uncertain/high-risk pairs and cluster anomalies | Queue ranked by expected value-of-information × business risk (not FIFO). Shows the evidence waterfall, not raw rows. Four-eyes approval for high-risk merges (sanctions-flagged, high-value, PEP). Every verdict captured as a structured label with reason codes. |
| 8 | **Survivorship Engine** | Compose the golden profile per cluster from source records | Declarative, versioned, attribute-level rules (see §4.3). Golden profile is a *recomputable projection* — re-running survivorship over the same inputs and rule version reproduces it bit-for-bit. |
| 9 | **Learning Loop** | Convert operational feedback into measurable improvement | See §3.4. |
| 10 | **Data Product Interfaces** | Serve consumers under outbound contracts | Confidence tiers are explicit in the contract; recall-hungry consumers (fraud/AML investigation) may read probable links, precision-critical consumers (statements, reporting) read confirmed only. |

## 3.3 Data flow (steady state, event-driven with batch fallback)

1. Source emits change (CDC event or batch delta) → contract gate validates → Bronze append.
2. Standardisation produces/updates the canonical record (Silver) with per-attribute DQ scores; features refresh.
3. **Intra-system resolution first**: the record is resolved against its own system's records (kills W8).
4. **Incremental scoping**: blocking keys of the changed record select its candidate neighbourhood — only that neighbourhood is re-scored (not the universe).
5. Tiered engine scores pairs → decisions: auto-link / auto-non-link / review, each with an evidence bundle written to the **decision audit log**.
6. Graph service applies edges under constraints; runs cluster QA; emits `PARTY_MERGED` / `PARTY_SPLIT` / `LINK_PROPOSED` events.
7. Survivorship recomputes golden profiles for affected clusters only; emits `GOLDEN_ATTR_CHANGED` events with old/new values and reasons.
8. Interfaces update: xref, views, events, snapshots on schedule.
9. Review-band pairs enter the workbench; steward verdicts flow back as edges (step 6) *and* labels (learning loop).

**Batch fallback / full re-resolution:** periodically (and after major rule/model version changes) the entire estate is re-resolved from Bronze in a shadow run and diffed against production — catching drift and validating that incremental and full computation agree.

**Real-time vs batch:**
- *Authoritative* linkage is asynchronous (seconds-to-minutes event-driven; batch for backfills).
- *Advisory* synchronous candidate lookup API (tens of ms) serves onboarding journeys ("this applicant looks like existing party X, confidence 0.93") without gating account opening on the full pipeline. The distinction is contractual.

## 3.4 The learning loop (defined precisely)

**Signals captured (all as structured, versioned label records):**

| Signal | Source | Use |
|--------|--------|-----|
| Steward ACCEPT on a pair/cluster | Workbench | Positive label; reinforces contributing feature weights |
| Steward REJECT | Workbench | Hard negative label **and** a persistent `NOT_SAME_AS` cannot-link edge — the same wrong suggestion can never resurface, and the constraint shapes clustering forever |
| Steward SPLIT of an existing cluster | Workbench | High-value negative (an overmatch escaped) → error analysis + hard negative |
| Downstream correction (fraud confirms same person; complaint reveals wrong merge; returned mail) | Consumer feedback API | Delayed ground truth, weighted by evidence quality |
| Deterministic late confirmation (two parties later share a verified passport number) | Pipeline itself | Auto-label for pairs T1/T2 scored low → recall diagnostics |

**Improvement mechanisms, in increasing governance weight:**

1. **Threshold recalibration** (monthly): with accumulating labels, re-estimate precision/recall at each
   score band; move auto-link / review-band boundaries to hold the precision SLO (e.g. ≥99.9% on
   auto-links). Lightweight change control.
2. **F-S parameter refresh**: recompute m/u probabilities as data volumes/quality shift (e.g. a source
   cleans up its DOBs → DOB agreement earns more weight). Versioned, shadow-validated.
3. **ML model retraining** (quarterly or drift-triggered): retrain the grey-zone re-scorer on the label
   store; validate as **challenger** in shadow against the champion on a held-out, temporally split
   label set; promotion requires model-governance sign-off (§5).
4. **Active learning**: the review queue preferentially surfaces pairs whose labels most reduce model
   uncertainty (disagreement between T1 and T2 is a prime signal) — maximising information per steward
   hour instead of burning it on redundant easy cases.
5. **Systematic error mining**: rejected suggestions are clustered by evidence pattern; recurring
   patterns (e.g. "twins: same surname+DOB+address, different first name") become new deterministic
   Tier-0 *reject* rules — learning that hardens into the cheapest, most explainable tier.

**Safety property:** learning updates *never* silently rewrite history. A new model/threshold version
applies forward; retro-active re-resolution is an explicit, audited, shadow-validated operation.
