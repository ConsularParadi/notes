---
tags:
  - ai/rag
---
Cache Augmented Generation

```mermaid
graph LR
id1["Documents"]
subgraph LLM
id2["KV Cache"]
id3["Model"]
end
id1-- creates context window for LLM -->id2
id2---id3
id4["Query"]
id5["Output"]
id4-->id3
id3-->id5
```

### Components
##### KV Cache
Key-value cache
- represented model's encoded form of all the documents
- created from each self-attention layer

### Use Cases
1. IT Helpdesk Bot
	- not frequently updated
	- small knowledge base