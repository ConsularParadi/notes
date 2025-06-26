---
tags:
  - dev/tool/argo
  - dev/ops
---
##### What
A continuous delivery tool for [[Kubernetes]] based on [[GitOps]] prinicples.
##### Why
- K8s access control
- Extension to K8s (reads resources through etcd, see cluster state through controller)
- Cluster observability
##### How
![[ArgoCD - Flow.png]]
- Deploy in K8s cluster
- Configure to track Git repo
- It monitors for any changes and maintains the desired state automatically.

## Configuration
- Can be configured using K8s manifest file for Application CRD.

## Working with Multiple Clusters
1. Git branch for each cluster
2. Use overlays with kustomize

###### Alternatives
- Flux
- JenkinsX

