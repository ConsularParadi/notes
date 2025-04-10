**Remote Procedure Call**
Protocol or a method that allows a program to **execute a function** or a procedure on a **remote serve**
Standardizes communication between microservices. 

Communication framework introduced in 2015, governed by [[CNCF]].

```mermaid
---
title: Backend Microservices
---
graph LR
id1[Python]<-->id2[Golang]
id2<-->id3[Rust]
id1<-->id3
```

#### Why: 
- Convenience: Abstracts API calling mechanism regardless of the programming langauge. Hides the complexity of remote call. Easy to use and strong API contract. Invoke remote call just like local call. Most RPC frameworks support most modern languages. Mundane tasks are abstracted :
	- failures (payload conversion to native objects)
	- retries (n/w protocol and multiplexing)
> [!warning] 
> Slower than local calls:
>- Marshalling and unmarshalling
> - Network packet movement

- Protocol buffers: Helps in code generation, schema is defined by the protocol.
- Performance: Implements connection with HTTP 2.0 and protocol buffers are serialized and sent as binaries. (whereas JSON is not very space efficient).
	- compression
	- multiplexing
	- connection pool
	- streaming
- Security is a plug.
- Multi language communication
- RPC can use any layer 3 communication protocol (TCP or UDP). RCP can also happen over HTTP. gRPC uses HTTP/2 as transport.

#### Stub
Converts methods, request types, response types into form used by RPC system.

Stub interface description language (.proto)
1. Write the interface definition
2. Write server program that implements the interface (generates stub and developer writes the business logic)
3. Write client program that uses the same interface to talk to the server.

#### Cons
- Stubs need to be regenerated when signature changes
- Testing RPC is non-trivial
- Getting started is a little challenging.
- Browser support is limited.














