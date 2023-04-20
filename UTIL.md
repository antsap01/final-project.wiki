Use the “nmtui” command on the CentOS7 machine to configure hostname and networking, and add an admin user to the machine; see the “Redundant DHCP” section for help on this.

Joining to Domain
Install the following yum packages: realmd, oddjob, oddjob-mkhomedir, sssd, adcli, samba-common-tools. 

To join, use the command “realm join –user=[domain user account] [domain name]
As a example, the command “realm join –user=Administrator student.local” was used

To verify, use the command “realm list”. The output should look like the following: 

![image](https://user-images.githubusercontent.com/113813026/233453131-5a272951-49ef-405f-b235-3f86c187e31e.png)

adding a new user named deployer with sudo privilages

useradd deployer

passwd deployer 

usermod -aG wheel deployer 