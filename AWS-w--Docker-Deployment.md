**Part 1 Project**: The Main Purpose of the project is to Deploy the developed rails application into the AWS EC2 using docker.Docker is the used for creating packages for cross environments Another objective of this project is to learn about how to deploy applications into the cloud and also how to use docker for deployments.

**You tube link:** [https://youtu.be/oWjq_W8oBn0](https://youtu.be/oWjq_W8oBn0)
**Part2** : [ https://youtu.be/oQuhdkKEnAY]( https://youtu.be/oQuhdkKEnAY)
Docker Discovery: Initially , we read all the commands that are used for build the image , display the images and run the image. Later, we created id in the docker hub which only accepting the college emails. They are not sending verification code to personal emails.Later we also went through how to install docker in local system as well as in AWS EC2.We also discussed about issues that we are got while working with docker.I wrote docker file and docker-compose.yml files where I specified all the dependencies that are required for application to run. Then I build image and pushed it to docker hub by creating a repository. I installed docker in aws ec2 ubuntu server and pulled the repository and ran the application.
**Part 2** Section 2 :- Demonstration of Application working

First of all, I gave the command for docker to build the image-
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/1PNG.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/2.JPG)



![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/3.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/4.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/5.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/6.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/7.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/8.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/9.JPG)We use the following commands to push the created image to the docker hub repository

1.docker login

2.docker build -t xyz .

3.docker-compose up

4.docker tag xxxxxxx name/repository:latest

5.docker push name/repository

![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/10.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/11.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/12.JPG)

Using these commands we install docker onto the instance and then pull it from the docker hub

1.sudo snap install docker

2.docker run -d -p 3000:3000 name/repository:latest

3.docker pull name/repository

![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/13.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/14.JPG)
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/app/assets/15.JPG)

**Part-3**
The Application deployed successfully and it is up Implemented Everything

**Part 4**:- 
**You tube link:** [https://youtu.be/oWjq_W8oBn0](https://youtu.be/oWjq_W8oBn0)
**Part2** : [ https://youtu.be/oQuhdkKEnAY]( https://youtu.be/oQuhdkKEnAY)

**Part 5**:- Special ISSUE 1 : what happens when an instance stops running Answer- when you shut down, your data is lost hence we create image so that the data is not lost and can be retained for that instance.
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/17.JPG)

Part 6: Special ISSUE 2 : The solution to IP address changing is creating Elastic IPs. In EC2 we can create elastic IPs and allocate them to one instance. This way we can have the same IP even if the Instance stops or reboots.
![](https://github.com/ShreyaPrajapati05/PhotoSite/blob/master/16.JPG)