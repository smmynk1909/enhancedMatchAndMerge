# 4. Matching, Confidence Scoring, Survivorship and Explainability — Detailed Design

## 4.1 Where deterministic rules are preferable vs where AI genuinely adds value

| Concern | Deterministic (preferred) | Probabilistic / AI (adds value) |
|---|---|---|
| Standardisation & cleansing | Always — PAF/UPRN, E.164, checksums, nickname tables are exact assets | Never for the canonical value itself (only e.g. ML-assisted address parsing feeding a deterministic validator) |
| Verified strong identifiers (passport, NINO, verified doc numbers) | Auto-accept on exact match of *verified* identifiers | — |
| Hard contradictions (different verified DOBs, cannot-link) | Auto-reject | — |
| Evidence weighting across fuzzy fields | Rules cannot express informativeness | **F-S weights** — the core value-add |
| Feature interactions in the grey zone | Rules explode combinatorially | **ML re-scorer** on steward labels |
| Candidate recall beyond key-based blocking | Blocking keys only | **Embedding ANN** (recall-only, zero merge authority ⇒ low model risk) |
| Steward-queue ordering | FIFO wastes effort | **Ranking model** (value-of-information × risk) |
| Survivorship | Always deterministic & declarative — auditors must reproduce the golden record by hand | ML may *inform* attribute-trust statistics offline, never decide survivorship online |
| Final merge authority | Deterministic thresholds over calibrated scores + constraints | Never a model's raw output alone |

Guiding principle: **AI widens the funnel (recall) and sharpens ranking; deterministic logic keeps the
gate (precision and accountability).**

## 4.2 Confidence scoring strategy

**Per-pair score construction:**

1. **Tier 0** outcomes carry categorical confidence: `DETERMINISTIC_ACCEPT` (≈1.0, rule ID attached) or
   `DETERMINISTIC_REJECT` (≈0.0). No blending — certainty is not averaged with uncertainty.
2. **Tier 1 (F-S):** each compared field contributes a log₂ match weight
   `log₂(m/u)` at its observed agreement level (exact / fuzzy-close / fuzzy-far / disagree /
   missing-or-junk). Weights sum to a total; **term-frequency adjustment** discounts common values
   (agreeing on surname "Smith" or a default DOB earns near zero; a rare surname earns a lot).
   Missing/junk fields contribute **zero** — absence of evidence is never evidence.
3. **Calibration:** raw weights are mapped to probability and then **calibrated** (isotonic/Platt on
   labelled outcomes once available) so that "0.97" empirically means ~97% — a regulatory-grade
   statement, and the only honest basis for thresholding.
4. **Tier 2 (grey band only):** the ML re-scorer produces an adjusted score; the *final* score in the
   grey band is `min`-guarded: the ML can lower a score or flag support for review, but a pair can only
   auto-link if the calibrated evidence *also* clears the probabilistic bar and no contradiction/
   cannot-link exists.

**Decision bands (illustrative; per-party-type, versioned, governance-owned):**

| Band | Calibrated score | Action |
|------|------------------|--------|
| Auto-link | ≥ 0.995 *and* no contradicting strong identifier *and* cluster QA passes | Link without review |
| High review | 0.95–0.995 | Steward queue, high priority |
| Grey (ML re-score) | 0.70–0.95 | Tier 2 → review or non-link |
| Auto-non-link | < 0.70 | Store score for audit/recall analysis; no link |

**Cluster-level confidence:** a cluster's confidence = min over its spanning links, penalised by size
anomaly and internal contradictions. Pairs strong, cluster weak ⇒ review (anti-chain-merge).
**Asymmetric thresholds by consequence:** merges touching sanctions/PEP/fraud-marked parties always
require human four-eyes regardless of score — consequence, not just probability, sets the bar.

## 4.3 Survivorship strategy

**Principles:** (1) attribute-level, not record-level; (2) declarative and versioned, evaluated by a
generic engine — never hand-coded per source; (3) fully recomputable and reproducible; (4) lineage on
every golden value.

**Trust model — replace the Source Trust Matrix with an attribute-trust function:**

```
trust(value) = f( source_system,            -- seeded per contract at onboarding
                  attribute,                -- source×attribute base trust, not source-only
                  verification_status,      -- doc-verified > RM-captured > self-entered > migrated
                  capture_channel,          -- automated/validated form > free text
                  recency,                  -- decay for volatile attrs (phone/email/address);
                                            -- ~none for stable attrs (DOB, place of birth)
                  attribute_DQ_score,       -- from the standardisation layer (junk ⇒ ~0)
                  historical_accuracy )     -- earned: measured agreement with verified truth
                                            -- over time (feedback loop updates this offline)
```

**Rule evaluation per attribute (declarative config, illustrative):**

```yaml
attribute: date_of_birth
strategy: highest_trust
tie_breaker: [most_frequent_across_sources, most_recent_verified]
constraints: [must_pass_validation, reject_default_values]

attribute: mobile_phone
strategy: highest_trust_with_recency_decay
recency_half_life_days: 365
constraints: [must_be_E164, not_shared_across_other_parties_check]

attribute: address
strategy: highest_trust
prefer: [UPRN_matched]
note: keep_full_address_history_with_validity_periods   # temporal, not just latest
```

**Cross-source corroboration:** independent agreement of ≥2 sources on a standardised value boosts
survivorship confidence above any single source's trust (with source-lineage checks so that two systems
fed by the same upstream don't count twice).

**Outputs per golden attribute:** value + winning source record ID + rule version + trust score +
runner-up values ("silver" alternates retained for stewards and for recall-tier consumers) +
`GOLDEN_ATTR_CHANGED` event on change. Unmerge is therefore trivial: remove the edge, recompute the
projection.

## 4.4 Explainability strategy (three audiences)

1. **Machine-readable evidence bundle** stored with *every* decision (auto or human):
   pair ID, tier, rule IDs fired, per-field F-S weight contributions, term-frequency adjustments,
   ML score + top SHAP attributions (if Tier 2 touched it), calibration version, threshold version,
   cluster-QA results, cannot-link checks, timestamps, and the standardised values compared
   (with field-level masking rules for PII in audit views).
2. **Steward-facing narrative**, generated deterministically from the bundle (template over the
   waterfall — no free-form LLM generation in the audit path):
   > *Proposed link (0.982): surname exact after normalisation (+7.1, rare name boosts weight),
   > DOB exact (+9.0), address same UPRN (+6.2), first name Bill≈William via nickname table (+3.4),
   > email disagrees (−1.8, low weight — CRM email is 6 years old). No contradicting verified
   > identifiers. Grey-band model agrees (0.97; top factors: name-nickname + UPRN interaction).*
3. **Regulator/auditor reproducibility:** given a golden record and a date, the platform can replay:
   which source records, which links, which evidence, which rule/model/threshold versions, which human
   (if any) decided — because every artefact is versioned and every decision is an immutable event.

**Explainability standards:** Tier-2 models are constrained for interpretability — monotonic feature
constraints where domain-sensible (more name similarity must never *decrease* match probability),
feature set limited to human-meaningful comparisons, and SHAP attributions validated for stability.
If a model's explanation quality degrades, it is grounds for rollback independent of accuracy.
