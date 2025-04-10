---
tags:
  - projects/k8-rag
status: ongoing
---

## Custom RAG Backend + [[Existing Solutions#**2. How K8sGPT Works**|k8sgpt]]
### v1

```mermaid
graph LR
id1["k8sgpt"]
subgraph Go
id2["Open AI compatible API"]
id3["Generate LLM Response"]
end
id3-- LLM Output -->id1
id1-->id2
subgraph Python
id6["Convert Documents to Embeddings"]
id4["Retrieve Embeddings"]
end
id2-- Query -->id4
subgraph Docker
id5["Qdrant Vector Store"]
end
id4<-->id5
id4-- Context -->id3
```

#### Workflow

##### 1. Detect Kubernetes Issues  
- **K8sGPT** scans logs and detects potential errors in the Kubernetes cluster.  

##### 2. Query the Vector Database for Relevant Information  
- K8sGPT sends a **query** to the **Go-based OpenAI-compatible API**.  
- The API forwards this query to the **Python-based retrieval system**.  

##### 3. Retrieve Relevant Documents  
- The Python system searches for relevant documents in the **Qdrant vector store** using embeddings.  
- It finds and fetches similar documents that match the issue description.  

##### 4️. Generate a Response Using LLM  
- The retrieved documents are sent back to the **Go API** as "context."  
- The **LLM (Large Language Model)** processes the query along with the retrieved context.  
- The LLM generates a detailed response explaining the issue and possible solutions.  

##### 5️. Send Response to K8sGPT  
- The response from the LLM is returned to **K8sGPT**, which presents it to the user.  

#### Features
- OpenAI compatible APIs. Drop in replacement for existing k8sgpt supported backends.
- RAG based solution generation using runbooks stored as embeddings in Qdrant vector store.

#### [[Results#v1|Output]]

#### Limitations and Challenges
1. All embeddings need to be regenerated whenever server is started.
2. Not all local cluster errors are being processed.

#### Future Scope
- Provide link to documents that were referred to in the response.
- Prompt engineering to get better response. Custom prompt input in k8sgpt.
- Cleaning the incoming request from K8sgpt for better context retrieval.
- Try different chunking & retrieval methods. Use different file formats.

## [K8 MCP](https://github.com/Flux159/mcp-server-kubernetes) + Claude


```mermaid
sequenceDiagram
    participant Client
    participant Transport as StdioTransport
    participant Server as MCP Server
    participant Handler as Request Handler
    participant K8sManager as KubernetesManager
    participant K8s as Kubernetes API

    Client->>Transport: Send Request via STDIO
    Transport->>Server: Forward Request

    alt Tools Request
        Server->>Handler: Route to tools handler
        Handler->>K8sManager: Execute tool operation
        K8sManager->>K8s: Make API call
        K8s-->>K8sManager: Return result
        K8sManager-->>Handler: Process response
        Handler-->>Server: Return tool result
    else Resource Request
        Server->>Handler: Route to resource handler
        Handler->>K8sManager: Get resource data
        K8sManager->>K8s: Query API
        K8s-->>K8sManager: Return data
        K8sManager-->>Handler: Format response
        Handler-->>Server: Return resource data
    end

    Server-->>Transport: Send Response
    Transport-->>Client: Return Final Response
```

####  Workflow

###### 1. Client Sends Request  
   - The **Client** sends a request using **STDIO** (Standard Input/Output Transport).  
   - The **Transport** forwards this request to the **MCP Server**.  

###### 2. MCP Server Routes Request  
   - If the request is for **tools**, it's routed to the **Tools Handler**.  
   - If it's a **resource request**, it's routed to the **Resource Handler**.  

###### 3. Handling a Tools Request  
   - The **Tools Handler** calls the **KubernetesManager** to execute the tool operation.  
   - The **KubernetesManager** interacts with the **Kubernetes API** to process the request.  
   - The response is sent back through the chain: **KubernetesManager → Handler → MCP Server**.  

###### 4. Handling a Resource Request  
   - The **Resource Handler** requests resource data from the **KubernetesManager**.  
   - The **KubernetesManager** queries the **Kubernetes API** for the required information.  
   - The response is formatted and sent back through the chain: **KubernetesManager → Handler → MCP Server**.  
###### 5. Final Response  
   - The **MCP Server** sends the response back via **Transport (STDIO)**.  
   - The **Client** receives the final processed response.  

#### Features
- Automated k8 debugging by LLM using native k8 APIs.
- LLM takes into account outputs from multiple APIs in order to debug and explain the problem.
- Accepts natural queries, creates filters for pod names, namespaces based on the problem at hand.

#### [[Setup#MCP Server + Claude|Setup]]
#### Limitations & Challenges
- Yet to be discovered.
#### [[Results#MCP Server + Claude|Output]]

#### Future Scope
- Integrate custom runbooks for more defined responses.
- Look at auto-remediation using tools in MCP.
- Integrate metrics from monitoring tools.
- Read up on other components of MCP and their impact on the response accuracy.
