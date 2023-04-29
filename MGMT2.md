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

once this is installed make a ansible directory in your /home/deployer directory and a roles directory in the ansible directory 

![image](https://user-images.githubusercontent.com/113813026/233227501-6a3c3b31-5352-4937-97a1-55eab3839383.png)

after these are created go into the ansible.cfg file in the /etc/ansible directory and make this change to the file (screen shot below)

![image](https://user-images.githubusercontent.com/113813026/232661118-a16ad805-a8ee-41e9-bef1-e81326d35adf.png)

make sure this part of the config file is uncommented. 

Once this is done make a inventory.txt file in your /home/deployer/ansible directory and make it look like this 

![image](https://user-images.githubusercontent.com/113813026/233228004-278ababc-6b7f-443c-9add-10b9d666ac7e.png)

run ansible linux -i inventory.txt -m ping 

![image](https://user-images.githubusercontent.com/113813026/233228115-9ca98613-4347-4a26-83a9-a60e795f2e86.png)


(note, inorder to ping the windows boxes you will have to make sure OpenSSH is installed on configured on mgmt1 and the other windows boxes). 

to do this run these commands on all windows boxes via powershell (except workstations and the firewall)

Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0

Start-Service sshd

Set-Service -Name sshd -StartupType 'Automatic'

Set the default shell to powershell with these commands

Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true

New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force

once these commands are run on all your windows boxes (MGMT1, DCO1 & DC03, DFS01 & DFS02) run this command 

![image](https://user-images.githubusercontent.com/113813026/233228645-88d68568-7cee-4da4-a6b1-12f26d30ecd5.png)

**Installing a YUM package (nginx) with ansible playbook onto util**

To start this we want to install the nginx package that ansible will then install onto util later. Do this by running _ansible-galaxy install geerlingguy.nginx -p roles/_

Once this is done go into the roles directory and create a nginx.yml file and create the following in the file 

![image](https://user-images.githubusercontent.com/113813026/235224356-c66fb57d-9b33-4dac-ae22-66095fd68978.png)

after this is created run the command _ansible-playbook -i inventory.txt roles/nginx.yml_. output should look like this: 

![image](https://user-images.githubusercontent.com/113813026/235225479-11362396-94de-4414-873f-c67d5d73380f.png)

to check if this was properly installed go to util and run systemctl status nginx and you should see this 

![image](https://user-images.githubusercontent.com/113813026/235244963-04fae5bd-1523-44a8-abf1-df9c4af55422.png)

**installing an apt package with ansible-playbook onto mgmt2**

to do this we have to get the apache package first and we do this by running the command _ansible-galaxy install geerlingguy.apache -p roles/_

once this package is install create a yaml file called 

**creating a new user on util** 

go into the role directory and create a file called new-user.yml and put the following into the file apache-install.yml and add the following:


![image](https://user-images.githubusercontent.com/113813026/235272776-4b87a9b4-9e9c-4045-8bcf-b306541dc57d.png)

next run _sudo ansible-playbook roles/apache-install.yml_

if this worked you should be able to run _systemctl status apache2_ and your output will look like this:

![image](https://user-images.githubusercontent.com/113813026/235272873-8646f0da-3d51-4210-b65a-b8820af71ead.png)

![image](https://user-images.githubusercontent.com/113813026/235267394-87c9deda-2318-4e8d-bfdf-bbbf02c402ad.png)

next run the command _ansible-playbook -i inventory.txt roles/new-user.yml_

once this is ran you can check by logging into the user via util

![image](https://user-images.githubusercontent.com/113813026/235267562-1c77307a-77a7-477a-a922-da568c3c3f5b.png)






