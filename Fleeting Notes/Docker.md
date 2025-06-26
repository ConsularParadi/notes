---
tags:
  - dev/concepts
  - dev/containers
---
# What
Containerization
# Why
# How

## Dockerfile

#### Image Layers
#### ![[Docker - Dockerfile Image Lauers.png]]
## Best Practices
- Use alpine image alternatives.
	- [[Alpine]] is build for container images. It is lightweight, stripped to only contain bare essentials needed to run an apps. Potential compatibility issues.
- Layer Caching
		- Cache invalidation occurs when changes to files being copied,  changes to dockerfile instructions, changes to previous layer
- Use dockerignore
- Layer Squashing - combine run commands with removal of files to save space in a single image layer
- Multi-stage builds - Use required images for building and run the built executable on a lightweight image
- Use tools like [slim](https://github.com/slimtoolkit/slim) to further inspect and reduce image size.
