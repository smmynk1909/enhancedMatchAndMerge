# 1. Current-State Critique, Weaknesses, Risks and Improvement Levers

> Panel: Principal Data Architect, MDM Solution Architect, AI/ML Research Engineer, Data Product Owner,
> Banking Domain SME (Customer Identity & KYC), Data Governance Lead, Senior Spark/Databricks Engineer.
>
> This section is deliberately critical. Each expert reviews the current platform independently;
> a consolidated weakness/risk register follows.

---

## 1.1 What the current platform is (as described)

- ~14 source systems (CustDB, Avaloq, CRM, KYC, Core Banking, ...), each with independent customer data,
  inconsistent identifiers, intra-system duplicates, heterogeneous and conflicting attributes.
- **Deterministic Match & Merge** driven by a **Source Trust Matrix** (verified docs, capture channel,
  RM-assisted vs self-entered, trusted external sources, data confidence).
- Output: a **Golden Record**.
- Operating philosophy: *a missed match is preferable to a wrong merge* (precision over recall on merges).

The philosophy is correct for a bank. Most of the architecture built around it is not.

---

## 1.2 Independent expert critiques

### Principal Data Architect

1. **Matching and merging are conflated.** The current design has one decision ("merge or not") when
   identity resolution actually needs three distinct outputs: *match evidence* (how similar are two
   records), *linkage* (are they the same party, at what confidence), and *survivorship* (what does the
   golden profile look like). Collapsing these into a single deterministic merge step is the root cause
   of both undermatching (everything below the deterministic bar is discarded rather than recorded as a
   probable link) and expensive remediation (a wrong merge is destructive and hard to reverse).
2. **The golden record appears to be a physical, merge-on-write artefact.** If source records are merged
   into a persistent golden row, unmerge/split requires forensic reconstruction. The golden profile
   should be a *recomputable projection* over immutable source records plus a linkage graph — merge
   decisions become metadata, not data mutations.
3. **Onboarding a new system is a code/rules project.** With deterministic pairwise rules, every new
   source multiplies rule combinations. 14 systems already implies an unmaintainable rule surface;
   "continuous onboarding of new systems" makes this O(n²) rule sprawl a structural defect, not a
   backlog item. Onboarding must become configuration: a data contract, a standardisation mapping, and
   trust seeding — not new match code.
4. **No stated candidate-generation strategy.** At bank scale (tens of millions of parties, hundreds of
   millions of source records) all-pairs comparison is infeasible; deterministic key joins as the only
   blocking mechanism means recall is capped by the dirtiest key.

### MDM Solution Architect

1. **Source-level trust is too coarse.** A Source Trust Matrix ranks *systems*; real data quality varies
   by *attribute within a system*. CRM typically has the best phone/email (customer-maintained,
   recently touched); KYC has the best DOB and document identifiers (verified); Core Banking has the
   best address-of-record for statements. A single trust score per source guarantees wrong survivorship
   for some attributes. Trust must be a **source × attribute × verification-status × recency** function.
2. **No intra-system entity resolution stated as a first-class step.** "A single customer may exist
   multiple times within the same system" — if intra-system dedup isn't done *before* cross-system
   matching, duplicates inflate candidate sets, corrupt trust statistics, and create chain-merge risk.
3. **No survivorship versioning or lineage.** When a golden attribute changes, downstream consumers
   (AML, regulatory reporting) need to know *why*: which source, which rule version, which decision.
   Absent that, every dispute becomes a manual investigation.
4. **No party model.** Individuals, organisations, joint parties, and households have different
   identifiers, different matching semantics and different regulatory treatment. A single "customer"
   entity type undermatches organisations (name variation is the norm) and overmatches family members
   (shared address, surname, sometimes DOB proximity — twins at the same address are a classic
   overmatch).

### AI/ML Research Engineer

1. **Deterministic rules have a hard recall ceiling on dirty data.** Exact or near-exact rules cannot
   see that "Mohammed Al-Rashid, 12 High St" and "Mohamed Alrashid, 12 High Street" are the same person
   — transliteration, typos, nicknames (Bill/William), married-name changes, address formats, and
   partial DOBs all defeat them. The reported *undermatching* is exactly what this predicts.
2. **Deterministic rules also cause the reported overmatching.** A rule like "exact name + DOB + postcode"
   fires on fathers/sons with shared names, twins, and common names (there are thousands of "David Smith
   1980" pairs in the UK). Rules cannot express *how much* evidence a field carries — a match on a rare
   surname is worth far more than on "Smith", and a match on a default DOB (01/01/1900) is worth nothing.
   Probabilistic frameworks (Fellegi–Sunter) exist precisely to weight evidence by informativeness.
3. **Manual review effort is being wasted.** Every steward decision is a perfect labelled training
   example (a pair, its evidence, a human verdict). Today those labels evaporate. This is the single
   cheapest improvement available: *capture decisions as data*.
4. **Caution against the opposite failure mode:** replacing rules with an opaque end-to-end model would
   be unacceptable in a UK bank (model risk, PRA SS1/23, explainability to auditors and customers).
   AI belongs in a *bounded grey zone* between deterministic auto-accept and auto-reject, with
   interpretable features and calibrated scores — not as the whole engine.

### Banking Domain SME (Customer Identity & KYC)

1. **Undermatching is a regulatory exposure, not just a data-quality nuisance.**
   - **FSCS Single Customer View**: UK deposit-takers must produce an accurate SCV; fragmented
     identities directly corrupt per-depositor aggregation against the £85k protection limit.
   - **AML/Sanctions**: a customer split across systems can hold exposure or exhibit behaviour that
     never aggregates to an alert; sanctions screening on fragmented profiles misses matches.
   - **GDPR DSAR / right to erasure**: a subject access request must surface *all* records for the
     person; missed links mean incomplete DSAR responses and incomplete erasure — each an ICO-reportable
     failure.
   - **Credit risk / large exposures**: single-obligor aggregation is wrong if the obligor is split.
2. **Overmatching is a data breach.** Merging two real customers exposes one customer's data (balances,
   address) to the other via statements, apps and RM views, and can block the innocent party
   (inherited sanctions/fraud markers). The "prefer missed match" philosophy is right — but the current
   platform still overmatches, which shows the rules are simultaneously too loose in some regions of the
   evidence space and too tight in others. Precision/recall must be tuned per evidence region, which
   rules alone cannot do.
3. **UK-specific standardisation is missing from the description**: addresses should be normalised
   against **PAF/AddressBase** (UPRN as a strong address key), phone numbers to E.164, NINO format
   validation, document number checksums (passport MRZ, driving licence encoding of DOB/name). These
   deterministic assets dramatically improve both rules and models and are cheap.
4. **Identity is temporal.** People move, marry, change names, replace passports. A match engine
   comparing only *current* values misses a customer whose old address in system A equals the current
   address in system B. History must be part of the comparison space.

### Data Product Owner

1. **There is no product, only a table.** Downstream consumers (AML, Fraud, CRM, Risk, Reporting) have
   different needs: Fraud wants low-latency lookup and *possible* links (recall-biased); Regulatory
   Reporting wants point-in-time reproducible snapshots (precision-biased); CRM wants attribute-complete
   profiles. One golden table with one threshold serves none of them well. The product must expose
   **confidence-tiered views**, a **cross-reference (xref) service**, **identity-change events**
   (MERGE/SPLIT/UPDATE), and **point-in-time snapshots** — under versioned data contracts with SLOs.
2. **No feedback channel from consumers.** Fraud confirms two "different" customers were the same
   mule; a complaint reveals a wrong merge. These signals never reach the match engine today.

### Data Governance Lead

1. **No decision audit trail.** "Which rule version, which trust matrix version, which data, decided
   this merge on this date?" must be answerable for every golden record, for years. Deterministic
   systems *can* provide this cheaply — if it isn't captured, that is a governance gap independent of
   any AI ambition.
2. **Thresholds and trust matrices are model-like artefacts.** Under PRA SS1/23 (model risk management),
   even the deterministic trust matrix and any future match thresholds need ownership, change control,
   validation and periodic review. Introducing ML raises the bar further: model inventory, model cards,
   independent validation, champion/challenger with approval gates.
3. **Consent/purpose limitation:** linking records across systems is itself processing; the lawful basis
   and purpose must be documented, and some sources (e.g. marketing-consented CRM data) may carry usage
   restrictions that survivorship must respect.

### Senior Spark/Databricks Engineer

1. **Full-recompute batch matching won't survive 14+ systems.** Nightly all-source re-matching grows
   super-linearly; the platform needs *incremental* resolution — when a record changes, re-resolve only
   its blocking neighbourhood, not the universe.
2. **Transitive closure is a correctness problem, not just a compute problem.** If A≈B and B≈C are
   accepted independently, A and C are implicitly merged even if A vs C evidence is weak
   ("chain merges" / hairball clusters). Cluster formation needs constraints: cluster-level consistency
   checks, cannot-link edges, and size anomaly detection. Naïve connected components over match edges is
   how MDM hairballs are born.
3. **Idempotency and replay:** with event-driven sources, out-of-order and duplicate events must not
   flip merge decisions; decisions must be deterministic given (inputs, model version, threshold version).

---

## 1.3 Consolidated weakness register

| # | Weakness | Consequence observed today |
|---|----------|---------------------------|
| W1 | Single-shot deterministic decision; no probabilistic middle ground | Undermatching (grey-zone pairs discarded) |
| W2 | Rules can't weight evidence informativeness (rare vs common names, default DOBs) | Overmatching in dense regions, undermatching in sparse ones |
| W3 | Source-level (not attribute-level) trust | Inconsistent golden attribute values |
| W4 | Merge-on-write golden record; destructive merges | Costly remediation; fear of merging → more undermatch |
| W5 | No standardisation/cleansing layer described before matching | Rules compare raw noise; both error types inflated |
| W6 | Steward decisions not captured as data | Manual effort with zero compounding value |
| W7 | Onboarding = new rules per source | O(n²) maintenance; slow onboarding |
| W8 | No intra-system dedup as explicit first step | Duplicate inflation, chain-merge risk |
| W9 | No temporal identity (history not compared) | Missed matches after moves/renames |
| W10 | No party model (person vs org vs household) | Wrong matching semantics per party type |
| W11 | Uncontrolled transitive closure | Hairball clusters; hidden overmatch |
| W12 | No consumer-specific product interfaces or feedback channel | One-size-fits-none golden table |
| W13 | Thin decision audit trail / no versioned thresholds & trust | Governance and audit exposure |

## 1.4 Risk register (bank lens)

| Risk | Driver | Severity | Type |
|------|--------|----------|------|
| Incorrect FSCS SCV aggregation | Undermatch (W1, W2, W9) | High | Regulatory |
| Missed AML/sanctions aggregation | Undermatch | High | Regulatory / FinCrime |
| Incomplete DSAR / erasure | Undermatch | High | GDPR |
| Cross-customer data exposure | Overmatch (W2, W11) | Critical | Data breach / Conduct |
| Wrong credit aggregation (single obligor) | Undermatch | High | Prudential |
| Irreversible wrong merges | W4 | High | Operational |
| Unauditable identity decisions | W13 | Medium-High | Governance / SS1/23 |
| Onboarding stalls transformation programmes | W7 | Medium | Strategic |
| Review-queue growth outpaces stewards | W1, W6 | Medium | Operational cost |

## 1.5 Improvement levers (what the target design must deliver)

1. **Separate match evidence, linkage, and survivorship** into distinct, individually auditable stages.
2. **Link, don't just merge**: persist graded relationships (`SAME_AS` confirmed / probable / possible /
   `NOT_SAME_AS`) in an identity graph; the golden profile is a projection over *confirmed* links, while
   recall-hungry consumers (Fraud, AML investigation) can see probable links.
3. **Standardise before matching** using deterministic, UK-aware reference assets (PAF/UPRN, E.164,
   NINO/document checksums, name normalisation and nickname/transliteration tables).
4. **Tiered hybrid decisioning**: deterministic where certain (both accept and reject), probabilistic
   scoring in between, ML only in the residual grey zone, humans only where the machine is genuinely
   uncertain *and* the risk warrants it.
5. **Attribute-level trust and declarative, versioned survivorship**; golden record fully recomputable.
6. **Every steward decision becomes a label**; rejected merges become hard negatives and cannot-link
   constraints; accepted merges reinforce weights — a real learning loop with governance gates.
7. **Product-grade interfaces**: xref API, identity-change events, confidence-tiered views,
   point-in-time snapshots, data contracts, SLOs.
8. **Governance built in**: decision audit log, versioned rules/models/thresholds, SS1/23-compliant
   model lifecycle, GDPR-aware linkage and erasure propagation.
