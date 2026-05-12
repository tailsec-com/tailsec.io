---
title: GitHub Actions
description: GitHub Actions integration for Tailsec
---

# GitHub Actions

Integrate Tailsec scanners in GitHub Actions workflows.

## Basic Setup

```yaml
name: Security Scans
on: [push, pull_request]

jobs:
  tailsec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Tailsec
        run: npm install -g @tailsec/cli

      - name: Run scanners
        run: |
          scan-k8s ./manifests --severity high
          scan-terraform ./infrastructure --severity high
```

## Use Official Action

```yaml
name: Security Scans
on: [push, pull_request]

jobs:
  tailsec:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Tailsec scanners
        uses: tailsec-com/action@v1
        with:
          scanners: k8s,terraform,secrets
          severity: high
```

## Full Example with All Scanners

```yaml
name: Security Scans
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  scan-k8s:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run K8s scanner
        run: npx @tailsec/scan-k8s ./k8s --severity high

  scan-terraform:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Terraform scanner
        run: npx @tailsec/scan-terraform ./tf --severity high

  scan-secrets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Secrets scanner
        run: npx @tailsec/scan-secrets ./src --severity high

  scan-deps:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Deps scanner
        run: npx @tailsec/scan-deps ./package.json --severity high
```

## With Artifacts

```yaml
name: Security Scans
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Tailsec
        run: npm install -g @tailsec/cli

      - name: Run scanner
        run: scan-k8s ./manifests --format json --output results.json

      - name: Upload results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: tailsec-results
          path: results.json
```

## Fail Only on Critical

```yaml
- name: Run scanner
  run: scan-k8s ./manifests --severity critical
  continue-on-error: true
```