# Introduction
Special ISSUE 2 : "what happens when you reboot an instance and what can you do?"


When we reboot an EC2 instance, the assigned IP of EC2 instance will be lost and a new IP will be assigned to EC2 instance automatically after reboot.  This makes it difficult for us to share the IP. In order o solve this problem, AWS is providing elastic IPs, which can be  associated to an EC2 instance. Elastic IP will not be changed/lost after reboot. 

