
***
After having run the Server.jar file on the designated Server machine, the next step consists in running the Client.jar file on all the machines that are going to act as Clients.

Once launched, the following big window will appear:
![client-side disconnected](http://i.imgur.com/SWo5Nke.png)

Here, you need to insert the username associated to your Client(which must be unique among the Clients connected to the same Server) and the IP Address of the Server machine. 
If the values inserted are correct, you should now be able to see the following two windows:

![client-side connected](http://i.imgur.com/iw3ggYJ.png)

The new window on the right is the Chat window. Upon establishing a connection, every Client is put in the Global Chat, which enables all its participants to send "broadcast" messages to all the Clients currently connected to this Server - even those who are not in the Global Chat. 

As you've probably noticed already, the window on the left changed a bit. I will list all the new buttons that appeared, along with their functionality:

**Disconnect:** closes the current Client connection to the Server. If the Client was modifying a file and accidently presses this button, all changes since the last save will be lost - UNLESS there were other Clients bonded to that file.

**Open and Bind:** used to choose the file to open and to establish a bond with. Once you select the file to bind your Client to, you will join the dedicated Chat Channel for that file. Also, a new button will appear: Close and Unbind.

**Hide Chat:** it simply minimizes the Chat window to the task bar.

**Push:** it is used to save the current file. If you are already bonded to a file, it will overwrite the file; on the other hand, if you are not bond to anything, you will be prompted to insert a name to save the file as, and you will create a bond with that file. SynCod does not modify the extension of any file, hence you are advised to specify the extension upon saving new files.

**Download Current File:** used to download the currently opened file to your machine. Upon pressing this button, a new window will appear, which enables you to choose the path to save the file to, along with the name you want to save the file as.

**Close and Unbind:** used to close YOUR session with the currently opened file. By doing so, YOUR bond will be voided, and you will be shown an empty text field. You will also be put back to the Global Chat.
Do note that this will not affect the other Clients (if any) currently bond to the file in any way.
 
Anyway, once connected, you can choose to either create a new file (remember that your collaborators will not be able to work on that file unless you save it first) or open an already saved file.

This is what you will see once you establish a bond with a file (the name of the file you are bonded to is shown in both the middle of the Text window and at the top of the Chat window):

![client side - bonded](http://i.imgur.com/p89gK4g.png)

We strongly advise all users to make use of our "Language" function, which includes a wide variety of programming languages which will hopefully improve your coding experience by highlighting your code properly. You can activate it by clicking on the "Language" menu at the top left of the window and choosing your preferred language:

![client-side setlanguage](http://i.imgur.com/ATqxQYM.png)

...the result will be something like this:

![client-side language](http://i.imgur.com/XQY84Q3.png)

On the left of the "Language" menu you can find the "Search" menu, which includes some useful functions to help you in your coding, such as:

1) a **Find** function, to help you find user-given occurrences in the file;

2) a **Replace** function, similar to the one above, but it will also replace a given occurrence with the given replacement string;

3) a **Go To Line function**, to simply jump to a given line in the code.

This is an example of the Find function:


![client-side find](http://i.imgur.com/pswQqCd.png)

If another user opens (and, thus, binds to) the same file you are working on, you will be notified of it in the Chat window.

This is the perfect opportunity to talk about our Synchronization mechanism: once a user starts typing text in the file, ALL the other users will be prevented from editing the text. They will be given the opportunity to make changes to the code once the "typer" has stopped typing for at least 3 seconds. This is done to prevent messy situations from occurring, and this is the main feature of our software: by ensuring that only a single user can type at a given moment will, hopefully, improve the effectiveness and accuracy of the code, since all the other developers will be "forced" to read the changes made by the writer. 

![client-side chatworking](http://i.imgur.com/hPOgysr.png)

In any case, once you are done with a particular file, you can press the "Close and Unbind" button to be brought back to the Global Chat. As you can see from the image below, when you are in the Global Chat your new sent messages will be delivered to all the users currently connected to your Server, although will not be able to reply to you directly.

![client-side end](http://i.imgur.com/I6Ot7Ty.png)

This concludes our overview of SynCod. We will try to keep this Wiki as up to date as possible.