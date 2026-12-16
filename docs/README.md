# Nexus Documentation Index

## Architecture and implementation
- [Architecture](architecture.md) — request lifecycle, data model, Compose, Kubernetes, and AWS target architecture.
- [Build guide](build-guide.md) — local setup, evaluation, container, Kubernetes, observability, CI/CD, and Terraform workflow.
- [Verification log](verification.md) — checks previously executed and checks not run in that build environment.

## Evaluation and operations
- [Evaluation reproducibility](evaluation/reproducibility.md) — datasets, metric definitions, published sample results, and commands to reproduce them.
- [Failure scenarios](operations/failure-scenarios.md) — outage, provider, database, authorization, prompt-injection, and load-test matrix.
- [Demo runbook](operations/demo-runbook.md) — architecture walkthrough and local deployment demonstration.

A runbook or test plan is not evidence that a scenario has passed. Use the verification log and attach dated raw artifacts for new executions.
