---
title: Jenkins
description: Jenkins integration for Tailsec
---

# Jenkins

Integrate Tailsec scanners in Jenkins pipelines.

## Declarative Pipeline

```groovy
pipeline {
    agent any

    stages {
        stage('Security Scan') {
            steps {
                sh 'npm install -g @tailsec/cli'
                sh 'scan-k8s ./manifests --severity high'
            }
        }
    }
}
```

## Scripted Pipeline

```groovy
node {
    stage('Security Scan') {
        sh 'npm install -g @tailsec/cli'
        sh 'scan-terraform ./infrastructure --severity high'
    }
}
```

## Full Example with Multiple Scanners

```groovy
pipeline {
    agent any

    environment {
        TAILSEC_SEVERITY = 'high'
    }

    stages {
        stage('Install') {
            steps {
                sh 'npm install -g @tailsec/cli'
            }
        }

        stage('Scan K8s') {
            steps {
                sh 'scan-k8s ./manifests'
            }
        }

        stage('Scan Terraform') {
            steps {
                sh 'scan-terraform ./infrastructure'
            }
        }

        stage('Scan Secrets') {
            steps {
                sh 'scan-secrets ./src'
            }
        }
    }
}
```

## With Results Archive

```groovy
pipeline {
    agent any

    stages {
        stage('Scan') {
            steps {
                sh '''
                    npm install -g @tailsec/cli
                    scan-k8s ./manifests --format json --output scan-results.json
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'scan-results.json'
        }
    }
}
```

## Docker Agent

```groovy
pipeline {
    agent {
        docker { image 'node:20' }
    }

    stages {
        stage('Security Scan') {
            steps {
                sh '''
                    npm install -g @tailsec/cli
                    scan-k8s ./manifests --severity high
                '''
            }
        }
    }
}
```

## Non-blocking (allow_failure)

```groovy
stage('Scan') {
    steps {
        catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
            sh 'scan-k8s ./manifests --severity critical'
        }
    }
}
```