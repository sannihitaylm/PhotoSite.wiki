Creating and launching the EC2 instance: Youtube link: https://www.youtube.com/watch?v=kpeqoJ9CYkU

1. Firstly, put in all your credentials and login to the AWS Educate.
2. Navigate to the AWS Management Console and click on EC2 under the services.
![Screen Shot 2021-02-26 at 5 33 16 PM](https://user-images.githubusercontent.com/65356966/109371482-0028dd80-785a-11eb-82bc-24e5e2fd123e.png)

3. Then click on the Launch Instance button.
![Screen Shot 2021-02-26 at 5 34 07 PM](https://user-images.githubusercontent.com/65356966/109371546-50a03b00-785a-11eb-90af-f8959cbba844.png)

4. We have to choose the AMI, which is Amazon Linux 2 AMI here in this case. 
![Screen Shot 2021-02-26 at 5 34 39 PM](https://user-images.githubusercontent.com/65356966/109371555-5a29a300-785a-11eb-8eba-e0b1244c805b.png)

5. Choosing the Instance type: t2.Micro in this case and then we can make changes in Configure Instance, Add Storage and Add Tags if there's a requirement.
![Screen Shot 2021-02-26 at 5 35 29 PM](https://user-images.githubusercontent.com/65356966/109371579-74fc1780-785a-11eb-8575-b35b7decc579.png)

6. Next, to the Configure security group, we create a new security group with the inbound rules SSH on Port 22, HTTP on port 80 from anywhere.
![Screen Shot 2021-02-26 at 5 37 21 PM](https://user-images.githubusercontent.com/65356966/109371591-804f4300-785a-11eb-963c-5b91adefc34c.png)


7. We have to enter a key name or choose an already existing key and download it and it has a .ppk extension and it is to be converted to a .ppk extension using the Puttygen. And store the .ppk as this will be used to login to the EC2 instance.
![Screen Shot 2021-02-26 at 5 41 38 PM](https://user-images.githubusercontent.com/65356966/109371606-91984f80-785a-11eb-811e-04697b310cf2.png)
![Screen Shot 2021-02-26 at 5 42 02 PM](https://user-images.githubusercontent.com/65356966/109371609-93621300-785a-11eb-81ce-470262004750.png)


8. We then click Review and launch.
