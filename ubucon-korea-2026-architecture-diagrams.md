# UbuCon Korea 2026 — Architecture Diagram

**Talk:** Ephemeral by Design: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju

Render any of these diagrams using [Mermaid Live Editor](https://mermaid.live) or paste into a Mermaid-compatible tool (Notion, GitHub, GitLab, Obsidian, etc.).

---

## Diagram 1: Full System Architecture (for Slide 12)

```mermaid
flowchart TD
    GH(["🐙 GitHub\n(workflow triggered)"])

    subgraph WG["Webhook Gateway Charm (Go)"]
        WGS["webhook-gateway\nvalidates HMAC-SHA256"]
    end

    MQ[("🐇 RabbitMQ\nAMQP message broker\ndurable queues")]

    subgraph PL["Planner Charm (Go)"]
        PLC["job-consumer\nprocesses webhook events"]
        PLA["planner API\nmanages flavors & tokens"]
    end

    PG[("🐘 PostgreSQL\njob records\nflavor definitions\nauth tokens")]

    subgraph RC["GitHub Runner Charm (Python/Juju)"]
        RCR["reconciliation loop\ndesired vs. actual runners"]
    end

    subgraph OS["☁️ OpenStack"]
        VM1["🟠 Ubuntu VM\n(ephemeral runner #1)"]
        VM2["🟠 Ubuntu VM\n(ephemeral runner #2)"]
        VMN["🟠 Ubuntu VM\n(ephemeral runner #N)"]
    end

    COS["📊 COS\nGrafana · Prometheus · Loki\nOpenTelemetry"]

    GH -->|"webhook POST\n(HMAC signed)"| WGS
    WGS -->|"validated event"| MQ
    MQ -->|"consume"| PLC
    PLC <-->|"read/write"| PG
    PLA <-->|"read/write"| PG
    PLA -->|"HTTP streaming\npressure info"| RCR
    RCR -->|"spawn VM"| VM1
    RCR -->|"spawn VM"| VM2
    RCR -->|"spawn VM"| VMN
    VM1 & VM2 & VMN -->|"run job\nthen destroyed"| GH
    WGS & PLC & PLA & RCR -->|"metrics / traces / logs"| COS
```

---

## Diagram 2: Simplified Flow (for Slide 7 — Ephemerality slide)

A cleaner version showing just the job lifecycle for the security slide.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub
    participant RC as Runner Charm
    participant OS as OpenStack
    participant VM as Ubuntu VM

    Dev->>GH: Opens pull request
    GH->>RC: Webhook: job queued
    RC->>OS: Create fresh Ubuntu VM
    OS-->>VM: VM boots (pre-baked image)
    VM->>GH: Runner registers
    GH->>VM: Assign job
    VM->>VM: Execute job
    VM->>GH: Report result
    RC->>OS: Destroy VM
    Note over VM: VM gone. No state survives.
```

---

## Diagram 3: Juju Relations (for Slide 10 — What is a charm?)

Shows how charms connect to each other via relations.

```mermaid
graph LR
    GR["github-runner\ncharm"]
    IB["github-runner-\nimage-builder charm"]
    PL["planner-operator\ncharm"]
    RMQ["rabbitmq\ncharm"]
    PG["postgresql\ncharm"]
    GA["grafana-agent\ncharm"]
    WG["webhook-gateway\ncharm"]

    IB -- "image relation" --> GR
    PL -- "planner relation" --> GR
    RMQ -- "rabbitmq relation" --> WG
    RMQ -- "rabbitmq relation" --> PL
    PG -- "postgresql relation" --> PL
    GA -- "cos-agent relation" --> GR
```

---

## Diagram 4: Security Layers (for Slide 14 — Security controls)

```mermaid
graph TB
    subgraph "Layer 1: GitHub level"
        L1["allow-external-contributor=false\nonly reviewed code triggers jobs"]
    end
    subgraph "Layer 2: Charm level"
        L2["GitHub App auth\nfine-grained permissions\nstored in Juju secret"]
    end
    subgraph "Layer 3: Network level"
        L3["aproxy — transparent HTTP proxy\nOpenStack security groups\nport 22 in, 10022 out only"]
    end
    subgraph "Layer 4: Isolation level"
        L4["Dedicated OpenStack project\nrunner VMs can't reach other infra"]
    end
    subgraph "Layer 5: Ephemerality"
        L5["One job → one VM → destroyed\nno shared state between jobs"]
    end

    L1 --> L2 --> L3 --> L4 --> L5
```

---

## Tools to Render These

| Tool | Notes |
|---|---|
| [mermaid.live](https://mermaid.live) | Instant online rendering, export SVG/PNG |
| GitHub / GitLab README | Renders Mermaid natively in fenced code blocks |
| Notion | Paste inside a `/code` block with `mermaid` language |
| Obsidian | Mermaid rendering built-in |
| VS Code | Install "Markdown Preview Mermaid Support" extension |
| Excalidraw | For hand-drawn style — redraw manually for more visual appeal |

---

## Slide-to-Diagram Mapping

| Slide | Diagram to use |
|---|---|
| Slide 10 (What is a Juju charm?) | Diagram 3 — Juju Relations |
| Slide 12 (Full architecture) | Diagram 1 — Full System Architecture |
| Slide 7 (Ephemerality) | Diagram 2 — Simplified sequence |
| Slide 14 (Security controls) | Diagram 4 — Security Layers |
