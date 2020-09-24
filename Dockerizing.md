# Introduction

Docker is an open platform for developing, shipping, and running applications. Docker enables you to separate your applications from your infrastructure so you can deliver software quickly. With Docker, you can manage your infrastructure in the same ways you manage your applications.

This document describes how to install, build a docker image, push the docker images to docker hub, pull the image and start the conatiner.

# Build a Docker image

Docker allows you to package up an application or service with all of its dependencies into a standardized unit. This unit is typically labeled as a Docker image.


## STEP 1: 
Installing Docker Engine onto the Ubuntu server (page referred - https://docs.docker.com/engine/install/ubuntu/). 
Before I installed Docker Engine for the first time on the EC2 machine, I had to set up the Docker repository. Afterward, I could install and update Docker from the repository.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-1.png)



## STEP 2: 
Installed the Docker Engine and in order to verify the Docker Engine is installed correctly run the hello-world image. The command **_$ sudo docker run hello-world_** downloads a test image and runs it in a container which when runs, it prints an informational message and exits.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-2.png)



## STEP 3: 
Cloned the Photosite Repository from GitHub in order to build the Docker Image.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-3.png)


Docker image got built successfully.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-4.png)



## STEP 4: 
Created an account in Docker Hub to push my docker images.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-5.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-5.png)



## STEP 5: 
Push the newly built docker image to Docker Hub.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-6.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-6.png)




![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-7.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-7.png)



## STEP 6:
The image got published in the Docker Hub.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-8.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-8.png)



## STEP 7:
Pull the image from docker hub to ubuntu server to run.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png)



## STEP 8:
Start the container.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png)



