## Diferences between Dev and Prod mode

### Dev

In dev mode, the code folder is a volume, nginx map this volume and deploy and you can do modifications at live without complications. Also this mode prepare xdebug for conection, Symfony launch in dev mode and composer load all dependencies off dev mode.

The Dev mode is for developping.

### Prod

The prod mode give the code folder and copy to the image when this is build. With this method you isolate the code. You cannot edit the code without connection to the docker image. Is more secure.