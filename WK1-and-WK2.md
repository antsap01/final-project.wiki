Setup of wk1

Wk1: 172.16.1.102 /24
Default gateway = 172.16.1.2 
DNS before configuration = 8.8.8.8 after change it to 172.16.1.12 (dc01 address) 

![image](https://user-images.githubusercontent.com/113813026/229326140-37a4a3f8-33b9-4053-8569-a70e98b5b3f3.png)


Once this is set go to google chrome and type in [http://172.16.1.](http://172.16.1.14/)2 to configure the firewall through the GUI 

Hostname is set to wk1 

![image](https://user-images.githubusercontent.com/113813026/229326255-8ff22fc4-6cb0-4213-b38b-11fe124b0967.png)


Creating users on wk1

Go to lusrmgr.msc

![image](https://user-images.githubusercontent.com/113813026/229326278-659fcc49-c300-4795-94ba-c7319322a89c.png)

Right click on users to create a new user 

![image](https://user-images.githubusercontent.com/113813026/229326292-b4609639-7663-47f6-a711-5dae74d344e3.png)


Password: Champlain@22Student 

Add user to the local administrator group 
Right click on your new user and go into properties and go to member of 

![image](https://user-images.githubusercontent.com/113813026/229326300-4bb44d88-768c-4f8f-abc7-d40f597b7048.png)

Log out of the default user and log into your newly created account 
Once this is done you can log into your newly created user

![image](https://user-images.githubusercontent.com/113813026/229326316-4e708a25-90b2-4cea-8a97-97802421acba.png)

Wk2 setup 

Follow the same steps as wk1

Wk2 IP address: 172.16.1.101 /24
Default gateway 172.16.1.2
DNS before configuration: 8.8.8.8 after change it to 172.16.1.12 (dc01 address) 

![image](https://user-images.githubusercontent.com/113813026/229326396-cca16ae3-36f7-46cb-9ba2-4db0ced0867f.png)

Hostname : wk2

![image](https://user-images.githubusercontent.com/113813026/229326401-25732e34-fee5-417c-adc5-6079bf9464a2.png)


New user: 

![image](https://user-images.githubusercontent.com/113813026/229326402-2c1bfa42-c24e-4b46-8cc5-633876560024.png)



Joining wk1 and wk2 to the domain (done after mgmt config)

Go into file manager and right click on this pc and go to properties 

![image](https://user-images.githubusercontent.com/113813026/229326342-8f9c9628-17ae-45d4-bf6c-35a2a88b6d67.png)

Click change settings and then click on change…

![image](https://user-images.githubusercontent.com/113813026/229326350-b1cd8c63-3e66-4f76-92a3-163fe3af0761.png)


Once you add the domain you want to join, click okay and a prompt will pop up asking you for credentials. Use your -adm account you made on management.

Restart your computer. 
