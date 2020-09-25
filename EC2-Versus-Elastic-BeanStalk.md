# Introduction

Comparing the deployment of an application using EC2 Versus Elastic Beanstalk:
 
EC2 is Amazon's service to create a server (instances) in the AWS cloud. We pay by the hour and only what you use. We can use whatever we need in the instance(like choice of OS, storage etc) and can even make multiple instances. It is designed to make web-scale cloud computing easier for developers. Amazon EC2's simple web service interface allows us to attain and configure capacity with minimal friction.

Elastic Beanstalk is one layer of abstraction away from the EC2 layer. Elastic Beanstalk makes it even easier for developers to quickly deploy and manage applications in the AWS cloud. Developers simply upload their application, and Elastic Beanstalk automatically handles the deployment details of capacity provisioning, load balancing, auto-scaling, and application health monitoring optional database. Thus, the Elastic Beanstalk will setup an "environment" for us and will manage all items for us whenever we want to update your software running in AWS. When you terminate your environment, Elastic Beanstalk terminates all the resources that it contains. Elastic Beanstalk doesn't add any cost on top of the resources that it creates for us.
Some of the biggest issues with using Elastic Beanstalk include unreliable deployments, lack of transparency and documentation around stack and application upgrades, and a lack of clear documentation.

Use of Elastic Beanstalk could be beneficial as its automation features allow us easily deploy updates to our Rails application. While it’s certainly not a perfect option, except the fact, if we are looking to reduce our system operations and just focus on what we are developing, Elastic Beanstalk could possibly be a solid choice.