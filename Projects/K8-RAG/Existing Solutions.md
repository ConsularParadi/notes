---
status: completed
tags:
  - projects/k8-rag
---
# K8sGPT[ ](https://github.com/k8sgpt-ai)

> [!tldr] 
> CLI tool that programmatically scans clusters for errors and delivers the information to user in plain English.

## **1. Introduction**

K8sGPT is an open-source diagnostic tool designed to analyze Kubernetes clusters, detect errors, and provide insights in natural language. This review examines its functionality, integrations, advantages, and limitations to understand its potential use cases.

## **2. How K8sGPT Works**

### **2.1 Core Functionality**

- K8sGPT scans **logs, configurations, and real-time Kubernetes events** for potential issues.
- It uses **AI-driven analysis** to interpret errors and explain them in a way that is human-readable.
- Can be used as a **CLI tool**. Also may support **multi-cluster monitoring** by running an **operator** inside a Kubernetes cluster.

### **2.2 Workflow Overview**

1. **Data Collection:**
    - Extracts logs, configurations, and cluster events.
    - Scans for anomalies in node conditions, pod statuses, and resource configurations.
2. **Error Detection & Analysis:**
    - Uses **predefined heuristics** to identify failures (e.g., CrashLoopBackOff, resource constraints).
    - Can integrate **cybersecurity scanners like Trivy** for vulnerability detection.
3. **Natural Language Explanation:**
    - AI-based response generation to **describe the problem in plain English**.
    - Customizable explanations based on fine-tuning parameters.
4. **Actionable Insights:**
    - Suggests remediation steps based on detected issues.
    - Can be **extended with external tools** for deeper analysis.

![[K8sGPT-LogicFlow.excalidraw.svg]]

### **2.3 Tech Stack**

- Cobra - CLI App
- Viper - Configuration Management

## **3. Deployment Models**

### **3.1 CLI Tool Mode**

- Runs on-demand in a **local environment** to troubleshoot Kubernetes clusters.
- Requires manual execution of commands and applying filters for specific checks.

### **3.2 Operator Mode (Cluster-Wide Monitoring)**

- **Deployed inside a Kubernetes cluster** to continuously watch for errors.
- Works in the background, scanning logs and configurations automatically.
- Can trigger notifications or alerts based on detected issues.

## **4. Integrations**

- **Trivy:** Security vulnerability scanning.
- **Potential future integrations:** ArgoCD (for deployment analysis), Prometheus (for observability).
- **Customization options:** Supports external plugins to extend functionality.

## **5. Pros and Cons Analysis**

| Feature                       | Pros                                                                                                                             | Cons                                                                                                                                                                      |
| :---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Proagrammatic Error Detection | Provides deterministic output with negligible hallucination.                                                                     | Not adaptive to changing k8 logs and error handling without manual programming.                                                                                           |
| Diagnostic Capabilities       | Limited to error detection. Integrations like Trivy and Prometheus provide cybersecurity and metric analysis.                    | Only looks for declared errors. May not be able to provide contextual information around the error. Does not work for application level or non-k8 errors out of the  box. |
| Input                         | Provides CLI interface for manually invoking commands. Also has an operator that watches for errors from inside the cluster.<br> | Does not have a natural langauge input interface which limits the userbase.                                                                                               |
| Output                        | Gives output with a natural langauge explaination which is useful for non-technical users.                                       | Provides general actionable insights which may not align with how the company handles the errors.                                                                         |

## **6. Limitations & Challenges**

- **Error-Only Focus:** Does not provide insights into overall cluster health beyond failures.
- **Manual Configuration:** Requires **explicit commands** and filters for specific insights.
- **Fine-Tuning Dependency:** Out-of-the-box responses may not be **organization-specific**.
- **No Built-in Application-Level Analysis:** Does not analyze business logic failures inside applications.

## **7. Future Scope**
 
![[Existing Solutions - K8sGPT-Advanced Approach.png]]
### 7.1 Learning from Human Operator
- Fine tune the existing model based on human operator response to an issue.
- The model learns to respond to errors in a similar way.
### 7.2 Auto Remediation
- Once the model is able to learn how to tackle general issues and errors as per the company policy, it either autonomously solves issue or raises PR requests with relevant resolutions to issues.
## **8. Conclusion & Future Considerations**

K8sGPT is a valuable tool for **Kubernetes troubleshooting**, offering **AI-powered diagnostics and integrations with security tools**. However, its **error-centric approach** means organizations must integrate it with additional monitoring and observability solutions for a **comprehensive cluster health assessment**. Further exploration should focus on:

- Expanding integrations with **observability tools** (e.g., Prometheus, OpenTelemetry).
- Exploring **fine-tuning approaches** for organization-specific needs.
- Evaluating **real-world performance** in large-scale multi-cloud environments.

# AI Agent based K8 Diagnosis

1. [Opsy ](https://github.com/datolabs-io/opsy)
2. [Kait](https://github.com/asaharland/kait/?tab=readme-ov-file)
	- [Demo](https://medium.com/@asajharland/building-a-kubernetes-ai-agent-using-autogen-6c3b401f8c20)


