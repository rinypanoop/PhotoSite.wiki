# Introduction
### Special ISSUE 2 : "what happens when you reboot an instance and what can you do?"

## Solution to the Special Issue 2: 

When we reboot an EC2 instance, the assigned IP of EC2 instance will be lost and a new IP will be assigned to EC2 instance automatically after reboot.  This makes it difficult for us to share the IP. In order to solve this problem, AWS is providing elastic IPs, which can be  associated to an EC2 instance. Elastic IP will not be changed/lost even after reboot. 
You can have **_one Elastic IP (EIP) address associated with a running instance at no charge_**. If you** _associate additional EIPs_** with that instance, you **_will be charged for each additional EIP associated_** with that instance on a pro rate basis. 

The following steps, explains how to allocate and associate Elastic IPs to an EC2 instance.

## STEP 1
Select Elastic IPs menu under Network & Security from AWS console.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-5.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-5.png)


## STEP 2
Clicking on Allocating Elastic IP address will show the following window, used to allocate an IP from AWS pool of IPs.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-1.png)


## STEP 3
Below image shows the allocated elastic IP.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-2.png)


## STEP 4
To associate an allocated Elastic IP to an EC2 instance, select Associate Elastic IP Address from Actions and, following window will be displayed.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elasticip-3.png)


## STEP 5
Choose the EC2 instance and an IP from the list and Elastic IP will be associated to the selected instance.

![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elaticip-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/ec2/elaticip-4.png)



