<p align="center">
  <picture>
    <source srcset="artifacts/img/xylent-logo-white-horizontal-kubernetes.svg" media="(prefers-color-scheme: dark)">
    <img src="artifacts/img/xylent-logo-horizontal-kubernetes.svg" alt="Ulricon logo" height="200px">
  </picture>
</p>
<p align="center">
  <a href="https://github.com/ulricon/xylent/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/ulricon/xylent/controller-build.yaml?style=flat&label=Controller&branch=trunk" alt="Controller Build Status">
    <img src="https://img.shields.io/github/actions/workflow/status/ulricon/xylent/webhook-build.yaml?style=flat&label=WebHook&branch=trunk" alt="WebHook Build Status">
    <img src="https://img.shields.io/github/actions/workflow/status/ulricon/xylent/vaultenv-build.yaml?style=flat&label=VaultEnv&branch=trunk" alt="VaultEnv Build Status">
  </a>

  <a href="https://goreportcard.com/report/github.com/ulricon/xylent">
    <img src="https://goreportcard.com/badge/github.com/ulricon/xylent?style=flat" alt="Go Report Card">
  </a>
 
  <a href="https://github.com/ulricon/xylent/releases/latest">
    <img src="https://img.shields.io/github/v/release/ulricon/xylent?sort=semver&style=flat&label=latest%20release" alt="Release">
  </a>

  <a href="https://github.com/ulricon/xylent/releases/latest">
    <img src="https://img.shields.io/github/v/tag/ulricon/xylent?style=flat&label=latest%20tag" alt="Tag">
  </a>

  <a href="https://hub.docker.com/r/spvest/azure-keyvault-controller">
    <img src="https://img.shields.io/docker/pulls/spvest/azure-keyvault-controller?label=controller%20downloads&style=flat" alt="Docker Pulls">
  </a>

  <a href="https://hub.docker.com/r/spvest/azure-keyvault-webhook">
    <img src="https://img.shields.io/docker/pulls/spvest/azure-keyvault-webhook?label=env-injector%20downloads&style=flat" alt="Docker Pulls">
  </a>
<p>

<p align="center"><i>A modern, lightweight way to bring vault secrets into Kubernetes.</i></p>

> Status: Early work in progress. APIs and behavior may change.

Xylent is a new project inspired by the lessons from **akv2k8s**, but it is **not a fork**. The goal is to solve a single problem well: securely surface secrets from **Azure Key Vault** to **Kubernetes** with a simple, CRD-first controller and modern cloud-native defaults.

## Why Xylent

- Built for Kubernetes **1.28+** with current API versions only.
- Uses **Azure Workload Identity** / federated credentials (no `aad-pod-identity`).
- CRD-driven: declare a `XylentSecret`, the controller syncs it into a native Kubernetes `Secret`.
- No sidecars or env-injection agents; keep pods lean and predictable.
- Secure-by-default controller pod (non-root, read-only root filesystem, minimal RBAC).
- Clear path to observability with JSON logging and Prometheus-ready metrics.

## Quick glance

```yaml
apiVersion: xylent.io/v1alpha1
kind: XylentSecret
metadata:
  name: sample-db-password
spec:
  vaultUri: https://my-key-vault.vault.azure.net
  secretName: db-password
  version: ""                # optional; empty = latest
  output:
    name: sample-db-password # Kubernetes Secret name
    type: Opaque
    key: password            # data key inside the Secret
```

Create the `XylentSecret`, and the controller fetches the value from Azure Key Vault and materializes it as a Kubernetes `Secret` your workloads can mount or reference with env vars.

## Requirements

- Kubernetes **1.28 or newer**.
- Azure Key Vault with the secrets you want to consume.
- Azure Workload Identity set up for the Xylent controller and your workloads (ServiceAccount with federated credentials).
- `kubectl` and `helm` for installation and day-two operations.

## Architecture overview

1. **Custom Resource**: You declare a `XylentSecret` that points to a Key Vault secret/certificate/key and how it should appear in Kubernetes.
2. **Controller**: Watches `XylentSecret` resources, retrieves values from Azure Key Vault using Workload Identity, and writes them into Kubernetes `Secret` objects.
3. **Consumption**: Workloads consume the generated `Secret` via environment variables or volume mounts—no sidecars or extra agents required.
4. **Observability**: Structured JSON logs and Prometheus-friendly metrics for sync counts, reconciliation duration, and Key Vault errors.

## How Xylent differs from akv2k8s

- **Fresh start**: new codebase and APIs; not a fork of akv2k8s.
- **Workload Identity-first**: no dependency on `aad-pod-identity`.
- **CRD-first model**: the `XylentSecret` resource is the single entrypoint; there is no env-injection webhook.
- **Modern Kubernetes only**: supports 1.28+ and avoids deprecated APIs.
- **Lean scope**: focused on Key Vault → Kubernetes `Secret`; avoids extra features that add operational complexity.

## Roadmap (short version)

- Define and stabilize the `XylentSecret` CRD (OpenAPI v3 schema, validation, webhooks if needed).
- Implement the controller with `controller-runtime`, leader election, and safe retry semantics.
- Publish multi-arch images (`linux/amd64` and `linux/arm64`).
- Ship a Helm chart (`apiVersion: v2`) with sane defaults and Workload Identity wiring.
- Add integration tests on Kind for Kubernetes 1.28, plus compatibility runs on 1.29/1.30.

## Contributing

Issues and PRs are welcome. Please review the [Code of Conduct](CODE_OF_CONDUCT.md) before contributing. This repository is evolving rapidly; filing an issue to discuss bigger changes up front is appreciated.

## License

Xylent is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
