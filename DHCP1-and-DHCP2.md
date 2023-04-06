IP address: 172.16.1.10 (DHCP1) Hostname DHCP1
IP address: 172.16.1.11 (DHCP2) Hostname DHCP2

Setting up DHCP 1 and 2

To start with the network configuation type in nmtui into the command prompt and click on edit a connection

![image](https://user-images.githubusercontent.com/113813026/229535203-032859d8-6524-4092-b5b9-aea134c11814.png)

Go to you network and click edit

![image](https://user-images.githubusercontent.com/113813026/229537770-a8de86c2-31b6-415d-b11d-90383e6791f2.png)


Here is the network configurations for DHCP 1, Click Ok

To Set hostname go to Set Hostname and type in dhcp1

Once the network is configured go into mgmt01 and make a DNS record for dhcp1

Creating a new user on dhcp1 

run the command sudo useradd team1
sudo passwd team1 (password = Ch@mpl@in22 )
usermod -aG wheel team1

Installing the DHCP service on DHCP 1 and 2

start by running the command sudo yum install -y dhcp

![image](https://user-images.githubusercontent.com/113813026/230481778-86214151-442c-4a8b-b38b-e117a993dbc7.png)

Configuring DHCP 



