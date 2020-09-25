


Deploying using EC2 vs. Beanstalk 
EC2 is Amazon's service to create a server (instances) in the AWS cloud. We pay by the hour and only what you use. We can use whatever we need in the instance(like choice of OS, storage etc) and can make multiple instance

Elastic Beanstalk is one layer of abstraction away from the EC2 layer. Elastic Beanstalk will setup an "environment" for us. It provides optional database, as well as a few other AWS components such as a Elastic Load Balancer, Auto-Scaling Group, Security Group. Then Elastic Beanstalk will manage these items for us whenever we want to update your software running in AWS. Elastic Beanstalk doesn't add any cost on top of these resources that it creates for us.
