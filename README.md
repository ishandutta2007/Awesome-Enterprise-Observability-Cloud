# Awesome-Enterprise-Observability-Cloud

# Top Enterprise Observability Cloud Ecosystem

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

- **[Dynatrace Enterprise Cloud Platform](https://dynatrace.com)**  
  AI-powered full-stack observability and application security platform featuring OneAgent zero-config instrumentation, Grail unified data lakehouse, and Davis causal AI root-cause analysis.

- **[Datadog](https://datadoghq.com)**  
  Cloud-scale monitoring and security platform uniting infrastructure metrics, APM distributed tracing, log management, Real User Monitoring (RUM), synthetics, and Cloud SIEM across 800+ integrations.

- **[New Relic](https://newrelic.com)**  
  All-in-one intelligent observability platform backed by NRDB telemetry database offering APM, infrastructure monitoring, browser/mobile RUM, errors inbox, and AI-assisted query exploration.

- **[Splunk Observability Cloud (Cisco)](https://splunk.com)**  
  Enterprise real-time observability suite combining Splunk Infrastructure Monitoring, no-sample APM, Real User Monitoring, Log Observer, and Splunk Enterprise SIEM.

- **[ServiceNow Cloud Observability (formerly Lightstep)](https://servicenow.com)**  
  OpenTelemetry-native observability and incident response platform connecting high-cardinality traces and metrics directly to ServiceNow ITOM/ITSM service maps and automated remediation.

- **[Grafana Cloud](https://grafana.com)**  
  Composable managed observability stack uniting Grafana dashboards, Prometheus/Mimir metrics, Loki logs, Tempo traces, Pyroscope continuous profiling, and k6 synthetic/load testing.

- **[Elastic Cloud (Elastic Observability)](https://elastic.co)**  
  Unified search-powered observability platform built on Elasticsearch combining APM, log analytics, infrastructure metrics, Universal Profiling, and AI Assistant root-cause diagnostics.

- **[IBM Instana](https://ibm.com)**  
  Automated Enterprise Observability and APM platform delivering 1-second granularity metrics, end-to-end distributed tracing without manual instrumentation, and dependency mapping.

- **[Cisco AppDynamics](https://appdynamics.com)**  
  Full-stack Application Performance Monitoring and business observability platform correlating code-level diagnostics, database performance, and network telemetry with business transaction KPIs.

- **[BMC Helix Operations Management](https://bmc.com)**  
  AIOps-driven hybrid cloud monitoring and service assurance platform featuring predictive event correlation, dynamic service modeling, and automated incident resolution.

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
