IP address 172.16.1.200
Hostname: MGMT2

Configuring the network:

Go inside the /etc/netplan directory and edit the 00-installer-config.yaml file.

Create a configuration that looks like this

![image](https://user-images.githubusercontent.com/113813026/232259310-1ed6f73f-2f88-47f3-b1bf-fbbc32b8a473.png)



run netplan apply to set these settings and to check if these settings worked run ip addr

![image](https://user-images.githubusercontent.com/113813026/231943264-74efec84-ac7c-4a9c-b896-bab9d63ed62a.png)

setting up a hostname on mgmt2:

run hostnamectl set-hostname mgmt02. If successful hostname should show this as your output:

![image](https://user-images.githubusercontent.com/113813026/231943624-e3ebec4e-8e42-4e71-8fc1-9f726df279dc.png)


creating a new user on mgmt02:

As for creating a new sudo user it is the following commands

Useradd team1

Passwd team1 

Usermod -aG sudo team1

Creating a user for deployer

useradd deployer 

passwd deployer 

usermod -aG sudo deployer

Creating the rsa key pair:

run the command ssh-key -t rsa -C "final"

enter a passphrase: champlainkey

once that is done you should see an output that looks like this: 

![image](https://user-images.githubusercontent.com/113813026/232510655-7b641da1-fdfd-4f24-92ec-4d8d5e8f6faf.png)

once these are created go to your /home/deployer/.ssh directory and you should see these two files 

![image](https://user-images.githubusercontent.com/113813026/232511379-07383e22-77bf-4a66-83ca-c883eecac4ef.png)

copy the id_rsa.pub file over to the util box:

run the command: ssh-copy-id -i /home/deployer/.ssh/id_rsa.pub deployer@172.16.1.15

if this worked you should now see an authorized_keys file in your .ssh/ directory that is located on your util box 

this file should contain the id_rsa.pub key you created on mgmt2

![image](https://user-images.githubusercontent.com/113813026/232517400-2031e98c-ace5-4a36-ad54-db0f612470f4.png)

once the ssh keys are created run these commands (screenshot below)

![image](https://user-images.githubusercontent.com/113813026/232660209-634aeb57-078d-4bce-ac75-33e093968c1c.png)

this opens up the ssh connection for 14400 seconds so you don't need to enter the passphrase for logging in

downloading ansible on mgmt2: 

run the command 

sudo apt install ansible sshpass python3-paramiko

once this is installed go to the /etc/ansible/hosts file and add the following to the bottom of the config file

![image](https://user-images.githubusercontent.com/113813026/232660745-9d32fd68-906d-4c52-91fd-d5c5634be061.png)

once this is done save the file and then go to /etc/ansible/ansible.cfg

![image](https://user-images.githubusercontent.com/113813026/232661118-a16ad805-a8ee-41e9-bef1-e81326d35adf.png)

make sure this part of the config file is uncommented. 

Once this is done you should be able to run ansible linux -m ping which will ping all the hosts in the hosts config file

(note, inorder to ping the windows boxes you will have to make sure OpenSSH is installed on configured on mgmt1 and the other windows boxes). 

Inorder to eliminate the password login create a rsa key chain just like you did on mgmt2

move your public key to mgmt2 with WinSCP (will have to install over the internet)


![image](https://user-images.githubusercontent.com/113813026/232673334-bdb23891-c052-4012-bbae-45b1739c5074.png)






