How do you set up the Rackspace server?

##Setting Up Carina

We deployed Virtual Address Space via a Rackspace Carina container using Docker. Our first step was to create a Carina cluster to host our application. Our cluster is named vas_custer. After creating our cluster we connected to it via docker. To do this we ran the following commands in terminal. 

    cd Downloads/vas_cluster
    $ mkdir -p $HOME/bin
    $ mv docker-1.10.1 $HOME/bin/docker
    $ chmod u+x $HOME/bin/docker
    $ export PATH=$HOME/bin:$PATH
    $ if [ -f ~/.bash_profile ]; then echo 'export PATH=$HOME/bin:$PATH' >> $HOME/.bash_profile; fi
    $ source docker.env

Then we created a network with

    docker network create wordnet

With the Carina setup complete, we began to load our web application into to Docker. First we initialized our default virtual box container with

    $ docker-machine create --driver virtualbox default
    $ eval "$(docker-machine env default)"
    $ env | grep DOCKER 

##Setting Up A Dev Environment

In order to set up a docker dev environment on your local machine, you must first create a docker machine.
`$ docker-machine create -d virtualbox dev`
This will create a docker VM using the virtual box driver with the name 'dev'.

The next step is to set your environment variables to point to your new docker machine.
`$ eval "$(docker-machine env dev)"`

Test your docker-machine to see that the machine is created and running.
`$ docker-machine ls`

##Docker Compose
Using the docker-compose command, build and then run the app from the root directory of the repository.
`$ docker-compose build
 $ docker-compose up -d`

 This command loads all of the files in our project directory into carina to allow our web application to run. We used further docker compose commands to initialize the database, although in this iteration of the project we are using static addresses to source the data and not our own database. To run the application locally on our machine we need to get an IP address from docker to use on a local browser. 

In your browser, navigate to the IP address of your host to view the app in your dev environment.
`$ docker-machine ip`

Once you can confirm that the page renders at the given IP address, confirm any changes you've made by navigating to any pages impacted.

##Deploying The Webpage

Once Virtual Address Space runs locally, we use Carina to deploy it across the world wide web. We built a few application images and pushed them to Docker Hub. We use declare images to do this, and include all folders we want in the image.

    $declare -a images=(lb app db)

After another docker compose, we are ready to view the application. We simply need to run docker port and specify a port number and Virtual Address Space is ready to go! 

    $docker port vas_lb 5000

##Editing the Working Application

After successfully getting our site running on Carina, changing it is a breeze. Simply rebuild the images, push them, and run docker-compose for any changes.
