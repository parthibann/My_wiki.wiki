***Docker:*** 

Docker is an amazing tool to run apps in isolated environments, regardless of which host they are being deployed to. It allows you to have apps (mostly) independent of the operating system you or your servers are running.

![docker-flask](https://user-images.githubusercontent.com/4667360/56296954-1093ab80-614d-11e9-83a2-64e05fddde90.jpg)

***Case scenario:***

We are building a Python 2.7 Flask app. The app use mongodb as backend and python-flask for web-service, both have their own set of dependencies, purpose, and responsibilities, so we can isolate each in a container. 

we will use this app for reference: https://github.com/parthibann/shield

***Building our Flask Docker image:***

Create a file named "Dockerfile" without any file extension
    
    `FROM python:2.7
    # we will use the python:2.7 image
    ADD . /code
    # Copy all the project files from current directory inside the docker container inside /code folder
    WORKDIR /code
    # set the working directory as /code
    RUN pip install -r requirements.txt
    # install all the project related dependencies
    CMD python ./bin/shield
    # run the command which will start the application`
    
we are not going to build out mongo-db container, instead we will use the mongo image provided by docker.

***Orchestrating with Docker Compose***
Now we are ready to run the Flask/uWSGI container, we can write the necessary configuration so that the entire stack will run just by typing 'docker-compose up' in our terminal.    

All the configuration for docker-compose goes in a YML file called docker-compose.yml. This file usually lives in the root of your project so that running any compose command will automatically pick it up. 

    `version: '3'
    services:
        # by default all the containers inside the services are created under the same network.
        # 'mongo-server' is the name which we used for connecting with mongo inside our app, it will # get resolved automatically since all the services are created under same network
        mongo-server:
            image: mongo
        shield:
            build: .
            ports:
                - "5050:5050"`

Isn’t that convenient? Now you can run docker-compose up to run your entire app instead of having to run all these commands:

    `$ docker build -t shield .
    $ docker pull mongo
    $ docker network create my-network
    $ docker run -d --name shield --net my-network shield
    $ docker run -d --name mongo-server --net my-network -p "5050:5050" mongo`
