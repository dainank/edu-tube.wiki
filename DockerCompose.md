# Docker Compose
> for managing multiple microservice containers

Docker Compose can be seen as simulation version of Kubernetes, allowing us to test a collection of microservices before switching over to the resource-heavy Kubernetes technology.

The **Docker Compose file** *specifies how to compose an application from multiple Docker containers*, thus, how to create a whole application from a collection of Dockerfiles. The following command can be used:  `docker-compose up --build`

## Additional Commands
* `docker compose ps` - see all running containers
* `docker compose stop` - stop all running containers
* `docker compose down` - remove all containers (cleanup)

# Kubernetes vs Docker Compose
It is easier to boot up many microservices during development in the lightweight Docker Compose compared to the heavyweight Kubernetes. Additionally, changing projects is much more fluid in Docker Compose compared to Kubernetes.

Docker Compose falters in production however due to the fact that a VM needs to be spun up in the cloud with Docker and the application code on it, with the application being booted up through Docker Compose. This is possible, but clunky, complicated and not very scalable.