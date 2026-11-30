# 0002. One repository per service, shared through a container contract

- Status: accepted
- Date: 2026-11-09

## Context

The brief requires "Code on GitHub (1 repo per service)", and the professor reviews the
commit history of each repository. The team also wants:

- the same pull request template, CI checks and deployment for every service
- the same `CLAUDE.md` rules in every repository
- the freedom to write services in different languages

GitHub reads `.github/` only from the repository itself or from the organization's special
`.github` repository. Claude Code reads `CLAUDE.md` only from the repository on disk. Neither
can load files from another repository, such as this hub.

## Decision

### Repositories

| Repository               | Holds                                                                                                                                                                                  |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Horizon-Social-Network` | the hub: full `CLAUDE.md`, ADRs, `hsn-openapi.yml` (the only edited copy, tagged `api-vX.Y.Z`), deployment config (Kubernetes or Compose, Istio, Prometheus rules, Grafana dashboards) |
| `.github`                | organization defaults: pull request template, issue templates, the reusable CI workflow and its caller template                                                                        |
| `hsn-service-template`   | a GitHub template repository that every service repository is created from                                                                                                             |
| `hsn-user-service`       | auth, profiles and connections (PostgreSQL)                                                                                                                                            |
| `hsn-post-service`       | posts, likes, comments and shares (MongoDB)                                                                                                                                            |
| `hsn-feed-service`       | news feed and SSE stream (Redis)                                                                                                                                                       |
| `hsn-frontend-web`       | web client                                                                                                                                                                             |
| `hsn-frontend-mobile`    | mobile client                                                                                                                                                                          |

### What is shared, and how

| What                                                                      | Lives in               | How a service gets it                                                                                                                                              |
| ------------------------------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Pull request and issue templates                                          | `.github`              | GitHub applies them by default to every repository without its own                                                                                                 |
| CI pipeline                                                               | `.github`              | a small caller workflow, created from the "Horizon container CI" workflow template: `uses: Horizon-Social-Network/.github/.github/workflows/container-ci.yml@main` |
| API contract                                                              | hub                    | fetched at a pinned release tag; types generated from it                                                                                                           |
| Full `CLAUDE.md`, ADRs, deployment                                        | hub                    | not copied; service `CLAUDE.md` points to the hub                                                                                                                  |
| Service `CLAUDE.md`, CI caller, Dockerfile, `.gitignore`, `.editorconfig` | `hsn-service-template` | copied once, when the repository is created with "Use this template"                                                                                               |

The hub `CLAUDE.md` is the source of truth for the shared sections. When one changes, update
`hsn-service-template` and every service copy in the same week.

No shared code library. Each service generates its API types from `hsn-openapi.yml` and
defines the few Redis Streams event types itself, following ADR 0001. Extract a package only
when real duplication appears.

### The container contract

CI and deployment never depend on a service's language. Every backend service must:

1. Have a multi-stage `Dockerfile` with a `test` stage that runs its lint and unit tests, and a
   final runtime stage. `docker build --target test .` passing means the checks passed.
2. Publish its image to GitHub Container Registry, tagged with the commit SHA.
3. Read all configuration and secrets from environment variables.
4. Expose `GET /healthz` (liveness), `GET /readyz` (readiness) and `GET /metrics`
   (Prometheus) on its own port.
5. Serve JSON over HTTP as defined in `hsn-openapi.yml`, with RFC 9457 errors.
6. Publish and consume Redis Streams events in the shape ADR 0001 defines.

The shared CI workflow therefore runs the same steps for every service: build the `test`
stage, build the runtime image, and push it to GHCR on `main`. Kubernetes manifests, Istio routes,
Prometheus rules and Grafana dashboards are the same for every service. Request rate, error
rate and latency come from the Istio sidecar, so SLIs need no per-language code.

### Languages

- At most two backend languages across the project.
- A service may use a language other than the first one only with a stated reason, recorded
  in its own ADR.
- Every service needs at least two team members able to review and explain it.

## Consequences

- One CI definition to fix and one deployment model to operate, whatever the language.
- Each repository keeps its own commit history, as the brief and the grading require.
- `CLAUDE.md` content is copied, so it can drift. The hub copy wins; the template makes the
  initial copy cheap.
- Code that cannot be shared across languages is written once per language: JWT verification
  and the event types.
- Coverage reports and other language-specific outputs need an extra step in that
  repository's CI, or an optional input on the shared workflow.
- A cross-repository API change goes through the spec first: change `hsn-openapi.yml` in
  the hub, tag the merge `api-vX.Y.Z`, then each affected repository moves to the new tag and
  implements it in its own pull request.

## When to revisit

- A real piece of logic is duplicated across three or more services: extract a package and
  publish it to GitHub Packages.
- The `CLAUDE.md` copies drift often: add a hub workflow that opens a pull request in each
  service repository when the shared sections change.

## Options considered

- **A monorepo.** Rejected: the brief requires one repository per service.
- **All `.github` files in the hub.** Rejected: GitHub ignores another repository's
  `.github/` folder, and the organization `.github` repository also offers workflow templates.
- **The API spec in a repository of its own.** Rejected: one more repository to keep in
  sync for a single file. `api-vX.Y.Z` tags in the hub give consumers the same pinned
  versions.
- **A copy of the spec edited in each consumer.** Rejected: copies drift silently.
- **`CLAUDE.md` imported from the hub with `@../Horizon-Social-Network/CLAUDE.md`.** Rejected:
  it only works when every member clones the repositories side by side, and it silently loads
  nothing otherwise.
- **The hub as a git submodule in every service.** Rejected: submodule upkeep in six
  repositories for one file.
- **A per-language CI workflow.** Rejected: the Dockerfile `test` stage gives one workflow for
  every language.
