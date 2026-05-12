---
title: Writing Rules
description: Create custom Tailsec rules
---

# Writing Rules

Create custom security rules for Tailsec scanners.

## Rule Format

Rules are JSON files with this structure:

```json
{
  "id": "CUSTOM-001",
  "name": "Description of the rule",
  "severity": "high",
  "pattern": "regex or glob pattern",
  "message": "Human readable message",
  "fileTypes": [".yaml", ".yml"],
  "resources": ["deployment", "statefulset"]
}
```

## Example: Kubernetes Rule

```json
{
  "id": "K8S-CUSTOM-001",
  "name": "Container without resource limits",
  "severity": "medium",
  "pattern": "resources:\\s*\\n\\s*limits:",
  "message": "Container should define resource limits",
  "fileTypes": [".yaml", ".yml"],
  "resources": ["container"],
  "fix": "Add resources.limits.cpu and resources.limits.memory"
}
```

## Example: Terraform Rule

```json
{
  "id": "TF-CUSTOM-001",
  "name": "S3 bucket without versioning",
  "severity": "low",
  "pattern": "resource\\s+\"aws_s3_bucket\"\\s+\"(\\w+)\"\\s*\\{[^}]*\\}",
  "message": "S3 bucket should have versioning enabled",
  "fileTypes": [".tf"],
  "check": "versioning"
}
```

## Example: Secrets Rule

```json
{
  "id": "SECRET-001",
  "name": "AWS Access Key ID",
  "severity": "high",
  "pattern": "AKIA[0-9A-Z]{16}",
  "message": "Potential AWS access key detected"
}
```

## Severity Levels

| Level | Description |
|-------|-------------|
| critical | Immediate security risk |
| high | Significant security risk |
| medium | Moderate security risk |
| low | Minor security issue |

## Pattern Types

### Regex
```json
{
  "patternType": "regex",
  "pattern": "password\\s*=\\s*\"[^\"]+\""
}
```

### Glob
```json
{
  "patternType": "glob",
  "pattern": "**/secrets.yaml"
}
```

### YAMLSPath
```json
{
  "patternType": "yamlpath",
  "pattern": "$.spec.template.spec.containers[*].securityContext.runAsNonRoot"
}
```

## Testing Rules

```bash
# Test with sample file
scan-k8s ./test.yaml --rules ./my-rules/

# Validate rule JSON
npx tailsec validate-rule ./my-rule.json
```

## Rule Bundles

Group rules into packages:

```json
{
  "name": "my-company-rules",
  "version": "1.0.0",
  "rules": [
    { /* rule 1 */ },
    { /* rule 2 */ }
  ]
}
```

## Best Practices

1. Use unique IDs (e.g., `COMPANY-001`)
2. Write clear messages
3. Test against real files
4. Minimize false positives
5. Document fixes when possible