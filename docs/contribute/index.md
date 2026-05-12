---
title: Contribute
description: Contribute to Tailsec
---

# Contribute

Tailsec is open source and we welcome contributions.

## Ways to Contribute

- Report bugs
- Suggest features
- Improve documentation
- Write new rules
- Create new scanners
- Submit rule packages

## Quick Start

```bash
# Fork and clone the repo
git clone https://github.com/tailsec-com/tailsec.git

# Install dependencies
npm install

# Run tests
npm test
```

## Contributing Rules

See [Writing Rules](/docs/contribute/writing-rules) to create security rules.

See [Submitting Rules](/docs/contribute/submitting-rules) to share your rules.

## Development

```bash
# Create a feature branch
git checkout -b feature/my-scanner

# Make changes
# ...

# Test
npm test

# Commit
git commit -m "feat: add my scanner"

# Push and create PR
git push origin feature/my-scanner
```

## Scanner Development

Each scanner is a separate npm package:

```
packages/
  scan-k8s/
  scan-terraform/
  scan-docker/
  scan-secrets/
  scan-deps/
  scan-license/
  scan-cfn/
  scan-sast/
```

## Rule Format

Rules are JSON files:

```json
{
  "id": "K8S-001",
  "name": "Container running as root",
  "severity": "high",
  "pattern": "securityContext:\\s*\\n\\s*runAsNonRoot:\\s*false",
  "message": "Container should not run as root"
}
```