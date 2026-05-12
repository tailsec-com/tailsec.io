---
title: scan-license
description: License compliance scanner
---

# scan-license

Checks dependency licenses for compliance with your policies.

## Installation

```bash
npm install -g @tailsec/scan-license
```

## Usage

```bash
scan-license [path] [options]
```

## Examples

```bash
# Scan package.json
scan-license ./package.json

# Scan entire project
scan-license ./

# Use custom policy
scan-license ./ --policy ./license-policy.json

# JSON output
scan-license ./ --format json
```

## Default Policy

Allowed licenses:
- MIT
- Apache-2.0
- BSD-2-Clause
- BSD-3-Clause
- ISC
- Unlicense

Blocked licenses:
- GPL-3.0
- AGPL-3.0
- SSPL
- Commons Clause

## Custom Policy

```json
{
  "allowed": ["MIT", "Apache-2.0", "BSD-3-Clause"],
  "blocked": ["GPL-3.0", "AGPL-3.0", "SSPL"],
  "review": ["LGPL-2.1", "MPL-2.0"]
}
```

## Example Output

```
$ scan-license ./package.json

  [HIGH] jsonwebtoken@9.0.0 - License: none (unknown)
  [MEDIUM] express@4.18.0 - License: MIT (allowed)
  [LOW] lodash@4.17.21 - License: MIT (allowed)
```

## License Categories

- **Allowed** - Permissive, safe to use
- **Blocked** - Copyleft or restricted
- **Review** - Needs legal review

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.