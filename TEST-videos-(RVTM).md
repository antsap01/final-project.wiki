|Requirement|Description|Test|
|-----------|-----------|----|
|1|Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [1](https://drive.google.com/file/d/1Pm8EsRACNIgtrrXAWGbPIPlWOG6u44xV/view?usp=share_link) [2](https://drive.google.com/file/d/1K4aZGRptCzSAhJwFf4UK3h5G4MoFR_aV/view?usp=share_link) |
|1.1|Connectivity testing for milestone 1. WK1, WK2 and mgmt1 should be able to access the internet via Fw1. All boxes should be able to ping each other via DNS| |
|2|DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.| [1](https://drive.google.com/file/d/19HyVK7l8uOpYT0Ra25Ho7-lLTVhQNe9N/view?usp=share_link) |
|3|MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.| [1](https://drive.google.com/file/d/1GVrpOlJsABGMmUC6lz6oyCnBzOKPMYIU/view?usp=share_link) |
|4|Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [1](https://drive.google.com/file/d/19HyVK7l8uOpYT0Ra25Ho7-lLTVhQNe9N/view?usp=share_link) |
|5|MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.| [1](https://drive.google.com/file/d/12r7FuVVovBx9jO0fAl5lefSDJ8A3eZq6/view?usp=share_link) [2](https://watch.screencastify.com/v/Fvr16Rj1EHd43csBk0MZ)|
|6|Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements). | [1](https://drive.google.com/file/d/1pFrNkswDOkaSZlfS5N6lL5s89eZzWute/view) |
|7|Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!) | |
|8|Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another. | |
|9|Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1. | |
|10| Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share. | [1](https://drive.google.com/file/d/1EK8s8kgW-WugF2IzXl9UaW-TaLqupaTr/view) |
|11|Use Ansible to install an apt-package.| [1](https://drive.google.com/file/d/1LKJOv_PUNP7O2vJCMiRC3VqF87cMIE58/view) |
|12|Use Ansible to install a yum package. | [1](https://watch.screencastify.com/v/Fvr16Rj1EHd43csBk0MZ) |
|13|Use Ansible to add a new Linux local user can be an SSH user or one with a password.|  [1](https://drive.google.com/file/d/1d5lvs1AiJyZ_Yl8B2EMDsUEzc1Thg9lq/view) |
|14|se Ansible to add a new Windows domain user. | |


