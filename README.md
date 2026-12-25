<p align="center">
  <img src="assets/banner.svg" alt="Awesome Enterprise Observability Cloud - Full-Stack APM, Distributed Tracing, OpenTelemetry, eBPF, and AIOps" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/OpenTelemetry-Native-blue?style=flat-square&logo=opentelemetry" alt="OpenTelemetry Native" />
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🔭 Awesome Enterprise Observability Cloud

**The Curated Guide to Enterprise Observability Cloud Platforms, SaaS APM, OpenTelemetry, eBPF, and Open-Source Telemetry Stacks**  
*Last updated: December 2026*

This repository tracks the top **SaaS/commercial enterprise observability platforms** and **open-source GitHub observability projects** for **Full-Stack APM**, **Distributed Tracing**, **High-Cardinality Metrics & Logs**, **Continuous eBPF Profiling**, **Real User Monitoring (RUM)**, and **AIOps Incident Response** across Kubernetes, microservices, and hybrid-cloud infrastructure.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global enterprise observability platform market is valued at **$3.1B–$3.5B** for core observability software (and **$10B–$11.7B+** when including broader APM and ITOM suites), growing at an estimated **11%–15% CAGR**. The market exhibits a **hybrid structure**: it is **concentrated at the top** among a few dominant giants (Datadog, Dynatrace, Cisco/Splunk, New Relic, and Elastic) that capture the majority of Fortune 500 spend, while remaining **highly fragmented across the broader ecosystem** due to **OpenTelemetry** standardization and specialized open-source/niche tools.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Revenue / Valuation, descending).*

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Cisco AppDynamics](https://appdynamics.com)** | Full-stack Application Performance Monitoring and business observability platform correlating code-level diagnostics, database performance, and network telemetry with business transaction KPIs. | ~$54B+ annual revenue / ~$230B+ market cap (Cisco) | $6/vCPU/mo (Infrastructure), $33/vCPU/mo (Premium APM), $50/vCPU/mo (Enterprise), billed annually | 14- to 30-day free trial of Pro/Enterprise capabilities; transitions to AppDynamics Lite free-forever tier with 24-hour retention |
| **[Splunk Observability Cloud (Cisco)](https://splunk.com)** | Enterprise real-time observability suite combining Splunk Infrastructure Monitoring, no-sample APM, Real User Monitoring, Log Observer, and Splunk Enterprise SIEM. | ~$54B+ annual revenue / ~$230B+ market cap (Cisco; Splunk acquired for $28B) | $15/host/mo (Infrastructure Monitoring, billed annually); App & Infra from $60/host/mo; End-to-End Tracing from $75/host/mo | Free forever Edition for up to 15 hosts with full platform feature access (no credit card required); 14-day trial for broader Splunk Cloud |
| **[IBM Instana](https://ibm.com)** | Automated Enterprise Observability and APM platform delivering 1-second granularity metrics, end-to-end distributed tracing without manual instrumentation, and dependency mapping. | ~$62B+ annual revenue / ~$200B+ market cap (IBM) | $23.10/MVS/mo (SaaS, Managed Virtual Server) or $0.04/MVS-hr pay-per-use; Self-Hosted from $385.20/MVS/yr | 14-day full-featured free trial (self-hosted or SaaS) plus 2-minute interactive demo sandbox |
| **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)** | OpenTelemetry-native observability and incident response platform connecting high-cardinality traces and metrics directly to ServiceNow ITOM/ITSM service maps and automated remediation. | ~$11B+ annual revenue / ~$200B+ market cap (ServiceNow) | Starts around $85/active service/mo (historical team tier; enterprise tiers quoted via Subscription Units & Active Time Series) | Free Community tier with basic telemetry & limited capacity; trial access for logs up to 1 GB/day with short-term retention |
| **[Datadog](https://datadoghq.com)** | Cloud-scale monitoring and security platform uniting infrastructure metrics, APM distributed tracing, log management, Real User Monitoring (RUM), synthetics, and Cloud SIEM across 800+ integrations. | ~$4.3B TTM revenue / ~$55B–$65B market cap | $15/host/mo (Infrastructure Pro, billed annually) or $18/host/mo on-demand; APM from $31/host/mo (requires Infra, $46/host/mo combined) | Free forever for up to 5 hosts with 1-day metric retention, basic dashboards, and 1 alert (no production APM) |
| **[BMC Helix Operations Management](https://bmc.com)** | AIOps-driven hybrid cloud monitoring and service assurance platform featuring predictive event correlation, dynamic service modeling, and automated incident resolution. | ~$2.3B+ annual revenue / ~$10B–$20B+ est. private valuation | Estimated $150–$300+/user or node/mo (enterprise contracts typically start at $250,000+/yr) | 30-day Proof of Concept (PoC) free trial available upon sales qualification (no self-service free tier) |
| **[Dynatrace Enterprise Cloud Platform](https://dynatrace.com)** | AI-powered full-stack observability and application security platform featuring OneAgent zero-config instrumentation, Grail unified data lakehouse, and Davis causal AI root-cause analysis. | $2.02B FY26 revenue / multi-billion market cap | $0.01/hr per host (Foundation & Discovery; ~$7/mo) or $0.04/hr per host (Infrastructure; ~$29/mo); Full-Stack from $0.01/GiB-hr (~$58/mo for 8 GiB host) | 15-day full-featured free trial (no credit card required); public interactive Playground environment |
| **[Elastic Cloud (Elastic Observability)](https://elastic.co)** | Unified search-powered observability platform built on Elasticsearch combining APM, log analytics, infrastructure metrics, Universal Profiling, and AI Assistant root-cause diagnostics. | $1.74B FY26 revenue / ~$9B+ market cap | $99/mo (Hosted Standard reference configuration); Serverless from ~$0.09/GB ingested for logs/traces | 14-day full-featured free trial across hosted and serverless options |
| **[Grafana Cloud](https://grafana.com)** | Composable managed observability stack uniting Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo traces, Pyroscope continuous profiling, and k6 synthetic/load testing. | ~$600M+ ARR / ~$9B private valuation (Grafana Labs) | $19/mo platform fee (Pro) + usage over allowances ($6.50 per 1,000 active series, $0.05–$0.40/GB logs/traces, $8/mo per extra user) | Free forever: 10,000 active metric series, 50 GB logs, 50 GB traces, 3 active users, and 14-day retention |
| **[New Relic](https://newrelic.com)** | All-in-one intelligent observability platform backed by NRDB telemetry database offering APM, infrastructure monitoring, browser/mobile RUM, errors inbox, and AI-assisted query exploration. | ~$1B ARR / $6.5B private valuation | $0.40/GB data ingest over 100 GB; Core users ~$49/user/mo, Full Platform users ~$99/user/mo (Standard) or ~$349/user/yr (Pro) | Free forever: 100 GB/month data ingest, 1 Full Platform user, and unlimited Basic users (no credit card required) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending).*

- **[Netdata (`netdata/netdata`)](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration open-source monitoring agent collecting thousands of per-second OS, container, eBPF, and database metrics with automated anomaly detection.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Ubiquitous open-source operational analytics and visualization platform querying 150+ telemetry backends (Prometheus, Loki, Tempo, ClickHouse, Elasticsearch) in unified dashboards.

- **[Prometheus (`prometheus/prometheus`)](https://github.com/prometheus/prometheus)** [![GitHub_Stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  Industry-standard CNCF graduated open-source systems monitoring and alerting toolkit featuring a multi-dimensional time-series data model, PromQL query language, and service discovery.

- **[Sentry (`getsentry/sentry`)](https://github.com/getsentry/sentry)** [![GitHub_Stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers)  
  Industry-standard open-source error monitoring, crash reporting, and performance tracing platform offering release health tracking, breadcrumbs, and source-map debugging.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Leading open-source, OpenTelemetry-native APM and observability platform powered by ClickHouse—serving as a unified self-hosted alternative to Datadog and New Relic for traces, metrics, logs, and exceptions.

- **[Grafana Loki (`grafana/loki`)](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus—indexing only metadata labels while storing compressed log chunks in S3/GCS/MinIO.

- **[Apache SkyWalking (`apache/skywalking`)](https://github.com/apache/skywalking)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Comprehensive open-source APM and observability analysis platform engineered for microservices, cloud-native clusters, and service meshes with auto-instrumented agents and topology maps.

- **[Jaeger (`jaegertracing/jaeger`)](https://github.com/jaegertracing/jaeger)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers)  
  CNCF graduated open-source distributed tracing backend enabling root-cause latency analysis, service dependency graphs, and OpenTelemetry-native trace ingestion.

- **[OpenObserve (`openobserve/openobserve`)](https://github.com/openobserve/openobserve)** [![GitHub_Stars](https://img.shields.io/github/stars/openobserve/openobserve?style=social&color=white)](https://github.com/openobserve/openobserve/stargazers)  
  Cloud-native, single-binary open-source observability platform written in Rust backed by Parquet and S3/local storage—delivering high-compression logs, metrics, traces, and RUM with SQL/PromQL support.

- **[Vector (`vectordotdev/vector`)](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance, end-to-end observability data pipeline written in Rust for collecting, transforming, scrubbing PII, and routing logs and metrics.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Ultra-fast, cost-effective open-source monitoring solution and time-series database drop-in compatible with Prometheus/PromQL, offering high ingestion throughput and low RAM/storage footprint.

- **[Thanos (`thanos-io/thanos`)](https://github.com/thanos-io/thanos)** [![GitHub_Stars](https://img.shields.io/github/stars/thanos-io/thanos?style=social&color=white)](https://github.com/thanos-io/thanos/stargazers)  
  CNCF incubating open-source highly available Prometheus setup with long-term S3/GCS object storage capabilities and global PromQL querying across clusters.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Open-source AIOps and alert management platform that deduplicates, correlates, and enriches alerts across Datadog, Prometheus, Sentry, and PagerDuty with automated workflows.

- **[Grafana Pyroscope (`grafana/pyroscope`)](https://github.com/grafana/pyroscope)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/pyroscope?style=social&color=white)](https://github.com/grafana/pyroscope/stargazers)  
  Open-source continuous profiling engine using eBPF and language agents to capture CPU, memory allocation, and lock contention flamegraphs in production with <1% overhead.

- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com/hyperdxio/hyperdx)** [![GitHub_Stars](https://img.shields.io/github/stars/hyperdxio/hyperdx?style=social&color=white)](https://github.com/hyperdxio/hyperdx/stargazers)  
  Developer-friendly open-source observability platform built on ClickHouse and OpenTelemetry correlating structured logs, traces, metrics, and browser session replays.

- **[Highlight.io (`highlight/highlight`)](https://github.com/highlight/highlight)** [![GitHub_Stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers)  
  Open-source full-stack monitoring platform combining session replay, error monitoring, logging, and OpenTelemetry distributed tracing.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  Super-fast, lightweight log and metrics processor and forwarder written in C, widely deployed as a DaemonSet across Kubernetes clusters.

- **[Coroot (`coroot/coroot`)](https://github.com/coroot/coroot)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Modern open-source eBPF-powered APM and observability platform automatically discovering service maps, inspecting slow SQL/Redis queries, profiling CPU/memory, and pinpointing root causes.

- **[Zabbix (`zabbix/zabbix`)](https://github.com/zabbix/zabbix)** [![GitHub_Stars](https://img.shields.io/github/stars/zabbix/zabbix?style=social&color=white)](https://github.com/zabbix/zabbix/stargazers)  
  Enterprise-grade open-source infrastructure, network, SNMP, VM, and application monitoring suite supporting distributed proxies, auto-discovery, and custom remediation actions.

- **[Pixie (`pixie-io/pixie`)](https://github.com/pixie-io/pixie)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers)  
  CNCF open-source Kubernetes observability tool using eBPF to automatically capture telemetry data without manual instrumentation or code changes.

- **[Grafana Tempo (`grafana/tempo`)](https://github.com/grafana/tempo)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/tempo?style=social&color=white)](https://github.com/grafana/tempo/stargazers)  
  High-scale, easy-to-operate open-source distributed tracing backend requiring only object storage, with native TraceQL search and Grafana integration.

- **[Grafana Mimir (`grafana/mimir`)](https://github.com/grafana/mimir)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/mimir?style=social&color=white)](https://github.com/grafana/mimir/stargazers)  
  Horizontally scalable, multi-tenant open-source time-series database providing long-term storage for Prometheus metrics.

- **[OpenTelemetry Collector Contrib (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Flagship CNCF vendor-neutral observability framework and telemetry collector standardizing the generation, processing, and export of traces, metrics, and logs across all languages and platforms.

- **[Parca (`parca-dev/parca`)](https://github.com/parca-dev/parca)** [![GitHub_Stars](https://img.shields.io/github/stars/parca-dev/parca?style=social&color=white)](https://github.com/parca-dev/parca/stargazers)  
  Open-source eBPF-based continuous profiling tool for analyzing CPU and memory usage across infrastructure and applications with minimal overhead.

- **[Cilium Hubble (`cilium/hubble`)](https://github.com/cilium/hubble)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers)  
  Distributed network, service, and security observability platform for Kubernetes built on top of Cilium and eBPF.

- **[Uptrace (`uptrace/uptrace`)](https://github.com/uptrace/uptrace)** [![GitHub_Stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Lightweight, fast open-source OpenTelemetry APM tool written in Go and backed by ClickHouse providing distributed tracing, metrics, logs, and SQL-like query filtering.

- **[OpenTelemetry Demo (`open-telemetry/opentelemetry-demo`)](https://github.com/open-telemetry/opentelemetry-demo)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-demo?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-demo/stargazers)  
  Official OpenTelemetry Astronomy Shop microservice demo showcasing real-world distributed tracing, metrics, and logging across polyglot services.

- **[Grafana Beyla (`grafana/beyla`)](https://github.com/grafana/beyla)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/beyla?style=social&color=white)](https://github.com/grafana/beyla/stargazers)  
  Zero-code open-source eBPF auto-instrumentation agent capturing HTTP/HTTPS/gRPC RED metrics and distributed trace spans directly from Linux kernels without modifying application source code.

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Observability-Cloud&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Observability-Cloud&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Observability Cloud**! If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your SRE, DevOps, and Platform Engineering teams
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

Pricing, valuations, and Stars_Counts are accurate as of December 2026 and are subject to change. Always verify current pricing and licensing directly with the respective vendors.
