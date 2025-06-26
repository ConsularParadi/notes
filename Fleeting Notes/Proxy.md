---
tags:
  - dev/ops
  - dev/concepts
---
## Forward Proxy
![[Proxy - Forward.png]]
Acts as a shield between private network and public network.
1. Access control
2. Monitoring
3. Security
4. Cache responses

Ex: [[Socks]], [[HTTP(s) Proxy]]


## Reverse Proxy
![[Proxy - Reverse.png]]
Redirects external request to an internal resource.
1. Security - protects IP address
2. Logging
3. Cache responses

Ex: Nginx reverse proxy, Traefik, Caddy

> [!faq] Why do we need a reverse proxy if we have a load balancer ?
> Reverse proxy provides features which makes the layered approach better :-
> 1. More fine-grained routing rules (ex: a user always connects to the same server).
> 2. SSL and TLS termination.

