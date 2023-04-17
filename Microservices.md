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