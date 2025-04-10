---
tags:
  - ai/gen
  - dev/api
---
Model Context Protocol

Efficient and structured context to LLM. 
Standard way to connect AI models to different data sources and tools.
Works on standard input/output

### Components
- **MCP Hosts**: Programs like Claude Desktop, IDEs, or AI tools that want to access data through MCP
- **MCP Clients**: Protocol clients that maintain 1:1 connections with servers
- **MCP Servers**: Lightweight programs that each expose specific capabilities through the standardized Model Context Protocol
- **Local Data Sources**: Your computer’s files, databases, and services that MCP servers can securely access
- **Remote Services**: External systems available over the internet (e.g., through APIs) that MCP servers can connect to.


### Resources
Expose data and content from your servers to LLMs

Resources are a core primitive in the Model Context Protocol (MCP) that allow servers to expose data and content that can be read by clients and used as context for LLM interactions.

> [!note] 
> Resources are designed to be **application-controlled**, meaning that the client application can decide how and when they should be used. Different MCP clients may handle resources differently. For example:
>- Claude Desktop currently requires users to explicitly select resources before they can be used
>- Other clients might automatically select resources based on heuristics
>- Some implementations may even allow the AI model itself to determine which resources to use
>
>Server authors should be prepared to handle any of these interaction patterns when implementing resource support. In order to expose data to models automatically, server authors should use a **model-controlled** primitive such as [Tools](https://modelcontextprotocol.io/docs/concepts/tools).

Resources represent any kind of data that an MCP server wants to make available to clients. This can include:

- File contents
- Database records
- API responses
- Live system data
- Screenshots and images
- Log files

Resource can be in text format or binary.

> [!tip] 
> Use `resources/list` endpoint to expose a list of concrete resources.

> [!warning] 
> Still need to read more about dynamic resource exposure.

For dynamic resources, servers can expose [URI templates](https://datatracker.ietf.org/doc/html/rfc6570) that clients can use to construct valid resource URIs:

```typescript
{
  uriTemplate: string;   // URI template following RFC 6570
  name: string;          // Human-readable name for this type
  description?: string;  // Optional description
  mimeType?: string;     // Optional MIME type for all matching resources
}
```


### [Prompts](https://modelcontextprotocol.io/docs/concepts/prompts)

Prompts enable servers to define reusable prompt templates and workflows that clients can easily surface to users and LLMs. They provide a powerful way to standardize and share common LLM interactions.

Prompts in MCP are predefined templates that can:
- Accept dynamic arguments
- Include context from resources
- Chain multiple interactions
- Guide specific workflows
- Surface as UI elements (like slash commands)

> [!question]
> Understand how fetching a prompt using `prompts/get` works.

### [Tools](https://modelcontextprotocol.io/docs/concepts/tools)
Tools are a powerful primitive in the Model Context Protocol (MCP) that enable servers to expose executable functionality to clients. Through tools, LLMs can interact with external systems, perform computations, and take actions in the real world.

### [Transport](https://modelcontextprotocol.io/docs/concepts/transports)
Transports in the Model Context Protocol (MCP) provide the foundation for communication between clients and servers. A transport handles the underlying mechanics of how messages are sent and received.

- Uses JSON-RPC 2.0

Provides two standard transport implementations:
1. stdio (Standard Input/Output)
2. SSE (Server-Sent Events)

Can also create custom transport implementations.

Can find many server implementations [here](https://github.com/modelcontextprotocol/servers?tab=readme-ov-file)