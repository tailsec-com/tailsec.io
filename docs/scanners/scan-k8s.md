---
title: scan-k8s
description: Kubernetes security scanner
---

# scan-k8s

Scans Kubernetes manifests for security issues.

## Installation

```bash
npm install -g @tailsec/scan-k8s
```

## Usage

```bash
scan-k8s [path] [options]
```

## Examples

```bash
# Scan current directory
scan-k8s

# Scan specific path
scan-k8s ./kubernetes

# JSON output
scan-k8s ./manifests --format json

# High severity only
scan-k8s ./manifests --severity high
```

## Detects

- Containers running as root
- Privileged containers
- Host network access
- Host path mounting
- Missing resource limits
- Insecure image tags (latest)
- Missing security context
- ClusterRoleBindings with wildcards
- NetworkPolicies missing
- PodDisruptionBudgets missing

## Example Output

```
$ scan-k8s ./manifests

  [HIGH] deployment.yaml:23 - Container running as root
  [MEDIUM] service.yaml:8 - NodePort service exposed
  [LOW] configmap.yaml:15 - Sensitive data in configmap
```

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.