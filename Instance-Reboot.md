## 6. What happens when you reboot an instance? What can be done?

When an instance is rebooted, The IP address changes. Thereafter application can be accessed using the new IPv4. The way to access the web app without changing the IP address is to Use Elastic IP Allocating and Associating Elastic IP

* Navigate to Network & Security -> Elastic IP
* Then select the IP you have created and click on Actions -> Associate Elastic IP address

![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(148).png)

* Select the instance for which you want to associate elastic IP and give its Private IP address.
* And then click on Associate


![](https://awspicsmanish.s3.amazonaws.com/Screenshot+(149).png)

Now we can access the app with the Elastic IP Address.
