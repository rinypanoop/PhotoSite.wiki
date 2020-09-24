# Introduction

Amazon EC2 is a web service from AWS that provides secure, scalable compute capacity in the cloud. Amazon EC2’s has web service interface, which allows you to get and configure compute capacity with minimal effort. This interface helps to control of the computing resources. You can create an EC2 from a variety of available operating systems, number of cpus, etc. Cost of using these services varies according to the infrastructure we use.


# Deploy to EC2


## STEP 1: 
Open **Launch a virtual machine** from the AWS Console web interface used to launch EC2 instance and select an _Ubuntu_ server (64-bit x86).


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-1.png)



## STEP 2: 
Choose a General purpose _**t2.micro**_ from the list of available instance types and _Review and Launch_.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-2.png)


## STEP 3:
Do some preliminary settings and configurations required to Launch the EC2 Instance.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-3.png)

 

## STEP 4: 
Download the key-pair which will be further used to login to the EC2 instance using SSH.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-4.png)



## STEP 5:
The EC2 instance is launched and is running now.
 

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-6.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-6.png)



## STEP 6:
Configure Security groups and edit the Inbound Rules.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-7.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-7.png)



 
## STEP 7:
Get the SSH command to login from the terminal using the following window.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-8.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-8.png)



 
## STEP 8: 
Now login to EC2 instance using the downloaded key-pair.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-9.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-9.png)



Using the command **ssh -i "csueb.fall.2020.web.pem" ubuntu@ec2-54-237-34-101.compute-1.amazonaws.com** we will get into EC2 Ubuntu server console.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-10.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-10.png)



## STEP 9:
Installed Ruby on Ubuntu server referring to the page - https://linuxize.com/post/how-to-install-ruby-on-ubuntu-18-04/ 


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-11.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-11.png)



![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-12.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/ec2-12.png)








