# Kasirajan Mahalingam

AI/ML architect for large enterprises in regulated, high-volume industries: financial services, insurance, travel and the public sector. I work on the decisions that sit between an AI pilot and a platform a whole organisation can rely on: what to standardise, what to build or buy, what it costs to run, and how to keep it accountable once it's live.

- **Now:** Technical Architect, Machine Learning, on enterprise GenAI and agentic platforms on Google Cloud (Vertex AI, ADK, Agent Engine, GKE) for regulated industries.
- **Before:** 10+ years in geospatial AI and GIS, across government, logistics and development-sector work.
- **Writing:** *AI Pilot to P&L*, a LinkedIn newsletter every two weeks on making enterprise AI pay for itself.

## An enterprise AI platform, one building block at a time

Each repo below is one block of the same reference platform. Together they cover the questions an organisation running many AI teams has to answer. All of them run on synthetic data and go public at their first release.

| Layer | Question it answers | Repo | First release |
|---|---|---|---|
| **Decide** | What should the platform look like, and which decisions shape it? | **enterprise-ai-reference-architecture** · capability map, architecture decision records and a target-state roadmap | Planned, Jan 2027 |
| **Govern** | Is this pilot ready for production, and who signs it off? | [**pilot-to-production-gates**](https://github.com/MKasirajan/pilot-to-production-gates) · scores a pilot against six gates and prints a one-page readiness report | **Released** 17 Dec 2026 (v0.1.0) |
| **Control** | Who can call which model, within what budget, through which route? | **llm-gateway-controls** · an offline reference gateway with attribution, budgets, routing, caching and chargeback | 27 Dec 2026 |
| **Observe** | Is our GenAI telemetry on the current OpenTelemetry standard? | **genai-semconv-migrate** · moves telemetry, Collector configs and dashboards to semantic-conventions-genai v0.1.0, building on Weaver | 12 Jan 2027 |
| **Measure** | What does one outcome really cost, and where does the money leak? | [**cost-per-resolved-case**](https://github.com/MKasirajan/cost-per-resolved-case) · the cost of one closed case with AI in the loop | **Released** 10 Dec 2026 (v0.1.0) |
| | | **genai-unit-economics** · joins OpenTelemetry GenAI traces to business outcomes and a FOCUS-shaped chargeback table | 26 Dec 2026 |

## How I approach architecture

- **Decide before you build.** Most AI cost and risk is locked in by a handful of early choices: gateway or direct model access, central or federated evaluation, who owns an agent's mistakes. I write those down as decisions with the trade-offs, not as diagrams alone.
- **Standardise the boring parts.** Identity, telemetry, cost attribution and evaluation should work the same way for every team. Where teams differ is the use case, not the plumbing.
- **Measure the outcome, not the model.** Cost per resolved case and time to detect a bad output say more about an AI system than token prices or benchmark scores.

## Toolbox

Python · Google Cloud (Vertex AI, ADK, Agent Engine, GKE, BigQuery, Pub/Sub) · OpenTelemetry · FastAPI · Pydantic · uv, ruff, mypy, pytest · geospatial ML

MSc Geo-Information Science and Earth Observation, University of Twente.
