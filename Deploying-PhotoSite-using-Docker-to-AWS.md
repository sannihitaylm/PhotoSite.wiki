In order the deploy the PhotoSite application to AWS using docker, the following are the steps that are to be followed.

1) Firstly, an Instance has to be created using the AWS Amazon services. The link to know more about the creation and launching of it is as follows: https://github.com/sannihitaylm/PhotoSite/wiki/Launching-the-AWS-EC2-instance

![Screen Shot 2021-02-26 at 6 45 24 PM](https://user-images.githubusercontent.com/65356966/109373497-f7d5a000-7863-11eb-86e3-b07bc13e8767.png)

2) Right before launching the Instance. We have to create a key-value pair that has to be downloaded. And it is download in the .pem extension and that has to be converted to a .ppk extension by using PuttyGen.
![Screenshot (25)](https://user-images.githubusercontent.com/65356966/109373491-eab8b100-7863-11eb-8db7-c7efe39d1c87.png)
![Screen Shot 2021-02-26 at 5 41 38 PM](https://user-images.githubusercontent.com/65356966/109371606-91984f80-785a-11eb-811e-04697b310cf2.png)
![Screen Shot 2021-02-26 at 5 42 02 PM](https://user-images.githubusercontent.com/65356966/109371609-93621300-785a-11eb-81ce-470262004750.png)

3) Then after clicking on the created instance which will open up a summary page for that instance created. Then copy the IPV4 address and then open up the Putty Confi and paste it in the HostName section and the port number has to be set to 22 and connection types as SSH. Under connections open Data and type in the auto-login username 'ec2-user'. After which we have to open Auth under SSH in the category list. The .ppk extension key has to be opened from there.

![Screen Shot 2021-02-26 at 6 57 24 PM](https://user-images.githubusercontent.com/65356966/109373722-767f0d00-7865-11eb-9fc5-48b246bde0af.png)

![Screen Shot 2021-02-26 at 6 57 47 PM](https://user-images.githubusercontent.com/65356966/109373724-7979fd80-7865-11eb-806b-b9cf37042995.png)

![Screen Shot 2021-02-26 at 6 59 24 PM](https://user-images.githubusercontent.com/65356966/109373727-7bdc5780-7865-11eb-8d09-bce0f971e1c1.png)

![Screen Shot 2021-02-26 at 7 02 28 PM](https://user-images.githubusercontent.com/65356966/109373730-7ed74800-7865-11eb-8596-bb48de4db7f2.png)

![Screen Shot 2021-02-26 at 7 02 39 PM](https://user-images.githubusercontent.com/65356966/109373733-80a10b80-7865-11eb-94a1-b0513bc80461.png)


4) This will then open the Amazon Linux AMI.

![Screen Shot 2021-02-26 at 7 03 19 PM](https://user-images.githubusercontent.com/65356966/109373709-67985a80-7865-11eb-8d75-1a85500849d2.png)

5) The following are the commands that need to be entered into the Amazon Linux AMI so we can connect to docker from the Amazon AWS. ****sudo yum update -y. sudo yum install docker. sudo service docker start. sudo usermod -a -G docker ec2-user.****

![Screen Shot 2021-02-26 at 7 06 14 PM](https://user-images.githubusercontent.com/65356966/109373869-5ac83680-7866-11eb-9ae9-e2314c0a0f18.png)

![Screen Shot 2021-02-26 at 7 06 55 PM](https://user-images.githubusercontent.com/65356966/109373872-5d2a9080-7866-11eb-8217-629e4e1b07f0.png)

![Screen Shot 2021-02-26 at 7 07 13 PM](https://user-images.githubusercontent.com/65356966/109373877-60be1780-7866-11eb-8fb6-3f49394de4d0.png)

6) Finally, the IPV4 address in the instance summary previously should be copied again and pasted in the browser section since the EC2 instance is connected to docker.

![Screen Shot 2021-02-26 at 7 13 03 PM](https://user-images.githubusercontent.com/65356966/109373944-b0044800-7866-11eb-915e-5ab3e647fbd3.png)

![Screen Shot 2021-02-26 at 7 13 46 PM](https://user-images.githubusercontent.com/65356966/109373982-ee016c00-7866-11eb-82c7-22732cc0a13b.png)

7) Here is the output of it. The rest of the output is in this link: https://github.com/sannihitaylm/PhotoSite/wiki/Screenshots-of-PhotoSite-application-from-AWS-EC2

![Screen Shot 2021-02-26 at 7 14 20 PM](https://user-images.githubusercontent.com/65356966/109374008-27d27280-7867-11eb-80de-c3e7b9a35362.png)

![Screen Shot 2021-02-26 at 7 14 44 PM](https://user-images.githubusercontent.com/65356966/109374011-2a34cc80-7867-11eb-8aaa-ca71e8972036.png)






