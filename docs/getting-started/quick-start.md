---
title: Quick Start
description: Get started with Tailsec in 5 minutes
---

# Quick Start

Scan your first project in under 5 minutes.

## 1. Scan Kubernetes Manifests

```bash
npx @tailsec/scan-k8s ./kubernetes
```

Example output:

```
$ npx @tailsec/scan-k8s ./kubernetes

  Tailsec K8s Scanner v1.0.0

  Scanning 12 files...

  [HIGH] deployment.yaml:23 - Container running as root
  [MEDIUM] service.yaml:8 - NodePort service exposed
  [LOW] configmap.yaml:15 - Sensitive data in configmap

  3 issues found (1 high, 1 medium, 1 low)
```

## 2. Scan Terraform Files

```bash
npx @tailsec/scan-terraform ./infrastructure
```

## 3. Scan for Secrets

```bash
npx @tailsec/scan-secrets ./src
```

## 4. CI Integration

Add to your CI pipeline:

```yaml
- name: Run Tailsec
  run: npx @tailsec/scan-k8s ./manifests
```

## Next Steps

- [Explore all scanners](/docs/scanners)
- [Configure the CLI](/docs/cli)
- [Integrate with CI/CD](/docs/ci-cd)