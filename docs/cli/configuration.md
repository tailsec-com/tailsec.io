---
title: Configuration
description: Tailsec CLI configuration
---

# Configuration

Tailsec scanners can be configured via config files, environment variables, or CLI flags.

## Config File

Create `.tailsec.json` in your project root:

```json
{
  "scanner": "scan-k8s",
  "severity": "medium",
  "format": "json",
  "output": "scan-results.json",
  "rules": {
    "enabled": ["*"],
    "disabled": ["deprecated-latest-tag"]
  },
  "exclude": ["node_modules", "dist", "*.test.yaml"]
}
```

## Environment Variables

```bash
# Set default severity
export TAILSEC_SEVERITY=high

# Set output format
export TAILSEC_FORMAT=json

# Set config path
export TAILSEC_CONFIG=/path/to/config.json

# Disable color
export TAILSEC_NO_COLOR=1
```

## Per-Scanner Config

Each scanner can have its own config:

```json
{
  "scan-k8s": {
    "severity": "medium"
  },
  "scan-secrets": {
    "patterns": [".env", "secrets.yaml"]
  }
}
```

## Ignoring Files

Use `.tailsecignore` file:

```
# Ignore test files
*.test.yaml
*.spec.yaml

# Ignore vendor
vendor/
node_modules/
```

## Rule Configuration

Enable/disable specific rules:

```json
{
  "rules": {
    "enabled": [
      "container-running-as-root",
      "privileged-container"
    ],
    "disabled": [
      "deprecated-latest-tag"
    ]
  }
}
```

## CI Configuration

In CI environments:

```bash
# Non-interactive mode
export TAILSEC_NO_COLOR=1
export TAILSEC_NO_EXIT=1

# Always exit 0 in CI
scan-k8s --no-exit
```