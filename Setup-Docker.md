In order to setup docker, the steps below are to be followed:

1) Set up your account in the docker hub and then login with the credentials.

2) Go into the repository tab and then click on create a repository.
![Screen Shot 2021-02-26 at 6 24 48 PM](https://user-images.githubusercontent.com/65356966/109373010-6107e400-7861-11eb-9bc4-c0a988abea2d.png)

3) After doing so, we then have to name it, choose whether private or public, and then click create.

![Screen Shot 2021-02-26 at 6 25 09 PM](https://user-images.githubusercontent.com/65356966/109373025-70872d00-7861-11eb-8994-8b0438ff718e.png)


4) Then open up the RubyMine IDE and the following commands are to be typed in the terminal of the photosite project.For creating or building **docker build -t sannihitaylm/photosite:1.0 .**
For running it, **docker run sannihitaylm/photosite:1.0**. And finally to push it to the container, **docker push sannihitaylm/photosite:1.0**

![Screen Shot 2021-02-26 at 6 26 11 PM](https://user-images.githubusercontent.com/65356966/109373043-88f74780-7861-11eb-9aab-c8898927a4df.png)

![Screen Shot 2021-02-26 at 6 26 41 PM](https://user-images.githubusercontent.com/65356966/109373044-8bf23800-7861-11eb-83c9-5b7a50eb08c5.png)

![Screen Shot 2021-02-26 at 6 27 00 PM](https://user-images.githubusercontent.com/65356966/109373046-8e549200-7861-11eb-89ef-4a38b03e4451.png)



5) Next, to build and run the image. Using the following commands in the terminal **docker-compose build. docker-compose run web rails db:create db:migrate. docker-compose up**

6) Finally, make sure to create the DockerFile, .dockerignore, docker-compose.yml, .env files.

![Screen Shot 2021-02-26 at 6 33 49 PM](https://user-images.githubusercontent.com/65356966/109373051-97456380-7861-11eb-834b-4b7b9a38dfe8.png)




