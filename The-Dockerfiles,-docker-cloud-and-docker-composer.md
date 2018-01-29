This project have a 2 DockerFiles for environment. 2 for development mode and 2 for production mode. This dockerfiles have storage in the folder of docker of this repository. But the docker composer don't use this docker files directly.

In docker cloud automatically compile the images storage in this repository and safe in the repositories.

The docker composer use the repositories that autocompile when publish new release at master.
This are the repositories

## Development mode

[Symfony App Dev](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-symfony-app-dev/general)
[Nginx Dev](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-nginx-dev/general)


## Production mode

[Symfony App Prod](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-symfony-app-prod/general)
[Nginx Prod](https://cloud.docker.com/swarm/fiser/repository/docker/fiser/phpdddstandar-nginx-prod/general)