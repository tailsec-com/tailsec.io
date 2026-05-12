---
title: Scanners
description: Tailsec security scanner suite
---

# Scanners

Tailsec provides multiple security scanners for different targets.

## Available Scanners

| Scanner | Target | Quick Install |
|---------|--------|--------------|
| [scan-k8s](/docs/scanners/scan-k8s) | Kubernetes manifests | `npm install -g @tailsec/scan-k8s` |
| [scan-terraform](/docs/scanners/scan-terraform) | Terraform IaC | `npm install -g @tailsec/scan-terraform` |
| [scan-docker](/docs/scanners/scan-docker) | Dockerfiles | `npm install -g @tailsec/scan-docker` |
| [scan-secrets](/docs/scanners/scan-secrets) | Secrets in code | `npm install -g @tailsec/scan-secrets` |
| [scan-deps](/docs/scanners/scan-deps) | Dependency vulnerabilities | `npm install -g @tailsec/scan-deps` |
| [scan-license](/docs/scanners/scan-license) | License compliance | `npm install -g @tailsec/scan-license` |
| [scan-cfn](/docs/scanners/scan-cfn) | CloudFormation | `npm install -g @tailsec/scan-cfn` |
| [scan-sast](/docs/scanners/scan-sast) | Static analysis | `npm install -g @tailsec/scan-sast` |
| [scan-aws](/docs/scanners/scan-aws) | AWS best practices | `npm install -g @tailsec/scan-aws` |

## Common Options

All scanners support these options:

```bash
--format     Output format: json, yaml, table (default: table)
--output     Write results to file
--severity   Minimum severity: critical, high, medium, low (default: low)
--no-exit    Exit with code 0 even if issues found
```

## Exit Codes

- `0` - No issues found
- `1` - Issues found
- `2` - Scanner error