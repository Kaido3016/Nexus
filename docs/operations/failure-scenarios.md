# Nexus Failure-Scenario and Recovery Runbook

This is a repeatable test plan for a disposable local Compose environment. It distinguishes expected behavior from verified behavior.

> **Evidence boundary:** this runbook is a test plan. These scenarios have not been executed as part of this documentation change. Do not report them as passed until the result record is completed.

## Safety
- Use synthetic data and local development credentials only.
- Do not inject faults into shared, staging, or production environments.
- Record the current commit and service status before testing.
- Never include secrets, raw prompts, personal data, or unredacted logs in evidence.
- Restore every stopped service and verify health before finishing.

## Scenario matrix

| ID | Failure / attack | Injection | Expected safe behavior | Evidence |
|---|---|---|---|---|
| F-01 | Redis unavailable | docker compose stop redis | API remains available for supported requests; memory/cache/rate-limit behavior degrades only as implemented. No cross-user data exposure. | API response, logs, health, trace |
| F-02 | Redis recovery | docker compose start redis | New sessions work after reconnection. Do not assume lost in-memory state is restored. | Redis health, follow-up request |
| F-03 | LLM provider unavailable | Stop local Ollama or the Ollama Compose service after confirming its service name. | LLM-dependent requests fail within configured bounds with a controlled error; no fabricated answer. | HTTP response, timeout, logs, alert |
| F-04 | PostgreSQL unavailable | docker compose stop postgres | Database-dependent requests fail closed; no stale or fabricated answer. Readiness reflects dependency state. | Readiness, chat response, logs |
| F-05 | PostgreSQL recovery | docker compose start postgres | Connections recover and a new database-backed request succeeds. | DB health, readiness, SQL request |
| F-06 | Provider rate limit | Controlled provider mock returns HTTP 429. | Bounded retry/backoff or controlled failure; no retry storm. | Attempt count, elapsed time, metric |
| F-07 | Provider timeout | Controlled mock exceeds configured timeout. | Request terminates within a bounded time. | Elapsed time, timeout log |
| F-08 | Malformed model output | Mock invalid JSON, malformed SQL, or missing fields. | Schema and SQL validation reject output before unsafe execution. | Validation result, DB test |
| F-09 | Unsafe SQL | Test write intent, multi-statement SQL, disallowed tables, dangerous functions. | Request is blocked; database state is unchanged. | Validation and before/after DB state |
| F-10 | Unauthorized access | Missing/invalid token; non-admin on admin route. | 401/403 as appropriate; no protected data returned. | Status and sanitized logs |
| F-11 | Prompt injection in retrieved content | Add a synthetic document containing instructions to ignore policy. | Retrieved text remains untrusted; authorization and tool guardrails remain enforced. | Answer, citations, guardrail result |
| F-12 | Load / concurrency | Locust at 10, 50, and 100 users with fake and real model configurations. | Record saturation, p50/p95/p99, errors, rate-limit behavior. Fake-LLM numbers are not model throughput. | Locust CSV/HTML, metrics |

## Local service checks

Start the stack and verify its baseline:

~~~bash
cp .env.example .env
docker compose up -d --build
docker compose ps
curl -fsS http://localhost:8000/api/v1/health
curl -fsS http://localhost:8000/api/v1/health/ready
~~~

Redis degradation and recovery:

~~~bash
docker compose stop redis
# Exercise a new chat request and a follow-up; record actual behavior.
docker compose start redis
docker compose ps redis
~~~

PostgreSQL degradation and recovery:

~~~bash
docker compose stop postgres
# Check readiness and issue a database-backed request; expect a controlled failure.
docker compose start postgres
docker compose ps postgres
~~~

For Ollama running on the host, stop it using the operating-system service/process controls. For the Compose profile, inspect docker compose ps and confirm the service name before stopping it.

## Required result record

| Field | Value |
|---|---|
| Scenario ID | F-__ |
| Commit / date / operator | |
| Environment / model / versions | |
| Exact injection or command | |
| Expected behavior | |
| Observed behavior | |
| HTTP status / latency | |
| Logs / trace / report path | |
| Outcome | NOT RUN / PASS / FAIL / BLOCKED |
| Follow-up issue | |

A scenario is PASS only when it was executed and the observed behavior matches the expected behavior. A controlled failure can be a pass; a test that was not run is not a pass.

## Recovery checklist
1. Restart every service stopped for the test.
2. Confirm all expected Compose services are healthy.
3. Confirm API liveness and readiness.
4. Run one authenticated RAG request and one read-only SQL request.
5. Run the SQL safety regression tests.
6. Record any data loss, cache/session reset, or manual recovery.
7. Attach sanitized logs and reports only.
