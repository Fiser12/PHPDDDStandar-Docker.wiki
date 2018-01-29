This project have a 2 DockerFiles for environment. 2 for development mode and 2 for production mode. This dockerfiles have storage in the folder of docker of this repository. But the docker composer don't use this docker files directly.

In docker cloud automatically compile the images storage in this repository and safe in the repositories.

The docker composer use the repositories that autocompile when publish new release at master.

## Repositories in Docker cloud

[Symfony App](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-symfony-app/general)

[Nginx](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-nginx/general)