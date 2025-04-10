---
status: ongoing
---
### Jan 2025
##### Week 3
- JEDI
##### Week 4
- JEDI
### Feb 2025
##### Week 1
- Got familiar with Flipkart internal tools and infrastructure.
- Onboarded to multiple internal platforms.
##### Week 2
- Understand the fundamentals of go.
- Create a web server in go.
##### Week 3
- Understand the fundamentals of kubernetes.
- Deploy the created go web server in k8s.
##### Week 4
### March 2025
##### Week 1
##### Week 2
##### Week 3

- Explored MCP protocol – architecture, components, and pipeline design.  
- Tried implementing an MCP server on top of K8sGPT using **gRPC**.  
> [!warning] Blocker
> Deep dive into gRPC for better understanding of the protocol if k8sgpt MCP server is required.

##### Week 4
- Built a prototype combining **Claude + MCP server** for LLM-assisted K8s debugging.  
- Documented findings & current workflow.
- Deep dived into RAG, MCP and Agentic architectures and documented their fundamental concepts.
- Compared the 3 approaches with respect to current problem statement.
- Found ways to provide context to LLM before it starts planning.

### April 2025
##### Week 1
- Explored multi-agent and event driven architecture.
- Created MCP server for Flipkart's internal RAG platform (for chat completetion).
- Tried integrating MCP with Ollama using oterm (not yet supported officially).
- Successfully integrated own MCP server with Claude, solving dependency issues.
###### Week 2
- Migrated rag MCP server to Go from python.
- Documented current workflow involving multiple MCP calls with RAG support.
- Worked on creating a mock backend to simulate memory spikes and observed the metrics using Grafana.

