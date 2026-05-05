**Docker** - container technology; tool for creating and managing container
**Container** - standardized unit of software; package of code and dependencies to run the code

# Key Docker Commands
For a full list of all commands, add --help after a command - e.g. docker --help , docker run --help etc.

- `docker build .` - Build a Dockerfile and create your own Image based on the file
	- `.` - build context
	- `-t NAME:TAG` - Assign a `NAME` and a `TAG` to an image
	- `docker build -t NAME:TAG .`
- `docker run IMAGE_NAME` - Create and start a new container based on `IMAGENAME` (or use the image id)
	- `--name NAME` - Assign a `NAME` to the container. The name can be used for stopping and removing etc.
	- `-d` - Run the container in **detached** mode (i.e. output printed by the container is not visible, the command prompt/terminal does NOT wait for the container to stop)
	- `-it` - Run the container in "**interactive**" mode - the container/application is not visible, the command prompt/terminal. You can stop the container with `CTRL + C` when using the `-it` flag
	- `--rm` - Automatically remove the container when it's stopped
	- `docker run --name NAME --rm -d`
- `docker attach CONTAINER` - attaches you to a running Container with an ID or name of `CONTAINER`
- `docker ps` - List all running containers
- `docker images` - List all locally stored images
- `docker rm CONTAINER` - Remove a container with name `CONTAINER` (you can also use the container ID)
- `docker rmi IMAGE` - Remove an image by name/id
- `docker image prune` - Remove all dangling images (untagged images)
	- `-a` - Remove all locally stored images
- `docker push IMAGE` - Push an image to DockerHub (or any other registry) - the image name/tag must include the repository name/url
	- `docker push REPOSITORY/NAME:TAG`
- `docker pull IMAGE` - Pull (download) an image from DockerHub (or any other registry) - this is done automatically if you just `docker run IMAGE` and the image wasn't pulled before
	- `docker pull REPOSITORY/NAME:TAG`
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


"If you don't specify a CMD, the CMD of the base image will be executed. With no base image and CMD, you'd get an error"

- The `EXPOSE 80` line in a Dockerfile is **just a note**. It says, “This app uses port 80,” but it doesn’t actually open the port.
- To really make the port accessible from outside the container, you must use `-p` when running the container (for example: `docker run -p 80:80 …`).
- So the **only thing required** for exposing a port is `-p`.
- Adding `EXPOSE` is still considered **good practice** because it documents which ports the container is meant to use.

# Container
- isolated, single-task-focused, shareable, reproducible
- "A container (and therefore also the image) contains environment + code"
- stateless (+ volumes); meaning that the data is lost whenever is shut down with the exception of volumes; volumes survives a container shutdown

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


`docker compose up` - building and pulling images then starting the container
`docker compose up -d` - in detached mode
`docker compose down` - stop the container; does not delete the created volume
`docker compose down -v` need to add -v flag to also remove the volume

`depends_on` in yaml is specifying which container the current container will be depended to

for `-it`. write `stdin_open: true` and `tty: true`

# Utility Containers
- a container that only have a certain environments in them (ex. nodejs env. php env, etc.)

`docker exec` command
- allows us to execute certain commands inside a running container besides the default command, this container executes (without interrupting the default command which starts when the container starts)

`docker compose run`
- allows us to run a single service in a yaml file, in case we have a multiple service, by the service name
- Ex. `docker compose run npm init`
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

## Uploading to a Repository in DockerHub
1. build the image
2. create a repository in dockerhub and take note of the docker command tag ex; `sofiacardenas/goals-node`
3. then name the tag ex: `docker tag goals-node sofiacardenas/goals-node`
4. then push to hub `docker push sofiacardenas/goals-node`

## AWS and EC2
Connecting to EC2 instance
- Through SSH Client
	1. Open ssh client
	2. Locate private key file (pem) must be in the same directory of the project
	3. `chmod 400 "example-1.pem"`
	4. Connect to instance using it public DNS Ex: `ssh -i "example-1.pem" ec2-user@ec2-3-27-88-104.ap-southeast-2.compute.amazonaws.com`

Deploying containers on ECS Fargate [tutorial](https://www.youtube.com/watch?v=nWfwlOqs2p4)

ECS Deployment bugfix [github](https://github.com/unsivilaudio/acad-learning/blob/master/docker-kubernetes/ECS%20Deployment.md)
"Create the new VPC.  This will create a new default security group!  You will need to edit the inbound rules (0.0.0.0).  But you will notice the service can't be saved until you have subnets (it will not autopopulate because you don't have any subnets for that new VPC!).  You have to create the new subnet manually before you create the service.  Make sure you add that subnet to the new VPC you created (start naming things, it will help, you will get lost with the IDs if you have a bunch like i did from all my attempts).   You will have to add the outbound route Destination of 0.0.0.0 and the target IGW (internet gate way).   You will have to create this first too, so open up a new tab, create it, name it.  Then go back and add that IGW id to the target.  Finally, you will be able to deploy the service."

### Notes
- ALWAYS CHECK THE AWS REGION (CONNECT TO THE SAME REGION) because it where your created clusters, tasks, and services are stored
	- currently connected to Sydney
- Must create Target Group, Listener, Security Group, Load Balance
- Load balancer is for creating a single and unique url which we can access instead of letting the ECS to always generate url when we update our container/serivce/task
- For DNS name, to access it must include the route handles for the root path at the end of it ()
	- DNS: http://alb-goals-node-88046457.ap-southeast-2.elb.amazonaws.com
	- to access it: http://alb-goals-node-88046457.ap-southeast-2.elb.amazonaws.com/goals
- For adding a volume(EFS - Elastic File System), for its network access configurations, create a new security group and set the inbound rules type to NFS, then choose the security group you created for managing container
	- now connect it to mongodb container (or whichever container it is designed for)
	- add mount point to the created volume 
		- Ex. container: monogdb, source volume: data, container path: /data/db
	- for the volume(data) to persist even if we updated the service, must stop first the current running task (the updated service will create a new task)

### Credit Charges
- Amazon ECS (36.9% of costs - ~$0.86/day)
- Elastic Load Balancing (36.6% of costs - ~$0.86/day)
-  VPC Services (22.5% of costs - ~$0.53/day)
- EC2 Compute (2.8% of costs - ~$0.07/day)
- Task definitions (versions) has no charges

## Installing Docker on this VM
- `sudo yum update -y`
- `sudo yum -y install docker`
- `sudo service docker start`
- `sudo usermod -a -G docker ec2-user`
- then docker login and logout
- `sudo systemctl enable docker`
- then check if docker is available: `docker version`


## MongoDB Atlas
- Create a cluster
- must use the same version of mongodb official image from dockerhub as the mongodb in the created cluster
- to successfully connect to mongodb
	- change the version of node in dockerfile `FROM node:24`
	- do the following
Add dns in docker compose, in backend service
```
dns:
- 8.8.8.8
- 8.8.4.4
```
Change the mongoose.connect 
```
mongoose.connect(
`mongodb+srv://${process.env.MONGODB_USERNAME}:${process.env.MONGODB_PASSWORD}@${process.env.MONGODB_URL}/${process.env.MONGODB_NAME}?appName=Cluster0`,
	{
	family: 4 # add this to connect to aws
	})
	.then((res) => {
		console.log('CONNECTED TO MONGODB!!');
		app.listen(80);
	})
	.catch((error)=> {
	console.error('FAILED TO CONNECT TO MONGODB');
	console.log(error);
	});
```
Also change the mongoose version in package.json from backend/ (for assurance)
```
"mongoose": "^8.0.0"
```


Building
`docker build -f frontend/Dockerfile.prod -t sofiacardenas/goals-react ./frontend`
`frontend/Dockerfile.prod` - full path of the dockerfile
`f` - (file) to specify the specific dockerfile 
`-t` tag(name) the image
`./frontend` - build context, reference files from this folder


# Multi-Stage Builds
- more than one nodes in dockerfile will produce multi-stage
	-  can name the node `FROM node:alpine AS build`
- stages can copy results (created files and folders) from each other
- can either build the complete image or select individual stages
- to build a specific stage
	- `docker build --target build -f frontend/Dockerfile.prod ./frontend`
	- `docker build --target <stagename> -f <path/dockerfile> ./<ref_folder>`

# Deployment Considerations
- replace bind mounts with volumes or copy
- multiple containers might need multiple hosts; but they can also run on the same host (depends on application)
- multi-stage builds help with apps that need a build step
-  you can launch a remote server, install Docker and run your containers
	- full control but you also need to manage everything
- you can use a managed service instead
	- less control and extra knowledge required but easier to use, less responsibility

# Kubernetes
- open-source system (and de-facto standard) for orchestrating container deployments
	- automatic deployment, scaling & load balancing, management
- you don't run container on your own, but still need to build image
 - kubernetes is like docker compose for deploying containers
 - Kubernetes Setup (before it does its job)
	 - create the cluster and the node instances (worker + master nodes)
	 - setup API server, kubulet and other kubernetes services/software on nodes
	 - create other (cloud) provider resource that might be needed (e.g. Load Balancer, Filesystems)
- Worker Node - like one computer/machine/virtual instance; it is managed by master node

## Important Terms and Concepts
- **Cluster** - set of Node machines which are running the Containerized Application (Worker Nodes) or control other Nodes (Master Node)
- **Nodes** -  physical or virtual machine with a certain hardware capacity which hosts one or multiple Pods and communicates with the Cluster
	- **Master Node** 
		- cluster Control Plane, managing the Pods across Worker Nodes
		- scheduler analyzes currently running Pods and finds the best Node for thenew Pod(s)
	- **Worker Node** - Hosts Pods, running App Containers (+ resources)
- **Pods** - hold the actual running App Containers + their required resources (e.g. volumes); a "shell" for a container- responsible for running and containing that container (+ any required config and volumes)
- **Container** - normal (docker containers)
- **Services** - a logical set (group) of Pods with a unique, Pod- and Container- independent IP address
- **kubelet** - manages the pod and containers
- **Replica** - instance of a pod/container (3 replicas meand that the same pod/container is running 3 times)

# Installation
kubectl (kube control tool loop) - tool for sending instructions to the cluster (e.g. a new deployment)
- install minikube
- install kubectl

`minikube dashboard` - to see the kubernetes dashboard
`minikube start` -  to initialize minikube, need to run before using kubectl
`minikube status` - to check if the cluster is running
`minikube service <servicename>` - access the service
`minikube service list` - list all services

## Objects
**Pod**
- smallest unit Kubernetes interacts with
- contains and runs one or multiple containers (common is one container per pod)
- contain shared resources (e.g. volumes) for all Pod containers
- has a cluster-internal IP by default (containers inside a Pod can communicate via localhost)
- designed to be ephemeral (temporary); kubernetes will start, stop, and replace them as needed
- for pods to be managed by kubernetes, need a "controller" (e.g. a "deployment") first

**Deployment**
- can control one or more pods
- you use deployment to set a desired state, kubernetes then changes the actual state (define which pods and containers to run and the number of instances)
- can be paused, deleted, and rolled back
- can be scaled dynamically (and automatically) (you can change the number of desired pods as needed)
- it manage a pod for you, can also create multiple deployments

**Service**
- responsible for exposing pods to the cluster of externally
- it groups pods with a shared IP (unchangeable)
- it can allow external access to pods

## Deployment
### Imperative Approach
- individual commands are executed to trigger certain kubernetes actions
- comparable to using docker run only
- `kubectl create deployment <name> --image=<dockerhubtag` - to create deployment
	- Ex: `kubectl create deployment first-app --image=sofiacardenas/kub-first-app`
- `kubectl get deployments` - to see all deployments in minkube demo cluster
- `kubectl get pods` - to see the list of pods in the deployment
- `kubectl expose` - exposes a pod created by a deployment by creating such a service 
	- Ex: `kubectl expose deployment first-app --type=LoadBalancer --port=8080`
- `kubectl get services` - see the list of services
- `kubectl scale deployment/<deployment/servicename> --replicas=#` - to scale/run the same pod number of times
	- Ex: `kubectl scale deployment/first-app --replicas-3`
- `kubectl set` - to update an existing resource
	- Ex: `kubectl set image deployment/first-app kub-first-app=sofiacardenas/kub-first-app:2`
- `kubectl rollout status` - shows the progress of a rollout of a resource
	- Ex: `kubectl rollout status deployment/first-app`
- `kubcetl rollout undo deployment/<containername>` - to undo a deployment rollout
	- Ex: `kubectl rollout undo deployment/first-app`
- `kubectl rollout history deployment<containername>` - to see the deployment rollout history
	- Ex: `kubectl rollout history deployment/first-app`
	- Ex: `kubectl rollout history deployment/first-app --revision=3` - to see the details of that version
	- Ex: `kubectl rollout undo deployment/first-app --to-revision=1` to directly go back to the version you want
- `kubectl delete service <servicename>` - to delete service
- `kubectl delete deployment <name>` - to delete a deployment
- `kubectl get sc` - list all storage classes
- `kubectl get pv` - list all persistent volumes
- `kubectl get configmap` - list all configmap
- `kubectl get services` or `kubectl get svc` - list all services

### Declarative Approach
- a config file is define and applied to change the desired state
- comparable to using docker compose with compose files
- `kubectl apply -f config.yaml`
	- Ex: `kubectl apply -f=deployment.yaml`
- `kubectl delete -f=config.yaml` - to delete a resources
	- Ex: `kubectl delete -f=deployment.yaml -f=service.yaml`
- `kubectl delete <selector/label> -l group=example` - to delete by selector or label
	- `kubectl delete deployments,service -l group=example`

Sample:
deployment.yaml
```
apiVersion: apps/v1
kind: Deployment
metadata:
	name: second-app-deployment
spec:
	replicas: 1
	selector:
		matchLabels:
			app: second-app
			tier: backend
	template:
		metadata:
			labels:
				app: second-app
				tier: backend
			spec:
				containers:
				- name: second-node
				  image: sofiacardenas/kub-first-app:3
				# - name: ...
				# image: ..
```

service.yaml
```
apiVersion: v1
kind: Service
metadata:
	name: backend
spec:
	selector:
		app: second-app
	ports:
		- protocol: 'TCP'
		  port: 80
		  targetPort: 8080
		# - protocol: 'TCP'
		# port: 443
		# targetPort: 443
	type: LoadBalancer
```

"if you want to put service and deployment in the same file, it is a good practice to put service first, so that it will be the first to be created (it has selector)"

## Kubernetes Volumes
- Kubernetes needs to be configured to add volumes to our containers
- supports many different drivers and types unlike in docker volumes which basically has no driver/type support
- volumes are not necessarily persistent unlike in docker volumes which are persists until manually cleared; volumes are destroyed when a pod is removed if not persistent volume is used
- normal volumes survive container restarts and removals; is not attached to container but attached to pod and pod lifecycle
- kubernetes also has persistent volumes which are pod and node independent and will always persist even in shutdown of pods
	- must create a persistent volume claim

### Volume Types 
emptyDir 
- creates a new empty directory whenever the pod starts and it keeps the directory alive and filled with data as long as the pod is alive
- containers can then write to this directory, and if the container is restarted or removed, the data survives
- but if the pod is removed, this directory is also removed; and if the pod is recreated, a new empty directory is created
```
volumes:
	- name: story-volume
	  emptyDir: {}
```

hostPath
- instead of the volume being attached to the pod, it i attached to a node so having replicas won't be a problem
- hostPath partially works around that in "One-Node" environments
- for single node testing only -- local storage is not supported in any way and will not wokr in a multi-node cluster
```
volumes:
	- name: story-volume
	  hostPath:
		path: /data
		type: DirectoryOrCreate
```

csi - container storage interface

Use **emptyDir** when…
- You don’t care if data disappears
- You just need scratch space, cache, temp files
- Containers in the same pod share files
- Example: build artifacts, ML temp data, sidecar sharing logs
Pod dies → data gone → fine 

Use **hostPath** when…
- You need something from the node itself
- Logs from `/var/log`
- Access to `/dev`, Docker socket, node agents
- Mostly for **Daemons, agents, debugging**, not apps
Pod must run on _this_ node to see the data

Use **CSI (EBS/EFS via EKS)** when…
- Data must survive pod restarts, rescheduling, node death
- You are running databases, uploads, user data, stateful apps
- You want proper cloud storage
Pod dies → new pod mounts same volume → data still there

### Persistent Volume
Structure
- include spec 
	- capacity
		- storage
	- volumeMode - Block or Filesystem (Block access storage are deployed in storage-are network(SAN), File access storage are consumed via network-attached storage (NAS))
	- storageClassName - `kubectl get sc`
	- accessModes
		- ReadWriteOnce - this volume can be mounted as a read-write volume by a single node (can be multiple pods but need to be on same node)
		- ReadOnlyMany - it's read-only but can be claimed by multple nodes (multiple pods on different nodes can claim this)
		- ReadWriteMany - mounted as read-write but can be claimed by multiple nodes (multiple pods on different nodes can claim this)
	- its path (example: hostPath)

create persistent volume claim
sample yaml
```
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
	name: host-pvc
spec:
	volumeName: host-pv # Persistent Volume name
	accessModes:
		- ReadWriteOnce
	storageClassName: standard
	resources: # counterpart of capacity in PV
		requests:
			storage: 1Gi
```

now to connect to pvc, instead of the path, indicate the persistent volume claim in the volumes part in the deployment.yaml
```
			volumes:
				- name: story-volume
			persistentVolumeClaim:
				claimName: host-pvc
```

**Storage Classes** - is template/profile that describes how storage should be created for you. Kubernetes doesn't care what "class" means- it just follows the rules the admin define

Think of it like
**PVC = the request form** (“I need a place to store data”)  
**StorageClass = the type of storage** (“make it fast, backed up, and encrypted”)  
**Provisioner = the machine that actually creates it for you**

now apply both pv and pvc
`kubectl apply -f=host-pv.yaml`
`kubectl apply -f=host-pv.yaml`


## Services
- mechanism to expose applications both internally and externally
### Types of Services
1. **Cluster IP**
	- default, an address that can be used inside the cluster
	- creates a connection using an internal Cluster IP address and a port
	- only works internally and won't work outside
2. **NodePort**
	- it exposes a port in each node
	- preferred element for non-HTTP communication
	- still need to access each of the nodes separately
3. **LoadBalancer**
	- creates an outside available IP address (use this if you need outside world access to the services and its pods)
	- automatically distributes incoming requests across all ports no matter on which node they run
	- creates a service like ClsuterIP and opens a port in every node like NodePort

# AWS EKS
## Creating EKS Cluster
for custom configuration
- create Cluster IAM role, choose EKS-Cluster
- for networking, create stack? i created a vpc instead
- for cluster endpoint access, choose public and private
- configure observability, click next
- don't select anything for add ons
- review and create, this will only in creating status, need to configure aws first
- need to install aws cli and configure it by entering the Access key ID, Secret access key
- find the .kube folder then create a copy of the config file(this is how kubectl knows how to communicate to minikube but we want it to communicate now with aws) and name it config.minikube
- download your access key from security credentials then run `aws configure` then enter your AWSAccessKeyID, AWSSecretKey
- then run this `aws eks --region <your_region> update-kubeconfig --name <clustername>` Ex: `aws eks --region ap-southeast-2 update-kubeconfig --name kub-dep-demo`
- if can't connect to dbatlas, create a new cluster
## Creating Cluster IAM role
- click the create recommended role
- choose AWS service
- in Service or use case, choose EKS cluster
- add the needed permission policies and trust policy
## Creating Stack
- provide stack name, then leave all the default parameters and stack options
## Creating VPC
- select vpc and more
- then provide a name for the tag then leave all the default options
## Add Node Groups
- provide a name
- create IAM role
	- choose AWS service for Trusted entity type, then EC2 for Use Case
	- in permission policies, add AmazonEKSWorkerNodePolicy, AmazonEKS_CNI_Policy, AmazonEC2ContainerRegistryReadOnly
	- provide a role name
- in node group compute config, select the cheapest option (t3.small; don't use micro)
- select ONLY THE PRIVATE subnets in your vpc
- enable the auto-assign public IPv4 address for the subnets
1. **Configuration**:
    
    - **Name**: demo-dep-node-v2
    - **Instance type**: **t3.small**
    - **AMI type**: AL2023_x86_64_STANDARD
    - **Capacity type**: ON_DEMAND
2. **Scaling**:
    
    - **Desired size**: 2
    - **Minimum size**: 1
    - **Maximum size**: 3

CSI volume type is useful for aws

## Create EFS
- before creating efs, create security group first
- select the vpc of your project
- for inbound type, select NFS, for inbound source, select custom and enter the CIDR blocks from your vpc's IPv4 CIDR 
- file system settings, choose bursting for throughput mode
- network access, choose your vpc and remove the default security groups and replace it with what you created
