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