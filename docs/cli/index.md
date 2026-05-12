---
title: CLI Reference
description: Tailsec command line interface
---

# CLI Reference

All Tailsec scanners share a common CLI interface.

## Global Options

```bash
--format      Output format: table, json, yaml (default: table)
--output      Write output to file
--severity    Minimum severity: critical, high, medium, low (default: low)
--no-color    Disable colored output
--no-exit     Always exit with code 0
--verbose     Show detailed output
--debug       Show debug information
--version     Show version
--help        Show help
```

## Output Formats

### Table (default)

```
  [HIGH] file.yaml:23 - Container running as root
  [MEDIUM] file.yaml:8 - NodePort service
```

### JSON

```bash
scan-k8s --format json
```

```json
{
  "scanner": "scan-k8s",
  "version": "1.0.0",
  "issues": [
    {
      "severity": "high",
      "file": "file.yaml",
      "line": 23,
      "rule": "container-running-as-root",
      "message": "Container running as root"
    }
  ]
}
```

### YAML

```bash
scan-k8s --format yaml
```

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | No issues found |
| 1 | Issues found |
| 2 | Scanner error |
| 3 | Invalid arguments |

## Configuration

See [Configuration](/docs/cli/configuration) for CLI configuration options.