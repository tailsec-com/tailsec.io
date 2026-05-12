---
title: scan-terraform
description: Terraform IaC security scanner
---

# scan-terraform

Scans Terraform files for infrastructure misconfigurations.

## Installation

```bash
npm install -g @tailsec/scan-terraform
```

## Usage

```bash
scan-terraform [path] [options]
```

## Examples

```bash
# Scan current directory
scan-terraform

# Scan specific path
scan-terraform ./infrastructure

# JSON output
scan-terraform ./tf --format json

# AWS-specific checks
scan-terraform ./aws-resources --provider aws
```

## Detects

- S3 buckets without encryption
- Public RDS instances
- Open security groups
- Missing IAM password policy
- EC2 instances without proper IAM roles
- CloudTrail disabled
- DynamoDB without point-in-time recovery
- Lambda functions with excessive permissions
- Secrets in environment variables
- Unencrypted EBS volumes

## Example Output

```
$ scan-terraform ./infrastructure

  [HIGH] main.tf:45 - S3 bucket is public
  [MEDIUM] network.tf:12 - Security group has open ports
  [LOW] variables.tf:8 - Hardcoded region
```

## Supported Providers

- AWS
- Azure
- GCP
- Kubernetes

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.