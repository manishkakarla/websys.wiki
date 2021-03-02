## [5. What happens when an instance stops running? What shall I do?](https://github.com/manishkakarla/websys/wiki/Home/_edit)
While running if an instance stops, the user will lose the working environment and all the data in that and the user needs to re-do the setup. To avoid this loss we can create an AMI on our own Follow the following steps to create AMI

* Select your instance and click on Actions -> Image and templates -> create image



![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(144).png)

Then create an image

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(145).png)
* You can see the images you have created under Images -> AMIs

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(146).png)

IT may take few minutes to create an image
* Once the image is available click on Launch


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(147).png)

* After launching an image create an instance as explained in step 2.2. Later, if you try to login, you can run the docker container for your application without setting it up again.