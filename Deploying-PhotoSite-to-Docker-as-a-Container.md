There are certain steps and commands to be used to push the image to the Dockerhub. These commands are to be given in the PhotoSite project in the terminal of RubyMine IDE.
LINK and PICS----

1. The following are the commands for each process. For creating or building **docker build -t sannihitaylm/photosite:1.0 .**
For running it, **docker run sannihitaylm/photosite:1.0**. And finally to push it to the container, **docker push sannihitaylm/photosite:1.0**
2.  Next, to build and run the image. Using the following commands in the terminal **docker-compose build. docker-compose run web rails db:create db:migrate. docker-compose up**
3. To check if the tag was pushed to the DockerHub, we have to log-in to Dockerhub, Click on PhotoSite Repository and click on the Tag tab. Called 1.0.
4. Similarly open the docker desktop to check the photosite running. And the browser can be accessed from there as well which will display the same output but running on the Docker Container.