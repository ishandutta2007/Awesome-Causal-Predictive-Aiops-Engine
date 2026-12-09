![Awesome Causal & Predictive AIOps Engine Banner](assets/banner.svg)

# Awesome-Causal-Predictive-Aiops-Engine

## 🧠 Top Causal & Predictive AIOps Engine Tools Ecosystem

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine?style=social)](https://github.com/ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine?style=social)](https://github.com/ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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



Every repository below is **sorted by live GitHub_Stars_Count in descending order** and features a social Stars_Badge directly linking to its stargazers page:

| Repository | GitHub_Stars | Category | Key Capabilities |
|:---|:---|:---|:---|
| **[netdata/netdata](https://github.com/netdata/netdata)** | [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers) | **Predictive & Anomaly Detection** | ⚡ Real-time, per-second infrastructure monitoring with built-in unsupervised ML anomaly detection at the edge. |
| **[prometheus/prometheus](https://github.com/prometheus/prometheus)** | [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers) | **Telemetry & Alerting** | 📈 Industry-standard time-series database and PromQL alerting engine forming the metric backbone of cloud-native AIOps. |
| **[keephq/keep](https://github.com/keephq/keep)** | [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers) | **Alert Correlation & AIOps** | 🔔 Open-source AIOps and alert management platform with deduplication, correlation, and automated incident workflows. |
| **[microsoft/dowhy](https://github.com/microsoft/dowhy)** | [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/dowhy?style=social&color=white)](https://github.com/microsoft/dowhy/stargazers) | **Causal Inference & RCA** | 🧠 Python library for causal inference and counterfactual reasoning, widely used to build causal root-cause analysis graphs. |
| **[k8sgpt-ai/k8sgpt](https://github.com/k8sgpt-ai/k8sgpt)** | [![GitHub_Stars](https://img.shields.io/github/stars/k8sgpt-ai/k8sgpt?style=social&color=white)](https://github.com/k8sgpt-ai/k8sgpt/stargazers) | **AI SRE & Kubernetes RCA** | ☸️ Scans Kubernetes clusters, diagnoses issues with AI analyzers, and surfaces actionable root-cause explanations. |
| **[open-telemetry/opentelemetry-collector](https://github.com/open-telemetry/opentelemetry-collector)** | [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) | **MELT Telemetry Pipeline** | 🔭 Vendor-neutral pipeline to receive, process, and export metrics, logs, and traces for downstream AIOps engines. |
| **[zabbix/zabbix](https://github.com/zabbix/zabbix)** | [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers) | **Predictive Monitoring** | 🖥️ Enterprise-grade open-source monitoring with built-in predictive trend forecasting and baseline anomaly triggers. |
| **[salesforce/Merlion](https://github.com/salesforce/Merlion)** | [![GitHub_Stars](https://img.shields.io/github/stars/salesforce/Merlion?style=social&color=white)](https://github.com/salesforce/Merlion/stargazers) | **Time-Series Forecasting & AD** | 🔮 End-to-end machine learning framework for univariate and multivariate time-series forecasting and anomaly detection. |
| **[HolmesGPT/holmesgpt](https://github.com/HolmesGPT/holmesgpt)** | [![GitHub_Stars](https://img.shields.io/github/stars/HolmesGPT/holmesgpt?style=social&color=white)](https://github.com/HolmesGPT/holmesgpt/stargazers) | **AI SRE & Auto-Investigation** | 🤖 Agentic AI troubleshooting assistant that investigates alerts across Prometheus, Kubernetes, logs, and traces. |
| **[robusta-dev/robusta](https://github.com/robusta-dev/robusta)** | [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers) | **Kubernetes AIOps & Remediation** | 🛠️ Kubernetes observability and automated incident response platform with Prometheus alert enrichment and auto-remediation. |
| **[alerta/alerta](https://github.com/alerta/alerta)** | [![GitHub_Stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers) | **Alert Consolidation** | 🚨 Lightweight alert aggregation and deduplication engine that unifies events from multiple monitoring tools. |
| **[linkedin/luminol](https://github.com/linkedin/luminol)** | [![GitHub_Stars](https://img.shields.io/github/stars/linkedin/luminol?style=social&color=white)](https://github.com/linkedin/luminol/stargazers) | **Anomaly Detection & Correlation** | 🔗 Lightweight Python library for time-series anomaly detection and root-cause event correlation. |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Causal-Predictive-Aiops-Engine&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Causal & Predictive AIOps Engine**! 🙏

If you find this curated directory helpful for your SRE, DevOps, or Platform Engineering workflows, please:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute your favorite tools
- 📢 **Share** it with your engineering team and community

☕ **Buy me a coffee / Sponsor:** [Support via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Whether you want to add a new **Causal AIOps**, **Predictive Anomaly Detection**, **AI SRE**, or **OpenTelemetry** tool, please open a Pull Request or check [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## ⚖️ Disclaimer

Pricing, valuation, and Stars_Counts are based on publicly available information and may change over time. Please verify commercial licensing and enterprise tiers directly with each vendor.
