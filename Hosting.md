How do you set up the Rackspace server?

We deployed Virtual Address Space via a Rackspace Carina container using Docker. The first step was to create a Carina cluster to host our application. Our cluster is named {insert name}. Then we connected to the cluster via docker. To do this we ran the following commands in terminal. 

{insert commands}

Then we created a network with

docker network create {insert network name}

With the Carina setup complete, we began to load our web application into to Docker. First we initialized our default virtual box container with

    $ docker-machine create --driver virtualbox default
    $ eval "$(docker-machine env default)"
    $ env | grep DOCKER 

after our docker was set up we used docker-compose to run Virtual Address Space. This command sets up set up all of the files we created in 