---
title: scan-aws
description: AWS best practices scanner
---

# scan-aws

Scans AWS resources and configurations for security best practices.

## Installation

```bash
npm install -g @tailsec/scan-aws
```

## Usage

```bash
scan-aws [region] [options]
```

## Examples

```bash
# Scan all regions
scan-aws --all-regions

# Scan specific region
scan-aws us-east-1

# JSON output
scan-aws --format json

# Specific services only
scan-aws --services s3,ec2,iam
```

## Detects

### S3
- Public buckets
- Unencrypted buckets
- Missing versioning
- No lifecycle rules
- ACL allowing public access
- Missing access logging

### EC2
- Open security groups
- Unencrypted volumes
- Key pairs in use
- Public AMIs
- Instance tenancy

### IAM
- Password policy disabled
- MFA disabled for root
- Access keys older than 90 days
- Wildcard resource policies
- Overly permissive roles

### CloudTrail
- CloudTrail disabled
- No log validation
- Single region only
- Missing S3 bucket logging

### RDS
- Public accessibility
- Unencrypted storage
- No automated backups
- Missing multi-AZ
- Default port 3306

## Example Output

```
$ scan-aws us-east-1

  [HIGH] s3://my-bucket - Bucket is publicly accessible
  [MEDIUM] ec2:ami-12345678 - Unencrypted volume attached
  [LOW] iam:role:admin - Policy has wildcard resources
```

## Required Permissions

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetBucketAcl",
        "s3:GetBucketPolicy",
        "ec2:DescribeSecurityGroups",
        "iam:GetAccountPasswordPolicy"
      ],
      "Resource": "*"
    }
  ]
}
```

## Rules

Rules are defined in JSON format. See [Writing Rules](/docs/contribute/writing-rules) to add custom rules.