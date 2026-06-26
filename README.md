# inenp-pt-dmp-backend

[![](https://img.shields.io/github/license/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend?style=for-the-badge)](LICENSE.md)
[![](https://img.shields.io/github/actions/workflow/status/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend/verify.yml?style=for-the-badge)](https://github.com/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend/actions/workflows/verify.yml)
[![](https://api.scorecard.dev/projects/github.com/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend)
[![](https://img.shields.io/github/release-date/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend?style=for-the-badge)](https://github.com/muhlba91/hochschule-burgenland-bswe-ws2024-2at-backend/releases)
[![](https://api.scorecard.dev/projects/github.com/inen-pt-group-e/inenp-pt-dmp-backend/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/inen-pt-group-e/inenp-pt-dmp-backend)

This is a reference implementation of the weather application's backend for the 2nd attempt of the "Software Management II" course at the Hochschule Burgenland in WS2024. Reused for the following Concept:

REST/data tier of the weather application — the public backend of the three-tier demo app
running on the **INENP-PT Data Management Platform**, a Kubernetes-based multi-tenant SaaS
platform built for the **MCCE — Cloud Computing Engineering** master's programme
(FH Burgenland), by group **inen-pt-group-e**.

> The platform's **main documentation entry point** is
> [`inenp-pt-dmp-platform-gitops`](https://github.com/inen-pt-group-e/inenp-pt-dmp-platform-gitops).
> On the platform this backend is deployed **per tenant** by Crossplane via GitOps.

## Purpose

Spring Boot REST backend (Java) for the weather application. On the platform every tenant
receives its own isolated instance with a dedicated PostgreSQL database (CloudNativePG)
provisioned on-the-fly by Crossplane. Database credentials and the AVWX API key are
injected **at runtime** via Kubernetes secrets / the External Secrets Operator — nothing is
hardcoded. The container image and Helm chart are published to the group's GitHub Container
Registry with SHA-pinned actions and SBOM/provenance attestations.

## API Specification

The OpenAPI specification can be found in [docs/openapi.yaml](./docs/openapi.yaml).

## Authentication / User Selection

The service does not provide authentication; users are selected by specifying their
identifier (UUID) in the request URL.

## Configuration

See [src/main/resources/application.yaml](./src/main/resources/application.yaml) for all
available and default configuration options. To run the service successfully, provide:

- `AVWX_API_KEY`: API key for the [Aviation Weather REST API](https://avwx.rest/) in the
  format `Token avwx-api-key`. Used in the `Authorization` header when calling the API.

## Development

Implemented in Java using Spring Boot, built with Gradle. Code quality is enforced by
Checkstyle, PMD, JaCoCo, PiTest, YAMLLint, Spectral, Helm Lint, Conform, CycloneDX (SBOM),
Grype and Renovate.

```shell
# test
./gradlew test jacocoTestReport jacocoTestCoverageVerification
./gradlew pitest

# lint
./gradlew checkstyleMain checkstyleTest
./gradlew pmdMain pmdTest
yamllint .
helm lint charts/*

# software bill of materials
./gradlew cycloneDxBom
grype sbom:build/reports/sbom.json

# run / build
./gradlew bootRun
./gradlew bootJar
```

Commit messages must follow
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (`conform enforce`).

## Container Image & Deployment

On the platform the backend is deployed **automatically per tenant** by Crossplane via the
GitOps repo — no manual install is required. The image is published at
`ghcr.io/inen-pt-group-e/inenp-pt-dmp-backend` and the Helm chart at
`ghcr.io/inen-pt-group-e/charts`.

For a standalone install, the provided [Helm chart](./charts/weather-app-backend/) can be
used:

```shell
export AVWX_API_KEY="<your-avwx-api-key>"

cat <<VALUES > weather-app-backend-values.yaml
---
apiKeys:
  avwx: "Token ${AVWX_API_KEY}"
VALUES

helm install weather-app-backend ./charts/weather-app-backend -f weather-app-backend-values.yaml
```

## Related repositories

| Repo | Purpose |
| --- | --- |
| [`inenp-pt-dmp-platform-gitops`](https://github.com/inen-pt-group-e/inenp-pt-dmp-platform-gitops) | GitOps source of truth (ArgoCD) — **main documentation entry point** |
| [`inenp-pt-dmp-platform-iac`](https://github.com/inen-pt-group-e/inenp-pt-dmp-platform-iac) | Terraform — GKE cluster, networking, IAM, Workload Identity, ArgoCD bootstrap |
| [`inenp-pt-dmp-frontend`](https://github.com/inen-pt-group-e/inenp-pt-dmp-frontend) | SPA frontend container source (private) |

## GenAI Usage

- **Architecture & approach** — planning and guiding.
- **File / code authoring** — assistance writing.
- **Troubleshooting** — debugging the runtime-config contract and the nginx/container
  serving setup.
- **Text Creation** — Providing generic Text for Issues and PRs. 

## Contributing

- Open a GitHub issue using one of the provided templates before starting work
- Branch naming: `<type>/<short-description>` (e.g. `feat/add-favorites-endpoint`)
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
- Every commit/PR references its issue (e.g. `Closes #14`)
- All changes land via squash-merged pull requests with at least one approving review;
  CI checks must pass
