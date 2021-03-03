## **********SECTION 1: Introduction and Purpose**********

This project is a photo-sharing website that makes use of the server-side web application framework called the Ruby-on-Rails along with SQLite Database and deploying this into an Amazon EC2 instance via Docker along with Amazon S3 which stores the images in this application. Rails is a Model-View-Controller framework and it's mostly for the development of the user interfaces, this splits the logic into three Interlinked components.

Ruby is easy to understand, general-purpose, and dynamic interpreted language. Which makes the programming of the web apps simpler and makes it possible to create complex websites. And Rails is a Ruby-based framework.
The purpose of creating this project is that it helps in the creation of a simple Photo Sharing site that will help tackle more intricate websites using a similar procedure.
AWS EC2 IaaS(infrastructure as a service)is a web service that gives us the wiggle room for customization of the storage, processor, networking and this provides secure computing capacity in the cloud. IaaS is a better service compared to the others in this application since it gives users the flexibility so they can configure the virtual machine themselves. AWS S3(Simple Storage Service) is a storage service that is used to store data in buckets which helps for the easy access of objects from the cloud.

Procedure:

_* Creating the Photo-Site application using RubyMine IDE_

_* Install Docker and use the Docker Container_

_* Deploy Ruby on Rails application into the DockerHub._

_* Deploying Ruby on Rails application on AWS instance using Docker._ 


Starting the process in the RubyMine IDE, we create 3 models called User, Photo, Comment. And create controllers user_controller, photo_controller, and application_controller which automatically create the views where we create the html.erb file that will implement the two URLs as shown below. The dB migration file is for the creation/updation of tables in the database. 

**The two URLs that are created are:**

* **Localhost:3000/user/index**  -This shows the list of all users in the database.

* **Localhost:3000/user/photo/id**  -Returns web pages displaying all photos belonging to the user.

Link to display the output of the URLs
https://github.com/sannihitaylm/PhotoSite/wiki/Ruby-on-Rails-application(Two-URLS) 
Ruby on Rails working application YouTube link: https://www.youtube.com/watch?v=yx7soRfTtD8

### **************Hosting photos on S3 bucket link:************** https://www.youtube.com/watch?v=4ZT7BakpHUs 

LINK that shows the creation of the EC2 configured instance.
https://github.com/sannihitaylm/PhotoSite/wiki/Launching-the-AWS-EC2-instance
Youtube link: https://www.youtube.com/watch?v=kpeqoJ9CYkU

Link for creating Docker contianer: https://github.com/sannihitaylm/PhotoSite/wiki/Deploying-PhotoSite-to-Docker-as-a-Container
Youtube link: https://www.youtube.com/watch?v=ytbeIjg6pFg&t=1s

## **********SECTION 2:**********
****Demonstration of the working application(Deployed via Docker)****

URL to show the Deploying of photosite to Docker container:
https://github.com/sannihitaylm/PhotoSite/wiki/Deploying-PhotoSite-to-Docker-as-a-Container
Youtube link: https://www.youtube.com/watch?v=FGca2C6uq28

Screenshots of photosite application from AWS Ec2.
https://github.com/sannihitaylm/PhotoSite/wiki/Screenshots-of-PhotoSite-application-from-AWS-EC2

Showing the usage inside the Amazon AWS console: https://github.com/sannihitaylm/PhotoSite/wiki/Usage-in-the-Amazon-AWS-console-&-Discussing-the-EC2-vs.-Elastic-BeanStalk 


## **********SECTION 3:**********

The Application is working successfully

## **********SECTION 4:**********

Youtube video inclusive of all the below points: https://www.youtube.com/watch?v=dG07tG1h-IY

1. Shows the setup of EC2 instance with Ruby on Rails ****[Time Stamp: 15:43]****

2. Shows the setup of an EC2 instance with PhotoSite files on S3 

3. Shows AWS console where to deploy EC2 instance URL to AWS console where deploy EC2 instance

4. Browser bringing up PhotoSite 2 URLs now deployed on AWS and working ****[Time Stamp: 27:29]****


## **********SECTION 5: Special issue 1**********

Link to show the solution for issue 1: https://github.com/sannihitaylm/PhotoSite/wiki/Special-Issue-1

## **********SECTION 6: Special issue 2**********

Link to show the solution for issue 2: https://github.com/sannihitaylm/PhotoSite/wiki/Special-Issue-2