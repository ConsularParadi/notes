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
- Worked on creating a mock backend to simulate memory spikes.
- Setup LibreChat and connect it to MCP using SSE.
##### Week 3
- Created K8 mcp server in go to test `get_pods` and `get_events` functionality.
- Explored k8s golang sdk for creating MCP.
- Developed K8s MCP with 4 basic functionalities, using best coding practices.
- Enabled server to switch between SSE and Stdio protocol on startup.
##### Week 5
- Developed P8s MCP server for querying P8s instance using LLM.
- Tested SSE protocol for both MCP servers.
- Debugged Stdio protocol not working for both servers.
- Understood what is ArgoCD and how to deploy its agent into K8s.
- Added a makefile for easier project setup
### May 2025
##### Week 1
- Transferred existing knowledge about project to official documentation standards
- Streamlined all POCs' workflow for faster testing and deployment
##### Week 2
- Completed documentation and prepare for demo.
- Refactored current MCPs to support error handling.
- Created PRD document for internal LLM access
##### Week 3
- Understood LLD and created a Kubernetes MCP LLD document
- Modified official documentation according to suggested changes
- Prepared report and video PPT according to course requirements

