# What is Docker and Carina?

## Docker Containers

A docker container is a lightweight and memory efficient alternative to virtual machines. It can be thought of as a stripped down version of the Linux operating system. As per the [wikipedia article](https://en.wikipedia.org/wiki/LXC), a container is an, "operating system-level virtualization through a virtual environment that has its own process and network space, instead of creating a full-fledged virtual machine." This allows us to package an application as well as all of its dependencies in a manner that doesn't require a full-fledged virtual-machine to run it. In our application, we can package our nginx load balancer, Flask application, and MySQL database into containers. The application can then be ported into any other system without the need to spin up a new VM each time. It can simply be run by the host's operating system.

## Docker Images

A docker container is composed of one or more docker images. A docker image could be thought of as the software that is loaded into your container. A docker container could be thought of as a running docker image. Each running image could be thought of as a layer in the container. The base image is the first application that is built and run (i.e. the flask app). Each subsequent layer are additional pieces of software that build upon the base layer (i.e. the database image and load balancer).

## Docker Hub

Docker hub is similar to GitHub in that it is a repository for your Docker images. Once an image is built locally, it can then be pushed to a repository on Docker Hub. Users can then pull down images from the Docker Hub repositories and run them on a local machine or deploy the app on a host server.

## Overlay Networks

When the docker daemon is initialized, a virtual bridge is created on the host that handles all host-container communication. This allows for all containers running on the host to be connected to a local network. An overlay network is the means by which Docker and Carina provide for isolated communication across nodes. In our docker compose file, we create a "backend" network that is used to communicate across containers. 

## Carina Clusters

Carina Clusters are composed of nodes, which are composed of a Swarm agent, a Docker Engine, and your Docker containers. The Swarm agent runs containers on its node by accepting commands from the Swarm manager. It utilizes the Docker Engine (or runtime environment) to actually run these containers.

# How do you set up the Carina Cluster?

## Getting started with Carina

Prerequisites: 
* [Install Docker (mac)](https://getcarina.com/docs/tutorials/docker-install-mac/)
* [Install Docker (pc)](https://getcarina.com/docs/tutorials/docker-install-pc/)

The Virtual-Address.Space app is deployed via a Carina cluster using docker-compose. The first step is setting up a Carina Cluster. To do this, see documentation [here](https://getcarina.com/docs/tutorials/create-connect-cluster/). If you'd like to run this on your localhost, create and start a local docker-machine by using the following command:

```
$ docker-machine create <name-of-machine>
$ docker-machine start <name-of-machine>
$ eval "$(docker-machine env <name-of-machine>)"  
$ docker-machine ls
NAME      ACTIVE   DRIVER       STATE   URL   SWARM   DOCKER    ERRORS
<name-of-machine>   *        virtualbox   Running                
``` 

The docker containers can also be run on a Carina node. In order to do this you must first source your docker.env file that you downloaded in the Carina tutorial for creating and connecting to a cluster. If this is your first time using docker, you should first set up your environment variables before sourcing the file:

    $ cd Path/To/Your/Cluster/Certs/<name-of-cluster-file>
    $ mkdir -p $HOME/bin
    $ mv docker-1.10.1 $HOME/bin/docker
    $ chmod u+x $HOME/bin/docker
    $ export PATH=$HOME/bin:$PATH
    $ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
    $ source docker.env

If you've done this previously, simply source the environment file like so:

```
$ cd Path/To/Your/Cluster/Certs/<name-of-cluster-file>
$ source docker.env
```

In our repository we have provided the following scripts for deployment to Carina:

***destroy.sh***: This bash script runs to docker compose commends. The first docker-compose command stops all running docker containers and the second removes and exited containers.

```
bash destroy.sh
```

or


```
docker-compose --file docker-compose-dark.yml stop && docker-compose --file docker-compose-dark.yml rm
```


***deploy.sh***:This bash script builds all of the images specified in the docker-compose-common.yml file that is extended by the docker-compose-dark.yml file. In our application, the directories for lb, app, and db are referenced. Each contains a Dockerfile. These are all built and then subsequently run by the deploy.sh script's `docker-compose up` call. Finally the ip address of your Carina node and port number for the load balancer (the service that serves our application to the end user) is printed to the screen. The value returned can be pasted into your browser and the app can be viewed.

```
bash deploy.sh
```

or

```
docker-compose --file docker-compose-dark.yml build
docker-compose --file docker-compose-dark.yml up -d
docker port pythonwebapp_lb 80
```

***initDB.sh***: A script that initializes the database by executing the "create_db" flask app manager command. For the purposes of the virtual-address.space database, the initDB.sh script should be called with mysql as an argument.

```
$ bash initDB.sh mysql
```

or

```
docker-compose --file docker-compose-dark.yml run -d --rm --no-deps app python app.py create_db
```



## Setting Up A Dev Environment

If you'd like to set up a development environment on Carina, a separate cluster should be created. This can be sourced by following the steps in the Carina Tutorial for Creating and Connecting to a cluster. Changes to the application should always be deployed to the development and be tested for user acceptance before being deployed on the production cluster.

If you'd like to set up a local dev environment to test changes locally, simply create a docker-machine locally, source the machine's ip address using the `$ eval "$(docker-machine env <name-of-machine>)"` command, and deploy the app using the commands below.

## Deploying The App

The three scripts above should be run when deploying the app to a production or development cluster on Carina.

```
$ bash destroy.sh
Going to remove pythonwebapp_db, pythonwebapp_db_data, pythonwebapp_lb, cs373idb_app_1
Are you sure? [yN] y
$ bash deploy.sh
$ bash initDB.sh mysql
```