---
tags:
  - dev/concepts
  - dev/tool/p8s
  - dev/monitoring
---
```mermaid
---
title: "Prometheus Architecture"
---
graph LR
A1(["Applications"])
A2(["Services"])
A3(["Servers"])
subgraph Server
B1["Data Retrieval Worker"]
B2["Storage - Time Series"]
B3["HTTP Server"]
B1--stores metrics data-->B2
B3--accepts PromQL queries-->B2
end
B1-- pulls metrics data -->A1
B1-->A2
B1-->A3
```

**Target** : components monitored by p8s.
- Ex: linux/windows server, apache server, single application, service like database
	
**Unit**: attributes monitored on the component.
- Ex: CPU status, memory/disk space usage, request count/duration, exception count.

##### Metrics

Human-readable format
Pull-based scraping

Metrics have the following structure:
	- <u>Help</u> : description of what the metric is.
	- <u>Type</u> : 3 metric types:
		- Counter - how many times x happened
		- Gauge - what is the current value of x now
		- Histogram - how long or how big

How metrics are collected?
Target should expose the units at `target-ip/metrics`.
p8s has client libraries for applications to expose their metrics at the same endpoint.

##### PushGateway
To push metrics for short-lived jobs directly to p8s database, targets can use push gateway provided by p8s.

##### Characteristics
- reliable
- stand-alone & self-containing
- works, even if other parts of infrastructure broken
- no extensive setup needed
- hard to scale


