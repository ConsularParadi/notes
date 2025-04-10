---
tags:
  - projects/k8-rag
status: ongoing
---

## Custom Rag Backend

### v1

|                                        Error                                        | Ollama                                                                                                                                                                                                                                                                                                                                                        | RAG                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Relevant Docs Found |     |
| :---------------------------------------------------------------------------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- | --- |
|               Service has not ready endpoints, pods:, expected 1<br>                | Solution:<br>1. Check pod status with `kubectl get pod go-web-7df994ff84-67d89 -o json`.<br>2. Verify if the pod is running and healthy.<br>3. If not, troubleshoot the issue (e.g., network connectivity, container issues).<br>4. Apply `kubectl rollout force` to update the pod.<br>5. Try again with `kubectl get svc` to see if service is updated.<br> | Error: The service is waiting for one of its pods to become ready, but none are available.<br><br>Solution: Check pod status with `kubectl get pod <pod-name> -o json` and update the pod's labels to match the service selector.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | 3                   |     |
|   Container image "go-web:doesNotExist" is not present with pull policy of Never.   | 1. Check if the image exists on Docker Hub or your private registry.<br>2. If it doesn't exist, create a new image or use an existing one.<br>3. Update the container image in your Kubernetes deployment YAML file.                                                                                                                                          | I'm ready to respond. Go ahead with your query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | -                   |     |
|            Deployment default/go-web has 1 replicas but 2 are available             | Error: The Deployment "default/go-web" has an incorrect number of replicas, causing inconsistency with available pods.<br><br>Solution:<br>1. Check pod status using `kubectl get pods -o wide`<br>2. Identify the extra pod(s) and note their names.<br>3. Run `kubectl delete pod <extra_pod_name>`                                                         | I'm ready to respond. Go ahead with your query.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | -                   |     |
| Back-off pulling image "edge.fkinternal.com/docker-external/grafana/grafana:8.5.50" | Error:<br>Back-off pulling image "edge.fkinternal.com/docker-external/grafana/grafana:8.5.50" due to rate limit exceeded.<br><br>Solution:<br>1. Check if the image is publicly accessible.<br>2. If not, contact your internal registry team to update the image URL.<br>3. Update the Dockerfile or deployment YAML with the corrected image URL.           | Here is a simplified version of the Kubernetes error message:<br><br>--- rpc error: code = NotFound desc = failed to pull and unpack image "edge.fkinternal.com/docker-external/grafana/grafana:8.5.60": failed to resolve reference "edge.fkinternal.com/docker-external/grafana/grafana:8.5.60": edge.fkinternal.com/docker-external/grafana/grafana:8.5.60: not found<br><br>Error: The image "edge.fkinternal.com/docker-external/grafana/grafana:8.5.60" was not found in the registry.<br><br>Solution:<br>1. Check if the image exists in the Docker Hub or other registries.<br>2. Verify that the image name is correct and spelled correctly.<br>3. Try pulling a different version of the image, e.g., "edge.fkinternal.com/docker-external/grafana/grafana:8.5.59".<br>4. If still failing, check the Kubernetes node's Docker configuration and ensure it can resolve the image reference. | 3                   |     |
|                                                                                     |                                                                                                                                                                                                                                                                                                                                                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |                     |     |

## [K8 MCP Server](https://claude.ai/share/e936f571-e529-4b6c-a275-68c6bc14ab32) + Claude

> [!example] Prompt
> Analyze my cluster's default namespace and suggest how can I fix the errors

> [!hint] Claude's Response  
> <i>I'll analyze your cluster's default namespace and identify any issues. Let me check what's running there first.</i>  
> ```json
>{
>  "namespace": "default",
>  "pods": [
>    {
>      "name": "go-web-679d655dbb-zqxfn",
>      "namespace": "default",
>      "status": "Running",
>      "createdAt": "2025-03-20T06:28:10.000Z"
>    },
>    {
>      "name": "go-web-7df994ff84-5sww2",
>      "namespace": "default", 
>      "status": "Pending",
>      "createdAt": "2025-03-20T06:28:10.000Z"
>    }
>  ]
>}
>```
> <i>I see there's a pod in Pending status. Let me investigate further:  </i>
> <i>Let me also check what deployments we have: </i>
>  
> <i>Let's look at any events that might provide more context: </i>
>  
> ## **Analysis Summary:**  
> Based on my investigation, I've identified the following issue in your default namespace:  
>  
> **Problem**: One pod (`go-web-7df994ff84-5sww2`) is stuck in Pending state because it's trying to use a non-existent image `go-web:doesNotExist` with a pull policy of "Never".  
>  
> The error has occurred **4,206 times since March 20th**, indicating this is an ongoing issue.  
>  
> ## **Root Cause:**  
> 1. The image `go-web:doesNotExist` doesn't exist locally on the node.  
> 2. The pull policy is set to **"Never"**, which means Kubernetes won't try to download it from a registry.  
> 3. This is causing the container to fail to start, leaving the pod in a **Pending** state.  
>  
> ## **Solution:**  
> You have a few options to fix this issue:  
>  
> ### **1. Update the deployment to use a valid image** (Recommended)  
> - You'll need to update the deployment to use a correct image name that either exists locally or can be pulled from a registry.  
>  
> ### **2. Build the required image locally**  
> - If you need this specific image, you can build it locally on the **minikube node**.  
> - Tag it as `go-web:doesNotExist` so the container can use it.  
>  
> ### **3. Change the pull policy**  
> - If the image exists in a registry, change the **pull policy** to `"IfNotPresent"` or `"Always"`.  
>  
> ## **Implementation Steps:**  
> Here's how to implement the first solution (assuming you want to use a standard **nginx** image instead):  
>  
> ```bash  
> # Update the deployment to use a valid image  
> kubectl set image deployment/go-web go-web=nginx:latest -n default  
>  
> # Verify the deployment updates  
> kubectl rollout status deployment/go-web -n default  
> ```  
>  
> If you need to keep your specific **go-web** application, you would need to:  
> 1. **Build your application's Docker image**  
> 2. **Tag it appropriately**  
> 3. Either:  
>     - **Push it to a registry** and update the deployment to pull from there, or  
>     - **Load it directly into minikube** with `minikube image load your-image:tag`  
>  
> **Would you like me to help you implement one of these solutions?**  
