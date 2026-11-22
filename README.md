# Group 4 - Dashboard Deployments

This repository contains the Kubernetes and Kustomize manifests used to deploy the Group 4 - Dashboard services to OpenShift.

Argo CD monitors this repository and automatically applies changes to the correct environment.

## Services

The repository currently deploys:

- `satellite-api`
- `satellite-decoder`
- `satellite-receiver`
- `satellite-simulator`

Container images are stored in the Group 4 - Dashboard GitHub Container Registry.

## Repository structure

```text
base/
├── satellite-api/
├── satellite-decoder/
├── satellite-receiver/
└── satellite-simulator/

overlays/
├── test/
└── showcase/
```

### Base

The `base` directory contains the common resources for each service:

- Deployment
- Service
- Route, when public access is required
- Kustomization configuration

Only `satellite-api` currently has a public OpenShift Route.

### Overlays

The overlays contain environment-specific settings.

| Overlay | OpenShift project | Image channel |
|---|---|---|
| `overlays/test` | `env-group4-test` | `dev-*` |
| `overlays/showcase` | `env-group4-showcase` | `prod-*` |

## Deployment flow

1. A service workflow builds and tests the application.
2. The workflow pushes a versioned image to GHCR.
3. The workflow updates the image tag in the correct overlay.
4. Argo CD detects the commit.
5. Argo CD deploys the new image to OpenShift.

Changes from `dev` are deployed to **test**.

Changes from `main` are deployed to **showcase**.

## Internal communication

Services communicate through their OpenShift Service names:

```text
http://satellite-api:8080
http://satellite-decoder:8080
http://satellite-receiver:8080
http://satellite-simulator:8080
```

All services can use port `8080` because every Pod has its own network address.

## Related repository

Argo CD Applications and project permissions are stored in the [Group4-Dashboard/argocd](https://github.com/Group4-Dashboard/argocd.git) repository.

## Important

- Do not commit passwords, tokens, or other secrets.
- Do not manually edit resources managed by Argo CD.
- Make deployment changes through this repository.
- Keep image tags immutable, such as `dev-abc1234` or `prod-abc1234`.
- Add new services to `base/kustomization.yaml`.
- Add environment differences only to the relevant overlay.
