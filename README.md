# Awesome-Unified-Telemetry-Agent

## Top Unified Telemetry Agent Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Single-Agent Collection, Multi-Signal Processing & Self-Hosted Pipelines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Unified Telemetry Agents**. These tools consolidate metrics, logs, traces, and profiles into a single collection layer—replacing the operational sprawl of running separate agents for each signal and each vendor with one binary, one configuration language, and one pipeline that fans out to any backend .

**Examples** include OpenTelemetry Collector, Fluent Bit, Grafana Alloy, Datadog Agent, Elastic Agent, Dynatrace OneAgent, New Relic Infrastructure Agent, Telegraf, Cribl Edge, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **overwhelmingly open-source at the collector layer**. **OpenTelemetry Collector** is the vendor-neutral standard—one binary that receives, processes, and exports traces, metrics, and logs over OTLP to any backend . **Fluent Bit** is the lightweight C-based specialist for log collection with 5–10 MB idle memory and 15 billion+ downloads . **Grafana Alloy** is the OpenTelemetry Collector distribution with native Prometheus pipelines and built-in clustering . **Telegraf** provides 300+ input plugins for metrics collection. The gap versus SaaS is **managed fleet operations and vendor-specific auto-instrumentation**—Datadog Agent and Dynatrace OneAgent bundle automatic discovery, deep code-level instrumentation, and managed backends that open-source collectors require you to assemble .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Agent](https://docs.datadoghq.com/agent/)**  
  **Unified host agent for metrics, traces, and logs**—deployed via Helm, Operator, DaemonSet, or one-step Docker install. **Agent 5** is legacy; **Agent 6/7** are current . **Capabilities**: collects host metrics, APM traces, logs, live processes, and network performance; integrates with 850+ services. **Best for**: Datadog customers wanting deep automatic instrumentation and a managed backend—accepting that the proprietary agent is one more daemon per host .

- **[Elastic Agent](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)**  
  **Single, unified agent for logs, metrics, and security data**—installed once per host, managed centrally via Fleet in Kibana . **Restrictions**: only one Elastic Agent per host (containerized agents with distinct volume mounts are exempt); requires writable filesystem and superuser permissions . **Flavors**: **Basic** (default) includes core components; **Servers** flavor (9.0+) adds full pre-9.x functionality—for full capability in 9.0+, install the servers flavor . **Integrations**: powered by Elastic Agent for Nginx, Google Pub/Sub, and more . **Best for**: Elastic-centric organizations wanting a single agent managed through Fleet—accepting the one-agent-per-host restriction and flavor selection requirement .

- **[Dynatrace OneAgent](https://docs.dynatrace.com/docs/ingest-from/dynatrace-oneagent)**  
  **Full-stack auto-instrumentation agent**—one agent per host, automatically discovers processes, instruments code, and collects metrics, traces, and logs . **OneAgent 1.351** adds Micronaut 5.x HTTP client instrumentation (Graal, JDK 25+), JMS 2.0/3.0 for z/OS Java, Python 3.15 support, Azure Linux 3/4, and SUSE Linux Enterprise Server 16 on s390 . **Deployment**: bare metal, containers, Kubernetes; Docker container requires privileged mode . **Best for**: enterprises wanting deep code-level instrumentation with automatic discovery—accepting proprietary agent and Dynatrace backend dependency .

- **[New Relic Infrastructure Agent](https://docs.newrelic.com/docs/infrastructure/install-infrastructure-agent/)**  
  **Host metrics agent for New Relic**—supports Linux x86_64, Windows x86_64, ARM64 (AWS Graviton 2), macOS x86_64 and Apple silicon . **v1.73.0** adds least-privileged service account support on Windows, upgrade preservation of service accounts, and MSI rollback safety . **Best for**: New Relic customers wanting host-level metrics with the option to run under least-privileged accounts—accepting that it collects infrastructure metrics, not full APM traces.

- **[Sumo Logic Collector](https://docs.sumologic.com/)**  
  **Installed collector for Sumo Logic**—configured via `collector.properties` for internal processes, log ingestion, and forwarding . **Parameters**: `collector.pipeline.maxMessageCount` (default 1000), `collector.pipeline.maxMessagesSize` (default 1 MB), multiline detection up to 512 KB . **Best for**: Sumo Logic customers wanting on-premises log collection with configurable internal pipeline settings.

## Open-Source GitHub Projects

- **[OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib)**  
  **Vendor-neutral telemetry pipeline**—receives traces, metrics, and logs over OTLP (gRPC 4317, HTTP 4318), processes them (sampling, batching, PII redaction, Kubernetes metadata enrichment), and exports to any backend: Datadog, New Relic, Splunk, Honeycomb, Grafana Cloud, Tempo, Mimir, Loki, ClickHouse, S3 . **Contrib repository**: **5,124 GitHub stars**, 4,009 forks, Apache 2.0 . **Component support levels**: Stable, Beta, Alpha, Development—a component can be Stable for traces but Alpha for metrics . **Custom distributions**: use the OpenTelemetry Collector Builder to include only the components you need . **Best for**: teams wanting a universal pipeline that fans out to any combination of backends—accepting that you manage the collector configuration and deployment yourself .

- **[Fluent Bit](https://github.com/fluent/fluent-bit)**  
  **High-performance telemetry agent for logs, metrics, and traces**—written in C, designed for embedded and containerized environments . **Resource footprint**: **5–10 MB memory at idle**, processes thousands of log records per second with minimal CPU . **Scale**: deployed **over 10 million times daily**, surpassed **15 billion downloads**; CNCF graduated project under the Fluentd umbrella . **Plugins**: 70+ built-in for Inputs, Filters, and Outputs; SQL stream processing; built-in TLS/SSL; Prometheus and OpenTelemetry compatible . **Configuration**: INI-style (YAML production-ready in 2.0, standard in 3.2) . **Best for**: Kubernetes and resource-constrained environments needing lightweight log collection—accepting that metrics and traces support is more basic than OpenTelemetry Collector .

- **[Grafana Alloy](https://github.com/grafana/alloy)**  
  **OpenTelemetry Collector distribution with native Prometheus pipelines**—one collector for metrics (Prometheus and OTel), logs (Loki and OTel), traces, and profiles . **Components**: 50+ OTel components including community-maintained Datadog Exporter and Splunk HEC exporter . **Native pipelines**: run Alloy with OTel config and components, or with Prometheus pipeline, or convert between signal types . **Enterprise features**: native clustering for production scale, built-in Vault support . **Migration**: use existing OTel Collector YAML without modification; add any upstream OTel component not bundled by default . **Adoption**: 500 organizations within two weeks of launch; surpassed Grafana Agent adoption four months later . **Best for**: Grafana-centric teams wanting one collector for Prometheus and OTel signals—accepting that some upstream OTel components are not bundled by default .

- **[Telegraf](https://github.com/influxdata/telegraf)**  
  **Metrics collection agent with 300+ input plugins**—single static binary, easy installation via binary downloads, Homebrew, Linux packages, Docker, or build from source . **Input plugins**: OS metrics, databases, message queues, network services, IoT sensors; polling and service inputs (Kafka, MQTT, webhooks) . **No plugin for your source?** Use `exec`/`execd` to run any program, `file`/`tail` to read files, or `http`/`http_listener_v2` to poll or listen . **Best for**: metrics-first collection with broad plugin coverage—accepting that traces and logs support is not its primary focus.

- **[Cribl Edge](https://cribl.io/edge/)**  
  **Lightweight edge agent for Cribl Stream**—runs on edge nodes, collects and routes data to Cribl Stream or other destinations . **Sources**: Windows Event Forwarder, TCP (raw), and more . **Best for**: organizations already on Cribl Stream wanting edge collection with centralized routing—accepting Cribl's commercial platform dependency .

### Additional Strong Open-Source Options

- **OpenTelemetry Collector Core** — The core distribution with essential components (OTLP, Jaeger, Prometheus, batch, memory_limiter) for minimal deployments . **Best for**: teams wanting a smaller collector footprint with only core components.
- **Vector** — Rust-based observability pipeline with VRL transforms—high-performance alternative to OpenTelemetry Collector for log and metric routing. **Best for**: teams wanting programmable transforms with a Rust-based pipeline.
- **Fluentd** — Ruby-based log collector (CNCF graduated)—predecessor to Fluent Bit with larger plugin ecosystem (1,000+). **Best for**: legacy log pipelines needing Ruby ecosystem plugins.

**Frameworks for building custom systems**: For **a universal pipeline that fans out to any backend**, **OpenTelemetry Collector** is the vendor-neutral standard—one binary, OTLP ingest, and exporters to Datadog, New Relic, Splunk, Grafana Cloud, ClickHouse, S3 . For **lightweight log collection on resource-constrained nodes**, **Fluent Bit** delivers 5–10 MB idle memory and 15 billion+ downloads . For **Grafana-centric teams needing Prometheus and OTel in one collector**, **Grafana Alloy** provides native pipelines for both . For **metrics-first collection with 300+ input plugins**, **Telegraf** covers OS, databases, queues, and IoT . **No open-source project matches Datadog Agent's or Dynatrace OneAgent's automatic code-level instrumentation and managed backend**—open-source collectors require you to configure instrumentation and operate the backend .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **OpenTelemetry Collector vs. Fluent Bit are complementary, not competing**: Fluent Bit is the **lightweight specialist for log collection** (5–10 MB idle memory, C-based, 15B+ downloads) . OpenTelemetry Collector is the **generalist for all telemetry types** (30–50 MB minimal, 100–300 MB under load) . Running them together—Fluent Bit at the edge, OTel Collector centrally—often gives the best results .
- **Elastic Agent has a one-agent-per-host restriction**: Only one Elastic Agent per host (containerized agents with distinct volume mounts are exempt) . In 9.0+, full pre-9.x functionality requires the **servers flavor**—the basic flavor includes only core components .
- **Dynatrace OneAgent Docker deployment requires privileged mode**: The container must run with `--privileged` and specific capabilities (`SYS_ADMIN`, `SYS_PTRACE`, `NET_ADMIN`, etc.)—and installation within the container is not supported .
- **New Relic Infrastructure Agent does not collect APM traces**: It collects **host metrics**—for APM traces, you need a separate language-specific agent or OpenTelemetry instrumentation . The v1.73.0 release adds least-privileged service account support on Windows—a security improvement for enterprise deployments .
- **Cribl Edge is tied to Cribl Stream**: It is a **commercial product** that routes data to Cribl Stream—not a standalone open-source collector. The sources (Windows Event Forwarder, TCP raw) require Cribl Stream for full pipeline processing .

---

**Made for platform engineers, SREs, and observability architects evaluating unified telemetry collection and pipeline infrastructure.**  
Let's make agent choices more open, signal-aware, and honestly scoped.
