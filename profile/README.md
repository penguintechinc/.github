<div align="center">

# 🐧 Penguin Technologies

### Securely powering your platform and AI infrastructure — open source, open models, multi-cloud.

We build the complete, hardened stack for modern platform and AI infrastructure: bare metal to Kubernetes, data to AI control planes, zero-trust networking to endpoint agents.
Run it on your own hardware, in any cloud, or across all of them — with the security already turned on.

[**penguintech.io**](https://penguintech.io) · [**PenguinCloud**](https://penguincloud.io)

</div>

---

## Why we exist

Modern platform and AI infrastructure makes you pay twice: once in licensing, and again in the operational drag of gluing a dozen vendors together — each with its own control plane, its own identity model, and its own security gaps. Open source was supposed to fix that. Too often it just moves the integration and hardening burden onto you.

So we build the whole stack in the open, engineered to work as one system and designed to be left alone.

| Our goal | What that actually means |
|---|---|
| **Secure by default** | Hardened defaults you have to deliberately opt *out* of — zero-trust networking, PII redaction, and supply-chain verification baked in, not bolted on after an incident. |
| **Platform & AI unified** | One control-plane philosophy from bare-metal provisioning and Kubernetes data services to GPU inference fleets and AI gateways. |
| **Open source & open models** | What ships open source *stays* open source. AI defaults to open weights on hardware you control; commercial providers are an option, never a dependency. |
| **Multi-cloud & air-gapped** | Deploy once; run on bare metal, AWS, Azure, GCP, or completely air-gapped. No vendor's proprietary control plane in your critical path. |

---

## The stack

Most of this organization is one cohesive portfolio for **securely powering your platform and AI infrastructure** — each product useful on its own, with **PenguinCloud** tying the core infrastructure, networking, and AI control planes together across bare metal, any cloud, or hybrid environments.

```
   ╭─────────────────────────────────────────────────────────────────────────────╮
   │  PenguinCloud              unified hybrid-cloud & MSP management portal     │
   ╰─────────────────────────────────────────────────────────────────────────────╯
        unifies everything below
   ┌─────────────────────────────────────────────────────────────────────────────┐
   │  AI INFRA    WaddleAI      AI control plane, GPU fleets, proxy & guardrails │
   │  GOVERNANCE  Elder         WIRED IT assets, identity, SBOM/CVE & playbooks  │
   │  ACCESS      Tobogganing   SASE / ZTNA, WireGuard, DoH/DoT DNS (incl. Squawk)│
   │              Penguin       unified Rust endpoint agent (penguind) + mobile  │
   │  FOUNDATION  Gough         bare-metal PXE, LXD hypervisor & K8s provisioning│
   │              Nest          multi-cloud & K8s data, storage, DBs & streaming │
   └─────────────────────────────────────────────────────────────────────────────┘

   ╭─────────────────────────────────────────────────────────────────────────────╮
   │  Waddles                   community & bot platform (WASI 0.2 App Bundles)  │
   │  Experiments               consolidated prototypes (Current, SkausWatch, …) │
   ╰─────────────────────────────────────────────────────────────────────────────╯
```

### Common by design

Whatever you deploy, the foundations are the same. Every core product is built on shared engineering guarantees:

- **Multi-tenant from the ground up** — tenant isolation is enforced at the query layer and checked before anything else, not bolted on as a filter someone has to remember.
- **OIDC scope-based authorization** — permissions resolve to OIDC scopes (`resource:action`), never role names. Roles are pre-bundled scope sets, so a new role never means new authorization code.
- **Short-lived JWTs & SPIFFE-ready mTLS** — one-hour tokens, refresh tokens that rotate on every use (reuse revokes the chain), and SPIFFE/X.509-SVID readiness across every service.

One identity and security model across your platform and AI stack means access review is a single conversation instead of ten of them.

---

### Foundation — bare metal, clusters, and data

| Project | What it does | Release | Live |
|---|---|---|---|
| [**Gough**](https://github.com/penguintechinc/gough) | Bare-metal PXE/iPXE, LXD hypervisor, and Kubernetes provisioning | `release/v1.0.X` | [gough.app](https://gough.app) |
| [**Nest**](https://github.com/penguintechinc/nest) | Kubernetes-native and multi-cloud data infrastructure (Storage & DBaaS) | `release/v1.2.x` | [nestdata.app](https://nestdata.app) |

**Gough** discovers physical servers over PXE/iPXE and provisions Canonical LXD workloads and full Kubernetes clusters (`k8s-controller` / `k8s-worker` biomes) — then extends into AWS, Azure, GCP, Vultr, and local LXD from the same control plane (`api-manager`, `access-agent`, `discovery-agent`, `worker-ipxe`).

**Nest** turns storage, databases, search, streaming, and analytics into a single Kubernetes `DataResource` custom resource across three origination modes:
- **Managed (`origination: managed`)** — provisions and lifecycle-manages Rook-Ceph (block, file, S3-compatible object), CNPG PostgreSQL with PITR, Valkey/Redis, Kafka, OpenSearch, ClickHouse, Trino, Iceberg, vector databases, NFS, and iSCSI on-cluster.
- **Cloud-Native (`origination: external`)** — provisions AWS EBS/S3, Azure Managed Disk/Blob, and GCP Persistent Disk/GCS via native provider APIs with unified tenant isolation and quotas.
- **Imported (`origination: imported`)** — adopts existing RDS/Aurora, Cloud SQL, or self-hosted endpoints in strictly read-only mode for unified monitoring without taking ownership.

---

### Access & network — zero trust, all the way to the endpoint

| Project | What it does | Release | Live |
|---|---|---|---|
| [**Tobogganing**](https://github.com/penguintechinc/tobogganing) | SASE / ZTNA, WireGuard, SD-WAN, and DoH/DoT DNS security | `release/v1.2.X` | [tobogganing.app](https://tobogganing.app) |
| [**Penguin (`penguind`)**](https://github.com/penguintechinc/penguind) | Unified hardened Rust endpoint & server agent | `release/v0.1.X` | [penguintech.io](https://penguintech.io) |
| [**Penguin Mobile (`penguinm`)**](https://github.com/penguintechinc/penguinm) | Unified Flutter/Dart mobile monorepo (Android & iOS) | `release/v0.1.X` | |

**Tobogganing** is an open-source SASE and Zero-Trust Network Access platform organized around **Security, Connectivity, and Policies (SCP)** across intra-cluster, inter-cluster, and external boundaries. It combines a Python 3.13/Quart `hub-api` control plane (`netsvcs`, `threatintel` with STIX/TAXII IOC feeds, `sase` Secure Web Gateway & DDoS protection, `sdwan`, `ziti`), a Go `hub-router` data plane (WireGuard termination, deny-by-default per-user firewall, out-of-band traffic mirroring), a unified Rust `node-agent` (`aya`/`tonic`), and the `netsvcs-dns` DoH/DoT DaemonSet (absorbing **Squawk** for split-horizon DNS and IOC filtering). It also employs **OpenZiti** to even further implement the **CSA SDP (Software-Defined Perimeter)** paradigm.

**Penguin (`penguind`)** has completed its Go → Rust migration into a single Cargo workspace providing the privileged daemon (`penguind`), unprivileged CLI (`penguin`), and system tray (`penguin-tray`). It hosts PenguinTech modules (Squawk DoH, Tobogganing SASE, and future agents) behind one plugin framework (wire-compatible with `hashicorp go-plugin`) and coexists cleanly with OpenTelemetry and FleetDM.

**Penguin Mobile (`penguinm`)** consolidates all PenguinTech mobile apps into a single Flutter/Dart monorepo (with Kotlin/Swift native-only bridges) backed by shared auth, telemetry, offline sync, and license-gated modules.

---

### Governance — know what you run, automate remediation, prove it's safe

| Project | What it does | Release | Live |
|---|---|---|---|
| [**Elder**](https://github.com/penguintechinc/elder) | Unified IT asset, identity governance, security & automation platform | `release/v4.0.X` | [elderrms.app](https://elderrms.app) |

**Elder** brings your entire internal IT estate into one graph-backed control plane built around the **WIRED** model (*Workstreams, Issues, Relationships, Entities, Documents*):
- **Asset & Infrastructure Inventory** — unified CMDB across cloud, Kubernetes, VMs, and endpoints with auto-discovery, interactive Topology Maps, React-Flow Diagrams, and full IPAM.
- **Identity & Access Governance** — consolidated identity directory with SAML 2.0 / OIDC SSO, SCIM 2.0 provisioning, periodic Access Reviews, and Secrets / API Keys / Certificate tracking.
- **Security & Compliance** — continuous SBOM and CVE scanning via remote-capable `svc-scanner` fleets, vulnerability tracking, compliance metadata, and immutable Audit Logs.
- **Workstreams & Automation** — event- and schedule-driven Visual Playbooks with Human Approvals, sandboxed serverless CodeRuns via `svc-runworker`, HMAC Webhooks, and S3 + Valkey CSV bulk imports.
- **Built for Everywhere** — modern React WebUI, hosted **MCP server** (`hub-mcp`) for AI agents, **Python & Rust SDKs**, and a standalone **Rust CLI** (`elder`).

---

### Platform & AI infrastructure

| Project | What it does | Release | Live |
|---|---|---|---|
| [**PenguinCloud**](https://github.com/penguintechinc/penguincloud) | Unified hybrid-cloud & MSP management portal | `release/v0.1.x` | [penguincloud.io](https://penguincloud.io) |
| [**WaddleAI**](https://github.com/penguintechinc/waddleai) | The Control Plane for AI — proxy, GPU fleets & coding assistant | `release/v0.5.X` | [waddleai.app](https://waddleai.app) |

**PenguinCloud** is the unified management and WebUI layer for MSPs, Enterprises, and hosting providers — bringing core infrastructure systems (**Gough**, **Nest**, **Tobogganing**) together with **WaddleAI**, **Elder**, and **Waddles** under one coherent hybrid-cloud control plane via direct API integration.

**WaddleAI** is the control plane for AI infrastructure — sitting in front of commercial and self-hosted models alike so policy, security, and cost visibility belong to your platform rather than whichever provider serves the request:
- **OpenAI & Anthropic-compatible proxy** (`/v1/chat/completions`, `/v1/messages`) routing across OpenAI, Anthropic, Google Gemini, xAI, AWS Bedrock, local **Ollama**, self-hosted **llama.cpp** DaemonSets with shared RWX model caches, and **vLLM on Ray** across mixed NVIDIA/AMD/Intel GPU nodes.
- **Platform-owned AI security** — PII detection and redaction, prompt-injection scanning (including native Granite/Gemma request security), output guardrails, personal vs. organizational memory scopes, and full audit logging across every provider.
- **Efficiency without degrading the harness** — caching, JIT RAG, lazy MCP loading, virtual API keys, per-user and per-team budget quotas, and OpenTelemetry `gen_ai.*` span tracing.
- **WaddleAI Assistant (PenguinCode)** — multi-agent coding companion (CLI & VS Code extension) with local Ollama or platform-routed inference, persistent memory, documentation RAG, and MCP tool discovery.

---

## Waddles — community & bot platform

| Project | What it does | Release | Live |
|---|---|---|---|
| [**Waddles**](https://github.com/penguintechinc/waddles) | Multi-platform community & bot platform with WASI 0.2 App Bundles | `release/v3.0.X` | [waddles.app](https://waddles.app) |

**Waddles** (formerly `waddlebot`) unifies Twitch, Discord, Slack, YouTube, Kick, Microsoft Teams, Mattermost, and Google Chat into one tenant-isolated control plane built around the **SCCEBM** (*Socials, Customer, Community, Event, Bot, Marketing*) architecture. Every extension ships as a versioned **App Bundle** running as a credential-less **WASI 0.2 WebAssembly component** inside **gVisor (`runsc`)** sandboxes, with polyglot SDKs (Python, Rust, JS/TS), live OBS overlays, native WebRTC/HLS/RTMP/AV1 streaming, cross-platform moderation, and AI routing with token billing.

---

## Experiments & consolidated projects

Several standalone tools and earlier products — including **Current** (URL shortener, now [`current-urlshortener/`](https://github.com/penguintechinc/experiments/tree/main/current-urlshortener) in `experiments`), [**SkausWatch**](https://github.com/penguintechinc/skauswatch) (security scanning & threat intel prototypes), and [**Squawk**](https://github.com/penguintechinc/squawk) (multistep DoH/DoT DNS) — have been merged/consolidated into [**experiments**](https://github.com/penguintechinc/experiments) (MPL-2.0) or absorbed into core platform products:

- **[`experiments`](https://github.com/penguintechinc/experiments)** houses self-contained prototypes and consolidated repos including `aiassistant/`, `agentic-kanban/`, `current-urlshortener/`, `openshell/`, `orca-discord-bridge/`, and `squawk-multistepdns/` (alongside consolidated `current` and `skauswatch` work).
- **Production capabilities live on in the core stack**: DNS-over-HTTPS/TLS security and IOC filtering live in **Tobogganing** (`netsvcs`), while continuous SBOM/CVE scanning and compliance workflows live in **Elder** (`svc-scanner`).

---

## Penguin Libs — MIT, and yours to use

Everything above is built on [**penguin-libs**](https://github.com/penguintechinc/penguin-libs): the shared auth, data-access, RPC, licensing, and UI foundations our own products depend on. Published to public registries under **MIT** (and **Apache-2.0** for `pRPC` HTTP/3/QUIC packages) — no private scopes, no account required.

| Language | Install from | What you get |
|---|---|---|
| **Python** | PyPI | `penguin-aaa` (OIDC, RBAC scopes, SPIFFE, tenant isolation) · `penguin-dal` (SQLAlchemy, cache, stream, document backends) · `penguin-sal` (secrets) · `penguin-crypto` · `penguin-security` · `penguin-limiter` · `penguin-licensing` · `penguin-email` · `penguin-utils` · `penguin-rpc` (pRPC over HTTP/3, Apache-2.0) |
| **TypeScript / React** | public npm (`@penguintechinc/*`) | `react-aaa` (auth context, OIDC, token manager, protected routes) · `react-libs` · `react-login` · `react-form-builder` · `react-sidebar` · `react-hooks` · `react-console-version` · `react-testutils` |
| **Go** | `go get github.com/penguintechinc/penguin-libs/packages/{name}` | `go-aaa` (OIDC RP with PKCE + SPIFFE) · `go-h3` (HTTP/3 interceptors) · `go-dal` · `go-logging` · `go-numa` (NUMA-aware buffer pools) · `go-xdp` (XDP/AF_XDP helpers) · `go-rpc` (Apache-2.0) |
| **Rust** | in the repo | `penguin-rpc` and `penguin-h3-tower` (Connect RPC over HTTP/3, Apache-2.0) · `penguin-licensing` (license entitlement + PostHog feature flags) |

*(Mobile shared Dart/Flutter code is migrating from `penguin-libs` into `penguinm`.)*

---

## Security isn't a feature here. It's the substrate.

Several of our engineers have spent 20+ years in security — application security, network security, cryptography, identity and access management, offensive security and red teaming, incident response, compliance and audit, and supply chain. Between us we've built and defended at Fortune 100, DoD, and big-tech scale.

That background shows up as engineering defaults, not marketing bullets:

| Practice | How it works in these repos |
|---|---|
| **Zero trust between services** | Every service is SPIFFE-ready and accepts mTLS/X.509-SVID identity, and every inter-service call carries a short-lived signed JWT — including internal gRPC — with no long-lived shared secrets. Beyond SPIFFE auth, we drop our own **Tetragon**, **Kyverno**, and **NetworkPolicy** (`CiliumNetworkPolicy`) policies directly into the repos for you to use, enforcing authentication and networking/namespace microsegmentation wherever possible — and employ **OpenZiti** in Tobogganing to further implement the **CSA SDP** paradigm. |
| **Scope-based authorization** | Permission decisions run on OIDC scopes, never role names. Tenant isolation is a hard boundary enforced at the query layer, checked before anything else. |
| **Encrypted both directions** | TLS 1.2+ minimum in transit, at-rest encryption on every store holding sensitive data — database, object storage, and backups alike — and we are **quickly adopting post-quantum encryption across all products**. Platform-managed keys are the baseline, not the upsell. |
| **PII tokenization** | One identity table per product. Everything else references UUIDs. No PII in logs, cache keys, or downstream tables. |
| **Validated in *and* out** | Inputs validated server-side, and every response scoped to an explicit schema — because an over-sharing endpoint fails silently and is far harder to notice than a crash. |
| **Rootless by default** | Rootless container runtime *and* non-root process, at both layers. Exceptions require a documented, approved reason. |
| **Default-deny networking** | Deny-by-default `CiliumNetworkPolicy` in every namespace, egress filtered to known destinations, external access scoped to the port a pod actually serves. |
| **Supply chain discipline** | Every dependency pinned to an immutable, cryptographically verified reference — SHA256 digests for images, hashed requirements, full commit SHAs for CI actions. No `latest`, anywhere. |
| **Scanned before it ships** | SAST, DAST, dependency audit, container, IaC, and secrets scanning run in pre-commit and pre-push hooks — not just in CI where they're easy to ignore. |
| **90% coverage, enforced** | Lines, branches, functions, statements — every language. Builds fail below the threshold. Every bug reported gets a regression test before its issue closes. |

None of this is something you have to configure, buy as an add-on tier, or remember to turn on. It's how the software is built, so the secure path is the default path — and the paranoid can read every line of it.

---

## What this means for you

**If you run the platform** — fewer pagers. Bare-metal provisioning, Kubernetes data services, zero-trust networking, and endpoint agents share one identity model and self-test out of the box.

**If you run AI infrastructure** — control without lock-in. Route across open-weight GPU fleets and commercial APIs through one hardened proxy with PII redaction, prompt-injection defense, quotas, and OpenTelemetry tracing.

**If you write the code** — stop caring whether you're on bare metal or which cloud. Deploy once, run anywhere, and pull MIT-licensed libraries off public registries instead of rebuilding auth and data access for the fourth time.

**If you sign the checks** — less risk and less complexity at the same time, without per-seat licensing on the core. The security work is already done and auditable, which is considerably cheaper than doing it after an incident.

---

## Guiding principles

- We make software that is secure, performant, and scalable.
- **What we deploy as open source features stays open source.** Always.
- We preserve as much freedom as we can for individual users outside of corporations.
- No shortcuts on safety, stability, or feature-completeness — no partial features with TODOs standing in for error handling.

## Free, Professional, Enterprise

The split is consistent across the portfolio, and the core is never the thing we hold back.

| Tier | Who it's for | What it adds |
|---|---|---|
| **Free / Community** | Individuals, non-commercial use, and small startups still finding their footing | The complete core product — not a trial, not a crippled demo |
| **Professional** | Established organizations, typically 50–150 people | Whitelabelling and Google OAuth2 SSO |
| **Enterprise** | Larger established companies, government, and regulated industries | SAML 2.0 / OIDC SSO, audit logging and compliance tooling, **default external KMS encryption for all at-rest data** (databases, object storage, backups, etc. — letting you control encryption in-app from a trusted source like AWS KMS), advanced analytics, and WaddleAI |

Paid tiers gate advanced organizational capabilities — the kind you only need once you have a compliance team. They never gate the product itself.

## Licensing

Most products are **AGPL-3.0 with a contributor and commercial-use exception**. In plain terms: use them, run them internally, modify them, and build on them freely — we only want to make sure nobody repackages and resells our work. Organizations that employ official contributors receive community-edition access under limited GPL-2.0 terms, and **contributor companies can also fork our code using GPL-2.0 terms**. The exception is **penguin-libs**, which is MIT (and Apache-2.0 for `pRPC` packages) and published to PyPI, npm, and Go module registries for anyone to use, commercially or otherwise, and **experiments**, which is MPL-2.0.

Non-profits can reach out for a free Professional-level license for up to **300 seats on our SaaS platforms** once their **501(c)(3)** status has been validated and we have investigated the NPO. We reserve the right to refuse to grant the NPO free license for any reason, without disclosure of reason, and we explicitly do **not** grant free licenses — even with 501(c)(3) status — to political or sports-based organizations.

## Contributing

We'd genuinely like the help. Before you open a PR:

- Code follows the project's style and format guidelines
- Security and build scanners and tests all pass
- Contributions are offered without strings, by someone with the authority to do so

Check the employer GPL-2.0 notice in our licenses for recognized contributors.

## Current status

Building toward large-enterprise scale, and rebuilding selected pieces on what we learned the first time. Expect active development, frequent releases, and honest changelogs.

### Production Release Roadmap

```mermaid
gantt
    title Production Release Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %b %Y

    section Open Source
    WaddleAI (26Q4 / NLT 27Q1)            :2026-10-01, 2027-03-31
    Waddles (26Q4 / NLT 27Q1)             :2026-10-01, 2027-03-31
    Elder (26Q4 / NLT 27Q1)               :2026-10-01, 2027-03-31
    Tobogganing (27H1)                    :2027-01-01, 2027-06-30
    Nest (27H1)                           :2027-01-01, 2027-06-30
    Gough (27H2)                          :2027-07-01, 2027-12-31
    PenguinCloud (27H2)                   :2027-07-01, 2027-12-31

    section Core Framework
    penguind & penguinm (26Q4 / NLT 27Q1) :2026-10-01, 2027-03-31

    section Hosted SaaS (USA - Free Tier)
    WaddleAI (27H1)                       :2027-01-01, 2027-06-30
    Waddles (27H1)                        :2027-01-01, 2027-06-30
    Elder (27H1)                          :2027-01-01, 2027-06-30
    Tobogganing (27H1)                    :2027-01-01, 2027-06-30
    Nest (27H1)                           :2027-01-01, 2027-06-30
    Gough (27H2)                          :2027-07-01, 2027-12-31
    PenguinCloud (27H2)                   :2027-07-01, 2027-12-31

    section Hosted SaaS (EU - NET 27H2)
    EU Hosting (demand-driven)            :2027-07-01, 2027-12-31
```

| Target Window | Scope / Products | Availability | Hosting / Region |
|---|---|---|---|
| **26Q4 (NLT 27Q1)** | **WaddleAI**, **Waddles**, **Elder** | Open source (hosted SaaS in **27H1**) | Self-hosted |
| **26Q4 (NLT 27Q1)** | **Penguin (`penguind`)**, **Penguin Mobile (`penguinm`)** | Core framework (product modules built alongside each main product) | Endpoint / Mobile |
| **27H1** | **Tobogganing**, **Nest** *(+ **WaddleAI**, **Waddles**, **Elder** SaaS)* | Open source + hosted SaaS (with **free tier**) | **USA** |
| **27H2** | **Gough**, **PenguinCloud** | Open source + hosted SaaS (with **free tier**) | **USA** |
| **27H2+ (NET 27H2)** | **EU SaaS Expansion** | Hosted SaaS (with **free tier**, based on demand) | **EU** |

All of our SaaS customer-facing products will include a **free tier**, and all initial SaaS hosting will be within the **USA** (with **EU hosting** added no earlier than **27H2**, or later depending on demand).

---

<div align="center">

**Found something broken? Open an issue.**
**Found something insecure? We run responsible disclosure — please report it privately to [security-disclosure@penguintech.io](mailto:security-disclosure@penguintech.io) rather than in a public issue.**

</div>
