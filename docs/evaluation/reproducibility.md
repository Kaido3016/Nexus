# Nexus AI Evaluation — Reproducibility Guide

This guide documents how to reproduce published measurements and how to report new runs without overstating what they establish.

## Evaluation inventory

| Evaluation | Dataset | Metric | Published result | Scope |
|---|---:|---|---:|---|
| Semantic retrieval | 16 labelled questions | Hit@4 | 1.000 | Correct document in top four |
| Semantic retrieval | 16 labelled questions | Page recall@4 | 1.000 | Correct document and page in top four |
| Semantic retrieval | 16 labelled questions | Hit@1 | 0.938 | Correct document ranked first |
| Semantic retrieval | 16 labelled questions | MRR | 0.958 | Reciprocal rank of expected document |
| Text-to-SQL | 10 questions | Execution accuracy | 0.700 (7/10) | Generated result compared with gold-query result |
| End-to-end RAG | 16 questions | Faithfulness | 0.689 | Ragas local-judge score |
| End-to-end RAG | 16 questions | Answer relevancy | 0.743 | Ragas local-judge score |
| End-to-end RAG | 16 questions | Context precision / recall | 0.724 / 0.700 | Ragas local-judge scores |
| End-to-end RAG | 16 questions | Route / citation accuracy | 0.812 / 0.750 | Application-level checks |
| API load test | 10 / 50 / 100 users | p50 / p95 / p99 | Root README | Fake-LLM platform-overhead run |

These are small synthetic evaluation sets. They demonstrate a repeatable engineering workflow, not statistical proof of enterprise-wide accuracy or production SLOs.

## Published environment

- Answer model: llama3.2:3b
- Embedding model: nomic-embed-text
- Ragas judge: llama3.1:8b
- Retrieval store: PostgreSQL + pgvector (HNSW)
- Ragas execution: black-box against the local API
- Retrieval sample: 16 questions
- SQL execution sample: 10 questions
- Published load test: fake LLM, one Uvicorn worker, local PostgreSQL and Redis

For each new run, record OS, CPU/GPU, RAM, Docker, Python, model tags, database/vector extension versions, commit SHA, and configuration. Do not compare runs if model, dataset, prompt, embedding, or retrieval configuration changed without noting it.

## Reproduce retrieval

Start the local services and ingest the synthetic documents using the root README quickstart.

~~~bash
# With the Compose API running:
make eval-retrieval

# Or run the evaluator in the configured Python environment:
python -m app.evaluation.retrieval --k 4 --out reports/retrieval_eval.json

# Optional thresholds:
python -m app.evaluation.retrieval --k 4 --min-hit-rate 0.85 --min-mrr 0.75
~~~

Dataset: data/eval/rag_eval.json. The evaluator reports Hit@1, Hit@K, page recall@K, MRR, and questions not ranked first. Preserve the generated JSON report.

## Reproduce text-to-SQL execution accuracy

With PostgreSQL seeded and the configured LLM reachable:

~~~bash
make eval-sql
# Or:
python -m app.evaluation.sql_eval --min-accuracy 0.0 --out reports/sql_eval.json
~~~

Dataset: data/eval/sql_eval.json. Generated queries are compared with hand-written gold-query results by normalized row values. The implementation ignores column names and row order; therefore, execution accuracy is not a complete semantic-correctness measure. Inspect generated SQL and per-question results, and separately test authorization, allowed tables/columns, and read-only execution.

The currently published result is 7/10 (70%) for llama3.2:3b. Do not present it as 90% or generalize it to other models or datasets.

## Reproduce Ragas

Start the API with the real local model:

~~~bash
make eval-ragas
~~~

Select the judge model with JUDGE=llama3.1:8b. Retain the per-question report and record both answer and judge models. Ragas scores depend on model versions and judge behavior; they are not deterministic unit-test assertions.

## Reproduce load measurements

~~~bash
make load-test
~~~

The Locust scenario is scripts/locustfile.py. The Make target runs 10, 50, and 100 users and writes CSV/HTML reports under reports/. Published fake-LLM results measure platform overhead, not real model generation speed. Run a separate Ollama-backed test for end-to-end behavior and record model, hardware, cache state, request mix, rate-limit settings, and duration.

## Required report metadata

Every published evaluation must include:
- Git commit SHA and date
- execution environment and software versions
- dataset path, sample count, and checksum
- model/provider, embedding model, and judge model
- prompt/configuration changes
- exact command and exit status
- raw JSON/CSV/HTML artifacts
- metric definitions and known limitations

Keep dated reports rather than overwriting old evidence.
