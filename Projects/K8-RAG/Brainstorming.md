---
tags:
  - projects/k8-rag
status: pending
---
# RAG

![[K8-RAG-Brainstorming-Mindmap.svg]]
## 1. Query Refinement and Restructuring

### 1.1 Metadata Identification
- Provide LLM with cluster context such as resource naming, namespaces etc.
- Pass query through LLM to identify resources being requested and generate metadata and resource names accordingly

## 2. Document Retrieval

### 2.1 Reduce Search Space
- As k8 logs are always updating, it does not make sense to store everything beforehand in a VectorDB.
- Realtime document retrieval and embedding generation based on query is a more suitable approach.
- As k8 logs can be structured into datetime and resources, filter and fetch relevant documents based on metadata provided by LLM.
