# 6. Technology Mapping (chosen after the architecture, to fit it)

Principles: buy/reuse proven open components for the solved problems (probabilistic linkage, lakehouse,
streaming); build only the differentiating logic (trust model, tiering policy, workbench UX, contracts).
Every choice below has a stated role and an alternative.

| Architecture component | Primary recommendation | Rationale | Alternatives |
|---|---|---|---|
| Lakehouse & processing | **Databricks / Spark + Delta Lake** (Bronze–Silver–Gold, Unity Catalog) | Bank-proven scale; ACID + time travel gives point-in-time reproducibility almost for free; Unity Catalog covers lineage + fine-grained access | Snowflake + Snowpark; open-source Spark + Iceberg |
| CDC / event backbone | **Kafka** (or Confluent/Event Hubs) + Delta Live Tables / Structured Streaming | Event-driven incremental resolution; identity-change events to consumers on the same backbone | Debezium for CDC capture; cloud-native equivalents |
| Standardisation reference data | **PAF/AddressBase (UPRN)**, libpostal for parsing, E.164 libs, curated nickname/transliteration tables | Deterministic, UK-specific, high-ROI | SaaS address validation (Loqate/Experian) if licensing preferred |
| Probabilistic linkage (Tier 1) | **Splink** (open source, UK MoJ) on Spark | Exactly the F-S engine specified: EM-based unsupervised training, term-frequency adjustment, per-field weight waterfalls (native explainability), proven at 100M+ records | Zingg; commercial MDM match engines (Informatica/Reltio/Quantexa) if buy-over-build is mandated |
| Grey-zone re-scorer (Tier 2) | **LightGBM/XGBoost with monotonic constraints** + SHAP, trained on the label store | Tabular similarity features are GBM's home turf; interpretable enough for SS1/23 with constraints; cheap inference | Logistic regression (max interpretability) as first challenger |
| Embedding recall net & candidate lookup | Sentence-transformer-class name/address embeddings + **vector search** (Databricks Vector Search / OpenSearch k-NN / FAISS) | Recall-only role, low model risk; catches transliteration/typo cases | Phonetic + q-gram indexes only (Phase-1 fallback) |
| Feature store | **Databricks Feature Store** (or Feast) | One definition of comparison features across batch scoring, retraining, and the online lookup API | Feast if multi-cloud portability required |
| Identity graph — system of record | **Delta edge/decision tables + GraphFrames** for clustering | Scale + auditability; append-only events natively | — |
| Identity graph — serving/investigation | **Neo4j / Amazon Neptune / TigerGraph** projection (Phase 3+) | Millisecond traversal for fraud rings, households, UBO; steward graph views | Skip entirely if investigation UX not required |
| Xref & candidate API serving | Low-latency store (**Cosmos DB / DynamoDB / Postgres+cache**) fed from Gold | Spark is not a serving tier; p99 SLOs need OLTP | Redis cache in front for hot lookups |
| ML lifecycle | **MLflow** (registry, versioning, shadow deployments) + model cards | Champion/challenger and audit trail requirements map directly | SageMaker/Vertex registries |
| Orchestration & quality | **Databricks Workflows / Airflow** + Great Expectations/DLT expectations for contract gates | Contract enforcement as code; quarantine paths | dbt tests for Silver/Gold assertions |
| Steward workbench | Build thin UI over decision/evidence tables (React + API), or adapt an MDM stewardship UI | The evidence-waterfall UX and label capture are differentiating — worth owning | Commercial MDM consoles if a suite is bought |
| Observability | Lakehouse monitoring (Databricks Lakehouse Monitoring / custom KPI marts) + Grafana/PowerBI ops dashboards | KPIs in §5.2 are queries over decision/label/event tables — keep them in the lakehouse | — |

**Build-vs-buy note (asked implicitly by any bank):** commercial platforms (Quantexa, Reltio, Informatica
MDM) deliver Tiers 0–1, some Tier 2, and stewardship out of the box, and are credible accelerators. The
trade-offs: trust/survivorship semantics and the learning loop become constrained by vendor models;
per-record licensing at 100M+ records is material; and the identity *product* layer (contracts, events,
confidence-tiered views) still has to be built around them. The architecture above is deliberately
vendor-neutral at the interfaces so a commercial match engine could replace Splink at Tier 1 without
changing the platform's shape — that optionality is itself a design decision.
