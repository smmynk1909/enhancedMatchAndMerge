# 7. Implementation Roadmap — MVP to Enterprise Production

Phases are gated by *evidence*, not calendar time: each phase has entry criteria, deliverables, and exit
criteria measured by the KPIs in §5.2. Value must land at every phase; no phase depends on ML being
ready.

---

## Phase 0 — Foundations & Baseline (de-risking phase)

**Scope:** 2–3 sources (suggest CustDB + KYC + CRM: high overlap, contrasting trust profiles).

- Inbound data contracts + Bronze ingestion with immutable history for pilot sources.
- Standardisation layer v1: names, PAF/UPRN addresses, E.164, DOB validation, junk detection;
  per-attribute DQ scores.
- Canonical party attribute model (person first; org model designed, deferred).
- **Baseline measurement:** replay the *existing* deterministic engine's decisions over standardised
  data; clerical-sample ~1–2k pairs to estimate current precision/undermatch. This baseline is the
  benchmark every later phase must beat — without it, "improvement" is unfalsifiable.
- Decision audit log schema + versioning discipline established from day one (cheapest to retrofit never).

**Exit:** standardisation measurably reduces trivial mismatches; baseline precision/recall published;
governance forum and artefact-versioning in operation.

## Phase 1 — MVP: Probabilistic Core + Linkage Graph (first production value)

- Multi-pass blocking + **Splink/F-S Tier 1** with EM-trained parameters; calibrated bands
  (conservative: narrow auto-link, wide review, everything auditable).
- Tier 0 codified: verified-identifier auto-accepts, contradiction auto-rejects, cannot-link support.
- Intra-system dedup as an explicit first pass per source.
- Identity graph v1 in Delta: graded `SAME_AS` / `NOT_SAME_AS` edges; constrained connected components;
  cluster QA (size anomaly holds); stable Enterprise Party IDs; MERGE/SPLIT as events.
- Survivorship engine v1: declarative attribute-level rules + attribute-trust seeds; recomputable Gold.
- Steward workbench v1: evidence-waterfall view, accept/reject/split with reason codes,
  **label capture from the first decision onward**.
- First product interfaces: xref table + confirmed-tier golden view + point-in-time snapshot.

**Exit:** auto-link precision ≥ target on sampled audit; measured undermatch reduced vs Phase-0 baseline;
zero unexplained hairballs; ≥ N thousand labels captured.

## Phase 2 — Scale-out, Event-driven, Product Hardening

- Onboard remaining sources via contract-driven onboarding (measure lead time per source — this is the
  proof that W7 is fixed).
- CDC/event-driven incremental resolution; time-to-resolve SLO; batch full-recompute as shadow +
  diff-check for determinism.
- Xref API + identity-change event stream under outbound contracts; first two consumers integrated
  (recommend FSCS SCV and AML — highest regulatory pull, clearest feedback signals).
- Confidence-tiered views (confirmed/probable) with purpose-based entitlements.
- Threshold recalibration cycle live (labels → precision/recall per band → governed threshold moves).
- Organisation-party matching (different comparators: registered numbers, LEI, name-token models).

**Exit:** all 14 sources live; event SLO met; ≥ 2 consumers on contracts; recalibration executed at
least twice with documented precision holding.

## Phase 3 — AI Activation (gated by label volume and governance readiness)

**Entry criteria:** label store large and class-balanced enough for honest temporal validation;
model-governance sign-off; Tier-1 fallback proven.

- **Tier-2 GBM grey-zone re-scorer**: shadow first, then live with promote/demote-only authority;
  champion/challenger + drift monitoring per §5.1.
- **Embedding + ANN recall net** for candidate generation (recall-only role); measure blocking-recall
  uplift.
- Active-learning queue ranking; steward-effort KPI (labels per hour of review, automation-rate lift).
- Systematic error mining → new Tier-0 reject rules (learning hardened into deterministic logic).
- Synchronous candidate-lookup API for onboarding journeys (advisory contract).

**Exit:** automation rate up with precision SLO intact; review queue shrinking at equal-or-better
quality; model inventory/validation artefacts complete.

## Phase 4 — Enterprise Platform & Advanced Capability

- Graph serving projection (Neo4j/Neptune) + investigation UX: households, fraud rings, UBO chains,
  relationship discovery beyond `SAME_AS` (shared devices/addresses/phones as *network* features for
  Fraud — explicitly not identity merges).
- Temporal identity: full attribute history in the comparison space (old addresses match current ones).
- DSAR/erasure tooling on the graph; regulatory point-in-time attestation packs.
- Remaining consumers onboarded (Fraud probable-tier feed, CRM, Risk, Analytics).
- Continuous improvement as business-as-usual: quarterly retraining, threshold reviews, per-source DQ
  scorecards feeding remediation at source (fix data where it is created, not only downstream).

**Exit = steady state:** identity quality KPIs trending correctly quarter over quarter; onboarding a new
source or consumer is routine configuration; the platform is the bank's single, audited answer to
"who is this customer?"

---

## Sequencing rationale (why this order)

1. **Standardisation before matching** — it improves every later tier and is pure deterministic value.
2. **Measurement before change** — the Phase-0 baseline makes every later claim testable.
3. **Probabilistic before ML** — F-S needs no labels, is maximally explainable, and *generates* the
   grey zone that defines where ML is later allowed to work; the workbench meanwhile accumulates the
   labels ML needs. The learning loop is designed before the learner is deployed.
4. **Graph before events before APIs** — linkage semantics must be right before they are broadcast.
5. **AI last, and gated** — by then it has data to learn from, a safe fallback, and a governance
   framework already exercised on simpler artefacts. AI arrives into a system that already works.
