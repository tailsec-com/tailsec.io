---
title: Python API
description: Use Tailsec in Python
---

# Python API

Use Tailsec scanners from Python.

## Installation

```bash
pip install tailsec
```

## Quick Start

```python
from tailsec import scan_k8s, scan_terraform, scan_secrets

# Scan Kubernetes manifests
results = scan_k8s("./manifests")
print(f"Found {len(results.issues)} issues")

# Scan Terraform
results = scan_terraform("./infrastructure")
for issue in results.issues:
    print(f"{issue.severity}: {issue.message}")

# Scan for secrets
results = scan_secrets("./src")
```

## Available Functions

```python
from tailsec import (
    scan_k8s,
    scan_terraform,
    scan_docker,
    scan_secrets,
    scan_deps,
    scan_license,
    scan_cfn,
    scan_sast
)
```

## Options

```python
results = scan_k8s(
    path="./manifests",
    severity="high",      # critical, high, medium, low
    format="json",       # json, yaml, table
    rules=["*"],         # glob patterns
    exclude=[]           # exclude patterns
)
```

## Results Object

```python
results = scan_k8s("./manifests")

# Access issues
for issue in results.issues:
    print(issue.file)
    print(issue.line)
    print(issue.severity)
    print(issue.rule)
    print(issue.message)

# Summary
print(results.summary.critical)
print(results.summary.high)
print(results.summary.medium)
print(results.summary.low)
```

## Async Usage

```python
import asyncio
from tailsec import scan_k8s_async

async def main():
    results = await scan_k8s_async("./manifests")
    print(results)

asyncio.run(main())
```

## Error Handling

```python
from tailsec import TailsecError, ScanError

try:
    results = scan_k8s("./manifests")
except ScanError as e:
    print(f"Scan failed: {e.message}")
except TailsecError as e:
    print(f"Error: {e}")
```