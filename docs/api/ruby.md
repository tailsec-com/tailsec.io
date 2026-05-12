---
title: Ruby API
description: Use Tailsec in Ruby
---

# Ruby API

Use Tailsec scanners from Ruby.

## Installation

```bash
gem install tailsec
```

## Quick Start

```ruby
require 'tailsec'

# Scan Kubernetes manifests
results = Tailsec.scan_k8s('./manifests')
puts "Found #{results.issues.count} issues"

# Scan Terraform
results = Tailsec.scan_terraform('./infrastructure')
results.issues.each do |issue|
  puts "#{issue.severity}: #{issue.message}"
end
```

## Available Scanners

```ruby
require 'tailsec'

# Kubernetes
results = Tailsec.scan_k8s(path, options)

# Terraform
results = Tailsec.scan_terraform(path, options)

# Docker
results = Tailsec.scan_docker(path, options)

# Secrets
results = Tailsec.scan_secrets(path, options)

# Dependencies
results = Tailsec.scan_deps(path, options)

# License
results = Tailsec.scan_license(path, options)

# CloudFormation
results = Tailsec.scan_cfn(path, options)

# SAST
results = Tailsec.scan_sast(path, options)
```

## Options

```ruby
options = {
  severity: 'high',    # critical, high, medium, low
  format: 'json',       # json, yaml, table
  rules: ['*'],         # glob patterns
  exclude: []           # exclude patterns
}

results = Tailsec.scan_k8s('./manifests', options)
```

## Results Object

```ruby
results = Tailsec.scan_k8s('./manifests')

# Access issues
results.issues.each do |issue|
  puts issue.file
  puts issue.line
  puts issue.severity
  puts issue.rule
  puts issue.message
end

# Summary
puts results.summary.critical
puts results.summary.high
puts results.summary.medium
puts results.summary.low
```

## Error Handling

```ruby
require 'tailsec'

begin
  results = Tailsec.scan_k8s('./manifests')
rescue Tailsec::ScanError => e
  puts "Scan failed: #{e.message}"
  puts "File: #{e.file}"
  puts "Line: #{e.line}"
rescue Tailsec::Error => e
  puts "Error: #{e.message}"
end
```

## Rails Integration

```ruby
# config/initializers/tailsec.rb
require 'tailsec'

Tailsec.configure do |config|
  config.severity = 'high'
  config.format = 'json'
  config.output = Rails.root.join('tmp', 'tailsec-results.json')
end
```