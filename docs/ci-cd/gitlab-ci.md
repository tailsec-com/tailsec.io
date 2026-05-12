---
title: GitLab CI
description: GitLab CI integration for Tailsec
---

# GitLab CI

Integrate Tailsec scanners in GitLab CI pipelines.

## Basic Setup

```yaml
stages:
  - security

tailsec:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-k8s ./manifests --severity high
```

## Full Example

```yaml
stages:
  - test
  - security

variables:
  TAILSEC_SEVERITY: "high"

scan-k8s:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-k8s ./manifests
  allow_failure: false

scan-terraform:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-terraform ./infrastructure
  allow_failure: false

scan-secrets:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-secrets ./src
  allow_failure: false
```

## Docker Image

```yaml
scan:
  stage: security
  image: tailsec/scanner:latest
  script:
    - scan-k8s /target
  artifacts:
    reports:
      json: scan-results.json
```

## With Artifacts

```yaml
scan-k8s:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-k8s ./manifests --format json --output scan-results.json
  artifacts:
    when: always
    paths:
      - scan-results.json
    expire_in: 1 week
```

## Fail Only on Critical

```yaml
scan-k8s:
  stage: security
  image: node:20
  script:
    - npm install -g @tailsec/cli
    - scan-k8s ./manifests --severity critical
  allow_failure: true
```