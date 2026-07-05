# 2. Candidate Architectures and Trade-offs

Four realistic candidates were evaluated. Each is summarised with its decision logic, strengths,
weaknesses, and the panel's verdict. The final recommendation (Option D) is a deliberate synthesis,
not a compromise: each layer is used only where it is the *best* tool.

---

## Option A — Enhanced Deterministic MDM (strengthen the status quo)

Keep the deterministic engine; add standardisation, attribute-level trust, better rules, richer audit.

**Decision logic:** cleanse → standardise → deterministic rules over normalised keys → merge/no-merge.

| Strengths | Weaknesses |
|-----------|------------|
| Fully explainable; every decision is a named rule | Recall ceiling stays: fuzzy real-world variation remains invisible |
| Cheapest to govern (no model risk framework needed) | Rule sprawl worsens with each source (O(n²) maintenance) |
| Low delivery risk; reuses existing skills | Cannot weight evidence informativeness → overmatch on common names persists |
| Standardisation alone fixes a real share of misses | No learning; steward effort never compounds |

**Verdict:** Necessary but not sufficient. Everything in Option A (standardisation, attribute trust,
audit) is *retained* as the foundation of the final design — but as a target architecture it merely
polishes a structurally limited engine.

---

## Option B — Probabilistic Record Linkage (Fellegi–Sunter / Splink-class)

Replace single-shot rules with a statistical linkage model: blocking for candidate generation, per-field
comparison levels, m/u probabilities estimated via EM (unsupervised — works before any labels exist),
log-likelihood match weights summed into a calibrated score, with accept/review/reject thresholds.

**Decision logic:** block → compare fields at graded similarity levels → sum evidence weights → score →
threshold bands.

| Strengths | Weaknesses |
|-----------|------------|
| Solves evidence weighting mathematically: rare-name agreement earns high weight, "Smith" earns little, default DOBs earn ~zero | Conditional-independence assumption between fields is imperfect (name and email correlate) |
| Highly explainable: per-field weight contributions are the native output (waterfall per pair) | Pairwise linear model; cannot capture interactions ("name is a known nickname AND address adjacent AND email edit distance 1") |
| Unsupervised start (EM) — no training labels needed on day one | Still needs candidate generation (blocking) design |
| Proven at national scale (census bureaus, NHS, ONS; open-source Splink on Spark) | No native learning loop from steward feedback |
| Naturally produces the grey zone the hybrid design needs | Comparison-level engineering is real work |

**Verdict:** The correct *scoring backbone*. Explainability per pair is arguably better than rules
(quantified evidence vs binary rule fired). Adopted as the core of the final design.

---

## Option C — ML/Embedding-centric Entity Resolution

Learn pair-classification end-to-end: gradient-boosted trees or a pairwise deep model over engineered
similarity features; text/name embeddings + vector search (ANN) for candidate generation; optionally
GNNs over the identity graph.

| Strengths | Weaknesses |
|-----------|------------|
| Best raw accuracy once labelled data exists; captures feature interactions rules and F-S cannot | Cold start: needs labels the bank doesn't systematically have yet |
| Embedding blocking finds candidates deterministic blocking misses (transliteration, heavy typos) | Explainability is harder: SHAP is an attribution, not a reason — weaker in front of an auditor than a rule or an F-S weight |
| Improves continuously from steward feedback | Full SS1/23 model lifecycle: validation, monitoring, drift, inventory |
| | Overmatch risk if the model extrapolates confidently into unfamiliar regions |
| | As the *only* engine it is very hard to defend to regulators |

**Verdict:** Genuinely valuable, but only in bounded roles: (1) grey-zone re-scoring, (2) embedding-based
*candidate generation* (recall-only — it can never merge anyone by itself, so its model risk is low),
(3) review-queue prioritisation, (4) active learning. Rejected as the primary decision engine.

---

## Option D — Tiered Hybrid Identity Platform (recommended)

A layered funnel where each tier only handles what the tier above could not resolve confidently, wrapped
in an identity graph, a learning loop, and data-product interfaces.

```
                    all candidate pairs (after standardisation + blocking)
                                        │
   Tier 0  Deterministic AUTO-ACCEPT ───┤  verified doc numbers match, checksums valid,
           and AUTO-REJECT              │  or hard contradictions (different verified DOBs,
           (~60-75% of pairs)           │  cannot-link constraints) → decided, done
                                        │
   Tier 1  Probabilistic scoring ───────┤  Fellegi–Sunter weights → calibrated score
           (F-S / Splink-class)         │  high band → auto-link   low band → auto-non-link
                                        │
   Tier 2  ML grey-zone re-scorer ──────┤  GBM over engineered features, trained on steward
           (only middle band)           │  labels; monotonicity constraints; SHAP + evidence
                                        │  narrative; can only PROMOTE-to-review or DEMOTE —
                                        │  it never auto-merges above the F-S ceiling alone
                                        │
   Tier 3  Human-in-the-loop ───────────┤  residual uncertain pairs, ranked by expected
                                        │  value-of-information; decisions captured as labels
                                        ▼
                    identity graph (SAME_AS graded edges, cannot-link)
                                        │
                    survivorship engine → Golden Profile (recomputable projection)
```

**Why this composition wins:**

- **Low overmatch risk by construction.** Auto-merge requires *either* Tier-0 deterministic certainty
  *or* a high calibrated probabilistic score *plus* absence of contradicting evidence and cluster-level
  consistency. The ML tier cannot unilaterally merge; it can only move pairs between "review" and
  "non-link" bands or add evidence for stewards. The riskiest component has the least authority.
- **Explainable end-to-end.** Tier 0 explains as rules; Tier 1 explains as per-field evidence weights;
  Tier 2 attaches SHAP-derived narratives *on top of* the F-S waterfall; every decision stores its
  full evidence bundle and artefact versions.
- **Learns without betting the platform on ML.** Day one works with zero labels (Tiers 0–1 +
  unsupervised EM). Steward decisions accumulate into training data that activates Tier 2 later,
  behind a model-governance gate.
- **Onboarding becomes configuration**: a new source needs a data contract, standardisation mapping,
  and trust seeding. Tiers 0–2 operate on standardised attributes, not source-specific rules.

| Trade-off accepted | Mitigation |
|--------------------|------------|
| More moving parts than A or B alone | Each tier is independently testable/replaceable; tiers 2–3 can be disabled without breaking the pipeline |
| Two scoring paradigms to maintain (F-S + ML) | ML is optional and bounded; F-S alone is a complete fallback |
| Graph + event infrastructure cost | Directly required anyway by product requirements (xref, MERGE/SPLIT events, recall-tiered views) |
| Longer roadmap than A | Roadmap is staged so value lands at every phase (see §7) |

---

## Panel disagreements and how they were resolved

1. **AI/ML Engineer vs Governance Lead — role of ML.** The ML engineer argued a trained pairwise model
   will beat F-S on accuracy and should eventually own the score. The governance lead insisted no
   opaque model may auto-merge. **Resolution:** ML is confined to the grey zone with promote/demote
   authority only; a future expansion of its authority is an explicit governance decision backed by
   champion/challenger evidence, not a default.
2. **Data Architect vs Spark Engineer — graph database or not.** The Spark engineer argued Delta tables
   + GraphFrames connected-components cover the batch need; a graph DB adds operational burden. The
   architect countered that investigative traversal (fraud rings, households, UBO chains) and
   low-latency xref need graph-shaped serving. **Resolution:** system of record for edges is Delta
   (lakehouse); a serving graph store is *projected* from it when investigation/traversal SLAs demand
   it (Phase 3+), not before. Avoids premature infrastructure.
3. **Product Owner vs MDM Architect — one golden record or tiered views.** The MDM architect worried
   multiple confidence tiers re-fragment the "single version of truth". **Resolution:** one canonical
   linkage graph and one survivorship engine (single truth *process*), multiple *projections* with
   explicit confidence contracts. Fraud consuming probable links is a documented product feature, not
   a second truth.
4. **Domain SME vs everyone — real-time matching.** SME wanted onboarding-time duplicate detection
   synchronously. Engineers flagged latency/complexity. **Resolution:** two paths — a synchronous
   *candidate lookup* API (blocking + scoring on one record, tens of ms, advisory) at onboarding, while
   authoritative linkage remains asynchronous event-driven/batch. Advisory vs authoritative distinction
   is written into the data contract.
