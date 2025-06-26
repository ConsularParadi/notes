---
tags:
  - cs/networks
status: pending
---
```mermaid
---
title: How To Internet
---
graph LR;
subgraph India
id1[PC]
id2[Laptop]
id3[Mobile Phone]
id4(Switch)
id5(Access Point)
id6((Router))
id1-->id4
id2-->id4
id3-->id5
id4-->id6
id5-->id6
end
subgraph Russia
id12[Server]
id13[(Switch)]
id11((Router))
id12-->id13
id13-->id11
end
subgraph Internet
id6<-->id7[R1]
id7<-->id8[R2]
id8<-->id9[R3]
id9<-->id10[R4]
id7<-->id9
id7<-->id10
id8<-->id10
id10<-->id11
end
```
Internet : a public network of networks

WAN : a collection of LANs. Maybe used by companies to connect privately between different office locations using [[#VPN]].

#### VPN
High security encrypted packet transmission between two machines.

## Hardware

#### Hub
Rebroadcast data to every other machine connected to it on a local network. Can only detect if a device is connected it.
#### Switch
Stores physical (MAC addresses) of devices connected to it. Acts as a hub but only sends data packet to a specified machine.
- Exchange data on LAN

> [!attention] 
> To exchange data outside their own network, a device needs to be able to read IP addresses
#### Router
Routes or passes internet connection to all devices.
- May have built-in switch
- Also acts as a WAP

Routing Table

> [!summary] 
> Hubs and switches are used to create networks.
> Routers are used to connect networks.

#### Modem
Modem demodulates incoming analog signal (internet) into a digital signal (computer) and vice versa.

#### Access Point
Wireless alternative to switch

#### Cables
1. Fiber Optic
2. CAT
### Protocols

##### BGP
Border Gateway Protocol (2 napkin protocol)

- Allows different networks to communicate with each other.
- Runs on TCP protocol on port 179









- [ ] 