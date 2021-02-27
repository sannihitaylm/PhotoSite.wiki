There are certain steps and commands to be used to push the image to the Dockerhub. These commands are to be given in the PhotoSite project in the terminal of RubyMine IDE.
Youtube link: https://www.youtube.com/watch?v=ytbeIjg6pFg&t=1s

1. The following are the commands for each process. For creating or building **docker build -t sannihitaylm/photosite:1.0 .**
For running it, **docker run sannihitaylm/photosite:1.0**. And finally to push it to the container, **docker push sannihitaylm/photosite:1.0**

![Screen Shot 2021-02-26 at 6 01 13 PM](https://user-images.githubusercontent.com/65356966/109372217-492e6100-785d-11eb-8152-efee3058c31b.png)

![Screen Shot 2021-02-26 at 6 01 30 PM](https://user-images.githubusercontent.com/65356966/109372220-4cc1e800-785d-11eb-8e8d-3e0ba99bc549.png)

2.  Next, to build and run the image. Using the following commands in the terminal **docker-compose build. docker-compose run web rails db:create db:migrate. docker-compose up**

![Screen Shot 2021-02-26 at 6 02 28 PM](https://user-images.githubusercontent.com/65356966/109372227-59ded700-785d-11eb-9a1e-e4c567486f5e.png)

![Screen Shot 2021-02-26 at 6 03 05 PM](https://user-images.githubusercontent.com/65356966/109372232-5c413100-785d-11eb-840d-113028674f28.png)


![Screen Shot 2021-02-26 at 6 03 42 PM](https://user-images.githubusercontent.com/65356966/109372247-6f540100-785d-11eb-9824-e743332b93dd.png)


3. To check if the tag was pushed to the DockerHub, we have to log-in to Dockerhub, Click on PhotoSite Repository and click on the Tag tab. Called 1.0.

![Screen Shot 2021-02-26 at 6 05 38 PM](https://user-images.githubusercontent.com/65356966/109372302-b0e4ac00-785d-11eb-98f2-c9f10b405a11.png)

4. Similarly open the docker desktop to check the photosite running. And the browser can be accessed from there as well which will display the same output but running on the Docker Container.

![Screen Shot 2021-02-26 at 6 04 43 PM](https://user-images.githubusercontent.com/65356966/109372265-7f6be080-785d-11eb-9130-9f987279fe46.png)
