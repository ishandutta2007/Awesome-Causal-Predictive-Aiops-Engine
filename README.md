# Awesome-Causal-Predictive-Aiops-Engine

# Top Causal & Predictive AIOps Engine Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Causal & Predictive AIOps Engine

> 🌟 A curated directory of leading enterprise Causal AIOps engines, AI Site Reliability Engineers (AI SRE), predictive anomaly detection platforms, and open-source root-cause analysis (RCA), alert correlation, and autonomous remediation frameworks.

---

## 📌 Overview

As cloud-native microservices, distributed Kubernetes clusters, and AI workloads scale in complexity, reactive threshold alerting has collapsed under alert fatigue. Modern **Causal & Predictive AIOps Engines** combine topology-aware causal inference, time-series forecasting, and autonomous AI SRE agents to pinpoint root causes before customer-facing outages occur.

This repository tracks the modern causal and predictive AIOps stack across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Enterprise observability and AIOps platforms (e.g., Dynatrace Davis AI, Datadog Watchdog, New Relic AI, BigPanda, Moogsoft, Splunk AI, PagerDuty AIOps, Resolve, Traversal, Shoreline.io).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted alert correlation engines, causal inference & graph RCA libraries, predictive time-series anomaly detectors, OpenTelemetry pipelines, and automated runbook remediation engines.

---

## 📑 Table of Contents

- [💡 Core Causal & Predictive AIOps Concepts](#-core-causal--predictive-aiops-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Causal & Predictive AIOps Concepts

| Paradigm | Full Form / Mechanism | Primary Focus |
|:---|:---|:---|
| **Causal AIOps & RCA** | Topology & Causal Graph Root Cause Analysis | 🧠 Distinguishing true upstream failure sources from downstream cascading symptom alerts using dependency graphs and causal ML. |
| **Predictive AIOps** | Multivariate Time-Series & Log Forecasting | 🔮 Detecting subtle metric drift, seasonal anomalies, and resource exhaustion hours before SLA breaches occur. |
| **AI SRE & Auto-Remediation** | Agentic Investigation & Governed Runbooks | 🤖 Executing autonomous hypothesis testing across telemetry (`MELT`) and triggering safe, auditable self-healing workflows. |

---

## 📊 Sector Overview & Market Dynamics

> The global AIOps platform market stands at approximately **$2.2 billion–$2.8 billion** in 2026 and is projected to exceed **$16.1 billion by 2035** (expanding at a **20.4%–23.5% CAGR**), with the emerging **Agentic AIOps / AI SRE** segment accelerating at over **41% CAGR**. Full-stack observability giants (**Dynatrace**, **Datadog**, **Cisco/Splunk**, **New Relic**) hold dominant enterprise share via built-in causal engines, while specialized AI SRE challengers (**Traversal**, **BigPanda**, **Resolve**) and open-source stacks (**Keep**, **Robusta**, **Netdata**, **DoWhy**, **Prometheus**) empower engineering teams to build sovereign, vendor-neutral AIOps pipelines.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Causal & Predictive AIOps engines and AI SRE platforms. Companies are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Telemetry & Ecosystem Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Datadog Watchdog](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Algorithmic root-cause analysis, proactive log/metric anomaly detection, and deployment impact correlation. | Full-stack APM, Infrastructure, Logs, OpenTelemetry, 750+ integrations | **Included in APM / Pro+** (APM starts at **$31/host/mo** billed annually) | **Permanent Free Tier** (up to 5 hosts, 1-day metric retention) + **14-day full-feature free trial** |
| **[Splunk IT Service Intelligence (ITSI)](https://splunk.com)** | **~$28B Acquisition Scale** (Acquired by Cisco) | 📊 Predictive health scoring, ML-powered event analytics, and noise reduction across hybrid enterprise IT. | Splunk Observability, OpenTelemetry, ServiceNow, AWS/Azure/GCP | **Quote-based** (Starts ~$75–$150+/GB/day or host/entity licensing) | **No permanent free tier**; **14-day free trial** of Splunk Cloud & Observability Suite |
| **[Dynatrace Davis AI](https://dynatrace.com)** | **~$16B+ Market Cap** (NYSE: DT) | 🧠 Deterministic causal AI engine paired with predictive ML and generative Davis CoPilot over Smartscape topology. | Auto-instrumented OneAgent, OpenTelemetry, Kubernetes, AWS/Azure/GCP | **Usage-based (DPS)** (Full-stack monitoring starts at **~$0.08/hour per 8 GiB host**) | **No permanent free tier**; **15-day full-stack free trial** with Davis AI enabled |
| **[New Relic AI](https://newrelic.com)** | **~$6.5B Valuation** (Acquired by Francisco Partners & TPG) | 🔭 Predictive alerting, applied intelligence correlation, and natural-language root cause diagnostics across MELT data. | OpenTelemetry, Pixie (eBPF), Kubernetes, 700+ quickstart integrations | **Consumption-based** (**$0.30–$0.50/GB** ingested + **$49–$349+/mo** per Core/Full user) | **Permanent Free Tier**: 100 GB/month free data ingest + 1 Full Platform user forever |
| **[PagerDuty AIOps](https://pagerduty.com)** | **~$1.8B+ Market Cap** (NYSE: PD) | 🚨 Machine-learning alert grouping, probable origin identification, and event orchestration for real-time incident response. | Datadog, New Relic, Dynatrace, Prometheus, Slack, ServiceNow | **Add-on SKU** (Base plans from **$21/user/mo**; AIOps priced by monthly event volume) | **Permanent Free Tier** (up to 5 users for basic alerting) + **14-day free trial** |
| **[BigPanda](https://bigpanda.io)** | **$1.2B Valuation** ($190M+ raised, Series D unicorn) | 🐼 Open-box ML event correlation, topology-based root cause changes, and generative AI incident summaries. | Splunk, SolarWinds, Datadog, SCOM, Nagios, ServiceNow, Jira | **Quote-based** (Enterprise annual subscription starting ~$30,000–$60,000+/yr) | **No permanent free tier**; tailored enterprise sandbox & proof-of-concept |
| **[Traversal](https://www.traversal.com)** | **$1B Valuation** ($173M raised, Series B unicorn) | 🔬 Frontier AI SRE platform featuring a Production World Model and parallel Causal Search Engine for autonomous RCA. | OpenTelemetry, Datadog, Grafana, Kubernetes, GitHub, Slack | **Quote-based** (Enterprise AI SRE annual contracts) | **No permanent free tier**; guided enterprise POC on historical & live incidents |
| **[Moogsoft (Dell AIOps)](https://moogsoft.com)** | **~$100M+ Acquisition Scale** (Acquired by Dell Technologies) | 🌊 Entropy-based alert noise reduction, temporal/topological clustering, and early anomaly detection. | OpenTelemetry, Prometheus, AWS CloudWatch, ServiceNow, Slack | **Quote-based** (Integrated into Dell APEX / CloudIQ enterprise subscriptions) | **No permanent free tier**; interactive demo & enterprise trial upon request |
| **[Shoreline.io (NVIDIA)](https://shoreline.io)** | **~$100M Acquisition Scale** (Acquired by NVIDIA) | ⚡ Distributed fleet debugging and automated runbook remediation engine turning incident diagnostics into self-healing code. | AWS, Azure, GCP, Kubernetes, Linux fleets, PagerDuty, Datadog | **Quote-based** (Enterprise fleet/node licensing under NVIDIA AI Enterprise) | **No permanent free tier**; enterprise architectural demo upon inquiry |
| **[Resolve Systems](https://resolve.io)** | **~$50M+ Funding Scale** (Insight Partners backed) | ⚙️ Cross-domain AIOps correlation and event-driven IT process automation with thousands of pre-built remediation runbooks. | ServiceNow, SolarWinds, Dynatrace, VMware, Cisco, AWS/Azure | **Quote-based** (Enterprise annual subscription by node/automation volume) | **No permanent free tier**; customized enterprise ROI & sandbox walkthrough |

---

## 🛠️ Open-Source GitHub Projects

An exhaustive directory of open-source AIOps engines, causal inference frameworks, time-series anomaly detectors, OpenTelemetry collectors, and autonomous incident remediation tools.

### 🌟 Top Open-Source Repositories (Ranked by Stars)

Every repository below is **sorted by live GitHub Stars_Count in descending order** and features a social Stars_Badge directly linking to its stargazers page:
