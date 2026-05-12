---
title: Tekton
description: Tekton integration for Tailsec
---

# Tekton

Integrate Tailsec scanners in Tekton pipelines.

## Task Definition

```yaml
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: tailsec-scan
spec:
  steps:
    - name: scan
      image: node:20
      script: |
        #!/bin/sh
        npm install -g @tailsec/cli
        scan-k8s ./manifests --severity high
```

## Pipeline with Scanners

```yaml
apiVersion: tekton.dev/v1beta1
kind: Pipeline
metadata:
  name: security-scan-pipeline
spec:
  tasks:
    - name: scan-k8s
      taskRef:
        name: tailsec-scan
      params:
        - name: scanner
          value: k8s
        - name: path
          value: ./manifests

    - name: scan-terraform
      taskRef:
        name: tailsec-scan
      params:
        - name: scanner
          value: terraform
        - name: path
          value: ./infrastructure

    - name: scan-secrets
      taskRef:
        name: tailsec-scan
      params:
        - name: scanner
          value: secrets
        - name: path
          value: ./src
```

## Reusable Task with Parameters

```yaml
apiVersion: tekton.dev/v1beta1
kind: Task
metadata:
  name: tailsec-scanner
spec:
  params:
    - name: scanner
      type: string
    - name: path
      type: string
    - name: severity
      type: string
      default: "high"
  steps:
    - name: install
      image: node:20
      script: |
        npm install -g @tailsec/cli
    - name: scan
      image: node:20
      script: |
        scan-$(params.scanner) $(params.path) --severity $(params.severity)
```

## PipelineRun

```yaml
apiVersion: tekton.dev/v1beta1
kind: PipelineRun
metadata:
  name: security-scan-run
spec:
  pipelineRef:
    name: security-scan-pipeline
  params:
    - name: severity
      value: "high"
```