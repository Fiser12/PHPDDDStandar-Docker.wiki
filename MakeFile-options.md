# Parameters for makefile

The makefile have multiple options and params that you can send with this variables
- COMMAND: Is for some commands that you can specify the command that you can launch. By Default=debug:container
- IMAGE: Is for specify the docker image to launch the command. By Default=app
- ENV: Is for specify the enviroment. Now dev|prod avaliable. In the future, test enviroment. By Default=dev
- DIR: Is for symfony commands specify the microservice of symfony, in this application App|CompositeUI. By Default=App

# Commands

## Docker commands

- make build ENV="dev": It's for build to docker the docker compose, by default dev mode
- make start ENV="dev": Start the project
- make start-hard ENV="dev": It's for start the project but checking the migrations and dependencies 
- make stop ENV="dev": Stop the project
- make docker-compose-exec ENV="dev" COMMAND="" IMAGE="app": It's for launch a specific command to docker image selected
- make docker-connect IMAGE="app: Enter in the image deployed with bash terminal

## Symfony commands
- make create-database ENV="dev" IMAGE="app" DIR="App": Create the database if not exist
- make migrations ENV="dev" IMAGE="app" DIR="App": Execute the docker migrations
- make cache-clear ENV="dev" IMAGE="app" DIR="App": Clear the cache of symfony
- make symfony-console ENV="dev" IMAGE="app" DIR="App" COMMAND="debug:container": Execute symfony command specify
- yarn-install-and-build ENV="dev": Execute yarn install and yarn build

## Composer commands
- make composer-install ENV="dev" IMAGE="app" DIR="App": Execute composer install in docker image proyect
- make composer-update ENV="dev" IMAGE="app" DIR="App" COMMAND="debug:container": Execute composer update in docker image proyect