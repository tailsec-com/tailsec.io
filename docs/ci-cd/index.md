---
title: CI/CD Integration
description: Integrate Tailsec in your CI/CD pipeline
---

# CI/CD Integration

Tailsec scanners integrate with popular CI/CD platforms.

## Quick Start

Add any scanner to your pipeline:

```yaml
- name: Security Scan
  run: npx @tailsec/scan-k8s ./manifests
```

## Available Integrations

- [GitHub Actions](/docs/ci-cd/github-actions)
- [GitLab CI](/docs/ci-cd/gitlab-ci)
- [Jenkins](/docs/ci-cd/jenkins)
- [Tekton](/docs/ci-cd/tekton)

## Best Practices

### Fail on High/Critical

```bash
scan-k8s ./manifests --severity high
```

### Non-blocking in Dev

```bash
# Only fail CI on critical issues
scan-k8s ./manifests --severity critical --no-exit
```

### Output Artifacts

```bash
# Save results
scan-k8s ./manifests --format json --output scan-results.json
```

## GitHub Actions Example

```yaml
name: Security Scans
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - name: Install scanners
        run: npm install -g @tailsec/cli
      - name: Scan K8s
        run: scan-k8s ./manifests --severity high
      - name: Scan Secrets
        run: scan-secrets ./src --severity high
```