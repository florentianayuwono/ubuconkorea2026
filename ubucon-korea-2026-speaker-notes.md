# UbuCon Korea 2026 — Speaker Notes

**Talk:** Ephemeral by Design: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju
**30 minutes total** | Key: [B] = beginner hook, [P] = technical depth for pros

---

## Section 1 — The CI Problem (5 min)

### Slide 2 — What is GitHub Actions?
> [B] "Before we get into the architecture, let me do a 30-second orientation for anyone who hasn't used GitHub Actions before."

GitHub Actions is a CI/CD platform built into GitHub. You describe your pipeline in a YAML file — it's called a *workflow* — and GitHub runs it whenever you push code, open a pull request, or on a schedule.

The thing that actually executes your workflow is called a **runner**. A runner is just a machine — Linux, macOS, or Windows — that picks up jobs from a queue and runs them.

GitHub gives you free hosted runners, but you can also bring your own machines. Those are called self-hosted runners.

---

### Slide 3 — GitHub-hosted runners: convenient, but…
> "For a small team or open source project, GitHub-hosted runners are fantastic. Zero setup, always up-to-date. But when you're Canonical, with hundreds of repositories and thousands of jobs a day — the limitations start to bite."

Key points to hit:
- **Cost**: GitHub charges per-minute for private repos. At Canonical's scale, that adds up fast.
- **Access**: GitHub-hosted runners are isolated from your private network. You can't test against your private OpenStack, your internal services, or hardware in your data centre.
- **Data residency**: your code and secrets run on GitHub's infrastructure. For enterprise compliance, that can be a problem.
- **Hardware**: need an ARM build? A GPU? A machine with 64GB RAM? GitHub-hosted can't always help.

> "So we decided to operate our own runner infrastructure on Ubuntu, inside Canonical's OpenStack environment."

---

### Slide 4 — So Canonical needed self-hosted runners
> "And the first question we asked ourselves was: 'How do we do this *securely*?'"

Set up the tension: self-hosted runners are powerful, but power comes with responsibility.

> "GitHub's own documentation has a warning: self-hosted runners pose a significant security risk of arbitrary code execution. That's a pretty direct statement from the platform you're integrating with."

Transition: "Let me show you why they say that."

---

## Section 2 — The Security Wake-up (5 min)

### Slide 5 — The threat model
> [B] "Here's the scary part. When you trigger a GitHub Actions workflow with a pull request, GitHub runs that workflow on your runner. Your machine. Your network. Your secrets."

For beginners: draw the mental model slowly. A pull request from a stranger → GitHub queues a job → your runner picks it up → it runs arbitrary code on your machine.

> "If you're running a public repo and have self-hosted runners without protection — anyone in the world can trigger code execution on your infrastructure."

---

### Slide 6 — What can go wrong with reusable runners
> [P] "Let's get specific about the attacks."

**Secrets leak**: environment variables like `GITHUB_TOKEN`, AWS credentials, SSH keys — they persist in the process environment. If Runner A sets a secret and Runner B starts on the same machine, environment isolation isn't guaranteed.

**Cache poisoning**: GitHub Actions has a caching mechanism. Job A could deliberately write a malicious tool to the shared tool cache. Job B reads from cache, runs the malicious tool.

**Dependency confusion**: similar idea — a compromised build plants a malicious binary that a later job unwittingly executes.

> [B] "You don't need to understand all the details — the point is that shared, reusable runner environments carry forward state between jobs. That state is a vulnerability."

Real-world context (mention briefly): the SolarWinds compromise and the CodeCov breach both involved CI pipeline compromise. Supply chain security starts at CI.

---

### Slide 7 — Our insight: ephemerality as a security primitive
> "Our solution was conceptually simple: **one job, one VM, then it's gone.**"

Pause here. Let it land.

> "Every GitHub Actions job at Canonical runs in a *brand new* Ubuntu virtual machine. The VM is created, the job runs, the VM is destroyed. The next job gets a fresh VM. There is no shared state. There is no carry-over."

> [B] "If you've used Docker, think of it like running your job in a fresh container — except it's a full VM, so you get proper isolation, not just container-level isolation."

Mention the charm config: `allow-external-contributor=false` — this blocks pull requests from non-collaborators from triggering jobs at all. Reviewed code only.

> "Ephemerality isn't just convenient. It's a security decision."

---

### Slide 8 — But how do you operate that at scale?
> "The obvious question: spinning up a fresh VM for every single CI job sounds expensive and complex. How do you manage hundreds of VMs? How do you know when to create more? When to destroy them? How do you keep the images fresh?"

> "You need infrastructure that manages itself. That's where **Juju** comes in."

This slide is the bridge to the technical section. Don't over-explain Juju yet — the payoff is slide 10.

---

## Section 3 — What We Built (10 min)

### Slide 9 — The open source stack
> "Before I go into the architecture, here's the stack at a glance. Every single piece is open source."

Go through the logos briefly:
- **Ubuntu**: the OS the runner VMs run on. Familiar territory for this audience.
- **OpenStack**: the cloud platform that hosts the VMs. Canonical's private cloud.
- **Juju**: the operator framework that ties everything together — more on this in a moment.
- **RabbitMQ**: message queue for delivering webhook events reliably.
- **PostgreSQL**: stores job state and runner configuration.
- **COS**: Canonical Observability Stack — Grafana, Prometheus, Loki.
- **OpenTelemetry**: distributed tracing across the system.

> "We didn't build any of these. We composed them. That's the Ubuntu philosophy."

---

### Slide 10 — What is a Juju charm?
> [B] "Quick explainer for those unfamiliar with Juju."

A **charm** is a software operator. Think of it as a smart package that knows not just how to install software, but how to:
- Configure it
- Scale it up and down
- Respond to changes in related services
- Handle upgrades and rollbacks
- Expose observability hooks

Charms are written in Python using the `ops` library. They communicate through **relations** — declared interfaces that let charms say "I need a database" and another charm to say "I provide a database".

> [P] "If you've used Kubernetes operators, it's a similar pattern — but for machine infrastructure too, not just K8s workloads."

> "The power is composability. We can connect the runner charm to RabbitMQ, PostgreSQL, Grafana, a proxy — all with a single `juju integrate` command."

---

### Slide 11 — The GitHub runner image builder
> "Before a VM can run a CI job, it needs an image — a pre-baked Ubuntu disk image with the GitHub Actions runner agent already installed."

The `github-runner-image-builder` charm handles this. It:
- Builds a custom Ubuntu image
- Pre-installs the GitHub Actions runner binary and dependencies
- Publishes the image ID via a Juju relation

The runner charm queries this relation to always use the freshest image.

> "Pre-baked images mean VMs boot fast. Fast boot = faster feedback for developers. We went from 'runner available in 5 minutes' to seconds."

> [P] "The image build itself is automated and triggered on a schedule — you never run a stale image without knowing it."

---

### Slide 12 — The full architecture
> "Here's the full picture. Let me walk you through a single CI job."

Walk the diagram step by step:

1. A developer opens a pull request on GitHub. GitHub sends a **webhook** to your infrastructure.
2. The **webhook-gateway-operator** (a Go service wrapped in a Juju charm) receives it. It validates the HMAC-SHA256 signature to confirm it genuinely came from GitHub.
3. The validated event is published to **RabbitMQ** — durable, so even if the next service is momentarily down, no event is lost.
4. The **planner-operator** (another Go service + Juju charm) consumes the event, stores job state in **PostgreSQL**, and calculates how many runners of each type are needed (the "pressure").
5. That pressure info streams via HTTP to the **github-runner-operator**.
6. The runner charm reconciles: creates Ubuntu VMs on **OpenStack**, registers them with GitHub as available runners.
7. GitHub assigns the queued job to the runner. The VM picks it up, runs it, reports the result.
8. **The VM is destroyed.** GitHub deregisters it. The whole lifecycle is complete.

> [B] "Think of the planner as the 'brain' that decides how many runners you need. The runner charm is the 'hands' that actually creates and destroys VMs."

---

### Slide 13 — The reconciliation loop
> [P] "For the engineers in the room, the reconciliation pattern will be familiar."

The runner charm periodically compares:
- **Desired state**: how many runners the planner says we need
- **Actual state**: how many VMs are actually running on OpenStack

If there's a gap, it creates or destroys VMs to close it.

Commands that make this tangible:
```bash
# Manually trigger reconciliation
juju run github-runner/0 reconcile-runners

# Replace all runners (e.g. after a security patch)
juju run github-runner/0 flush-runners

# Scale up
juju config github-runner base-virtual-machines=10
```

> "The `flush-runners` command is particularly useful when you've deployed a new image — you replace all running VMs with fresh ones in one shot."

---

### Slide 14 — Security controls in the charm
> "Remember our security threat model? Let me show you how the charm addresses each concern."

- **External contributor control**: `juju config github-runner allow-external-contributor=false` — PRs from outside collaborators don't trigger jobs. Code must be reviewed first.
- **aproxy**: many enterprise networks route traffic through HTTP proxies. GitHub Actions often break in proxied environments. The charm integrates with `aproxy` — a transparent proxy that makes Actions work seamlessly.
- **OpenStack project isolation**: runner VMs live in their own dedicated OpenStack project. Even if a job does something malicious, it can't reach other Canonical infrastructure.
- **Security groups**: tightly scoped network rules — VMs can only receive SSH (port 22) and send tmate debug traffic (port 10022). Everything else is denied.
- **GitHub App auth**: preferred over personal access tokens. Fine-grained permissions, no personal account dependency, private key stored in a Juju secret.

> "Security is layered. No single control is sufficient — the depth is what matters."

---

### Slide 15 — Observability
> "You can't operate what you can't see. COS integration was essential."

What you get:
- **Grafana dashboards**: runner count over time, job queue depth, reconciliation duration, VM creation success rate
- **Prometheus metrics**: scrape the charm, alert on queue backup or reconciliation failures
- **OpenTelemetry traces**: end-to-end trace from webhook ingestion through the planner to runner assignment
- **Loki log forwarding**: the `enable-log-forwarding` GitHub Action lets workflow authors forward specific log files (e.g., `/var/log/syslog`) to Loki with GitHub context labels — query by `{github_run_id="..."}` 

Integration is a single command:
```bash
juju integrate grafana-agent github-runner
```

> [B] "If you've heard of the 'three pillars of observability' — metrics, logs, traces — we have all three, and they all connect via Juju relations."

---

### Slide 16 — Deployment is one command
> "One of my favourite things about this system: deploying a full self-hosted runner fleet takes about five minutes."

Show the command, walk through the config options briefly.

> "And then to connect the image builder and Grafana:"

```bash
juju integrate github-runner-image-builder github-runner
juju integrate grafana-agent github-runner
```

> "Juju handles the wiring. The charms negotiate what they need from each other through relations."

Optional: show `juju status` output with charms in Active/Idle state and mention what that means.

---

## Section 4 — Lessons Learned (5 min)

### Slide 17 — What worked really well
Be genuine and enthusiastic here.

> "Honestly? The ephemeral VM model just *works*. We've had zero cross-job contamination incidents since switching. That alone was worth it."

The Juju operator model shone when we needed to change the observability stack — we just swapped a relation and the charms negotiated the rest.

Ubuntu as the runner OS: predictable behaviour, well-supported packages, snaps available for tooling.

---

### Slide 18 — Surprising failure modes
Be honest — this is what the audience most wants to hear.

> "Here's what bit us that we didn't expect."

**VM pool exhaustion**: during a CI spike (e.g., many PRs opened at once), the OpenStack quota ran out. Jobs queued indefinitely. We now monitor OpenStack quota utilisation and alert before we hit the ceiling.

**Webhook ordering**: GitHub doesn't guarantee webhook delivery order. A "job completed" event arrived before the "job queued" event in some edge cases. RabbitMQ's durable queues helped, but the planner had to be idempotent.

**Image freshness**: we once ran with a 3-week-old image and hit package-not-found errors because the Ubuntu package index was stale. Now we run image builds on a cron, not just on demand.

**GitHub API rate limits**: at scale, the charm makes many GitHub API calls. We had to move from PAT to GitHub App auth to get higher rate limits and avoid 429 errors at peak.

---

### Slide 19 — Things we'd do differently
> "With hindsight:"

- **Observability-first**: we added Grafana dashboards reactively, when incidents showed us blind spots. Should have been on day one.
- **Runbooks**: on-call engineers needed a runbook for "VM pool exhausted" and "webhook gateway down". Writing these retrospectively is harder than writing them during the build.
- **Image smoke tests**: we added automated smoke tests for new runner images after one bad image made it to production. Test the image like you test code.

> "None of these are specific to this system — they're lessons any infrastructure team will recognise."

---

### Slide 20 — Tips for teams adopting self-hosted runners
Practical, actionable. This is what people will tweet.

1. **Start with one repo**: deploy to a test repo, run for a week, understand the behaviour before expanding.
2. **Use ephemeral runners, even if you can't use OpenStack**: Docker-based ephemeral runners are better than reusable ones.
3. **Never run self-hosted runners on public repos**: GitHub warns against this. Treat it as a hard rule.
4. **Isolate the runner network**: separate OpenStack project, separate security groups. Don't share with production.
5. **Monitor the reconciliation loop**: a stuck reconciliation is your first sign something is wrong.

---

## Section 5 — Takeaways + Q&A (5 min)

### Slide 21 — How to get started
> "Everything I've shown you is available today."

Read out the links and explain each briefly. Emphasise that the charms on Charmhub are the exact same ones Canonical runs in production.

---

### Slide 22 — What you can take home today
Read these slowly. Let each land.

> "Self-hosted runners are worth the investment — but only if you do them right."
> "Ephemerality is a security decision, not just a convenience."
> "The Juju operator pattern makes infrastructure feel like software."
> "Ubuntu and open source are the foundation — no vendor lock-in, anywhere in this stack."

---

### Slide 23 — Q&A
Likely questions to prepare for:
- **"Does this work with GitLab CI?"** — The charms are GitHub-specific, but the ephemeral-VM principle applies anywhere.
- **"What about cost — isn't spinning up a VM per job expensive?"** — VM boot time with pre-baked images is fast. The cost trade-off vs. GitHub-hosted runners depends on job volume; at scale, on-prem OpenStack is cheaper.
- **"Can we use AWS/Azure instead of OpenStack?"** — OpenStack is what Canonical uses internally, but the operator pattern is general. Community contributions welcome.
- **"Is Juju hard to learn?"** — Getting started with `juju deploy` takes an afternoon. Building charms from scratch takes more time, but the docs and `ops` library are solid.
- **"What happens if the planner goes down?"** — RabbitMQ queues are durable. Events wait until the planner recovers. Jobs in flight complete on their existing VMs.
