![Awesome Unified Telemetry Agent Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome Unified Telemetry Agent

## Top Unified Telemetry Agents & Observability Pipelines

**Curated List of SaaS Platforms & Open-Source GitHub Projects for Metrics, Logs, Traces, and Profiles**  
*Focused on Single-Agent Collection, OpenTelemetry Pipelines, Multi-Signal Processing & Self-Hosted Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS observability platforms** and **open-source telemetry projects** for **Unified Telemetry Agents**. These tools consolidate metrics, logs, traces, and continuous profiles into a single collection layer—replacing the operational sprawl of running separate agents for each signal and vendor with one binary, one configuration language, and one observability pipeline that fans out to any backend.

**Examples** include OpenTelemetry Collector, Fluent Bit, Grafana Alloy, Datadog Agent, Elastic Agent, Dynatrace OneAgent, New Relic Infrastructure Agent, Telegraf, Cribl Edge, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **overwhelmingly open-source at the collector layer**. **OpenTelemetry Collector** is the vendor-neutral standard—one binary that receives, processes, and exports traces, metrics, and logs over OTLP to any backend . **Fluent Bit** is the lightweight C-based specialist for log collection with 5–10 MB idle memory and 15 billion+ downloads . **Grafana Alloy** is the OpenTelemetry Collector distribution with native Prometheus pipelines and built-in clustering . **Telegraf** provides 300+ input plugins for metrics collection. The gap versus SaaS is **managed fleet operations and vendor-specific auto-instrumentation**—Datadog Agent and Dynatrace OneAgent bundle automatic discovery, deep code-level instrumentation, and managed backends that open-source collectors require you to assemble .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global observability and telemetry pipeline market is estimated at **$25B–$30B+** annually, driven by cloud-native infrastructure, microservices, and AI-assisted operations. The SaaS backend layer is **moderately fragmented**—led by major incumbents like Datadog, Dynatrace, and Elastic—while the **collector layer is rapidly consolidating around open-source standards** such as OpenTelemetry and Fluent Bit to avoid vendor lock-in.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Best For | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Datadog Agent](https://docs.datadoghq.com/agent/)** | Unified host agent for metrics, traces, and logs—deployed via Helm, Operator, DaemonSet, or Docker; integrates with 850+ services. | Datadog customers wanting deep automatic instrumentation and a managed backend. | Starts at $15/host/mo (Infrastructure Pro, annual) | Up to 5 hosts, 1-day metric retention (no APM/logs) | $70B+ market cap ($4.28B TTM rev) |
| **[Dynatrace OneAgent](https://docs.dynatrace.com/docs/ingest-from/dynatrace-oneagent)** | Full-stack auto-instrumentation agent—automatically discovers processes, instruments code, and collects metrics, traces, and logs. | Enterprises wanting deep code-level instrumentation with automatic discovery. | Starts at $0.01/hr per host (~$7/mo Foundation & Discovery; $0.04/hr Infra) | 15-day free trial, no credit card required | $15B+ market cap ($2.18B TTM rev) |
| **[Elastic Agent](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html)** | Single, unified agent for logs, metrics, and security data—installed once per host and managed centrally via Fleet in Kibana. | Elastic-centric organizations wanting a single agent managed through Fleet. | Starts at $99/mo (Elastic Cloud Hosted Standard; Serverless ~$24–$27/mo) | 14-day free trial (8GB RAM, 240GB storage); Self-Managed Basic tier free forever | $8.2B+ market cap ($1.87B TTM rev) |
| **[New Relic Infrastructure Agent](https://docs.newrelic.com/docs/infrastructure/install-infrastructure-agent/)** | Host metrics agent for New Relic—supports Linux, Windows, ARM64, and macOS with least-privileged service account support. | New Relic customers wanting host-level metrics with least-privileged accounts. | Starts at $0.40/GB ingested beyond 100 GB (plus user seat fees) | 100 GB/mo data ingest, 1 Full Platform user, unlimited Basic users | $6.5B buyout valuation (~$1B est. rev) |
| **[Sumo Logic Collector](https://docs.sumologic.com/)** | Installed collector for Sumo Logic—configured via `collector.properties` for internal processes, log ingestion, and forwarding. | Sumo Logic customers wanting on-premises log collection with configurable pipelines. | Starts at $0.15/credit (Essentials plan) | 20 daily credits, 7-day retention, up to 3 users (30-day trial available) | $1.7B buyout valuation (~$350M est. rev) |

## 🛠️ Open-Source GitHub Projects

- **[Netdata](https://github.com/netdata/netdata)** [![GitHub_Stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  **Real-time infrastructure and application monitoring agent**—zero-configuration per-second metrics, logs, and eBPF-based system insights with an embedded web UI. **Best for**: teams wanting instant, high-granularity host and container telemetry with minimal setup.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  **High-performance observability data pipeline written in Rust**—collects, transforms (via Vector Remap Language / VRL), and routes logs and metrics to dozens of destinations. **Best for**: teams wanting programmable, memory-safe transforms and high-throughput log/metric routing.

- **[Telegraf](https://github.com/influxdata/telegraf)** [![GitHub_Stars](https://img.shields.io/github/stars/influxdata/telegraf?style=social&color=white)](https://github.com/influxdata/telegraf/stargazers)  
  **Metrics collection agent with 300+ input plugins**—single static binary, easy installation via binary downloads, Homebrew, Linux packages, Docker, or build from source. **Input plugins**: OS metrics, databases, message queues, network services, IoT sensors; polling and service inputs (Kafka, MQTT, webhooks). **No plugin for your source?** Use `exec`/`execd` to run any program, `file`/`tail` to read files, or `http`/`http_listener_v2` to poll or listen. **Best for**: metrics-first collection with broad plugin coverage—accepting that traces and logs support is not its primary focus.

- **[Fluentd](https://github.com/fluent/fluentd)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluentd?style=social&color=white)](https://github.com/fluent/fluentd/stargazers)  
  **Unified logging layer (CNCF graduated)**—Ruby-based log collector and forwarder with a massive ecosystem of 1,000+ community plugins. **Best for**: legacy or complex log pipelines needing broad Ruby plugin compatibility.

- **[Fluent Bit](https://github.com/fluent/fluent-bit)** [![GitHub_Stars](https://img.shields.io/github/stars/fluent/fluent-bit?style=social&color=white)](https://github.com/fluent/fluent-bit/stargazers)  
  **High-performance telemetry agent for logs, metrics, and traces**—written in C, designed for embedded and containerized environments. **Resource footprint**: **5–10 MB memory at idle**, processes thousands of log records per second with minimal CPU. **Scale**: deployed **over 10 million times daily**, surpassed **15 billion downloads**; CNCF graduated project under the Fluentd umbrella. **Plugins**: 70+ built-in for Inputs, Filters, and Outputs; SQL stream processing; built-in TLS/SSL; Prometheus and OpenTelemetry compatible. **Best for**: Kubernetes and resource-constrained environments needing lightweight log collection—accepting that metrics and traces support is more basic than OpenTelemetry Collector.

- **[OpenTelemetry Collector Core](https://github.com/open-telemetry/opentelemetry-collector)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers)  
  **Core vendor-neutral telemetry collector**—the minimal distribution with essential components (OTLP, Jaeger, Prometheus, batch, memory_limiter) for lightweight deployments. **Best for**: teams wanting a smaller collector footprint with only core OTel components.

- **[OpenTelemetry Collector Contrib](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  **Vendor-neutral telemetry pipeline**—receives traces, metrics, and logs over OTLP (gRPC 4317, HTTP 4318), processes them (sampling, batching, PII redaction, Kubernetes metadata enrichment), and exports to any backend: Datadog, New Relic, Splunk, Honeycomb, Grafana Cloud, Tempo, Mimir, Loki, ClickHouse, S3. **Custom distributions**: use the OpenTelemetry Collector Builder to include only the components you need. **Best for**: teams wanting a universal pipeline that fans out to any combination of backends—accepting that you manage the collector configuration and deployment yourself.

- **[Grafana Alloy](https://github.com/grafana/alloy)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/alloy?style=social&color=white)](https://github.com/grafana/alloy/stargazers)  
  **OpenTelemetry Collector distribution with native Prometheus pipelines**—one collector for metrics (Prometheus and OTel), logs (Loki and OTel), traces, and profiles. **Components**: 50+ OTel components including community-maintained Datadog Exporter and Splunk HEC exporter. **Enterprise features**: native clustering for production scale, built-in Vault support. **Best for**: Grafana-centric teams wanting one collector for Prometheus and OTel signals—accepting that some upstream OTel components are not bundled by default.

- **[Cribl Edge](https://cribl.io/edge/)** *(Commercial / Free tier available)*  
  **Lightweight edge agent for Cribl Stream**—runs on edge nodes, collects and routes data to Cribl Stream or other destinations. **Sources**: Windows Event Forwarder, TCP (raw), and more. **Best for**: organizations already on Cribl Stream wanting edge collection with centralized routing—accepting Cribl's commercial platform dependency.

**Frameworks for building custom systems**: For **a universal pipeline that fans out to any backend**, **OpenTelemetry Collector** is the vendor-neutral standard—one binary, OTLP ingest, and exporters to Datadog, New Relic, Splunk, Grafana Cloud, ClickHouse, S3 . For **lightweight log collection on resource-constrained nodes**, **Fluent Bit** delivers 5–10 MB idle memory and 15 billion+ downloads . For **Grafana-centric teams needing Prometheus and OTel in one collector**, **Grafana Alloy** provides native pipelines for both . For **metrics-first collection with 300+ input plugins**, **Telegraf** covers OS, databases, queues, and IoT . **No open-source project matches Datadog Agent's or Dynatrace OneAgent's automatic code-level instrumentation and managed backend**—open-source collectors require you to configure instrumentation and operate the backend .

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **OpenTelemetry Collector vs. Fluent Bit are complementary, not competing**: Fluent Bit is the **lightweight specialist for log collection** (5–10 MB idle memory, C-based, 15B+ downloads) . OpenTelemetry Collector is the **generalist for all telemetry types** (30–50 MB minimal, 100–300 MB under load) . Running them together—Fluent Bit at the edge, OTel Collector centrally—often gives the best results .
- **Elastic Agent has a one-agent-per-host restriction**: Only one Elastic Agent per host (containerized agents with distinct volume mounts are exempt) . In 9.0+, full pre-9.x functionality requires the **servers flavor**—the basic flavor includes only core components .
- **Dynatrace OneAgent Docker deployment requires privileged mode**: The container must run with `--privileged` and specific capabilities (`SYS_ADMIN`, `SYS_PTRACE`, `NET_ADMIN`, etc.)—and installation within the container is not supported .
- **New Relic Infrastructure Agent does not collect APM traces**: It collects **host metrics**—for APM traces, you need a separate language-specific agent or OpenTelemetry instrumentation . The v1.73.0 release adds least-privileged service account support on Windows—a security improvement for enterprise deployments .
- **Cribl Edge is tied to Cribl Stream**: It is a **commercial product** that routes data to Cribl Stream—not a standalone open-source collector. The sources (Windows Event Forwarder, TCP raw) require Cribl Stream for full pipeline processing .

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Unified-Telemetry-Agent&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Unified-Telemetry-Agent&type=date&legend=top-left)

---

**Made for platform engineers, SREs, and observability architects evaluating unified telemetry collection and pipeline infrastructure.**  
Let's make agent choices more open, signal-aware, and honestly scoped.

## 💖 Support

Thank you for exploring **Awesome Unified Telemetry Agent**! If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing 📢** the repository with your team and community.

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
