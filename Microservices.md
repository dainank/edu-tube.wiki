# A Microservice
Definition: _A microservice is a tiny and independent software process that runs on its own deployment schedule and can be updated independently._
* small
* indepdent
* seperate deployment frequency

Essentially, it **must be possible to update each microservice indepedently from other microservices**.

Usually, a microservice, or several microservices are operated by a development team, with all the responsibility of said microservice(s) being covered by that team (development, testing, deployment and operations).

Microservices can be exposed to the outside world or only internally available.

Typically, microservices have access to:
* a database
* file storage
* a method of state perstistence

![a microservice](https://user-images.githubusercontent.com/83029234/232522673-5a73de6a-7a78-4bff-a68f-219fad722bff.png)

Microservices are limited by themselves, however, a well-designed system can have several indepedent collaborating microservices providing great features and functioanlities; thus a **microservices application**.

# A Microservices Application
Definition: *A microservices application is a distributed program composed of many tiny services that collaborate to achieve the features and functionality of the overall project.*

Usually, a microservices application lives inside of a **cluster** and consists of:
* one or more services externally exposed (allowing users to interact with system), in our case:
  * video upload service
  * video storage service
  * video streaming service
* web backend API (not microservice usually)
* mobile backend API (not microservice usually)
* shared database server (usually outside of cluster) (all individual databases within microservices)

The **cluster** can be orchestrated by a tool such as Kubernetes, while the entire system can be hosted on a virtual infrastructure provided by a cloud vendor.

![a microservices application](https://user-images.githubusercontent.com/83029234/232525362-66c6c123-f64f-402f-8b8a-a79f0e95ad3d.png)

# Key Benefits of Microservices
- **Allows for fine-grained control** — _Microservices allow us to build an application with fine-grained control over scalability_
- **Minimizes deployment risk** — _Microservices help us minimize deployment risk while maximizing the pace of development_
- **Lets you choose your own tech stack** — _Microservices allow us to choose the right stack for the task at hand so that we aren’t constrained to a single tech stack_

# Key Drawbacks of Microservices
- more difficult (steep learning curve)
- core complexity

# Modern Tooling for Microserices
* **Docker** - To package and deploy our services
* **Docker Compose** - To test our microservices application on our development workstation
* **Kubernetes** - To host our application in the cloud
* **Terraform** - To build our production infrastructure in the cloud

# Best Practices
A few important practices when designing and implementing microservices:
* keep your design simple (don't over design or future-proof the architecture)
* apply continuous refactoring (to keep the simplicity during development)
* a good design will emerge naturally

## Key Principles
### Single Responsibility
Each microservice should be as small and simple as possible, thus each microservice should only cover a single conceptual area of business.

### Loose Coupling
Connections between microservices should be minimal, not sharing information unless required.

### High Cohesion
All `src` code within a single microservice should belong together, contributing to the problem in that service's area of responsbility.

## Domain Driven Design (DDD)
> a collection of principles and patterns that help developers craft elegant object systems

~~TODO~~
