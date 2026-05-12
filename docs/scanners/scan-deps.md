---
title: scan-deps
description: Dependency vulnerability scanner
---

# scan-deps

Scans dependencies for known vulnerabilities using OSV database.

## Installation

```bash
npm install -g @tailsec/scan-deps
```

## Usage

```bash
scan-deps [path] [options]
```

## Examples

```bash
# Scan package.json
scan-deps ./package.json

# Scan package-lock.json
scan-deps ./package-lock.json

# Scan all dependency files
scan-deps ./

# JSON output
scan-deps ./ --format json

# Ignore dev dependencies
scan-deps ./ --production
```

## Detects

- Known CVEs in npm packages
- Transitive dependency vulnerabilities
- Outdated packages with known issues
- Deprecated packages

## Example Output

```
$ scan-deps ./package.json

  [HIGH] lodash@4.17.15 - CVE-2021-23337
  [MEDIUM] axios@0.19.0 - CVE-2020-28168
```

## Supported Ecosystems

- npm
- pip
- gem
- cargo
- go
- maven
- gradle

## Updating Vulnerability Database

```bash
scan-deps --update-db
```

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.