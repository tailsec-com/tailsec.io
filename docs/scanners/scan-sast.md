---
title: scan-sast
description: Static application security testing
---

# scan-sast

Advanced static analysis scanner for source code.

## Installation

```bash
npm install -g @tailsec/scan-sast
```

## Usage

```bash
scan-sast [path] [options]
```

## Examples

```bash
# Scan source directory
scan-sast ./src

# Scan specific language
scan-sast ./src --language javascript

# JSON output
scan-sast ./src --format json

# Custom rules
scan-sast ./src --rules ./custom-rules/
```

## Detects

### JavaScript/TypeScript
- SQL injection
- XSS vulnerabilities
- Command injection
- Path traversal
- Insecure random
- eval() usage
- Hardcoded credentials
- JWT weaknesses
- Prototype pollution
- Buffer overflow

### Python
- SQL injection
- Command injection
- Pickle deserialization
- YAML unsafe load
- Hardcoded credentials
- Weak cryptography
- Path traversal

### Go
- SQL injection
- Command injection
- Hardcoded credentials
- Error handling
- Insecure TLS
- Template injection

## Example Output

```
$ scan-sast ./src

  [HIGH] auth.js:45 - SQL injection vulnerability
  [MEDIUM] user.js:23 - XSS reflected input
  [LOW] utils.js:12 - Insecure random usage
```

## Languages Supported

- JavaScript
- TypeScript
- Python
- Go
- Ruby
- Java
- C#
- PHP

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.