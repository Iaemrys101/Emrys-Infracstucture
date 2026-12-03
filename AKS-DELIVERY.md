# Azure infrastructure and AKS application delivery

This portfolio project demonstrates a repeatable delivery path for a containerised web application on Azure Kubernetes Service (AKS).

## Architecture

```mermaid
flowchart LR
    G[GitHub main branch] --> W[GitHub Actions]
    W -->|OpenID Connect| E[Microsoft Entra ID]
    W -->|Publish commit-tagged image| R[Azure Container Registry]
    W -->|Apply manifests and verify rollout| K[Azure Kubernetes Service]
    R -->|Pull image| K
    K --> P[Two web replicas]
    L[Public HTTP load balancer] --> P
```

Terraform manages Azure infrastructure. The delivery workflow authenticates with federated identity, publishes the image and checks rollout completion. The Kubernetes manifests define rolling updates, health probes, and resource requests and limits.

- [Delivery workflow](.github/workflows/Build-ci.yml)
- [Kubernetes manifests](k8s/)
- [Terraform configuration](terraform/)

## Proposed rollback exercise

Run the exercise only in an isolated test environment.

1. Establish a healthy baseline and record the deployment revision, image and expected HTTP response.
2. Introduce a controlled failure, such as a deliberately failing readiness probe. Capture rollout status and pod events. Check whether the baseline endpoint remains available.
3. Restore the known-good revision and wait for readiness. Verify the deployed image and expected response at the test endpoint.
4. Record detection and recovery times, verification outputs and any manual intervention. Remove temporary resources after collecting evidence.

Completion requires a healthy baseline, a detected failure, verified recovery and a reproducible record. This exercise has not yet been run.
