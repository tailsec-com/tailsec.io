---
title: Submitting Rules
description: Share your rules with the community
---

# Submitting Rules

Share your custom rules with the Tailsec community.

## Submission Process

1. Create a rules package
2. Test thoroughly
3. Open a PR or share via GitHub Issues

## Rules Package Format

```json
{
  "name": "my-company-security-rules",
  "version": "1.0.0",
  "description": "Custom security rules for CompanyName",
  "author": "Your Name",
  "scanner": "scan-k8s",
  "license": "MIT",
  "rules": [
    {
      "id": "COMPANY-001",
      "name": "Require specific labels",
      "severity": "medium",
      "pattern": "labels:\\s*\\n\\s*app:",
      "message": "Resources must have app label"
    }
  ]
}
```

## Submit via GitHub

Open an issue at [github.com/tailsec-com/tailsec](https://github.com/tailsec-com/tailsec/issues) with:

- Rule package JSON
- Description of what it detects
- Example false positives
- Test cases (optional)

## Share via npm

Publish your rules as an npm package:

```bash
# Create package
mkdir my-tailsec-rules
cd my-tailsec-rules
npm init

# Add rules
mkdir rules
cp my-rules.json rules/

# Publish
npm publish
```

## Use Community Rules

```bash
# Install community rules
npm install -g @my-company/tailsec-rules

# Use with scanner
scan-k8s ./manifests --rules @my-company/tailsec-rules
```

## Rule Registry

Browse community rules at:

- [github.com/tailsec-com/rules](https://github.com/tailsec-com/rules)
- [npmjs.com/packages/tailsec-rules-*](https://npmjs.com)

## Guidelines

- Only submit rules you have rights to share
- MIT license preferred
- Test before submitting
- Update version for changes