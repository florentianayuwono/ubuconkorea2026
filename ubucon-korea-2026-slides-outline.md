# UbuCon Korea 2026 — Slides Outline

**Talk:** Ephemeral by Design: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju
**Format:** 30-minute talk | ~23 slides | ~1.5 min/slide

---

## Section 1 — The CI Problem (5 min, ~4 slides)

### Slide 1 — Title slide
- Title: **Ephemeral by Design**
- Subtitle: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju
- Your name, role at Canonical
- UbuCon Korea 2026 logo

### Slide 2 — What is GitHub Actions? (for newcomers)
- Visual: GitHub Actions workflow YAML snippet
- "A YAML file in your repo describes jobs. GitHub runs them."
- A *runner* is the machine that actually executes each job
- Two flavours: GitHub-hosted (managed for you) vs. self-hosted (you run the machine)

### Slide 3 — GitHub-hosted runners: convenient, but…
- ✅ Zero setup, maintained by GitHub
- ❌ Limited hardware options (no GPU, no large RAM)
- ❌ Network restrictions (no access to private infra)
- ❌ Data residency concerns (jobs run on GitHub's infrastructure)
- ❌ Cost at scale (paid per minute for private repos)

### Slide 4 — So Canonical needed self-hosted runners
- Canonical has hundreds of repos and thousands of CI jobs per day
- Need: access to internal OpenStack infra, custom hardware, controlled environment
- Decision: build and operate our own runner infrastructure
- Question that immediately came up: **"How do we do this securely?"**

---

## Section 2 — The Security Wake-up (5 min, ~4 slides)

### Slide 5 — The threat model
- Self-hosted runners execute arbitrary code from pull requests
- GitHub's own docs warn: "significant security risk of arbitrary code execution"
- Visual: a simple diagram — PR → workflow triggered → code runs on YOUR machine

### Slide 6 — What can go wrong with reusable runners
- **Secrets leak**: env vars, files, process memory persist between jobs
- **Cache poisoning**: a malicious job writes to the tool cache, next job reads it
- **Dependency confusion**: a compromised build contaminates shared state
- **External contributor risk**: forks can trigger PRs — who runs their code?
- Real-world incidents: SolarWinds, CodeCov — supply chain starts at CI

### Slide 7 — Our insight: ephemerality as a security primitive
- Big bold text: **"One job. One VM. Then it's gone."**
- Each GitHub Actions job gets a *fresh* Ubuntu virtual machine
- When the job ends, the VM is destroyed — no state survives
- No shared cache, no lingering env vars, no cross-contamination
- Extra: `allow-external-contributor=false` blocks unreviewed code from running

### Slide 8 — But how do you operate that at scale?
- Spinning up and destroying VMs per job sounds expensive and complex
- You need: image management, VM lifecycle, health checks, reconciliation, observability
- "We needed infrastructure that manages itself"
- → Enter **Juju charms**

---

## Section 3 — What We Built (10 min, ~8 slides)

### Slide 9 — The open source stack
- Visual: logo grid or list
  - 🟠 **Ubuntu** — runner VM base OS
  - ☁️ **OpenStack** — VM pool
  - 🔵 **Juju** — operator/charm framework
  - 🐇 **RabbitMQ** — event messaging
  - 🐘 **PostgreSQL** — job state storage
  - 📊 **Canonical Observability Stack (COS)** — Grafana + Prometheus
  - 🔭 **OpenTelemetry** — distributed tracing
- "All open source. All composable."

### Slide 10 — What is a Juju charm? (60-second explainer)
- A **charm** is a software operator — it knows how to install, configure, scale, and integrate a service
- Written in Python using the `ops` library
- Charms talk to each other via **relations** (declared interfaces)
- Think: Helm chart + controller + lifecycle hooks, but for any infrastructure
- Visual: simple Juju model diagram showing a charm with relations

### Slide 11 — The GitHub runner image builder
- `github-runner-image-builder` charm
- Builds custom **Ubuntu** images baked with the GitHub Actions runner agent
- Images are pre-warmed and ready for instant use — no boot-time install
- Integrates with the runner charm via a relation: runner charm pulls the latest image ID
- Why this matters: fast boot = faster CI feedback loops

### Slide 12 — The full architecture (diagram)
- *See architecture diagram (Mermaid) in separate file*
- Walk through the flow:
  1. GitHub sends webhook → **webhook-gateway-operator** (Go, validates HMAC signature)
  2. Webhook forwarded → **RabbitMQ** (durable async delivery)
  3. **planner-operator** (Go) consumes events, stores job state in **PostgreSQL**
  4. Planner streams "pressure info" → **github-runner-operator** (Python/Juju)
  5. Runner charm reconciles: spins up **Ubuntu VMs on OpenStack** as needed
  6. VM registers with GitHub, runs job, then is destroyed

### Slide 13 — The reconciliation loop
- The runner charm runs a periodic reconciliation: check desired vs. actual runner count
- `juju run github-runner/0 reconcile-runners` (manual trigger also available)
- `juju run github-runner/0 flush-runners` (replace all runners, e.g. after config change)
- Scale up/down: `juju config github-runner base-virtual-machines=5`
- Visual: simple loop diagram — check → diff → spawn/destroy → sleep → repeat

### Slide 14 — Security controls in the charm
- `allow-external-contributor=false` — blocks PRs from non-collaborators from running
- **aproxy** integration — transparent HTTP(S) proxy for runner VMs (enterprise networks)
- **OpenStack project isolation** — runners in their own project, can't touch other infra
- **Security groups** — ingress/egress rules on runner VMs (only port 22 in, 10022 out)
- **GitHub App auth** (preferred over PAT) — fine-grained permissions, no personal account dependency

### Slide 15 — Observability: you can't secure what you can't see
- COS integration: `juju integrate grafana-agent github-runner`
- **Grafana dashboards** — runner count, job queue depth, reconciliation duration
- **Prometheus metrics** — scraped from charm, visualized in Grafana
- **OpenTelemetry tracing** — webhook ingestion → planner → runner, end-to-end traces
- **Loki log forwarding** — GitHub Action `enable-log-forwarding` sends runner logs to Loki with GitHub context labels (`github.job`, `github.workflow`, `github.run.id`)
- Visual: screenshot of Grafana dashboard (runner metrics)

### Slide 16 — Deployment is one command
```bash
juju deploy github-runner \
  --config openstack-clouds-yaml="$(cat clouds.yaml)" \
  --config openstack-flavor=m1.medium \
  --config path=myorg/myrepo \
  --config token=<github-token>
```
- Then integrate with image builder and observability:
```bash
juju integrate github-runner-image-builder github-runner
juju integrate grafana-agent github-runner
```
- Visual: terminal output of `juju status` showing Active/Idle

---

## Section 4 — Lessons Learned (5 min, ~4 slides)

### Slide 17 — What worked really well
- The Juju operator model: relations between charms made integration clean
- Ephemeral VMs: genuinely solved cross-job contamination, no secrets drama
- COS observability: catching reconciliation slowdowns before they became outages
- Ubuntu as runner OS: predictable, well-supported, snaps available

### Slide 18 — Surprising failure modes
- VM pool exhaustion: high concurrency can exhaust OpenStack quota unexpectedly
- Webhook delivery ordering: GitHub doesn't guarantee event order — RabbitMQ durable queues helped
- Image freshness: stale images with outdated packages needed an automated rebuild pipeline
- GitHub API rate limits: token rotation and GitHub App auth were necessary at scale

### Slide 19 — Things we'd do differently
- Start with observability earlier (Grafana dashboards were added reactively, not proactively)
- Better runbook for quota exhaustion (operations docs help on-call teams)
- Runner image testing: automated smoke tests for new images before they go to production

### Slide 20 — Tips for teams adopting self-hosted runners
- **Start small**: deploy to one repo, observe for a week, then expand
- **Use ephemeral runners**: even if not on OpenStack — Docker-based ephemeral is better than reusable
- **Never run self-hosted runners on public repos**: too much attack surface
- **Isolate the runner network**: don't share with production infra
- **Monitor the reconciliation loop**: it's your health signal

---

## Section 5 — Takeaways + Q&A (5 min, ~3 slides)

### Slide 21 — How to get started
- 📦 `charmhub.io/github-runner` — the runner charm
- 📦 `charmhub.io/github-runner-image-builder` — image builder charm
- 📚 `documentation.ubuntu.com/github-runner-operators` — full docs
- 🐙 `github.com/canonical/github-runner-operator` — open source, PRs welcome
- `juju deploy github-runner --channel=latest/stable`

### Slide 22 — What you can take home today
- ✅ Self-hosted runners are worth the investment at scale
- ✅ Ephemerality is a security primitive, not just a convenience
- ✅ The Juju operator pattern makes infrastructure composable
- ✅ Ubuntu + OpenStack + Juju = a fully open source CI platform
- ✅ You can use the exact same charms Canonical uses

### Slide 23 — Q&A
- Your contact info / social handles
- Link to the GitHub repo
- "Try it and file issues — contributions welcome!"
