Address: 172.16.1.5 
Hostname: docker 

**setting up a new user on docker:**
run these commands 

_useradd team1_

_passwd team1_ password = ch@mpl@1n!Docker

_usermod -aG wheel team1_

**Installing docker and docker compose**


**Installing joomla**

to start the installation run these 3 commands 

![image](https://user-images.githubusercontent.com/113813026/235028850-93bc8588-ad29-4da4-b990-b9f483528d72.png)

Next we have to create a volume for our database with the command _docker volume create mysql-data_

after this is done we have to deploy the database with this long command 

![image](https://user-images.githubusercontent.com/113813026/235029526-b204487e-0bf0-4543-a075-93ee9532d4d7.png)

next we have to create a  volume for joomla by running _docker volume create joomla-data_


once this is done run this command 

![image](https://user-images.githubusercontent.com/113813026/235031209-110423a1-bef9-4c0b-9778-8b0686a37916.png)

allow port 8005 into the firewall with ufw allow 8005

once this is done go to a browser and type in http:172.16.1.5:8005 and you should bring to a page that prompts you to create a setup site name which will be _sys265 final_ 

after this click Setup Login data and you are brought to a page that looks like this 

![image](https://user-images.githubusercontent.com/113813026/235031451-db5b0b99-20e5-4256-919c-32fc2b65a7d7.png)

password = ch@mpl@1n!joomla

