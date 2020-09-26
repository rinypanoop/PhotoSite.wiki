# Introduction

## Special Issue 1: "What happens when an instance stops running?"

## Solution to the Special Issue 1 (Data loss after instance shutdown): 


When we stop an instance, the data on that instance store volumes is erased. To prevent data loss from instance store volumes, be sure to back it up to persistent storage. AWS provides persistent storage S3 facility for this kind of storages. We will then be able to use the backed up image to restore, if needed.  

The following steps, explains how to allocate and associate Elastic IPs to an EC2 instance.

## STEP 1

Select Elastic Ips menu under Network & Security from AWS console.

Create an image, choose the EC2 instance and then select the option "Create Image" from Actions.
![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-1.png)

## STEP 2
A popup window for create image appears.
![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-2.png)


## STEP 3
After creating an image, the following message is displayed.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-3.png)


## STEP 4
You can view the list of AMI's, if you navigate to AMIs from AWS console.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-6.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-6.png)


## STEP 5
TO copy AMI image to a different location of AWS (eg: N-Virginia. to Asia Pacific), select the copy option from Actions.
![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-7.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-7.png)


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/sp1-4.png)
