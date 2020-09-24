# Introduction
Docker Hub contains many pre-built images that you can pull and try without needing to define and configure your own. The Photosite application is deployed on EC2 featuring our Docker container. 

This document describes how we use the pre-built image, currently residing in the docker hub and pull the image onto our EC2 machine. Once the container starts running on the Ubuntu, we can see our Photosite application running. There is a pictorial demonstration of the various pages of the Photosite application provided in this document with the help of screenshots. Also covered herewith, is the sample screenshot featuring the usage inside the Amazon AWS console.


## STEP 1:
Pull the image from docker hub to ubuntu server to run. To download a particular image, or set of images (i.e., a repository), we use command **_docker pull_**.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-9.png)



## STEP 2:
Start the container based on our new image.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/docker/doc-10.png)




## STEP 3:
Following is the application home page displaying the list of available users.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-1.png)




On clicking on Name(First or Last Name) we navigate to users page, which displays all the corresponding photos posted along with date and comments for each user.

User - 1



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-2.png)



User - 2



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-3.png)



User - 3



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-4.png)



User - 4



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-5.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-5.png)



Another screen shot of the same user (as he has 4 photos).



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-6.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-6.png)



User - 5



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-7.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-7.png)



User - 6



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-8.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-8.png)



Now, if we click on the Name of the person who commented to a photo, we can navigate to that person's page who commented. If we click on the name of the Commentator _**John Ousterhout**_ who commented on the photo of _**Paris Hilton**_, we will reach the photos page of _John Ousterhout_ and view his photo and all the comments which came to his photo.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-3.png)




If we Click on John Ousterhout we navigate to the following page.




![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-8.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-8.png)
