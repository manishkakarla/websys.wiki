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
