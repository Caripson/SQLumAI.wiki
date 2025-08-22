# SQLumAI Documentation

Welcome to SQLumAI — an AI‑powered, non‑blocking proxy for Microsoft SQL Server. Use this index to navigate all docs.

## Overview
- [Architecture](architecture): overall system components and data flow.
- [MVPs](mvp): capabilities across MVP 1–4 and configuration overview.

## Enforcement & Policy
- [Enforcement Guide](ENFORCEMENT): dry‑run vs enforce, rules model, thresholds, env gating.
- [QA Checklist](qa-checklist): release readiness and manual verification steps.
- [Test Strategy](test-strategy): coverage goals, patterns, and CI notes.

## How‑To Guides
- [Reports](howto-reports): generate daily and dry‑run reports; where artifacts are written.
- [Integration](howto-integration): running locally and via Docker, external data sources.
- [Examples](examples): small examples of inputs/outputs and typical flows.

## Metrics & Monitoring
- [Metrics Dashboard](metrics-dashboard): Prometheus endpoint and Grafana setup.
- [Dry‑Run Chart](dryrun-chart): how dry‑run summaries are visualized.

## LLM & Insights
- [LLM Providers](llm-providers): local Ollama and OpenAI‑compatible endpoints; environment variables.
- [Insights](insights): how decisions and profiles become actionable insights.

## Data & Internals
- [Dry‑Run JSON](dryrun-json): on‑disk JSONL formats for decisions and examples.
- [RPC Builder](rpc-builder): parameter encoding for SQL Server RPC calls.

## Operations
- [High Availability](ha): proxy topology and failover tips.
- [Release Process](release): versioning and publish steps.
- [Release Notes](RELEASE_NOTES): notable changes by version.

## Performance
- [Benchmarks](benchmarks): parser and RPC encoding microbenchmarks and methodology.

Tip: For quick commands, Makefile targets are documented in the repository README (setup, dev, test, fmt, lint, clean).
