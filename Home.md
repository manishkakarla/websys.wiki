# Project Name: project R_AWS-Simple PhotoSite in Ruby on Rails deploying to AWS
* ## [ Objective](https://github.com/manishkakarla/websys/wiki/_new)
* ## [ Demonstration of Application working -successfully deployed via Docker](https://github.com/manishkakarla/websys/wiki/_new) 
* ## [ Discussion on anything that is not working](https://github.com/manishkakarla/websys/wiki/Home/_edit)
* ## [ What happens when an instance stops running? What shall I do?](https://github.com/manishkakarla/websys/wiki/Home/_edit)
* ## [ Youtube Video](https://github.com/manishkakarla/websys/wiki/Home/_edit) 
* ## [ What happens when you reboot an instance? What can be done?](https://github.com/manishkakarla/websys/wiki/Home/_edit)

## 1) Objective
In this project, we'll build a Ruby on Rails application that implements only a portion of a Photo Sharing site, such as the comments section, using data from an SQlite database.

## Introduction
A photosite application is built using Ruby on Rails (RoR) and a SQLite database in this project. There are two UI pages in the submission.

1.The first page contains a USER's first and last name URI: user/index
2.Photo of the users and the comments, time of the comment, and name for the person who made the comment URI : photo/index/:id Initially, the user lands on the first page which has the names of all users which are fetched from the database. Each name is a hyperlink that redirects to the 2nd page.
## [2) Demonstration of Application working -successfully deployed via Docker](https://github.com/manishkakarla/websys/wiki/_new) 
## 2.1) Creating the Docker image
* Create a Dockerfile in your project repository and add the following set of code
![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(128).png)*
* ###  Also create Docker-compose.yml file and add the following set of code in it

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(142).png)

* Select t2.micro as instance type

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(86).png)



![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(129).png)

To launch the container the following command is used docker run manishkakarla/photosite:1.0

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(130).png)

Push the docker image to the registry using the following command docker push manishkakarla/photosite:1.0 
## 2.2) Creating EC2 instance

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(132).png)

* Login to an amazon AWS account
* Open EC2
* Create a new instance by clicking on “Launch instance”
![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(84).png)

* ###Select Ubuntu Server 20.04 LTS (HVM), SSD Volume Type – ami 03d315ad33b9d49c4 (64-bit x86) / ami-06866e21db8917d18 (64-bit Arm)

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(85).png)

* ###Select t2.micro as instance type


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(86).png)

* Next configure the instance, add storage, add tags(if needed, else leave them as default)
* Configure security group.

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(91).png)

* Create a new key and download it and launch the instance.


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(93).png)

* ###New instance is created

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(94).png)

* Open PuTTYGen and load the private key which is downloaded while creating an instance
* In putty under SSH -> Auth section add the private key for authentication

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(102).png)

* Login to PuTTY session using public IPv4 address(this will be available in amazon E2C console


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(103).png)


### 2.3) Installing Docker on EC2 Instance 
* Install docker in the instance - “sudo snap install docker”
* Then login to docker – “sudo docker login”
* Pull the image into EC2 instance – “sudo docker pull ramyaanupoju/photosite651:1.0”
* Finally run following command **“sudo docker run -p 3000:3000 –t ramyaanupoju/photosite651:1.0” ** The application will run Now.

### 2.4) UI Pages

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(143).png)

Image 1: User names are displayed

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(139).png)
Image 2: Photos of justin bieber and the comments for the photos are displayed

### 3) Discussion on anything that is not working

Application is running as per the requirement.

## 4) Youtube Video 
* [Photosite application in ruby on rails](https://youtu.be/QhMBJl3vPnc)

* [Docker build and run in photosite](https://youtu.be/w7lJGheirlg)
* [Creation of EC2 instance and deploying the Photosite ](https://youtu.be/R1WvWHawpTM)

## [5. What happens when an instance stops running? What shall I do?](https://github.com/manishkakarla/websys/wiki/Home/_edit)
While running if an instance stops, the user will lose the working environment and all the data in that and the user needs to re-do the setup. To avoid this loss we can create an AMI on our own Follow the following steps to create AMI

Select your instance and click on Actions -> Image and templates -> create image


You can see the images you have created under Images -> AMIs

IT may take few minutes to create an image

Once the image is available click on Launch



After launching an image create an instance as explained in step 2.2. Later, if you try to login, you can run the docker container for your application without setting it up again.

### 5. What happens when an instance stops running? What shall I do?

While running if an instance stops, the user will lose the working environment and all the data in that and the user needs to re-do the setup. To avoid this loss we can create an AMI on our own Follow the following steps to create AMI

Select your instance and click on Actions -> Image and templates -> create image

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(144).png)

Then create an image

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(145).png)
* You can see the images you have created under Images -> AMIs

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(146).png)

IT may take few minutes to create an image
* Once the image is available click on Launch


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(147).png)

* After launching an image create an instance as explained in step 2.2. Later, if you try to login, you can run the docker container for your application without setting it up again.

## 6. What happens when you reboot an instance? What can be done?

When an instance is rebooted, The IP address changes. Thereafter application can be accessed using the new IPv4. The way to access the web app without changing the IP address is to Use Elastic IP Allocating and Associating Elastic IP

* Navigate to Network & Security -> Elastic IP
* Then select the IP you have created and click on Actions -> Associate Elastic IP address

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(148).png)

* Select the instance for which you want to associate elastic IP and give its Private IP address.
* And then click on Associate


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(149).png)

Now we can access the app with the Elastic IP Address.




