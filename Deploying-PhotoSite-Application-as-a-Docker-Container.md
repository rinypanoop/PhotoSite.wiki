# Introduction
Docker Hub contains many pre-built images that you can pull and try without needing to define and configure your own. The Photosite application is deployed on EC2 featuring our Docker container. 

This document describes how we use the pre-built image, currently residing in the docker hub and pull the image onto our EC2 machine. Once the container starts running on the Ubuntu, we can see our Photosite application running. There is a pictorial demonstration of the various pages of the Photosite application provided in this document with the help of screenshots. 


## STEP 1:
Pull the image from docker hub to ubuntu server. To download a particular image, or set of images (i.e., a repository), we use command **_docker pull_**.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png)



## STEP 2:
Start the container based on our new image using the command **_sudo docker run --publish 3000:3000 --detach  --name ps  rinypanoop/csueb:photosite_**.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png)




## STEP 3:
Following screenshot is the home page of the running PhotoSite application, displaying the list of available users. (Note- Remaining screenshots of the application is available at [https://Photosite-Application-screenshots-from-EC2](https://github.com/rinypanoop/PhotoSite/wiki/Photosite-Application-screenshots-from-EC2) 


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-1.png)
