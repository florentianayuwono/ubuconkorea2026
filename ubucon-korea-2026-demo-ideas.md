# UbuCon Korea 2026 — Demo Ideas

**Talk:** Ephemeral by Design: How Canonical Runs Self-Hosted GitHub Actions Runners with Ubuntu and Juju

---

## Option A: Live Demo (High Impact, Higher Risk)

**Best for:** Slide 16 (Deployment) and Slide 13 (Reconciliation loop)
**Risk:** Requires network, Juju controller, and OpenStack access from the venue

### What to show:
1. **`juju status`** — show the running deployment with charms in Active/Idle state
   ```
   App                           Version  Status  Scale  Charm
   github-runner                 ...      active      1  github-runner
   github-runner-image-builder   ...      active      1  github-runner-image-builder
   grafana-agent                 ...      active      1  grafana-agent
   ```
2. **`juju run github-runner/0 reconcile-runners`** — trigger a reconciliation live, show output
3. **`juju config github-runner base-virtual-machines=3`** — scale up live
4. **GitHub UI** — show the Runners tab in a GitHub repo Settings page, showing runners appear/disappear
5. **`juju config github-runner base-virtual-machines=0`** — scale back down at the end

**Tip:** Pre-deploy the model before the talk. The demo is just running a few commands against an already-running deployment.

**Fallback plan:** Have recorded terminal output (asciinema recordings) ready if the network fails.

---

## Option B: Screenshot Walkthrough (Safe, Recommended)

**Best for:** Every section. Prepare a "demo reel" of screenshots embedded in your slides.

### Screenshot set to prepare:

#### 1. `juju status` output — show the model
```
App                           Version  Status  Scale  Charm
github-runner                          active      1  github-runner
github-runner-image-builder            active      1  github-runner-image-builder
grafana-agent                          active      1  grafana-agent
rabbitmq                               active      1  rabbitmq-k8s
postgresql                             active      1  postgresql-k8s
webhook-gateway                        active      1  webhook-gateway-operator
planner                                active      1  planner-operator

Unit                          Workload  Agent   Address    Message
github-runner/0*              active    idle    10.x.x.x   5 runners, 2 active
```
**Where:** Slide 16 (Deployment is one command)

#### 2. GitHub repo Settings → Actions → Runners
- Show 3–5 self-hosted runners listed as "Idle" or "Active"
- Show the runner labels (e.g., `self-hosted`, `linux`, `x64`, custom labels)
- Highlight: "These are the Ubuntu VMs Juju created"
**Where:** Slide 13 (reconciliation loop) or Slide 16

#### 3. OpenStack Horizon — Instance list
- Show VMs named `github-runner-*` in the instance list
- Show Created timestamp: seconds ago (fast boot time!)
- Optional: show VMs being created and destroyed between job runs
**Where:** Slide 12 (full architecture) or Slide 13

#### 4. Grafana dashboard — Runner metrics
- Runner count over time (graph)
- Job queue depth
- Reconciliation duration
- The dashboards are in `github-runner-operators/runner_grafana_dashboards/`
**Where:** Slide 15 (Observability)

#### 5. GitHub Actions job log — "Runs on" info
- Show a GitHub Actions job log with the runner name and OS info at the top:
  ```
  Runner name: 'github-runner-abc123'
  Runner group name: 'Default'
  Machine name: 'ip-10-x-x-x'
  Operating System
    Ubuntu
    24.04.2
    LTS
  ```
- This makes it viscerally real: "This job ran on an Ubuntu VM that no longer exists"
**Where:** Slide 7 (Ephemerality as a security primitive)

#### 6. `juju config` command
- Show a terminal with `juju config github-runner allow-external-contributor=false`
- Then `juju config github-runner` to show the running config
**Where:** Slide 14 (Security controls)

#### 7. GitHub Actions workflow YAML using self-hosted runner
```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, ubuntu-24.04]
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: make test
```
- Simple, clean. "The workflow author just adds `self-hosted` to `runs-on`."
**Where:** Slide 2 (What is GitHub Actions) or Slide 16

---

## Option C: Architecture Diagram Walkthrough (Interactive)

**Best for:** Slide 12 (Full architecture)

### Approach:
Use an **animated/step-by-step version** of the architecture diagram rather than showing it all at once.

Build the diagram incrementally:
1. Start with just GitHub on the left
2. Add `webhook-gateway` ← first arrow appears
3. Add `RabbitMQ` ← second arrow
4. Add `planner` + `PostgreSQL`
5. Add `github-runner` charm
6. Add `OpenStack` + Ubuntu VM
7. Add the return arrow (job result back to GitHub)
8. Add COS/Grafana floating above

**Tools for this:**
- PowerPoint/Keynote with animations
- [Excalidraw](https://excalidraw.com/) — free, open source, export as PNG/SVG for slides
- [draw.io / diagrams.net](https://diagrams.net/) — free, integrates with Google Drive

**Mermaid source** (for reference — see architecture diagram file):
The architecture diagram file has the Mermaid code you can render in any Mermaid-compatible tool.

---

## Recommended Demo Strategy

For a 30-minute talk at UbuCon Korea:

| Slide | Demo Element | Type |
|---|---|---|
| Slide 2 | GitHub Actions YAML | Code snippet |
| Slide 7 | Job log showing Ubuntu VM info | Screenshot |
| Slide 12 | Animated architecture diagram | Animated slide |
| Slide 13 | `juju status` output + reconciliation command | Screenshot or live |
| Slide 15 | Grafana dashboard | Screenshot |
| Slide 16 | `juju deploy` command + `juju status` | Code snippet + screenshot |

**Recommendation:** Use screenshots for safety, but have a live terminal ready in the background. If the talk is going well and time permits, you can switch to live for slide 16's deployment command — it's short and low-risk.

---

## Asciinema Recordings to Prepare (Optional but Impressive)

[asciinema](https://asciinema.org/) records terminal sessions as SVG/JSON that play back in the browser or embed in slides. Prepare these:

1. `juju status` — showing the active model
2. `juju run github-runner/0 reconcile-runners` — reconciliation output
3. `juju config github-runner base-virtual-machines=5` → `juju status` — scale-up
4. `juju config github-runner allow-external-contributor=false` — security config

These play back perfectly even without internet and look polished.
