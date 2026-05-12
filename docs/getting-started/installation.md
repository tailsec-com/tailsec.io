---
title: Installation
description: Install Tailsec scanners
---

# Installation

Tailsec scanners are distributed via npm.

## Requirements

- Node.js 18+
- npm 8+

## Global Installation

```bash
# Install all scanners at once
npm install -g @tailsec/cli

# Or install individual scanners
npm install -g @tailsec/scan-k8s
npm install -g @tailsec/scan-terraform
npm install -g @tailsec/scan-docker
npm install -g @tailsec/scan-secrets
npm install -g @tailsec/scan-deps
npm install -g @tailsec/scan-license
npm install -g @tailsec/scan-cfn
npm install -g @tailsec/scan-sast
```

## NPX Usage

```bash
# Run without installing
npx @tailsec/scan-k8s ./manifests
npx @tailsec/scan-terraform ./infrastructure
```

## Verify Installation

```bash
scan-k8s --version
scan-terraform --version
```

## Docker Usage

```bash
# Pull the all-in-one scanner image
docker pull tailsec/scanner:latest

# Run with volume mounts
docker run -v $(pwd):/target tailsec/scanner:latest scan-k8s /target
```