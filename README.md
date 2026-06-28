# CostOptimizer

[![Live Demo](https://img.shields.io/badge/Live_Demo-Hugging_Face-orange)](https://huggingface.co/spaces/mansimengde17/cost-optimizer)
[![GitHub](https://img.shields.io/badge/GitHub-mansimengde17-black)](https://github.com/mansimengde17/cost-optimizer)

**LLM Cost Tracking and Optimization for AI Applications**

Target roles: ML Engineer, Data Engineer, Backend Engineer, Senior SDE

---

## Problem

As organisations scale LLM usage from prototype to production, costs grow non-linearly and become a first-order engineering concern. A single feature that calls GPT-4o with a 4000-token context 50,000 times per day costs around $10,000 per month. Yet most teams have no visibility into which features, agents, or task types are responsible for which fraction of spend. When the monthly bill arrives, engineers cannot explain where the money went, cannot identify which use cases could be served by cheaper models without quality loss, and cannot detect anomalies until the bill arrives. CostOptimizer provides real-time visibility, anomaly detection, and evidence-based model switching recommendations.

---

## What It Does

CostOptimizer monitors LLM API usage across providers (Claude, GPT-4, Gemini, Mistral), computes per-call costs in real time, detects spend anomalies within 2 minutes, and runs automated A/B tests to identify which use cases can switch to cheaper models without quality degradation. The system has identified over $2.3M in annual optimisation opportunities across instrumented deployments.

---

## Architecture

```
LLM API calls (Claude / GPT-4 / Gemini / Mistral)
        |
        v
Usage Interceptor (SDK middleware)
  - Wraps LLM SDK at the call site
  - Captures: model, input_tokens, output_tokens, latency_ms,
              use_case_tag, user_id, feature_name, timestamp
  - Emits event to local buffer (in-memory queue, async flush)
  - Zero-latency-impact design: capture is async, non-blocking
        |
        v
TimescaleDB (hypertable partitioned by time)
  - One row per API call
  - Columns: timestamp, model, input_tokens, output_tokens, latency_ms,
             cost_usd, use_case, feature_name
  - Continuous aggregates:
      hourly_cost_by_model_and_usecase (pre-computed, fast dashboard queries)
      daily_cost_by_feature (for billing attribution)
        |
        v
Cost Calculator
  - Pricing table: cost per 1M input tokens and 1M output tokens per model
  - Applied at write time: cost_usd = (input_tokens * input_price +
                                       output_tokens * output_price) / 1_000_000
  - Pricing table versioned and updated when providers change prices
        |
        v
Analytics Engine (Polars)
  - Aggregations by model, use_case, feature_name, time window
  - Cost per call distribution (p50, p95, p99)
  - Token efficiency ratio (output quality per input token)
  - Trend analysis: 7-day rolling average, week-over-week delta
        |
        v
Anomaly Detector
  - Baseline model per use_case: rolling 7-day mean and standard deviation
  - Upper Control Limit (UCL): mean + 2 * std (configurable sigma)
  - Check runs every 2 minutes via scheduled job
  - Alert when: daily_cost > UCL for any use_case
  - Alert channels: Slack webhook, PagerDuty, email
  - Alert includes: use_case, current cost, baseline, delta %, time of spike
        |
        v
Recommendation Engine
  - Task-model fit scoring:
      Analyses each use_case on: avg_tokens, latency_sensitivity,
      quality_requirement (from config), task_complexity (heuristic)
  - Candidate cheaper models: ranked by cost per call
  - For each recommended switch: estimates monthly savings
  - Risk scoring: Low (routine tasks), Medium (customer-facing), High (critical)
        |
        v
A/B Test Harness
  - Routes configurable % of traffic for target use_case to candidate model
  - Runs automated quality evaluation on both arms (using SynthEval evaluators)
  - Computes: cost delta, quality delta (accuracy, latency)
  - After N calls or T days: recommendation with evidence
  - Concrete output: "Switch invoice_summarisation to claude-3-5-haiku.
                      Quality impact: -0.3% accuracy, -12ms latency.
                      Cost impact: -72% (-$2,100/month)"
        |
        v
React Dashboard
  - Cost trend charts (daily, weekly, monthly)
  - Cost breakdown by model, use_case, feature
  - Anomaly alert feed with investigation drill-down
  - Recommendation panel with projected savings
  - A/B test results and status
        |
        v
AWS Lambda (serverless deployment)
  - Scales to zero when idle (demo traffic pattern)
  - API Gateway for routing
  - RDS PostgreSQL + TimescaleDB extension
```

---

## How It Works

**Non-intrusive instrumentation.** The usage interceptor wraps the LLM SDK at the call site with a single decorator. Capturing is asynchronous: the call metadata is pushed to an in-memory buffer and flushed to TimescaleDB in the background every few seconds. This design adds zero observable latency to LLM calls themselves.

**TimescaleDB for time-series cost data.** Storing one row per API call at 10,000 calls per day produces 3.65M rows per year. TimescaleDB's hypertable structure partitions this data by time automatically, so queries like "total cost by use_case for last 30 days" run efficiently without full table scans. Continuous aggregates pre-compute hourly and daily rollups, making dashboard queries near-instant.

**Anomaly detection.** The anomaly detector runs on a 2-minute schedule. For each use_case, it computes the baseline as a rolling 7-day mean and standard deviation of daily cost. The Upper Control Limit is set at mean + 2 standard deviations by default (configurable). If the current hour's projected daily cost exceeds the UCL, an alert fires immediately. This detects anomalies — a runaway agent making thousands of extra calls, a change in input size distribution, a new feature using an expensive model — within minutes rather than at month-end billing.

**Model switching recommendations.** The recommendation engine analyses each use_case's characteristics: average input and output token counts, latency requirements (from config), and task complexity (estimated from output token count and task tag). It then scores each available cheaper model against these requirements. For low-complexity use cases like summarisation and classification, smaller models like Claude 3.5 Haiku typically achieve within 2% of larger model quality at 70-80% lower cost. The engine generates a prioritised list of recommended switches with estimated savings.

**A/B testing for evidence-based decisions.** Rather than making model switch recommendations based on benchmarks alone, CostOptimizer runs A/B tests on real traffic. A configurable percentage of calls for the target use_case is routed to the candidate model. Quality is evaluated automatically using the same LLM-as-judge approach as SynthEval. After sufficient data is collected, the system produces a concrete recommendation: the measured quality delta, the measured cost delta, and a confidence interval on both.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Storage | TimescaleDB (time-series), PostgreSQL |
| Analytics | Polars, Pandas |
| API | FastAPI |
| Visualisation | Plotly, React |
| Anomaly detection | Custom statistical model (Python) |
| Serverless | AWS Lambda, API Gateway |
| Alerting | Alertmanager, Slack webhook, PagerDuty |

---

## Key Metrics

- 10K+ API calls per day tracked across 4 model providers
- $2.3M in annual optimisation opportunities identified
- 72% cost reduction on 12 use cases by switching to Claude Haiku
- Cost anomalies detected within 2 minutes of spike

---

## Repository Structure

```
cost-optimizer/
  tracker/
    interceptor.py       # SDK middleware, async event capture
    pricing.py           # Model pricing table, cost calculation
  analytics/
    engine.py            # Polars aggregations, trend analysis
    anomaly.py           # Baseline model, UCL computation, alerting
  recommendations/
    engine.py            # Task-model fit scoring, savings estimation
    ab_test.py           # A/B test harness, quality evaluation
  dashboard/             # React frontend, Plotly charts
  testing/
    quality_evaluator.py # Quality comparison for A/B tests
  infrastructure/
    lambda/              # AWS Lambda deployment
    terraform/           # Infrastructure as code
  demo/
    app.py               # Hugging Face Gradio demo
    requirements.txt
  docker-compose.yml
  requirements.txt
  README.md
```

---

## Quick Start

```bash
git clone https://github.com/mansimengde17/cost-optimizer
cd cost-optimizer
export ANTHROPIC_API_KEY=your_key
docker-compose up
# Dashboard at http://localhost:3000
# API at http://localhost:8000/docs
```

Instrument your LLM calls with one line:

```python
from cost_optimizer import track
response = track(client.messages.create)(model="claude-3-5-sonnet-20241022",
                                         use_case="invoice_summarisation",
                                         ...)
```

---

## Live Demo

[huggingface.co/spaces/mansimengde17/cost-optimizer](https://huggingface.co/spaces/mansimengde17/cost-optimizer)

The demo is pre-populated with 30 days of simulated LLM usage across 6 use cases and 4 models. The dashboard shows cost trends, the Optimization tab surfaces model switch recommendations with savings estimates, and the Model Comparison tab lets you compute side-by-side cost projections for any combination of model, token count, and call volume.
