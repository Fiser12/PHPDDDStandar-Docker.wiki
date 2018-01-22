# Parameters for makefile

The makefile have multiple options and params that you can send with this variables
- COMMAND: Is for some commands that you can specify the command that you can launch. By Default=debug:container
- IMAGE: Is for specify the docker image to launch the command. By Default=app
- ENV: Is for specify the enviroment. Now dev|prod avaliable. In the future, test enviroment. By Default=dev
- DIR: Is for symfony commands specify the microservice of symfony, in this application App|CompositeUI. By Default=App

# Commands

## Docker commands

- make deploy ENV="dev": Is for deploy to docker the docker compose, by default dev mode
- make start ENV="dev": Is for start the image
- make stop ENV="dev": Is for stop the image
- make docker-compose-exec ENV="dev" COMMAND="" IMAGE="app": Is for launch a specific command to docker image selected

## Symfony commands
- make create-database ENV="dev" IMAGE="app" DIR="App": Create the database if not exist
- make migrations ENV="dev" IMAGE="app" DIR="App": Execute the docker migrations
- make cache-clear ENV="dev" IMAGE="app" DIR="App": Clear the cache of symfony
- make vendor-clear DIR="App": Clear the vendor of the Dir specify
- make symfony-console ENV="dev" IMAGE="app" DIR="App" COMMAND="debug:container": Execute symfony command specify

## Composer commands
- make composer-install ENV="dev" IMAGE="app" DIR="App": Execute composer install in docker image proyect
- make composer-update ENV="dev" IMAGE="app" DIR="App" COMMAND="debug:container": Execute composer update in docker image proyect
