# Nexus Architecture and Deployment Demonstration

A short walkthrough for technical interviews and portfolio review. The demo uses synthetic company data only.

## Before recording
- Check out the commit being demonstrated and record its SHA.
- Confirm Docker Desktop / Docker Engine is available.
- Use a local .env with non-production credentials; never show secrets.
- Confirm referenced screenshots exist in the checked-out revision.
- Choose either the deterministic fake-LLM path or real Ollama path and label it accurately.

## Three-minute walkthrough

### 0:00–0:35 — Architecture

Open docs/architecture.md and explain:
1. FastAPI authenticates and validates requests.
2. LangGraph contextualizes the question and selects RAG, SQL, or general LLM.
3. RAG retrieves page-level evidence from pgvector; SQL uses AST validation and a read-only transaction.
4. Redis provides conversation memory/cache/rate limiting.
5. Prometheus/Grafana and OpenTelemetry/Jaeger expose operational behavior.

### 0:35–1:35 — Run the application

~~~bash
cp .env.example .env
# Configure local secrets and the intended fake or Ollama provider.
docker compose up -d --build
docker compose ps
curl -fsS http://localhost:8000/api/v1/health
curl -fsS http://localhost:8000/api/v1/health/ready
~~~

Open the Streamlit UI at http://localhost:8501 and API docs at http://localhost:8000/docs.

### 1:35–2:20 — Show guarded workflows

Demonstrate:
- a policy question returning source/page citations;
- a structured-data question returning SQL route and validation metadata;
- a follow-up using the same session ID;
- a destructive request being rejected.

Use sample questions in the root README. Do not expose real employee or customer data.

### 2:20–3:00 — Show operations and evidence

Open Grafana at http://localhost:3000 and Jaeger at http://localhost:16686. Show request latency, route/guardrail metrics, and one request trace. Explain that README load-test numbers use a fake LLM and represent platform overhead; Ollama-backed latency depends on model and hardware.

## Optional Kubernetes demonstration

~~~bash
make k8s-up
kubectl -n agentic-ai get pods,svc,ingress,hpa
kubectl -n agentic-ai logs job/agentic-ai-bootstrap
~~~

Call this a local Kubernetes demonstration only if it is run and observed. It is not evidence of AWS production deployment. Terraform defaults to a mock plan and does not create cloud resources:

~~~bash
make tf-plan
~~~

## Evidence to publish
- short screen recording with commit SHA
- architecture diagram source and rendered image
- sanitized health-check output
- representative RAG and SQL trace
- evaluation JSON and Locust CSV/HTML reports
- exact deployment mode (Compose, kind, or cloud) and whether it was executed

Never publish secrets, tokens, database dumps, private documents, or unredacted logs.
