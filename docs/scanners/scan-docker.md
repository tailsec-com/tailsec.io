---
title: scan-docker
description: Dockerfile security scanner
---

# scan-docker

Scans Dockerfiles for security best practices.

## Installation

```bash
npm install -g @tailsec/scan-docker
```

## Usage

```bash
scan-docker [path] [options]
```

## Examples

```bash
# Scan Dockerfile in current directory
scan-docker

# Scan specific Dockerfile
scan-docker ./Dockerfile

# Scan multiple Dockerfiles
scan-docker ./docker/

# JSON output
scan-docker ./Dockerfile --format json
```

## Detects

- Missing USER instruction
- Use of latest tag
- Running as root
- Missing HEALTHCHECK
- Exposed sensitive ports
- Use of ADD instead of COPY
- Missing WORKDIR
- Apt-get without cleanup
- Secrets in ENV
- Inefficient base images
- No multi-stage build
- Missing label instructions

## Example Output

```
$ scan-docker ./Dockerfile

  [HIGH] Dockerfile:15 - Running as root user
  [MEDIUM] Dockerfile:8 - Using 'latest' tag
  [LOW] Dockerfile:22 - Missing LABEL maintainer
```

## Docker Security Best Practices

1. Always specify a non-root user
2. Use specific version tags
3. Use multi-stage builds
4. Copy only necessary files
5. Clean up in same layer

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.