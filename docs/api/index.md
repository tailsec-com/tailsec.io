---
title: API
description: Tailsec programmatic API
---

# API

Use Tailsec scanners programmatically in your code.

## Installation

```bash
npm install @tailsec/sdk
```

## Quick Start

```javascript
import { scanK8s } from '@tailsec/sdk';

const results = await scanK8s('./manifests');
console.log(results.issues);
```

## Available Modules

- [Python](/docs/api/python)
- [Go](/docs/api/go)
- [Ruby](/docs/api/ruby)

## Common Options

All API methods accept an options object:

```javascript
const results = await scanK8s('./manifests', {
  format: 'json',
  severity: 'high',
  rules: { enabled: ['*'], disabled: [] }
});
```

## Return Format

```javascript
{
  scanner: 'scan-k8s',
  version: '1.0.0',
  timestamp: '2024-01-15T10:30:00Z',
  files: 12,
  issues: [
    {
      severity: 'high',
      file: 'deployment.yaml',
      line: 23,
      rule: 'container-running-as-root',
      message: 'Container running as root user',
      resource: 'deployment/app'
    }
  ],
  summary: {
    critical: 0,
    high: 1,
    medium: 1,
    low: 1
  }
}
```