Creating and launching the EC2 instance: LINK

1. Firstly, put in all your credentials and login to the AWS Educate
2. Navigate to the AWS Management Console and click on EC2 under the services.
3. Then click on the Launch Instance button 
4. We have to choose the AMI, which is Amazon Linux 2 AMI here in this case. 
5. Choosing the Instance type: t2.Micro in this case and then we can make changes in Configure Instance, Add Storage and Add Tags if there's a requirement.
6. Next, to the Configure security group, we create a new security group with the inbound rules SSH on Port 22, HTTP on port 80 from anywhere.
7. We then click Review and launch.
8. We have to enter a key name or choose an already existing key and download it and it has a .ppk extension and it is to be converted to a .ppk extension using the Puttygen. And store the .ppk as this will be used to login to the EC2 instance.
