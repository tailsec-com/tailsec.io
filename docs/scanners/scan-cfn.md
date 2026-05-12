---
title: scan-cfn
description: AWS CloudFormation security scanner
---

# scan-cfn

Scans AWS CloudFormation templates for security issues.

## Installation

```bash
npm install -g @tailsec/scan-cfn
```

## Usage

```bash
scan-cfn [path] [options]
```

## Examples

```bash
# Scan CloudFormation template
scan-cfn ./template.yaml

# Scan directory
scan-cfn ./cfn-templates/

# JSON output
scan-cfn ./template.json --format json

# Validate AWS resources only
scan-cfn ./template.yaml --provider aws
```

## Detects

- S3 buckets without encryption
- RDS instances publicly accessible
- Security groups with open ports
- IAM roles with wildcard permissions
- Lambda functions without VPC
- CloudFront without WAF
- EBS volumes unencrypted
- DynamoDB without encryption
- SNS topics without encryption
- ElastiCache without encryption

## Example Output

```
$ scan-cfn ./template.yaml

  [HIGH] template.yaml:234 - S3 bucket encryption disabled
  [MEDIUM] template.yaml:156 - RDS publicly accessible
  [LOW] template.yaml:89 - Lambda function outside VPC
```

## Supported Formats

- JSON
- YAML

## Intrinsic Functions

Handles CloudFormation intrinsic functions:
- Ref
- Fn::GetAtt
- Fn::Join
- Fn::Sub
- Conditionals

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.