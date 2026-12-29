# tts.raizhost.com

A self-hosted PDF reader that reads books aloud and remembers where you stopped. Speech comes from a private GPU computer when it is on, and from two CPU pods in the cluster when it is not.

[![CI](https://github.com/JadenRazo/tts-raizhost/actions/workflows/ci.yml/badge.svg)](https://github.com/JadenRazo/tts-raizhost/actions/workflows/ci.yml)

[![One Linux server runs Caddy, a one-node k3s cluster and PostgreSQL. The web pod asks a private GPU computer first and uses two CPU pods when the GPU is away](https://cdn.jsdelivr.net/gh/JadenRazo/tts-raizhost@4d2b279d0d1f74e5996a54c0eb9ef4e921f6e57d/docs/diagrams/architecture.png)](docs/diagrams/architecture.svg)

> **What this repository shows:** the application, both speech services, Kubernetes manifests, alerts, a dashboard, tests and runbooks. It holds no credentials, no DNS or front-door configuration and no uptime history. The site is access-controlled, and its existence is not offered as proof of availability or scale.

## At a glance

- The GPU and CPU speech services answer the same HTTP contract, and tests compare it.
- A circuit breaker probes the GPU every 60 seconds. Three failed probes in a row switch to the CPU, one good probe switches back.
- Finished sentences are kept in a cache named by voice, speed and text, so a sentence is made only once.
- PDF text is taken out in the reader's own browser. No document goes to an outside parser.
- Containers run without root, with a read-only file system, no extra capabilities and no Kubernetes API token.
- The breaker rules are proven by unit tests. A failover on the live system has not been recorded.

## Architecture

| Part | What it does |
| --- | --- |
| Browser | Shows the PDF, takes out the text, plays sound. A strong device can also run the voice model itself |
| Caddy | HTTPS front door on the server. Its configuration is not in this repository |
| `tts-web` | Next.js app: sign-in, books, reading position, audio cache, choice of speech backend |
| `tts-kokoro` | Service with two CPU pods, FastAPI and ONNX Runtime |
| GPU computer | FastAPI and PyTorch with CUDA, reachable only over Tailscale |
| PostgreSQL | Accounts, books, sentences, settings and position |
| Monitoring | Prometheus metrics and OpenTelemetry traces, received by a stack outside this repository |

The layout is for one server. Books, cached audio and model files are on the node's disk, and the web pod uses the host network. That is a deliberate limit, not a highly available design. See [architecture and trust boundaries](docs/architecture.md).

## What happens when you press play

[![A sentence is looked up in the cache, then made by the GPU backend, or by the CPU backend when the GPU cannot be reached. A separate probe opens and closes the circuit breaker](https://cdn.jsdelivr.net/gh/JadenRazo/tts-raizhost@4d2b279d0d1f74e5996a54c0eb9ef4e921f6e57d/docs/diagrams/request-path.png)](docs/diagrams/request-path.svg)

1. The app checks that you are signed in and may read this book.
2. If the sentence is in the audio cache, it plays at once.
3. If not, it counts against a daily limit, 200,000 characters by default.
4. The active backend makes the audio. The browser hears it while the cache keeps a copy.
5. If the GPU cannot be reached, the same request is tried once on the CPU. If a backend answers "busy" or with an error, the reader gets that error and can try again.
6. Separately, a probe asks the GPU for its health and for a first piece of sound. Only this probe changes the active backend, never a single request.
7. While the CPU is active, new sentences skip the GPU and rendering whole books ahead of time is paused.

## Problems solved

**A half-ready speech service looked healthy.** A backend can accept a connection and still produce no sound. The health check now answers 503 until the model is loaded, and the probe also waits for the first byte of real audio before it trusts the GPU.

**Still open: application logs did not reach Loki.** Seen on 29 April 2026. The pods wrote logs, but Loki returned none. Metrics and traces kept working. The cause was not proven, so the [incident review](deploy/runbooks/loki-promtail-gap.md) lists guesses as guesses.

## Reliability

[Reliability contract](docs/reliability.md) separates provisional targets from evidence. The repository proves the breaker's behavior in tests and defines alerts and runbooks. It does **not** publish a sustained availability window or a completed live backend-failure drill.

The safe exercise plan is in [backend failover](docs/exercises/backend-failover.md), the response steps in the [backend failure runbook](deploy/runbooks/backend-failure.md).

## Verification

CI only reviews and has no deployment credentials. It runs:

- unit tests for the probe and the breaker
- type checks, lint and a production Next.js build
- contract tests for both speech services and a Python syntax check
- Kustomize rendering
- a check that every GitHub Action is pinned

Run the light checks on your computer:

```bash
cd apps/web
npm ci
npm test
npm run typecheck

cd ../..
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s services/kokoro/tests -p 'test_*.py'
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s services/kokoro-gpu/tests -p 'test_*.py'
```

The full web build needs the made-up environment values in `.github/workflows/ci.yml`. To run the app you also need PostgreSQL and real secrets. Start with [apps/web/.env.example](apps/web/.env.example).

## Deployment boundary

GitHub Actions does not build images for release, publish, deploy or change the cluster. The manifests use local image tags with `imagePullPolicy: Never`. A real release process would build fixed images, record digests and SBOMs, update a separate environment configuration through review and check the rollout. Those controls are future work.

Do not apply these manifests unchanged to another cluster. They expect outside secrets, local storage paths, host networking, monitoring CRDs and OpenTelemetry parts that are not set up here.

## Repository map

| Path | Content |
| --- | --- |
| `apps/web/` | Next.js 15, TypeScript, Better Auth, Drizzle, PDF reader, cache and backend choice |
| `services/kokoro/` | CPU speech service |
| `services/kokoro-gpu/` | GPU speech service for a private Windows computer |
| `deploy/k8s/` | Kustomize resources, monitors, tracing and alert rules |
| `deploy/grafana/` | Dashboard as JSON |
| `deploy/runbooks/` | Procedures and the open logging incident |
| `docs/` | [Architecture](docs/architecture.md), [decisions](docs/decisions.md), [reliability](docs/reliability.md) and the exercise plan |

## Security and privacy

Uploaded PDFs, reading history, sign-in material and recovery codes are sensitive. This public repository contains placeholders only. See [SECURITY.md](SECURITY.md) for reporting and scope.

An early notebook about the host and a deployment plan were removed from the current tree, because they showed details of the server and no longer matched the code. The decisions that still matter are in [docs/decisions.md](docs/decisions.md).

## License

MIT for original project code. Bundled and downloaded third-party material keeps its own license, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
