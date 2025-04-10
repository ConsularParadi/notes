> [!tldr]
> Creates identical images for multiple cloud infrastructure platforms from a single configuration file.

##### Hello

#### Advantages
2. Version controlled
3. Cross platform consistency
4. Automate everything

#### Stages
5. Builder -> platform responsible for creating the image
	- Base Image
6. Provisioners -> are used to provide instructions to configure/modify the base image
7. Post-processors -> run after builders and provisioners and can be used to upload artifacts, compress and repackage files/images

![[Packer - intro.png]]



```mermaid
---
title: Mutable Infrastructure
---
graph TD
id1["Develop Application"]-->Deploy
subgraph Deploy
id2(("Server 1"))
id8(("Server 2"))
id9(("Server 3"))
end
Deploy-->Configure
subgraph "Configure"
id3["Install OS"]
id4["Install packages"]
id5["Secure/Harden"]
id6["Install application"]
id7["Upgrade/Patch"]
end
```


> [!error] Mutable Infrastructure
> Difficult to configure and maintain multiple servers.
> ==Configuration Drift==



