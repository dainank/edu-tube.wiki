# A Container
> method of virtualizing server

In our case, we will use them to host microservices. Specifically, a container virtualizes the operating system and the hardware. We can therefore abstract the resources required per microservice. They essentially make it cost-effective to run microservices. The end-goal is to have many containers running on a Kubernetes cluster.

# An Image
> a bootable snapshot of a server 

Thus including everything needed to run:
- all `src` code
- dependencies
- assets

Images are *immutable* once created while containers are *mutable*. The contents of an image's file system can be modified. Essentially images are dormant, ready-to-be booted (instantiated) as a container.

# Docker
> a tool to package and publish microservices

Docker can be used to:
- package microservice into an image
- publish image to private container registry
- run microservice in container
