**Docker** - container technology; tool for creating and managing container
**Container** - standardized unit of software; package of code and dependencies to run the code

# Key Docker Commands
For a full list of all commands, add --help after a command - e.g. docker --help , docker run --help etc.

- `docker build .` - Build a Dockerfile and create your own Image based on the file
	-`-t NAME:TAG` - Assign a `NAME` and a `TAG` to an image
- `docker run IMAGE_NAME` - Create and start a new container based on `IMAGENAME` (or use the image id)
	- `--name NAME` - Assign a `NAME` to the container. The name can be used for stopping and removing etc.
	- `-d` - Run the container in **detached** mode (i.e. output printed by the container is not visible, the command prompt/terminal does NOT wait for the container to stop)
	- `-it` - Run the container in "**interactive**" mode - the container/application is not visible, the command prompt/terminal. You can stop the container with `CTRL + C` when using the `-it` flag
	- `--rm` - Automatically remove the container when it's stopped
- `docker attach CONTAINER` - attaches you to a running Container with an ID or name of `CONTAINER`
- `docker ps` - List all running containers
- `docker images` - List all locally stored images
- `docker rm CONTAINER` - Remove a container with name `CONTAINER` (you can also use the container ID)
- `docker rmi IMAGE` - Remove an image by name/id
- `docker image prune` - Remove all dangling images (untagged images)
	- `-a` - Remove all locally stored images
- `docker push IMAGE` - Push an image to DockerHub (or any other registry) - the image name/tag must include the repository name/url
- `docker pull IMAGE` - Pull (download) an image from DockerHub (or any other registry) - this is done automatically if you just `docker run IMAGE` and the image wasn't pulled before
- `docker cp` - copy files or folders into a running container or out of a running container
	- Copying a folder and its contents into a running container: `docker cp <folder>/<file> <container>:/<path>`
	- Example: `docker cp dummy/. intelligent_moore:/test`
	- Copying a folder from a container into the local path: `docker cp <container>:/<path> <folder>`
	- Example: `docker cp intelligent_moore:/test dummy`

**Build Image**
`docker build -t <name> .`

**Multi-container**
- **docker compose** - builds and runs all the services listed in the compose file
- `docker compose up -d`
- `docker compose watch` - to see changes in real-time


- for starting with `docker start` - the detached mode is the default
	- detached mode - 
- for running with `docker run` - the attached mode is the default
	- attached mode - whatever printed in the localhost, it also shows up in the terminal


**Images** - contain the code, the setup, the meet, the environment; blueprint for containers which then are running instances with read and write access
**Container** - the running instances of an image; isolated unit of software which is based on an image
**Layers** - every instruction in an image creates a cacheable layer; layer helps with image re-building and sharing


"A container (and therefore also the image) contains environment + code"

"If you don't specify a CMD, the CMD of the base image will be executed. With no base image and CMD, you'd get an error"

- The `EXPOSE 80` line in a Dockerfile is **just a note**. It says, “This app uses port 80,” but it doesn’t actually open the port.
- To really make the port accessible from outside the container, you must use `-p` when running the container (for example: `docker run -p 80:80 …`).
- So the **only thing required** for exposing a port is `-p`.
- Adding `EXPOSE` is still considered **good practice** because it documents which ports the container is meant to use.

# Images
- Images are one of the two core building blocks Docker is all about (the other one is "Containers")
- are **blueprints/templates** for containers. They are **read-only** and contain the application as well as the necessary application environment (operating system, runtimes, tools, ...)
- Images do not run themselves, instead, they can be executed as containers
- Images are either pre-built (e.g. official Images you find on DockerHub) or you build your own Images by defining a Dockerfile
- Dockerfiles contain instructions which are executed when an image is built (`docker build .`), every instruction then creates a layer in the image. Layers are used to efficiently rebuild and share images.
- Dockerfiles contain instructions which are executed when an image is built ( docker build . ), every instruction then creates a layer in the image. Layers are used to efficiently rebuild and share images.
- The `CMD` instruction is special: It's not executed when the image is built but when a container is created and started based on that image.

Everyone who has an image, can create containers based on the image; you can share an image by
- Sharing a Dockerfile
	- Simply run docker build .
	- might need surrounding files/folders (e.g. source code)
- Sharing a Built Image
	- Download an image, run a container based on it
	- No build step required, everything is included in the image already

## Two Main Places we can push Images
- **Docker Hub**
	- official docker image registry
	- can store public or private, and "official" (node, python) images
- **Private Registry**
	- may use any provider/registry
	- only your own(or team) images
	- in push and pull; the `<image_name>` must be `<HOST:NAME>` to talk to private registry
To Share: `docker push <image_name>`
To Use: `docker pull <image_name>`

# Containers
- Containers are the other key building block Docker is all about. 
- Containers are **running instances of Images**. When you create a container (via `docker run`), a thin read-write layer is added on top of the Image. 
- *Multiple Containers can therefore be started based on one and the same Image*. All Containers run in isolation, i.e. they don't share any application state or written data. 
- You need to create and start a Container to start the application which is inside of a Container. So it's Containers which are in the end executed - both in development and production.

# Volumes
- are folders on your host machine hard drive (managed by docker) which are mounted ("made available", mapped) into containers
- volumes persist if a container shuts down. If a container (re-)starts and mounts a volume, any data inside of that volume is available in the container.
- A container can write data into a volume and read data from it
- Container data is stored in volume
- Volume data is accessible in container
- volumes are read-write by default but you can make it read-only by including `ro` in the bind mount path and `-v /app/data`

## Two Types of External Data Storages
1. **Volumes** (Managed by Docker)
	1. **Anonymous Volumes**
		- closely attached to one specific container
		- are deleted automatically when a container is removed if and only if you run a container with `--rm` option
		- if not, the anonymous volume wouldn't be removed, even if you remove the container with `docker rm ...`
		- to remove them, `docker volume rm VOL_NAME` or `docker volume prune`
		- survives container shutdown/restart unless `--rm` is used
		- can not be shared across containers
		- since it's anonymous, it can't be re-used (even on same image)
		- but if created either in dockerfile with `VOLUME` instruction or with `-v` in command line, can be useful for avoiding overwriting a certain data that already exist in the container

	2. **Named Volumes** 
		- great for data which should be persistent but which you don't need to edit directly
		- not attached to a container
		- Example: `docker run -d -p 3000:80 --rm --name feedback-app -v feedback:/app/feedback feedback-node:volumes`
		- `feedback:/app/feedback`
			- `feedback:` - named volume
			- `/app/feedback` - path
		- survives container shutdown/restart-removal via Docker CLI
		- can be shared across containers
		- can be re-used for same container (across restarts)
	
	~ Whether anonymous or named, docker sets up a folder/path on your host machine, exact location is unknown to you (=dev). Managed via `docker volume` commands.

2. **Bind Mounts** (Managed by you)
	- are folders on the host machine which are specified by the user and mounted into containers; like Named Volumes
	- can help with direct container interaction
	- We define a folder/path on your host machine
	- Great for persistent, editable (by you) data (e.g. source code)
	- Location on host file system, not tied to any specific container
	- survives container shutdown/restart removal on host fs
	- can be shared across containers
	- can be re-used for same container (across restarts)
	- used only during the development and not in production hence the use of `COPY` in dockerfile to keep the snapshots images of our code

	Shortcuts:
	If you don't always want to copy and use the full path, you can use these **shortcuts**:
	**macOS / Linux**: `-v $(pwd):/app`
	**Windows**: `-v "%cd%":/app`

To keep the volumes and see the changes in the html file without rebuilding the image (if you didn't include VOLUME in the dockerfile because it is the same with 
`VOLUME [ "app/node_modules"]`) 
```
docker run -d --rm -p ####:## --name <container_name> -v <volume_name>:/<path>/<namedvolume_folder> -v "<server_path>" -v /<path>/<anonvolume_folder> <image_name>:<image_tag>

# Example (WSL)
docker run -d --rm -p 3000:80 --name feedback-app -v feedback:/app/feedback -v "/home/sofi/docker_lessons/data-volumes-01:/app" -v /app/node_modules feedback-node:volumes
```

Workaround for windows using wsl2 [file](C:\Users\SofiaBiancaCardenas\udemy\docker\windows-wsl2-file-events.pdf)

```
# Making the volume read-only

# Example
docker run -d --rm -p 3000:80 --name feedback-app -v feedback:/app/feedback -v "/home/sofi/docker_lessons/data-volumes-01:/app:ro" -v /
app/temp -v /app/node_modules feedback-node:volumes
```

## ARGuments 
- available inside of dockerfile, not accessible in CMD or any application code
- set on image build (`docker build`) via --build-arg

## ENVironmet
- available inside of dockerfile & in application code
- set via ENV in dockerfile or via --env on `docker run`

Build ARGuments and Runtime ENVironment variables can be used to images and containers mode dynamic/configurable (so we don't have to hard code everything into the dockerfile or our source code)


# Networks
to communicate with a dockerized app...
- you can send an HTTP request to some other websites or web API (request from container to WWW)
- request from container to local host machine
	- must use `host.docker.internal` as address
- request from container to other container
	- must use the IP Address of the other container (ex. mongodb)
	- requires a container network

## Creating Container Networks
- you can store multiple and isolated containers in one network by adding `--network <networkname>` in `docker run` command
- within a docker network, all containers can communicate with each other and IPs are automatically resolved
- to create: `docker network create <networkname>`
	- Example: `docker network create favorites-net`
- to run a container inside the created network
	- when running a container that another container will connect to which is in the same docker network; no need for port
		- Example: `docker run -d --name mongodb --network favorites-net mongo`
	- when running a container from the local host machine and we want to connect it in another container which is inside the network (ex. mongodb); require port tag
	- Example: `docker run --name favorites -- network favorites-net -d --rm -p 3000:3000 favorites-node`
- for multiple containers in the same network, you can use the name of the container in which the network is created as a domain
	- Example: `mongoose.connect('mongodb://<mongodb>:27017/swfavorites'`
	- note: the `<mongodb>` is the domain; in actual, no <>

## Drivers
- docker network support different kinds of "Drivers" which influence the behavior of the network
- the default driver is "bridge" driver (Containers can find each other by name if they are in the same Network)
- The driver can be set when a Network is created, simply by adding the `--driver` option.
	- docker network create --driver bridge my-net
	- if you want to use the "bridge" driver, you can simply omit the entire option since "bridge" is the default anyways.
- Docker also supports these alternative drivers - though you will use the "bridge" driver in most cases:
	- **host**: For standalone containers, isolation between container and host system is removed (i.e. they share localhost as a network)
	- **overlay**: Multiple Docker daemons (i.e. Docker running on different machines) are able to connect with each other. Only works in "Swarm" mode which is a dated / almost deprecated way of connecting multiple containers
	- **macvlan**: You can set a custom MAC address to a container - this address can then be used for communication with that container
	- **none**: All networking is disabled.
	- **Third-party plugins**: You can install third-party plugins which then may add all kinds of behaviors and functionalities

If encountered `FAILED TO CONNECT TO MONGODB MongoError: Authentication failed.` 
- delete the existing volume

# Docker Compose
- in docker-compose, you will have one configuration file which you can share with anyone and then it's just one command, no command copy and pasting-- just one command which will leverage this configuration file (instead of running multiple and long docker build and docker run)
- docker compose does not replace dockerfiles for custom images
- docker compose does not replace images and containers
- docker compose is not suited for managing multiple containers on different hosts (machines)

## Creating Compose Files
- start with creating a docker-compose.yaml or yml file
	- set up and configure the docker-compose.yaml
- create an env folder which contains the .env file (ex. mongo.env) that contains the the environments (username and password)
	- dash `-` if single value, colon `:`for key value pairs


`docker-compose up` - building and pulling images then starting the container
`docker-compose up -d` - in detached mode
`docker-compose down` - stop the container; does not delete the created volume
`docker-compose down -v` need to add -v flag to also remove the volume

`depends_on` in yaml is specifying which container the current container will be depended to

for `-it`. write `stdin_open: true` and `tty: true`

# Utility Containers
- a container that only have a certain environments in them (ex. nodejs env. php env, etc.)

`docker exec` command
- allows us to execute certain commands inside a running container besides the default command, this container executes (without interrupting the default command which starts when the container starts)

`docker-compose run`
- allows us to run a single service in a yaml file, in case we have a multiple service, by the service name
- Ex. `docker-compose run npm init`
- there's no `docker-compose up/down` in `docker-compose run`
	- you can add `-rm` Ex: `docker-compose run --rm npm init`


# Laravel - PHP Example
Need to delete everything (if you have existing src folder, container, and images)
```
# Stop and remove all containers 
docker-compose down --remove-orphans 

# Remove all Docker images (forces rebuild) 
docker-compose down --rmi all 

# Delete src folder 

# Make sure src folder exists 
mkdir -p src
```

composer.dockerfile
```
FROM composer:2.5.7

RUN addgroup -g 1000 laravel && adduser -G laravel -g laravel -s /bin/sh -D laravel

USER laravel

WORKDIR /var/www/html

#unsure if this is needed

USER root

ENTRYPOINT [ "composer", "--ignore-platform-reqs" ]
```

php.dockerfile
```
FROM php:8.2.4-fpm-alpine

WORKDIR /var/www/html

RUN docker-php-ext-install pdo pdo_mysql

RUN addgroup -g 1000 laravel && adduser -G laravel -g laravel -s /bin/sh -D laravel

# IF YOU GET PERMISSIONS ISSUES ON /var/www/html/storage
RUN chown -R laravel:laravel /var/www/html

USER laravel
```

to run `docker-compose run composer create-project --prefer-dist laravel/laravel .`

if encountered problem in saving the .env file, run this in the terminal
- `sudo chown -R $(whoami):$(whoami) src/`

**# Start your project**
`docker compose up -d server php mysql`

**# Edit your environment variables**
**_src/.env_**
1. # New field -- represents the database type
2. DB_CONNECTION=mysql
3. DB_HOST=mysql
4. DB_PORT=3306
5. DB_DATABASE=homestead
6. DB_USERNAME=homestead
7. DB_PASSWORD=secret

Save the file.

**# You must run the Artisan migration FIRST**
-- the default configuration now uses flatstorage (sqlite), and now we need to migrate the data to our SQL database
`docker compose run artisan migrate`

one more command to update the view's cache
`docker compose run artisan view:cache`

and finally (new with Laravel 12), _you MUST generate an encryption key_
`docker compose run artisan key:generate`


# Deploying Docker Container
- Bind mounts are not really used in production of docker container
- Container apps might need a build step
- Multi-container project might need to be split (or should be split) across multiple 
- Trade-offs between control and responsibility might be worth it

