---
tags:
  - ai/rag
  - dev/database
---
Provides semantic context

#### The Semantic Gap
how humans think vs how computers store data

```mermaid
graph TD
subgraph Unstructured
id1["Images"]
id2["Text"]
id3["Audio Files"]
end
Unstructured-->id4(["Vector Embeddings"])
id4-->id5[("Vector Database")]
```
