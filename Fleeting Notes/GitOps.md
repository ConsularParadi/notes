---
tags:
  - dev/concepts
  - dev/ops
---
##### What
GitOps is the practice of integrating git and ci/cd into your IaC deployment pipeline.
##### Why
- Access Control
- Version control.
- Automatic and efficient deployment.
- Better team collaboration.
- Integrated testing and enhanced security.
- Allows easy rollback in case of failure.
- Disaster recovery
##### How
![[GitOps - Flow.png]]

## Continuous Deployment/Delivery (CD)
##### Pull
![[GitOps - Pull Deployment.png]]
-  Agent installed in deployment environment , ex: K8s cluster
-  Monitors and compares desired state with actual state
-  Applies the changes necessary to get the desired state.
- Ex: [[ArgoCD]], Flux
##### Push