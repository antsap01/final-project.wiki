IP address 172.16.1.200
Hostname: MGMT2

Configuring the network:

Go inside the /etc/netplan directory and edit the 00-installer-config.yaml file.

Create a configuration that looks like this:


![image](https://user-images.githubusercontent.com/113813026/231943163-81de98c8-094d-4d9a-be4a-78ba1658a2e5.png)


run netplan apply to set these settings and to check if these settings worked run ip addr

![image](https://user-images.githubusercontent.com/113813026/231943264-74efec84-ac7c-4a9c-b896-bab9d63ed62a.png)

setting up a hostname on mgmt2:

run hostnamectl set-hostname mgmt02. If successful hostname should show this as your output:

![image](https://user-images.githubusercontent.com/113813026/231943624-e3ebec4e-8e42-4e71-8fc1-9f726df279dc.png)


creating a new suer on mgmt02:

As for creating a new sudo user it is the following commands

Useradd team1

Passwd team1 

Usermod -aG sudo team1



