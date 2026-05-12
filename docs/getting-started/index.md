---
title: Getting Started
description: Begin using Tailsec security scanners
---

# Getting Started

Tailsec is a suite of free, open source security scanners.

## Quick Start

```bash
# Install any scanner
npm install -g @tailsec/scan-k8s

# Run a scan
npx @tailsec/scan-k8s ./manifests
```

## Available Scanners

| Scanner | Description | File Types |
|---------|-------------|------------|
| scan-k8s | Kubernetes security | .yaml, .yml |
| scan-terraform | Terraform IaC | .tf |
| scan-docker | Dockerfile best practices | Dockerfile |
| scan-secrets | Secret detection | any |
| scan-deps | Dependency vulnerabilities | package.json |
| scan-license | License compliance | package.json |
| scan-cfn | CloudFormation | JSON/YAML templates |
| scan-sast | Advanced SAST | source code |

## Next Steps

- [Installation Guide](/docs/getting-started/installation)
- [Quick Start Tutorial](/docs/getting-started/quick-start)
- [All Scanners](/docs/scanners)