<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Application Topology Mapping - Open-Source & SaaS Service Dependency, eBPF, C4 Modeling & Cloud Topology Tools" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗺️ Awesome Application Topology Mapping

> **A curated list of the best open-source application topology mapping software, live runtime service dependency & eBPF network mappers (Dynatrace Smartscape / Datadog Service Map / Instana alternatives), software architecture & C4 modeling tools (Structurizr / IcePanel alternatives), Internal Developer Portals & service catalogs (Backstage alternatives), cloud infrastructure visualizers (Lucidscale alternatives), and commercial SaaS topology platforms.**

🌟 *Star this repository if you find it useful!* 🌟

---

## 📑 Contents

- [🚀 Open-Source Software](#-open-source-software)
  - [🔍 Runtime Service Maps, Distributed Tracing & eBPF Topology Discovery](#-runtime-service-maps-distributed-tracing--ebpf-topology-discovery)
  - [☸️ Kubernetes & Container Cluster Topology Visualizers](#️-kubernetes--container-cluster-topology-visualizers)
  - [📐 Software Architecture, C4 Modeling & Diagram-as-Code Tools (Structurizr / IcePanel Alternatives)](#-software-architecture-c4-modeling--diagram-as-code-tools-structurizr--icepanel-alternatives)
  - [🏢 Internal Developer Portals (IDPs), Service Catalogs & Dependency Graphs](#-internal-developer-portals-idps-service-catalogs--dependency-graphs)
  - [☁️ Cloud Infrastructure & Infrastructure-as-Code (IaC) Visualizers (Lucidscale Alternatives)](#️-cloud-infrastructure--infrastructure-as-code-iac-visualizers-lucidscale-alternatives)
  - [🖥️ IT Asset, Network Topology & CMDB Discovery Suites (LeanIX Alternatives)](#️-it-asset-network-topology--cmdb-discovery-suites-leanix-alternatives)
- [💼 SaaS / Hosted Platforms](#-saas--hosted-platforms)
  - [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🚀 Open-Source Software

### 🔍 Runtime Service Maps, Distributed Tracing & eBPF Topology Discovery

* **[Grafana (Node Graph & Tempo Service Map)](https://grafana.com)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) - Open-source observability console rendering interactive real-time service maps from OpenTelemetry, Tempo, and Prometheus metrics.
* **[SigNoz](https://signoz.io)** [![GitHub_Stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers) - Open-source OpenTelemetry APM and observability platform featuring interactive service maps showing request rates, error rates, and latency across services.
* **[Apache SkyWalking](https://skywalking.apache.org)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers) - Mature open-source APM system that automatically discovers and visualizes microservice, database, and message-queue dependency topologies.
* **[Jaeger](https://jaegertracing.io)** [![GitHub_Stars](https://img.shields.io/github/stars/jaegertracing/jaeger?style=social&color=white)](https://github.com/jaegertracing/jaeger/stargazers) - CNCF graduated open-source distributed tracing platform providing deep system architecture and service dependency DAG visualizations.
* **[Coroot](https://coroot.com)** [![GitHub_Stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers) - Open-source eBPF-powered APM and observability platform featuring automatic real-time service dependency maps, traffic flow matrices, and root-cause analysis.
* **[OpenTelemetry Collector](https://opentelemetry.io)** [![GitHub_Stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector/stargazers) - Vendor-agnostic telemetry pipeline with service-graph connectors that compute real-time service-to-service topology metrics from distributed traces.
* **[Pixie (CNCF)](https://px.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/pixie-io/pixie?style=social&color=white)](https://github.com/pixie-io/pixie/stargazers) - Open-source Kubernetes observability tool utilizing eBPF to automatically generate live cluster service maps without manual instrumentation.

### ☸️ Kubernetes & Container Cluster Topology Visualizers

* **[K9s](https://k9scli.io)** [![GitHub_Stars](https://img.shields.io/github/stars/derailed/k9s?style=social&color=white)](https://github.com/derailed/k9s/stargazers) - Terminal-based UI to interact with Kubernetes clusters, offering rapid navigation across pods, deployments, services, and cluster resource relationships.
* **[Kubernetes Dashboard](https://kubernetes.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/dashboard?style=social&color=white)](https://github.com/kubernetes/dashboard/stargazers) - General-purpose, web-based UI for Kubernetes clusters enabling overview of workloads, namespaces, and resource dependencies.
* **[Headlamp](https://headlamp.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/headlamp-k8s/headlamp?style=social&color=white)](https://github.com/headlamp-k8s/headlamp/stargazers) - Extensible open-source Kubernetes web UI featuring interactive cluster resource relationship maps and plugin support.
* **[Weave Scope](https://github.com/weaveworks/scope)** [![GitHub_Stars](https://img.shields.io/github/stars/weaveworks/scope?style=social&color=white)](https://github.com/weaveworks/scope/stargazers) - Classic open-source troubleshooting and monitoring tool that automatically generates real-time interactive maps of Docker containers, processes, and Kubernetes pods.
* **[Cilium Hubble](https://cilium.io)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/hubble?style=social&color=white)](https://github.com/cilium/hubble/stargazers) - eBPF-based networking and security observability layer for Kubernetes providing real-time L3/L4/L7 service dependency maps and network flow graphs.
* **[Kiali](https://kiali.io)** [![GitHub_Stars](https://img.shields.io/github/stars/kiali/kiali?style=social&color=white)](https://github.com/kiali/kiali/stargazers) - Comprehensive open-source observability console and topology visualizer for Istio service meshes showing live traffic routing, health, and edge metrics.
* **[Karpor (KusionStack)](https://kusionstack.io)** [![GitHub_Stars](https://img.shields.io/github/stars/KusionStack/karpor?style=social&color=white)](https://github.com/KusionStack/karpor/stargazers) - Open-source Kubernetes visualization and intelligence platform offering multi-cluster resource topology graphs and compliance insights.

### 📐 Software Architecture, C4 Modeling & Diagram-as-Code Tools (Structurizr / IcePanel Alternatives)

* **[Mermaid.js](https://mermaid.js.org)** [![GitHub_Stars](https://img.shields.io/github/stars/mermaid-js/mermaid?style=social&color=white)](https://github.com/mermaid-js/mermaid/stargazers) - Industry-standard JavaScript diagramming library rendering Markdown-inspired text into architecture diagrams, flowcharts, and entity-relationship graphs.
* **[Diagrams (Mingrammer)](https://diagrams.mingrammer.com)** [![GitHub_Stars](https://img.shields.io/github/stars/mingrammer/diagrams?style=social&color=white)](https://github.com/mingrammer/diagrams/stargazers) - Open-source Diagram-as-Code Python library for prototyping and rendering cloud system architecture topologies (AWS, GCP, Azure, Kubernetes) in code.
* **[D2 (Declarative Diagramming)](https://d2lang.com)** [![GitHub_Stars](https://img.shields.io/github/stars/terrastruct/d2?style=social&color=white)](https://github.com/terrastruct/d2/stargazers) - Modern open-source diagram scripting language turning text definitions into clean software architecture and network topology diagrams.
* **[PlantUML](https://plantuml.com)** [![GitHub_Stars](https://img.shields.io/github/stars/plantuml/plantuml?style=social&color=white)](https://github.com/plantuml/plantuml/stargazers) - Widely adopted text-to-diagram tool supporting C4-PlantUML, sequence, component, and deployment architecture diagrams.
* **[LikeC4](https://likec4.dev)** [![GitHub_Stars](https://img.shields.io/github/stars/likec4/likec4?style=social&color=white)](https://github.com/likec4/likec4/stargazers) - Modern open-source Architecture-as-Code tool allowing teams to describe software architecture in a clean DSL and render live, interactive C4 diagrams in React.
* **[Structurizr Lite / DSL](https://structurizr.com)** [![GitHub_Stars](https://img.shields.io/github/stars/structurizr/lite?style=social&color=white)](https://github.com/structurizr/lite/stargazers) - Open-source tooling and text-based DSL for creating C4 software architecture models (System Context, Containers, Components, Code) from a single source of truth.

### 🏢 Internal Developer Portals (IDPs), Service Catalogs & Dependency Graphs

* **[Backstage (Spotify)](https://backstage.io)** [![GitHub_Stars](https://img.shields.io/github/stars/backstage/backstage?style=social&color=white)](https://github.com/backstage/backstage/stargazers) - CNCF open-source framework for building Internal Developer Portals featuring a centralized Software Catalog and visual entity-relationship dependency graphs.
* **[Dependency-Track (OWASP)](https://dependencytrack.org)** [![GitHub_Stars](https://img.shields.io/github/stars/DependencyTrack/dependency-track?style=social&color=white)](https://github.com/DependencyTrack/dependency-track/stargazers) - Open-source Component Analysis platform mapping software supply-chain dependency graphs across applications via CycloneDX SBOMs.
* **[cdxgen (CycloneDX)](https://github.com/cyclonedx/cdxgen)** [![GitHub_Stars](https://img.shields.io/github/stars/cyclonedx/cdxgen?style=social&color=white)](https://github.com/cyclonedx/cdxgen/stargazers) - Universal SBOM and dependency-graph generator supporting polyglot applications, containers, and OS packages.
* **[Kratix](https://kratix.io)** [![GitHub_Stars](https://img.shields.io/github/stars/syntasso/kratix?style=social&color=white)](https://github.com/syntasso/kratix/stargazers) - Open-source platform engineering framework for defining composable platform APIs, service dependencies, and developer self-service workflows.

### ☁️ Cloud Infrastructure & Infrastructure-as-Code (IaC) Visualizers (Lucidscale Alternatives)

* **[CloudMapper](https://github.com/duo-labs/cloudmapper)** [![GitHub_Stars](https://img.shields.io/github/stars/duo-labs/cloudmapper?style=social&color=white)](https://github.com/duo-labs/cloudmapper/stargazers) - Open-source tool developed by Duo Security for analyzing and generating interactive network topology diagrams of AWS environments.
* **[Rover (Terraform Visualizer)](https://github.com/im2nguyen/rover)** [![GitHub_Stars](https://img.shields.io/github/stars/im2nguyen/rover?style=social&color=white)](https://github.com/im2nguyen/rover/stargazers) - Interactive open-source Terraform state and execution plan visualizer generating navigable resource dependency maps.
* **[Pluralith](https://github.com/pluralith/pluralith-cli)** [![GitHub_Stars](https://img.shields.io/github/stars/pluralith/pluralith-cli?style=social&color=white)](https://github.com/pluralith/pluralith-cli/stargazers) - Open-source CLI utility that converts Terraform IaC definitions into professional cloud architecture diagrams automatically.

### 🖥️ IT Asset, Network Topology & CMDB Discovery Suites (LeanIX Alternatives)

* **[NetBox](https://netboxlabs.com)** [![GitHub_Stars](https://img.shields.io/github/stars/netbox-community/netbox?style=social&color=white)](https://github.com/netbox-community/netbox/stargazers) - Premier open-source IP Address Management (IPAM) and Data Center Infrastructure Management (DCIM) source-of-truth with rack elevations and cable/interface topology maps.
* **[GLPI](https://glpi-project.org)** [![GitHub_Stars](https://img.shields.io/github/stars/glpi-project/glpi?style=social&color=white)](https://github.com/glpi-project/glpi/stargazers) - Comprehensive open-source IT Asset Management (ITAM) and CMDB suite featuring automated network discovery and dependency impact mapping.
* **[iTop (IT Operational Portal)](https://combodo.com)** [![GitHub_Stars](https://img.shields.io/github/stars/Combodo/iTop?style=social&color=white)](https://github.com/Combodo/iTop/stargazers) - Open-source ITIL-compliant CMDB and service management platform featuring graphical Configuration Item (CI) impact and dependency analysis.
* **[RackTables](https://racktables.org)** [![GitHub_Stars](https://img.shields.io/github/stars/racktables/racktables?style=social&color=white)](https://github.com/racktables/racktables/stargazers) - Open-source datacenter and server room asset management system for documenting hardware, IP space, and network port topology.

---

## 💼 SaaS / Hosted Platforms

### 📊 Sector Overview & Market Dynamics

The global Application Performance Monitoring (APM) and Observability market—which encompasses runtime application topology mapping, service dependency discovery, and distributed tracing—is estimated at **$10B–$12B+ annually** and is projected to grow at a double-digit CAGR driven by cloud-native and microservices adoption. The sector is **moderately concentrated at the enterprise tier** (with hyperscalers and public leaders like Datadog, Dynatrace, Cisco AppDynamics, and IBM Instana capturing a large share of enterprise budgets), while remaining **moderately fragmented** across specialized niches such as C4 architecture modeling (IcePanel) and managed Internal Developer Portals (Roadie).

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| [IBM Instana Application Perspectives](https://ibm.com) | Automated real-time dependency discovery and dynamic topology mapping updating every second as containers and microservices scale. | **$0.04/MVS-hour** (pay-per-use SaaS) or **$23.10/MVS/mo** (SaaS bundled) | **14–30 day free trial** (full-featured agent trial) + instant interactive sandbox demo; no permanent free tier. | **~$68B–$70B** annual revenue (~$230B market cap, IBM) |
| [Cisco AppDynamics Flow Maps](https://appdynamics.com) | Automated application topology mapping visualizing business transaction flows across distributed tiers, databases, and third-party APIs. | **$6/CPU core/mo** (Infrastructure) / **$33/CPU core/mo** (Premium APM, billed annually) | **14–30 day free trial** (full-stack APM & topology evaluation; restricted retention & enterprise modules); no permanent free tier. | **$3.7B** acquisition valuation (part of Cisco) |
| [Datadog Service Map](https://datadoghq.com) | Automatically generated visual map of application architecture derived from APM distributed traces, displaying service dependencies, latency, and error bottlenecks. | **$31–$36/APM host/mo** (billed annually; includes 150 GB ingested & 1M indexed spans/host/mo) | **Free tier for Infrastructure only** (up to 5 hosts, 1-day metric retention); **no free tier for APM/Service Map** (14-day free trial available). | **~$4.3B–$4.4B** TTM revenue (~$60B–$63B market cap) |
| [Dynatrace Smartscape](https://dynatrace.com) | Real-time, continuously updated full-stack topology mapping engine that automatically discovers all dependencies across applications, microservices, processes, hosts, and cloud infrastructure. | **$7/host/mo** (Foundation) / **$29/host/mo** (Infrastructure) / **$58 per 8 GiB host/mo** (Full-Stack) | **15-day free trial** (up to 30 days via cloud marketplaces; capped DDUs, 1-min metric intervals, 30-day post-trial data retention); no permanent free tier. | **~$2.0B–$2.2B** TTM revenue (~$13B–$14B market cap) |
| [New Relic Maps & Service Architecture](https://newrelic.com) | Interactive topology visualization correlating upstream and downstream service dependencies, infrastructure health, and golden signals in real time. | **$0.40/GB** (Standard/Pro data ingest over 100 GB) | **Free forever:** **100 GB/mo** data ingest, 1 full platform user, unlimited basic users, 500 synthetic checks, 8-day retention. | **~$926M–$1B** annual revenue ($6.5B acquisition valuation) |
| [Spotify Backstage (Managed / Roadie / Cortex)](https://roadie.io) | Managed SaaS Internal Developer Portals built on Backstage offering automated microservice dependency catalogs, scorecards, and ownership mapping. | **$24/developer/mo** (Teams plan, typically 50-seat minimum; unlimited free viewers) | **Free trial** of hosted Backstage instance with plugins & catalog templates (unlimited catalog entities); no permanent free tier. | **Private** (venture-backed growth-stage startup) |
| [IcePanel](https://icepanel.io) | Collaborative C4 model diagramming and software architecture tool enabling engineering teams to map interactive, zoomable system topologies synced with code. | **$40/editor/mo** (Growth tier, billed annually) | **Free forever:** 1 editor, unlimited viewers, 100 model objects, unlimited diagrams, 2 tag groups, 1 flow per diagram. | **~$440K+** est. annual revenue (YC W23) |

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Application-Topology-Mapping&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Application-Topology-Mapping&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Application Topology Mapping**! 🙏

If this curated list helped you discover the right observability, C4 modeling, or topology mapping tool:
- ⭐ **Star** this repository to help others find it
- 🍴 **Fork** it and customize it for your team
- 📢 **Share** it with your engineering network
- ☕ **Buy me a coffee / Sponsor** on [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request to add new open-source tools, update Stars_Counts, or improve descriptions.

---

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
