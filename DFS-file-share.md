Set a static ip address, hostname, and join the computers dfs1, dfs2 to the domain (see MGMT01 Configuration for help).

Add the computers to Server Manager and install the the following roles:
Remote Server Admin Tools - DFS Management Tools on mgmt01
DFS Namespace on mgmt01
File Server role on dfs1 and dfs2
DFS Replication on mgmt01, dfs1, and dfs2

Open DFS Management on mgmt01; your screen should look like this (ignore the DC servers shown) 

![image](https://user-images.githubusercontent.com/113813026/232873483-ca66dee4-ae46-4ca8-a0ba-fa1491399305.png)

Create a new namespace; select mgmt01 as the computer, DFSShare as the name (can be customized) and open settings to change the access permissions to Admin full access and all others read and write permissions. 


