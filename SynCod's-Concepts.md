SynCod uses a Client-Server model: every Client machine needs to connect to the designated Server machine in order for the program to work. 
You can have multiple Servers running on the same LAN, but every Client instance can connect only to a single Server. 

![Client-Server](http://i.imgur.com/eoytGTL.png)

It is important to note that you can NOT have multiple Servers instances running on the same machine, as the second instance would create a conflict with the first one, since the port (1099) they use to communicate is the same and this is not allowed by Java. On the other hand, it IS possible to run multiple Client Instances on the same machine, which can be connected either to the same or to different Servers.


When a Client connects to a Server, it will be put on the "Global" chat channel , that is, a channel whose messages can be read by any Client connected to that particular Server.

The role of the Server is to both receive and send information to the many Clients connected to it. For the sake of the program, however, its most important feature is to choose the **Root File Directory** (RFD) that will be used by the Clients to fetch and store the files that they edit or create: every Client connected to a Server will be able to fetch files from (and create files in) the very same RFD, which is chosen by the Server. 


![RFD](http://i.imgur.com/0yh1dy3.png)

Each Client instance can only open - and, hence, work on - one File at a time. If you want to work on different files simultaneously, you can easily do so by running multiple Client instances and having them all connect to the same Server (or to different Servers). 


When a Client opens a File, it creates a **Bond**. A Bond is, to put it simply, a _pair_ (Client, File) that is temporarily stored on the Server to keep track of the Clients' activities. Clients "bonded" to the same File can communicate with each other in a dedicated chat channel. They will still be able to read the messages pertaining to the Global Chat, but their messages will not be shown to anyone who is not bonded to that file.


Lastly, do keep in mind that SynCod currently only works in a Local Area Network (LAN) environment. As such, devices belonging to different Area Networks cannot make use of SynCod services.
