---
tags:
  - dev/ops
  - dev/concepts
  - dev/tool/k8
---

![[Kubernetes - HighLevelArchitecture.png]]

#### Namespaces

##### When is required
- Group similar resources (ex: logging, monitoring, elasticsearch)
- Conflicts: many teams, same application
- Resource sharing: staging and deployment use same monitoring and nginx ingress controlle, Blue Green Deployment
- Access and resource limits on namespaces

##### Characteristics
- Cant access most resources from another namespace (ex: configmap, secret)
- Can access services
- Volume and Node Volume among some other components cannot be defined inside a namespace
`kubectl api-services --namespaced=false`

Use namespace in Configmap instead of creating it using kubectl

Install `kubectx` and use `kubens` to set active namespace to avoid writing it in every file

### Ingress

[[Proxy#Reverse Proxy|Reverse Proxy]] for k8.
Specify routing rules

![[Kubernetes - Ingress.png]]
##### Ingress Controller
- evaluates all rules
- manages redirections
- entrypoint to cluster
- many third-party implementations (default k8-nginx)

Needs a load balancer (entrypoint) to ingress controller

Can create multiple paths or subdomains
Requires editing /etc/hosts for minikube
TLS can also be configured

### Helm

What is helm ?
Package Manager for K8 
- to package YAML files.
- templating engine (define a common blueprint) common values supplied via values.yaml (practical for CI/CD)
- Same applications deployed across diff. environments (dev, staging, prod)
- Release management

What is Heml Chart ?
packaged YAML files to be used as packages in different k8 projects.
Ex: MySQL, MongoDB, Elastic Search

Some values can be overwritten using another values file that is specified during `helm install`

##### Helm Chart Templates

Helm **chart templates** are reusable, dynamic configuration files used to define Kubernetes resources like Deployments, Services, ConfigMaps, etc. Instead of writing static YAML files, **Helm templates use Go templating syntax** (`{{ ... }}`) to make the configurations **dynamic and reusable**.

---

## **🔹 Why Use Helm Templates?**

1. **Avoid Repetitive YAML** → Define variables instead of hardcoding values.
2. **Parameterize Deployments** → Use `values.yaml` for environment-specific settings.
3. **Easier Maintenance** → One template can work for multiple environments (e.g., Dev, Staging, Prod).
4. **Override Configurations Easily** → Users can override settings via CLI or `values.yaml`.

```bash
mychart/
│── charts/                   # (Optional) Subcharts
│── templates/                 # Helm Templates
│   ├── deployment.yaml        # Deployment template
│   ├── service.yaml           # Service template
│   ├── _helpers.tpl           # Helper functions (optional)
│   ├── ingress.yaml           # Ingress template (optional)
│── values.yaml                # Default values for templates
│── Chart.yaml                 # Chart metadata
│── README.md                  # Documentation

```

## **How Do Helm Templates Work?**

- The files inside `templates/` contain **Go templates** (`{{ ... }}`) that are filled with values from `values.yaml`.
- When you **install or upgrade** a Helm chart, Helm **renders the templates** into complete YAML files and applies them to Kubernetes.
### Persistent Volume
- Storage doesn't depend on pod lifecycle
- Storage must be available on all nodes
- Needs to survive cluster crashes.

Outside of namespace

Persistent Volume Claim

```mermaid
graph LR;
subgraph Node;
subgraph NameSpace;
id1[[pod1]]
id2[[persistent volume claim]]
id1-->id2
end
id3(Remote Storage PV)
id4(Local Storage PV)
end
```

### Storage Class
Creates persistent volumes dynamically based on pv
can use a cloud storage provider

####  StatefulSet
For deploying stateful applications that store data
- Example : database

Replicating statefuls apps is difficult

Requirements:
- can't be created/deleted at same time
- can't be randomly addressed
- replica Pods are not identical
	- stick identity for each pod
	- same specification but not interchangeable
	- persistent identifier across any rescheduling (pod dying and restarting)

#####  Scaling databse applications
- Writing cannot be parallelised (master and slave pods for db)
- Pods do not use the same physical storage -> continuous synchronization of data
- Master changes data -> each slave pod also changes its own set of data
- Storage has pod state. So if a pod dies, the storage can reattach to the new instance of the pod.
- StatefulSet pod get fixed ordered names
- individual dns name for each pod also available alongside the normal service access.

### K8 Services

not a process, just an abstraction.

- pods are ephemeral - are destroyed frequently.
- service provides:
	- stable and persistent IP address.
	- loadbalancing
	- loose couping within and outside cluster

- list service endpoints (all pods it is communicating with) using:
`kubectl get endpoints`

- Multi port services (have to name each port)
	- Ex: Prometheus also wants to access logs which are on a mongodb pod with a different port

##### Service Communication
- selector : to identify pod based on labels (should match all the selectors)
- targetPort: which port to be used to communicate with the pod
##### Cluster IP
internal service
- default type
is only accessible within the cluster

##### Headless
Communication with specific pod (ex: stateful app master pod)
`clusterIP: None`
Usually headless is alongside a clusterIP so that client can access a specific pod as an extra feature

##### Nodeport
30000 - 32767
- Accessible for external traffic (ip address of worker node : nodeport)
- Not secure (NOT FOR PRODUCTION USE CASE). Either configure ingress or load balancer

##### LoadBalancer
- creates clusterip and nodeport service
- entrypoint is load balancer.
#### Deployment
Deployment -> Replicaset -> Pod

#### Kubectl

#### KT - 20/02
kubelet -> controlplane agent, periodic healthcheck update
CR -> container runtimer (ex: containerd)

Flipkart Custom Components:
- Service
	- CCM (cloud controller manager)- integrating self cloud constructs with k8
		- Ex: Assign virtual IP from FK load balancer, create k8 load balancer service according to custom network (underlying FK defined) for a pod group.
	- FKAdapter - For FK services to communicate with k8
		- Ex: Network services getting pods for a requested load balancer (polling call)
- Webhook
	- Validating
	- Mutating
(MTL team (monitoring, telemetry and logging))
- Logging - logsvc
- Monitoring
	- Alerts - zenduty
	- Dashboard - grafana-cosmos(prometheus)

```mermaid
graph TD
subgraph Node
subgraph Pod
id1[container1]
id7[container2]
end
id8{DaemonSet LogSVC}
end
subgraph Monitoring
id1-->id2[Cosmos]
end
subgraph Logging
id1-->id6[LogSvc]
end
subgraph User
id2-->id3[TPS,Request-Latency,Errors,Status]
end
subgraph ALM/System
id2-->id4["CPU(throttling),Memory(OOM),N/W(saturated,packet-drop)"]
id4-->id5((KubeP8S))
end
```

- DNS
	- FCP DNS (by network services) - Global DNS
	- Core DNS - cluster local DNS for Intracluster comm. (If cant, call another nameserver)
	- Node Local DNS -  for intranode comm. cached calls.
	- Multi Cluster Service Discovery - inter Core DNS comm.
- Cluster Registry
	- Query for cluster based on region, prod/dev etc.
- Billing
	- metering agent to bill each team based on cluster usage
- Tenant Registry
	- Self-served registry of all tenants to deploy clusters and update accesses
	- Reviewed using QMS (Capacity Review Board)
- PDB-controller (pod disruption budget)
	- how much % of pods can go down at any given time.
- Ottoscalr
	- horizontal scaling of pods based on usage
- Fleet
	- declarative way of cluster management
- Spyglass
	- debugging for heapdumps, memdumps, flame graphs
- GPU
	- gpu maintainenance
- Node Problem Detector
	- run checks on nodes for periodic health check
- Draino
	- drain node of pods
- Chaos
	- what happens in case of chaos (chaos scenarios)
- [Karmada](https://github.com/karmada-io/karmada)
	- multi-cloud k8 orchestration
#### Tests
unit, integration, regression (smoke) testing

#### Controller
- listen to events and react (reconcile)

### Stateless Application
- Deployment
- Service
- Configmap


### Stateful Applications
Manual intervention necessary (requires human operators)
- All replicas are different
- Own state and identity
- Order important

##### Operator
Allows automated software operator in stateful applications. (Custom Control Loop)
- makes use of CRDs (Custom Resource Definitions)
- application-specific knowledge to automate entire lifecycle management

##### ConfigMaps
Configuration files for 



## Control Plane
##### Components
1. API Server
	1. Communication between components, talks with kubelet inside a node for healthcheck
	2. Webhook communication

> [!question] 
> podgroups and instance groups in cluster communication

 > [!question] 
 > What are cloud controller managers
 
 




















