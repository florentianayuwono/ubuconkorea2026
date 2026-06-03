# UbuCon Korea 2026 — Talk Submission Spec

## Submission details

- **Conference:** UbuCon Korea 2026
- **CFP deadline:** 5 June 2026
- **Track:** Infrastructure and Cloud (`infra_cloud`)
- **Session type:** Talk (30 min)
- **Target audience:** Mixed (beginners to professional users)

---

## Title

**Ephemeral by Design: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju**

---

## Abstract (for CFP submission)

What happens when a CI runner is reused between jobs? Secrets linger in the environment,
caches can be poisoned, and a compromised build can affect the next team that uses the same
machine. The answer Canonical found was simple in concept but fascinating in implementation:
every GitHub Actions job gets its own fresh Ubuntu virtual machine — and that VM is destroyed
when the job ends.

In this talk, we'll walk through why Canonical needed self-hosted GitHub Actions runners, what
security challenges motivated an ephemeral-VM approach, and how we built a production system
using entirely open source tools: Juju charms, OpenStack, Ubuntu runner images, RabbitMQ,
PostgreSQL, and the Canonical Observability Stack.

You'll see how the Juju operator model makes it possible to compose infrastructure from building
blocks — webhook gateway, job planner, runner manager — each modelled as a charm with explicit
relations and lifecycle hooks. We'll share architecture decisions, surprising failure modes, and
practical lessons for teams considering self-hosted runners.

Whether you're new to CI/CD or a seasoned DevOps engineer, you'll leave with a concrete picture
of how open source Linux infrastructure can power secure, scalable developer workflows — and a
link to the charms on Charmhub if you want to try it yourself.

---

## Audience prerequisites

- Basic familiarity with CI/CD concepts (what a pipeline/job is)
- No prior Juju or OpenStack knowledge required

---

## Talk outline (30 min)

| Section | Time | Content |
|---|---|---|
| 1. The CI problem | 5 min | Why teams use GitHub-hosted runners; why Canonical needed self-hosted (scale, cost, data residency). Brief intro to GitHub Actions for beginners. |
| 2. The security wake-up call | 5 min | Reusable runner risks: secrets in env, cache poisoning, supply chain. The insight: ephemerality as a security primitive. |
| 3. What we built | 10 min | Open source stack: Ubuntu runner images (image-builder charm), OpenStack VMs, Juju charms (runner, planner, webhook-gateway), RabbitMQ, PostgreSQL, COS/Grafana. High-level architecture diagram walkthrough. |
| 4. Lessons learned | 5 min | Surprising failure modes, what we'd do differently, tips for teams adopting self-hosted runners. |
| 5. Takeaways + Q&A | 5 min | How to get started (charmhub.io/github-runner), community, open source contributions. |

---

## Open source technologies featured

- **Ubuntu** — runner VM base OS, custom images via `github-runner-image-builder`
- **Juju** — operator/charm framework orchestrating all components
- **OpenStack** — VM pool for ephemeral runner provisioning
- **RabbitMQ** — durable async event delivery (webhook → planner)
- **PostgreSQL** — job state storage in the planner
- **Canonical Observability Stack (COS)** — Grafana + Prometheus metrics + OpenTelemetry traces

---

## Key repos (reference)

- `github-runner-operator` — main runner Juju charm (Python/Ops)
- `github-runner-operators` — monorepo: planner-operator + webhook-gateway-operator (Go)
- `github-runner-image-builder-operator` — custom Ubuntu image builder charm
- `repo-policy-compliance` — policy enforcement charm

---

## Structural angle

Journey narrative (Option B):
- Problem → Security wake-up → Solution (open source stack) → Lessons → Call to action
- Security motivation is the story's turning point, not the opener
- Architecture kept at a digestible level for mixed audience
