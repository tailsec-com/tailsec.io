---
title: scan-secrets
description: Secret detection scanner
---

# scan-secrets

Detects secrets, API keys, passwords, and sensitive data in code and configs.

## Installation

```bash
npm install -g @tailsec/scan-secrets
```

## Usage

```bash
scan-secrets [path] [options]
```

## Examples

```bash
# Scan entire repository
scan-secrets ./

# Scan specific directory
scan-secrets ./src

# Scan specific file
scan-secrets ./config.env

# JSON output
scan-secrets ./ --format json

# Use custom patterns
scan-secrets ./ --patterns ./custom-patterns.json
```

## Detects

- AWS keys (AKIA...)
- GitHub tokens
- Private keys (RSA, EC, SSH)
- Database connection strings
- API keys (generic)
- Slack tokens
- Stripe keys
- SendGrid keys
- JWT tokens
- Passwords in configs
- Base64-encoded secrets
- Environment files with secrets

## Example Output

```
$ scan-secrets ./src

  [HIGH] config.js:12 - Potential AWS key detected
  [HIGH] .env:3 - Database password exposed
  [MEDIUM] secrets.yml:8 - API token in config file
```

## Custom Patterns

Create a JSON file with custom regex patterns:

```json
{
  "patterns": [
    {
      "id": "CUSTOM-001",
      "name": "Custom API Key",
      "pattern": "sk-[a-zA-Z0-9]{32}"
    }
  ]
}
```

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.