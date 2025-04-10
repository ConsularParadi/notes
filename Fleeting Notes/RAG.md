---
tags:
  - ai/gen
status: ongoing
---
Retrieval Augmented Generation

RAG is relevant when AI needs external knowledge to perform a task, but
1. It's too big to fit in the context window
2. It fits in the context window but contains too many distractors

Solves 2 problems with LLMs :
- No source
- Out of date
**

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXfz1Y18rPQAX12X6JHNXxHluRI8eacINZuCIxfBrd8-te6dFFOIIWlcqu9mu3dn99oZCD5JiJZb25u_UnhI-EyxBOC8xYVPl8Xd287P_6mFh2wsh8OrIonwsMPkVZ6uWoG0-e9JNQ?key=NiMG1ijhNqpZVtnbmnKA-pkv)

  

### What is RAG (Retrieval-Augmented Generation)?

RAG (Retrieval-Augmented Generation) is an AI framework that enhances language model outputs by combining two key processes:

1. Retrieval – The system first searches a knowledge base (e.g., a database, document store, or vector index) to find relevant information based on the input query.  
      
    
2. Generation – The retrieved information is then provided as context to a language model (LLM), which generates a response using both its trained knowledge and the retrieved data.  
      
    

This approach ensures that the model doesn’t rely solely on pre-trained information but can dynamically pull in relevant and updated facts before forming a response.

---

  
  
  

### Key Benefits of RAG

#### 1. Access to Up-to-Date Information

Traditional language models (like GPT-4) rely on static training data, which can become outdated. RAG allows the model to fetch the latest information from external sources, making it adaptable to new data without retraining.

#### 2. Improved Accuracy & Reduced Hallucinations

Since the model retrieves facts before generating a response, it’s less likely to hallucinate (i.e., make up incorrect information). This leads to more factually accurate and trustworthy outputs.

#### 3. Domain-Specific Knowledge Integration

RAG can be connected to private/internal databases, enabling it to generate responses that are highly relevant to a specific domain (e.g., enterprise documentation, proprietary systems) rather than relying on general web-trained knowledge.

#### 4. More Explainable & Verifiable Responses

Unlike black-box models that generate answers without showing sources, RAG allows us to trace back the information to its source, making responses more interpretable and auditable.

#### 5. Scalability & Efficiency

- Reduces the need for fine-tuning large LLMs by allowing external knowledge injection at runtime.  
      
    
- Efficiently retrieves relevant context without requiring the model to store everything in its parameters, leading to better memory management and scalability.  
      
    

---

### Why is RAG Preferred Over Fine-Tuning?

|   |   |   |
|---|---|---|
|Feature|Fine-Tuning Only|RAG Approach|
|Adaptability|Needs retraining for new knowledge|Can retrieve and use new knowledge dynamically|
|Data Efficiency|Requires a large dataset for retraining|Uses existing structured/unstructured knowledge sources|
|Explainability|No direct reference to sources|Provides source-backed responses|
|Computational Cost|Expensive retraining for updates|Low cost, fetches relevant data at runtime|

---

### Conclusion

RAG bridges the gap between static knowledge models and real-time, knowledge-driven AI. It allows LLMs to provide accurate, domain-aware, and up-to-date responses while reducing hallucinations and improving explainability.

  
**
##### Takeaways
- Every component matters
- Each component needs to be optimized

```mermaid title:"RAG Structure"
graph LR
subgraph OFFLINE
id1((unstructured docs))-->id2@{ shape: docs, label: "Multiple documents"}---id3[classfication, tagging, information extraction]---id4[docs, chunks, metadata]-->id5([Embeddings])-->id6[(Vector Database)]
end
subgraph ONLINE
id7((Prompt))---id8[Retrieval Model]---id9[Context Window]--->id10[LLM]-->id11{Output}
end
id6-->id8
```

## Components

### Offiline
#### Ingest and Index Data

Online
#### Retrieval
- vector search, bm25 search
- top k relevant document chunks

## Optimization
### Preprocessing
##### Document Chunking
- maybe too big, includes irrelevant context, maybe too small, leaving too much context.
- fixed vs dynamic chunking, physical vs semantic chunking (paragraph vs topic wise)
##### Metadata Creation
- directly within retrieval process to improve context quality, create usable retraining data
- Information extractors, classification models
##### Embedding
- The quality of your embeddings drive the quality of your retrieval model.
- used to score chunks in their relevancy to prompt.
- choose the correct pre-trained embedding model, baseline ability to distinguish relevant from irrelevant chunks
- Fine tune to better distinguish. (create prompt+relevant chunks, prompt+irrelevant chunks (manual, programmatic or synthetic generation))
### Retrieval
##### Relevance Score
- The more context you add. the noisier and slower it is, less context, higher risk of missing something (precision vs recall)
- Choose chunks based on ranked relevance and context window size (instead of ktop)
### Query
##### Structured Queries
- Filter query through LLM to find relevant keywords and create filters according to syntax and structure of original data.

> [!warning]
> May add latency to frontend


