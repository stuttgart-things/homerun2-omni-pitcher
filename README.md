# homerun2-omni-pitcher

A Go HTTP microservice that accepts JSON messages via `POST /pitch` and enqueues them into Redis Streams using [homerun-library](https://github.com/stuttgart-things/homerun-library).

[![Build & Test](https://github.com/stuttgart-things/homerun2-omni-pitcher/actions/workflows/build-test.yaml/badge.svg)](https://github.com/stuttgart-things/homerun2-omni-pitcher/actions/workflows/build-test.yaml)
[![Docs](https://img.shields.io/badge/docs-pages-blue)](https://stuttgart-things.github.io/homerun2-omni-pitcher/)

## API Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/health` | `GET` | None | Health check (returns version, commit, date) |
| `/metrics` | `GET` | None | Prometheus exposition (counters/histograms partitioned by source + severity, Go runtime metrics) |
| `/pitch` | `POST` | Bearer token or JWT | Submit a message to Redis Streams or file |
| `/pitch/grafana` | `POST` | Bearer token or JWT | Accept Grafana webhook alerts and enqueue as messages |
| `/pitch/alertmanager` | `POST` | Bearer token or JWT | Accept Alertmanager webhook alerts (v4 payload) and enqueue as messages |
| `/pitch/github` | `POST` | Bearer token or JWT | Accept GitHub webhook events and enqueue as messages |

<details>
<summary><b>Pitch a message</b></summary>

```bash
curl -X POST http://localhost:8080/pitch \
  -H "Authorization: Bearer <YOUR_AUTH_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Deployment Notification",
    "message": "Service xyz deployed successfully",
    "severity": "success",
    "author": "ci-pipeline",
    "system": "demo-system",
    "tags": "deployment,production,success",
    "assigneeaddress": "ops-team@example.com",
    "assigneename": "Ops Team",
    "artifacts": "docker://registry.example.com/xyz:1.0.0",
    "url": "http://example.com/deployment/xyz"
  }'
```

Response:

```json
{
  "objectId": "550e8400-e29b-41d4-a716-446655440000-demo-system",
  "streamId": "messages",
  "status": "success",
  "message": "Message successfully enqueued"
}
```

</details>

<details>
<summary><b>Message fields</b></summary>

| Field | Required | Description | Default |
|-------|----------|-------------|---------|
| `title` | Yes | Short title of the message | - |
| `message` | Yes | The actual message content | - |
| `severity` | No | Severity level (info, warning, error, success) | `info` |
| `author` | No | Creator of the message | `unknown` |
| `timestamp` | No | ISO-8601 timestamp | Current time |
| `system` | No | Originating system | `homerun2-omni-pitcher` |
| `tags` | No | Comma-separated list of tags | - |
| `assigneeaddress` | No | Email or address of the assignee | - |
| `assigneename` | No | Name of the assignee | - |
| `artifacts` | No | Related artifacts (e.g., container image) | - |
| `url` | No | Related URL | - |
| `payload` | No | Structured source object as JSON (e.g. a Kubernetes object), stored as nested JSON in the Redis document, at most 256 KiB. Requires homerun-library ≥ v4.6.0 (#214) | - |

</details>

<details>
<summary><b>Pitch from Grafana alerts</b></summary>

Configure a [Grafana webhook contact point](https://grafana.com/docs/grafana/latest/alerting/configure-notifications/manage-contact-points/integrations/webhook-notifier/) to send alerts to `/pitch/grafana`:

```bash
# Grafana webhook URL
https://<pitcher-host>/pitch/grafana

# Required header in Grafana contact point config
Authorization: Bearer <YOUR_AUTH_TOKEN>
```

Each alert in the payload is mapped to a `homerun.Message`:

| Grafana field | Message field |
|---|---|
| `labels.alertname` | `title` |
| `annotations.summary` / `description` | `message` |
| `labels.severity` + `status` | `severity` |
| `startsAt` | `timestamp` |
| `receiver` | `system` |
| `dashboardURL` / `panelURL` / `generatorURL` | `url` |
| remaining labels | `tags` |

Response:

```json
{
  "status": "success",
  "message": "2 of 2 alerts enqueued",
  "results": [
    {"objectId": "...", "streamId": "messages", "status": "success", "message": "Alert abc123 enqueued"}
  ],
  "errors": []
}
```

</details>

<details>
<summary><b>Pitch from Alertmanager</b></summary>

Add a [webhook receiver](https://prometheus.io/docs/alerting/latest/configuration/#webhook_config) that points at `/pitch/alertmanager`:

```yaml
receivers:
  - name: msteams
    webhook_configs:
      - url: https://<pitcher-host>/pitch/alertmanager   # ?group=true: one message per group
        send_resolved: true
        http_config:
          authorization:
            credentials: <YOUR_AUTH_TOKEN>
```

Each alert in the payload is mapped to a `homerun.Message`:

| Alertmanager field | Message field |
|---|---|
| `labels.alertname` | `title` |
| `annotations.summary` / `description`, then `commonAnnotations` | `message` (`Resolved: ` prefixed when resolved) |
| `labels.severity` (`critical`/`page`, `warning`, `info`); `success` when resolved | `severity` |
| `startsAt`; `endsAt` when resolved | `timestamp` |
| `receiver` | `system` |
| `generatorURL`, else `externalURL` | `url` |
| `status`, `fingerprint`, remaining labels (sorted) | `tags`: `status=firing\|resolved,fingerprint=<fp>,<label>=<value>,…` |

`author` is `alertmanager`. The `status` and `fingerprint` tags let a consumer
tell a resolution from its alert and pair the two (the notification-catcher's
cards, homerun2-notification-catcher#71). A comma in a label value becomes `;`,
so it cannot split the tags.

`?group=true` pitches one message per notification group instead: the common
labels and annotations, the highest severity of the firing alerts, `success`
when the group is resolved, and the tags `status=…,alerts=<n>`.

The response has the same shape as `/pitch/grafana`'s. A stream routing rule
for it needs `endpoint: /pitch/alertmanager`: a rule on `/pitch/grafana` does
not match it.

</details>

<details>
<summary><b>Pitch from GitHub webhooks</b></summary>

Configure a [GitHub webhook](https://docs.github.com/en/webhooks) on your repository or organization:

- **Payload URL**: `https://<pitcher-host>/pitch/github`
- **Content type**: `application/json`
- **Secret**: set a shared secret and configure `GITHUB_WEBHOOK_SECRET` on the pitcher

Supported events: `push`, `pull_request`, `issues`, `release`, `workflow_run` (unknown events are accepted with generic mapping).

| GitHub field | Message field |
|---|---|
| event-specific title | `title` |
| event body/description | `message` |
| action/conclusion | `severity` |
| sender.login / pusher | `author` |
| repository.full_name | `system` |
| repository topics | `tags` |
| resource HTML URL | `url` |

Severity mapping: merged PRs and successful workflows → `success`, workflow failures → `critical`, workflow cancelled → `warning`, everything else → `info`.

</details>

## Deployment

<details>
<summary><b>Download binary from releases</b></summary>

Pre-built binaries are available for Linux and macOS (amd64/arm64) on the [Releases](https://github.com/stuttgart-things/homerun2-omni-pitcher/releases) page.

```bash
# Download latest release (example: linux amd64)
VERSION=$(gh release view --json tagName -q .tagName)
curl -Lo homerun2-omni-pitcher.tar.gz \
  "https://github.com/stuttgart-things/homerun2-omni-pitcher/releases/download/${VERSION}/homerun2-omni-pitcher_${VERSION#v}_linux_amd64.tar.gz"

tar xzf homerun2-omni-pitcher.tar.gz
chmod +x homerun2-omni-pitcher

# Run with Redis
export REDIS_ADDR=localhost REDIS_PORT=6379 REDIS_STREAM=messages AUTH_TOKEN=mysecret
./homerun2-omni-pitcher
```

</details>

<details>
<summary><b>Container image (ko / ghcr.io)</b></summary>

The container image is built with [ko](https://ko.build) on top of `cgr.dev/chainguard/static` and published to GitHub Container Registry.

```bash
# Pull the image
docker pull ghcr.io/stuttgart-things/homerun2-omni-pitcher:<tag>

# Run with Docker
docker run -p 8080:8080 \
  -e REDIS_ADDR=redis -e REDIS_PORT=6379 \
  -e REDIS_STREAM=messages -e AUTH_TOKEN=mysecret \
  ghcr.io/stuttgart-things/homerun2-omni-pitcher:<tag>
```

</details>

<details>
<summary><b>Deploy full stack via Flux (recommended)</b></summary>

The [homerun2 Flux app](https://github.com/stuttgart-things/flux/tree/main/apps/homerun2) deploys the complete stack (Redis Stack + omni-pitcher + core-catcher) into a shared namespace using Kustomize Components.

```yaml
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: homerun2-flux
  namespace: flux-system
spec:
  interval: 1h
  retryInterval: 1m
  timeout: 5m
  sourceRef:
    kind: GitRepository
    name: flux-apps
  path: ./apps/homerun2
  prune: true
  wait: true
  postBuild:
    substitute:
      HOMERUN2_NAMESPACE: homerun2-flux
      HOMERUN2_OMNI_PITCHER_VERSION: v1.2.0
      HOMERUN2_OMNI_PITCHER_HOSTNAME: pitcher
      HOMERUN2_CORE_CATCHER_VERSION: v0.5.0
      HOMERUN2_CORE_CATCHER_KUSTOMIZE_VERSION: v0.5.0-web
      HOMERUN2_CORE_CATCHER_HOSTNAME: catcher
      GATEWAY_NAME: my-gateway
      GATEWAY_NAMESPACE: default
      DOMAIN: my-cluster.example.com
      HOMERUN2_REDIS_VERSION: "17.1.4"
      HOMERUN2_REDIS_STORAGE_CLASS: nfs4-csi
    substituteFrom:
      - kind: Secret
        name: homerun2-flux-secrets
```

See the [Flux app README](https://github.com/stuttgart-things/flux/tree/main/apps/homerun2) for all variables and a complete cluster example.

</details>

<details>
<summary><b>Deploy to Kubernetes with KCL</b></summary>

KCL manifests in `kcl/` are the source of truth for Kubernetes deployment. The modular KCL modules cover: `deploy.k`, `service.k`, `ingress.k`, `secret.k`, `configmap.k`, `serviceaccount.k`, `namespace.k`, `httproute.k`.

**Render manifests locally:**

```bash
# Render with kcl CLI
kcl run kcl/ -Y tests/kcl-deploy-profile.yaml

# Render via Dagger (non-interactive)
task render-manifests-quick

# Render via Dagger (interactive, prompts for source/profile/output)
task render-manifests
```

**Deploy to a cluster using the Dagger `kubernetes-deployment` blueprint:**

```bash
# Deploy with defaults (uses Taskfile vars)
task deploy-kcl

# Deploy with custom parameters
task deploy-kcl \
  OCI_SOURCE=ghcr.io/stuttgart-things/homerun2-omni-pitcher-kustomize \
  PARAMETERS='namespace=homerun2' \
  NAMESPACE=homerun2 \
  KUBECONFIG=~/.kube/movie-scripts
```

This uses the [`kubernetes-deployment`](https://github.com/stuttgart-things/blueprints) Dagger module (v1.68.0) which renders KCL from an OCI source and applies it to the target cluster.

**Build and push kustomize base as OCI artifact:**

```bash
# Render kustomize base from KCL
task render-kustomize-base

# Push to OCI registry (interactive, prompts for tag)
task push-kustomize-base
```

</details>

<details>
<summary><b>Deploy Redis (prerequisite)</b></summary>

```bash
helmfile apply -f \
  git::https://github.com/stuttgart-things/helm.git@database/redis-stack.yaml.gotmpl \
  --state-values-set storageClass=openebs-hostpath \
  --state-values-set password="<REPLACE>" \
  --state-values-set namespace=homerun2
```

</details>

## Stream routing

By default omni-pitcher writes every message to a single Redis stream (`REDIS_STREAM`, default `messages`). Set the `ROUTES_CONFIG` env var to a YAML file path to route messages to different streams based on which endpoint received them or what they contain.

```yaml
# routes.yaml
streams:                # allowlist of valid destination streams
  - messages
  - github-events
  - grafana-alerts
  - releases
default_stream: messages  # fallback when no rule matches; must be in `streams`
routes:                   # ordered; first match wins, AND inside a rule
  - match: { endpoint: /pitch/github }
    stream: github-events
  - match: { system: grafana }
    stream: grafana-alerts
  - match: { tag_contains: release }
    stream: releases
```

Available matchers (all substring, no regex):

| Matcher | Matches against |
|---|---|
| `endpoint` | Request URL path (e.g. `/pitch/github`) |
| `system` | `Message.System` |
| `author` | `Message.Author` |
| `tag_contains` | `Message.Tags` |
| `title_contains` | `Message.Title` (list — any match wins) |

Rules are evaluated top-to-bottom; **first match wins**. Inside a rule, all declared matchers must match (**AND**). If no rule matches, the message goes to `default_stream`.

Misconfiguration fails startup. Specifically:
- `streams` must be non-empty and unique
- `default_stream` and every `routes[*].stream` must be in `streams`
- every rule must declare at least one matcher

When `ROUTES_CONFIG` is unset, the legacy single-stream behavior is preserved (everything goes to `REDIS_STREAM`). See [`examples/routes.yaml`](examples/routes.yaml) for a full example.

## PR preview environments

Every open PR against `main` carrying the `preview` label gets an ephemeral preview environment on `homerun2-dev` — omni-pitcher + redis-stack in an isolated namespace, reachable end-to-end so reviewers can pitch test events against the PR build.

| Event | What happens |
|---|---|
| **PR open / push** | CI builds + pushes `ghcr.io/stuttgart-things/homerun2-omni-pitcher:pr-<num>-<sha>` (image) and `homerun2-omni-pitcher-kustomize:pr-<num>-<sha>` (kustomize OCI, includes the HTTPRoute alongside the Service). A bot comments the preview URL. |
| **ArgoCD reconcile** (≤10m) | The `homerun2-omni-pitcher-pr-preview` ApplicationSet on `platform-sthings` picks up the PR and renders Applications targeting the `homerun2-pr-<num>` namespace on `homerun2-dev`. |
| **PR merge / close** | The ApplicationSet drops the entry → ArgoCD prunes child Apps + the PR namespace → a cleanup workflow deletes the PR-tagged GHCR package versions. |

**Preview URL pattern**: `https://omni-pr-<num>.homerun2-dev.sthings-vsphere.labul.sva.de`

**Health check**: `/health` against the URL above returns version/commit/date once the pods are Ready.

The pilot uses a shared k3s preview cluster (`homerun2-dev`) with a wildcard Gateway listener and internal-CA TLS. Reviewers need the `cluster-ca` trusted to suppress browser warnings, or accept the self-signed prompt.

Catalog (where the preview chart lives): [`stuttgart-things/argocd` → `apps/homerun2/install`](https://github.com/stuttgart-things/argocd/tree/main/apps/homerun2/install). Tracking issue: [#108](https://github.com/stuttgart-things/homerun2-omni-pitcher/issues/108).

## Development

<details>
<summary><b>Dev mode (no Redis needed)</b></summary>

Run the pitcher without Redis using file mode — messages are written as JSON lines to a local file:

```bash
PITCHER_MODE=file AUTH_TOKEN=test go run .
```

Messages are appended to `pitched.log` by default. Override with `PITCHER_FILE`:

```bash
PITCHER_MODE=file PITCHER_FILE=my-output.log AUTH_TOKEN=test go run .
```

Test it:

```bash
# Health check
curl http://localhost:8080/health

# Pitch a message
curl -X POST http://localhost:8080/pitch \
  -H "Authorization: Bearer test" \
  -H "Content-Type: application/json" \
  -d '{"title": "test", "message": "hello from dev mode"}'

# View pitched messages
cat pitched.log | jq .
```

</details>

<details>
<summary><b>Project structure</b></summary>

```
main.go                    # Entrypoint, routing, graceful shutdown
internal/
  banner/                  # Animated startup banner (Bubble Tea)
  config/                  # Env-based config loading, slog setup
  handlers/                # HTTP handlers (pitch, health)
  middleware/              # Auth (token + JWT/JWKS), request logging
  models/                  # Response structs
  pitcher/                 # Pitcher interface (Redis + File backends)
kcl/                       # Kubernetes manifests (modular KCL)
.dagger/homerun2-omni-pitcher/   # CI functions (Lint, Build, Test, Scan)
.ko.yaml                   # ko build configuration
Taskfile.yaml              # Task runner
```

</details>

<details>
<summary><b>Configuration reference</b></summary>

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | HTTP server port | `8080` |
| `PITCHER_MODE` | Backend mode: `redis` or `file` | `redis` |
| `PITCHER_FILE` | Output file path (file mode only) | `pitched.log` |
| `REDIS_ADDR` | Redis server address | `localhost` |
| `REDIS_PORT` | Redis server port | `6379` |
| `REDIS_PASSWORD` | Redis password | (empty) |
| `REDIS_STREAM` | Redis stream name | `messages` |
| `REDIS_SEARCH_INDEX` | RediSearch index name (enables dual-write) | (empty = disabled) |
| `REDIS_STARTUP_TIMEOUT` | How long startup retries Redis before exiting (Go duration) | `120s` |
| `GITHUB_WEBHOOK_SECRET` | HMAC secret for GitHub webhook signature validation | (empty = skip) |
| `AUTH_MODE` | Auth mode: `token` or `jwt` | `token` |
| `AUTH_TOKEN` | Bearer token (token mode) | (required) |
| `JWT_JWKS_URL` | JWKS endpoint URL (jwt mode) | (required) |
| `JWT_ISSUER` | Expected JWT issuer (jwt mode) | (optional) |
| `JWT_AUDIENCE` | Expected JWT audience (jwt mode) | (optional) |
| `LOG_FORMAT` | Log format: `json` or `text` | `json` |
| `LOG_LEVEL` | Log level: `debug`, `info`, `warn`, `error` | `info` |
| `LOG_HEALTH_CHECKS` | Log `/health` probe requests (`true`/`false`) | `false` |
| `MAX_BODY_BYTES` | Max accepted request body on `/pitch*` (bytes); oversized requests get `413` | `1048576` (1 MiB) |

</details>

<details>
<summary><b>CI/CD and release process</b></summary>

Releases are fully automated via GitHub Actions and [semantic-release](https://semantic-release.gitbook.io/).

**Workflow chain on merge to `main`:**

1. **Build, Push & Scan Container Image** — builds the container image with ko, pushes it, then scans it with Trivy (`HIGH,CRITICAL`). The scan is currently **report-only** — findings are uploaded as a `trivy-image-report-*` artifact but do not fail the build; see [#158](https://github.com/stuttgart-things/homerun2-omni-pitcher/issues/158)
2. **Release** (triggered on successful image build) — runs semantic-release which:
   - Analyzes commit messages using [conventional commits](https://www.conventionalcommits.org/)
   - `fix:` → patch bump (e.g., 1.1.2 → 1.1.3)
   - `feat:` → minor bump (e.g., 1.1.2 → 1.2.0)
   - Creates a GitHub release with changelog
   - Stages the container image to `ghcr.io` with the release tag
   - Pushes the kustomize base as OCI artifact to `ghcr.io/stuttgart-things/homerun2-omni-pitcher-kustomize`

**Trigger a release manually:**

```bash
# Via GitHub Actions UI or CLI
task trigger-release

# Local release pipeline (interactive)
task release-local
```

**Branch naming convention:**

- `fix/<issue-number>-<short-description>` — bug fixes (patch)
- `feat/<issue-number>-<short-description>` — new features (minor)
- `test/<issue-number>-<short-description>` — test-only changes (no release)

</details>

## Testing

<details>
<summary><b>Unit tests</b></summary>

Unit tests run without Redis:

```bash
go test ./...
```

</details>

<details>
<summary><b>Integration tests (Dagger + Redis)</b></summary>

Integration tests spin up a Redis service via Dagger:

```bash
task build-test-binary
```

</details>

<details>
<summary><b>Lint</b></summary>

```bash
task lint
```

</details>

<details>
<summary><b>Build and scan container image</b></summary>

```bash
task build-scan-image-ko
```

</details>

## Links

- [GitHub Pages](https://stuttgart-things.github.io/homerun2-omni-pitcher/)
- [Flux App](https://github.com/stuttgart-things/flux/tree/main/apps/homerun2)
- [Releases](https://github.com/stuttgart-things/homerun2-omni-pitcher/releases)
- [Container Images](https://github.com/stuttgart-things/homerun2-omni-pitcher/pkgs/container/homerun2-omni-pitcher)
- [homerun-library](https://github.com/stuttgart-things/homerun-library)

## License

See [LICENSE](LICENSE) file.
