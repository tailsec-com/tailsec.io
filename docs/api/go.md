---
title: Go API
description: Use Tailsec in Go
---

# Go API

Use Tailsec scanners from Go.

## Installation

```bash
go get github.com/tailsec-com/tailsec-go
```

## Quick Start

```go
package main

import (
    "fmt"
    "github.com/tailsec-com/tailsec-go"
)

func main() {
    results, err := tailsec.ScanK8s("./manifests", nil)
    if err != nil {
        panic(err)
    }
    fmt.Printf("Found %d issues\n", len(results.Issues))
}
```

## Available Scanners

```go
import "github.com/tailsec-com/tailsec-go"

// Kubernetes
results, err := tailsec.ScanK8s(path, options)

// Terraform
results, err := tailsec.ScanTerraform(path, options)

// Docker
results, err := tailsec.ScanDocker(path, options)

// Secrets
results, err := tailsec.ScanSecrets(path, options)

// Dependencies
results, err := tailsec.ScanDeps(path, options)

// License
results, err := tailsec.ScanLicense(path, options)

// CloudFormation
results, err := tailsec.ScanCfn(path, options)

// SAST
results, err := tailsec.ScanSast(path, options)
```

## Options

```go
options := &tailsec.Options{
    Severity: "high",    // critical, high, medium, low
    Format:   "json",    // json, yaml, table
    Rules:    []string{"*"},
    Exclude:  []string{"node_modules"},
}

results, err := tailsec.ScanK8s("./manifests", options)
```

## Results Structure

```go
type Results struct {
    Scanner  string    `json:"scanner"`
    Version  string    `json:"version"`
    Timestamp string   `json:"timestamp"`
    Files    int       `json:"files"`
    Issues   []Issue   `json:"issues"`
    Summary  Summary   `json:"summary"`
}

type Issue struct {
    Severity string `json:"severity"`
    File     string `json:"file"`
    Line     int    `json:"line"`
    Rule     string `json:"rule"`
    Message  string `json:"message"`
    Resource string `json:"resource,omitempty"`
}

type Summary struct {
    Critical int `json:"critical"`
    High     int `json:"high"`
    Medium   int `json:"medium"`
    Low      int `json:"low"`
}
```

## Error Handling

```go
results, err := tailsec.ScanK8s("./manifests", nil)
if err != nil {
    if scanErr, ok := err.(*tailsec.ScanError); ok {
        fmt.Printf("Scan failed at %s:%d\n", scanErr.File, scanErr.Line)
    }
    panic(err)
}
```