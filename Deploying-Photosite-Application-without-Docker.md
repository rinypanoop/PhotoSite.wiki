# Introduction
After launching an EC2 instance and connecting to it successfully, we now need to deploy our Photosite application onto the Ubuntu server. In order to achieve this part, we will have to install all necessary softwares required to successfully run a Ruby On Rails Application (Photosite) like - Ruby, Rails, Yarn, etc. 

In this document, we cover all these software installation screenshots, displaying the respective commands used,  as well as the deployment of the source code from Github. Finally, we will also see the running home page of the application.



## STEP 1:
Installed Ruby on Ubuntu server referring to the page - https://linuxize.com/post/how-to-install-ruby-on-ubuntu-18-04/ 


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-11.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-11.png)



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-12.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-12.png)



## STEP 2:
Cloning the source code from Github on to the Ubuntu server.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-17.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-17.png)


## STEP 3:
When tried to start the application on EC2, faced some issues.



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-18.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-18.png)



## STEP 4:

The Ruby version of Ruby I installed on EC2 and the Ruby version of my Gemfile did not match.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-19.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-19.png)


## STEP 5:
So, uninstalled the Ruby.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-20.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-20.png)



## STEP 6:
Installed other version of Ruby with the previously missing gems.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-21.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-21.png)


## STEP 7:
Updated the Yarn package.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-22.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-22.png)



## STEP 8:
Finally, the application started working on the EC2 Ubuntu server.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-23.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-23.png)



## STEP 9:
When accessed the page in browser, got the following logs on the terminal.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-24.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-24.png)



## STEP 10:
Running the Photosite application on the browser. (Note here that the IP address showed in the following screenshot is the Elastic IP address used to solve the special issue 2.)


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/app_pages/app-2.png)






