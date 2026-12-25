# Awesome-Enterprise-Observability-Cloud

## Top Enterprise Observability Cloud Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Full-Stack APM, Distributed Tracing, High-Cardinality Metrics & Logs, OpenTelemetry Collectors, Continuous Profiling, eBPF Observability & AIOps Incident Response*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Observability Cloud**. These platforms and telemetry engines correlate the three pillars of observability—metrics, logs, and distributed traces—alongside continuous eBPF profiling, Real User Monitoring (RUM), synthetic checks, and AIOps root-cause analysis across hybrid clouds, Kubernetes clusters, and distributed microservices.



**Examples** include Dynatrace Enterprise Cloud Platform, Datadog, New Relic, Splunk Observability Cloud, ServiceNow Cloud Observability (Lightstep), Grafana Cloud, Elastic Cloud, IBM Instana, Cisco AppDynamics, and BMC Helix Operations Management (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack OpenTelemetry APM & observability suites (SigNoz, OpenObserve, Uptrace, HyperDX, Apache SkyWalking), high-scale time-series & log backends (Prometheus, VictoriaMetrics, Thanos, Mimir, Grafana Loki, VictoriaLogs), distributed tracing & profiling engines (Jaeger, Grafana Tempo, Pyroscope, Parca), and zero-instrumentation eBPF monitors (Beyla, Coroot, Pixie) — ideal for SREs, observability architects, DevOps engineers, and platform teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Dynatrace Enterprise Cloud Platform](https://dynatrace.com)** | AI-powered full-stack observability and application security platform featuring OneAgent zero-config instrumentation, Grail unified data lakehouse, and Davis causal AI root-cause analysis. | $0.01/hr per host (Foundation & Discovery; ~$7/mo) or $0.04/hr per host (Infrastructure; ~$29/mo); Full-Stack from $0.01/GiB-hr (~$58/mo for 8 GiB host) | 15-day full-featured free trial (no credit card required); public interactive Playground environment |
| **[Datadog](https://datadoghq.com)** | Cloud-scale monitoring and security platform uniting infrastructure metrics, APM distributed tracing, log management, Real User Monitoring (RUM), synthetics, and Cloud SIEM across 800+ integrations. | $15/host/mo (Infrastructure Pro, billed annually) or $18/host/mo on-demand; APM from $31/host/mo (requires Infra, $46/host/mo combined) | Free forever for up to 5 hosts with 1-day metric retention, basic dashboards, and 1 alert (no production APM) |
| **[New Relic](https://newrelic.com)** | All-in-one intelligent observability platform backed by NRDB telemetry database offering APM, infrastructure monitoring, browser/mobile RUM, errors inbox, and AI-assisted query exploration. | $0.40/GB data ingest over 100 GB; Core users ~$49/user/mo, Full Platform users ~$99/user/mo (Standard) or ~$349/user/yr (Pro) | Free forever: 100 GB/month data ingest, 1 Full Platform user, and unlimited Basic users (no credit card required) |
| **[Splunk Observability Cloud (Cisco)](https://splunk.com)** | Enterprise real-time observability suite combining Splunk Infrastructure Monitoring, no-sample APM, Real User Monitoring, Log Observer, and Splunk Enterprise SIEM. | $15/host/mo (Infrastructure Monitoring, billed annually); App & Infra from $60/host/mo; End-to-End Tracing from $75/host/mo | Free forever Edition for up to 15 hosts with full platform feature access (no credit card required); 14-day trial for broader Splunk Cloud |
| **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)** | OpenTelemetry-native observability and incident response platform connecting high-cardinality traces and metrics directly to ServiceNow ITOM/ITSM service maps and automated remediation. | Starts around $85/active service/mo (historical team tier; enterprise tiers quoted via Subscription Units & Active Time Series) | Free Community tier with basic telemetry & limited capacity; trial access for logs up to 1 GB/day with short-term retention |
| **[Grafana Cloud](https://grafana.com)** | Composable managed observability stack uniting Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo traces, Pyroscope continuous profiling, and k6 synthetic/load testing. | $19/mo platform fee (Pro) + usage over allowances ($6.50 per 1,000 active series, $0.05–$0.40/GB logs/traces, $8/mo per extra user) | Free forever: 10,000 active metric series, 50 GB logs, 50 GB traces, 3 active users, and 14-day retention |
| **[Elastic Cloud (Elastic Observability)](https://elastic.co)** | Unified search-powered observability platform built on Elasticsearch combining APM, log analytics, infrastructure metrics, Universal Profiling, and AI Assistant root-cause diagnostics. | $99/mo (Hosted Standard reference configuration); Serverless from ~$0.09/GB ingested for logs/traces | 14-day full-featured free trial across hosted and serverless options |
| **[IBM Instana](https://ibm.com)** | Automated Enterprise Observability and APM platform delivering 1-second granularity metrics, end-to-end distributed tracing without manual instrumentation, and dependency mapping. | $23.10/MVS/mo (SaaS, Managed Virtual Server) or $0.04/MVS-hr pay-per-use; Self-Hosted from $385.20/MVS/yr | 14-day full-featured free trial (self-hosted or SaaS) plus 2-minute interactive demo sandbox |
| **[Cisco AppDynamics](https://appdynamics.com)** | Full-stack Application Performance Monitoring and business observability platform correlating code-level diagnostics, database performance, and network telemetry with business transaction KPIs. | $6/vCPU/mo (Infrastructure), $33/vCPU/mo (Premium APM), $50/vCPU/mo (Enterprise), billed annually | 14- to 30-day free trial of Pro/Enterprise capabilities; transitions to AppDynamics Lite free-forever tier with 24-hour retention |
| **[BMC Helix Operations Management](https://bmc.com)** | AIOps-driven hybrid cloud monitoring and service assurance platform featuring predictive event correlation, dynamic service modeling, and automated incident resolution. | Estimated $150–$300+/user or node/mo (enterprise contracts typically start at $250,000+/yr) | 30-day Proof of Concept (PoC) free trial available upon sales qualification (no self-service free tier) |



## Open-Source GitHub Projects



- **[OpenTelemetry (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com)**  

  Flagship CNCF vendor-neutral observability framework and telemetry collector standardizing the generation, processing, and export of traces, metrics, and logs across all languages and platforms.



- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  

  Leading open-source, OpenTelemetry-native APM and observability platform powered by ClickHouse—serving as a unified self-hosted alternative to Datadog and New Relic for traces, metrics, logs, and exceptions.



- **[OpenObserve (`openobserve/openobserve`)](https://github.com)**  

  Cloud-native, single-binary open-source observability platform written in Rust backed by Parquet and S3/local storage—delivering high-compression logs, metrics, traces, and RUM with SQL/PromQL support.



- **[Prometheus (`prometheus/prometheus`)](https://github.com)**  

  Industry-standard CNCF graduated open-source systems monitoring and alerting toolkit featuring a multi-dimensional time-series data model, PromQL query language, and service discovery.



- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`) & VictoriaLogs](https://github.com)**  

  Ultra-fast, cost-effective open-source monitoring solution and time-series/log database drop-in compatible with Prometheus/PromQL, offering high ingestion throughput and low RAM/storage footprint.



- **[Grafana (`grafana/grafana`)](https://github.com)**  

  Ubiquitous open-source operational analytics and visualization platform querying 150+ telemetry backends (Prometheus, Loki, Tempo, ClickHouse, Elasticsearch) in unified dashboards.



- **[Grafana Loki (`grafana/loki`)](https://github.com)**  

  Horizontally scalable, multi-tenant open-source log aggregation system inspired by Prometheus—indexing only metadata labels while storing compressed log chunks in S3/GCS/MinIO.



- **[Jaeger (`jaegertracing/jaeger`) & Grafana Tempo (`grafana/tempo`)](https://github.com)**  

  CNCF graduated and high-scale open-source distributed tracing backends enabling root-cause latency analysis, service dependency graphs, and TraceQL search across microservices.



- **[Thanos (`thanos-io/thanos`) & Grafana Mimir (`grafana/mimir`)](https://github.com)**  

  CNCF and horizontally scalable open-source long-term storage engines extending Prometheus across multiple clusters with global PromQL querying and S3 object storage retention.



- **[Apache SkyWalking (`apache/skywalking`)](https://github.com)**  

  Comprehensive open-source APM and observability analysis platform engineered for microservices, cloud-native clusters, and service meshes with auto-instrumented agents and topology maps.



- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com)**  

  Developer-friendly open-source observability platform built on ClickHouse and OpenTelemetry correlating structured logs, traces, metrics, and browser session replays.



- **[Uptrace (`uptrace/uptrace`)](https://github.com)**  

  Lightweight, fast open-source OpenTelemetry APM tool written in Go and backed by ClickHouse providing distributed tracing, metrics, logs, and SQL-like query filtering.



- **[Grafana Beyla (`grafana/beyla`)](https://github.com)**  

  Zero-code open-source eBPF auto-instrumentation agent capturing HTTP/HTTPS/gRPC RED metrics and distributed trace spans directly from Linux kernels without modifying application source code.



- **[Coroot (`coroot/coroot`)](https://github.com)**  

  Modern open-source eBPF-powered APM and observability platform automatically discovering service maps, inspecting slow SQL/Redis queries, profiling CPU/memory, and pinpointing root causes.



- **[Grafana Pyroscope (`grafana/pyroscope`) & Parca (`parca-dev/parca`)](https://github.com)**  

  Leading open-source continuous profiling engines using eBPF and language agents to capture CPU, memory allocation, and lock contention flamegraphs in production with <1% overhead.



- **[Vector (`vectordotdev/vector`) & Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  

  High-throughput open-source telemetry pipelines written in Rust and C for collecting, parsing, scrubbing PII, and routing logs and metrics across edge nodes and clusters.



- **[Sentry (`getsentry/sentry`)](https://github.com)**  

  Industry-standard open-source error monitoring, crash reporting, and performance tracing platform offering release health tracking, breadcrumbs, and source-map debugging.



- **[Netdata (`netdata/netdata`)](https://github.com)**  

  Real-time, zero-configuration open-source monitoring agent collecting thousands of per-second OS, container, eBPF, and database metrics with automated anomaly detection.



- **[Zabbix (`zabbix/zabbix`)](https://github.com)**  

  Enterprise-grade open-source infrastructure, network, SNMP, VM, and application monitoring suite supporting distributed proxies, auto-discovery, and custom remediation actions.



- **[Keep (`keephq/keep`)](https://github.com)**
