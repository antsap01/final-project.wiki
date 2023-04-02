MGMT01 configuration: 

Hostname: mgmt01 

Go into sconfig on cmd and change the network settings, hostname, and join it to the domain 

![image](https://user-images.githubusercontent.com/113813026/229326562-a62faea6-3ded-4a5a-a584-3a05a69480d9.png)


Once this is done go to manage and click add server 

![image](https://user-images.githubusercontent.com/113813026/229326566-95c9ee3a-971d-4672-bea0-89cfcd1423f7.png)


Once here you'll see this as an option Add dc01 

Once added you should see ADDS

![image](https://user-images.githubusercontent.com/113813026/229326569-62f0c7d5-343a-4d3f-96da-0655aa13d738.png)

This adds the forest that was created on DCO1 onto mgmt

Now we have to add this server role to mgmt 

![image](https://user-images.githubusercontent.com/113813026/229326574-55325a25-7a8d-4551-b2e7-01cd13e70b4e.png)


Then go into features and install 

![image](https://user-images.githubusercontent.com/113813026/229326576-bfd5e8a8-e51b-4d0e-9a07-99333cc8063d.png)


Once these are installed promote mgmt to a domain user

Restart mgmt and then access user and computer so we can create our local account and our named admin account 



![image](https://user-images.githubusercontent.com/113813026/229326577-31c6ce3b-36d4-4a3f-9b34-878a5387a3a6.png)


Password: Champlain@dmin123
![image](https://user-images.githubusercontent.com/113813026/229326589-09da6b2a-e096-4791-a4dc-d2b0f0980aed.png)

 (renamed it to add the (adm) to distinguish the two accounts. 

Adding the user to domain admin group 

Go to add to a group 

![image](https://user-images.githubusercontent.com/113813026/229326596-b84a535f-8fad-4a3a-af84-0e15e705a02a.png)

Add to group Domain Admins 

![image](https://user-images.githubusercontent.com/113813026/229326603-33c6be8e-d343-44bf-a53e-537ac6dbbd30.png)
![image](https://user-images.githubusercontent.com/113813026/229326607-00bde7b8-46aa-4976-b465-c040b7917af4.png)


Follow the steps to create a user for the local account

Password for local: Ch@mplain123
![image](https://user-images.githubusercontent.com/113813026/229326612-9fc6eb65-c05b-4de5-bfef-d3cebf499acb.png)

Log into your new named admin account 

![image](https://user-images.githubusercontent.com/113813026/229326614-afb4e5c9-d7cf-411d-bc60-79e8d9731046.png)

Configuring DNS

Got to DNS and right click on DC01 and go to dns manager 

![image](https://user-images.githubusercontent.com/113813026/229326622-69225233-f157-411a-b990-b8fbf8c34dc4.png)


Once here we can create the DNS records for our servers 

Go into student.local and click on new host (A or AAAA) 

Here we can add our server dns and associated IP addresses 

![image](https://user-images.githubusercontent.com/113813026/229326628-2bfb3e20-e303-4a31-9906-bd6c3bf524a7.png)


This will be the end result 

Now for our ptr records 

Right click on Reverse look up zone and click new zone

![image](https://user-images.githubusercontent.com/113813026/229326637-508bbb55-fd9c-4782-aa5e-4103f43a57ba.png)


Here we can create our reverse lookup zone which will be 172.16.1

Once your zone is complete go back and update your Forward records so they have an associated ptr record 
