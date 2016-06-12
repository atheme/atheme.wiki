## InfoServ POST

POST allows you to post one-time messages to all users _(that will be sent when you run the command)_ or messages that all users will see upon connect or messages only opers will see when they oper-up.    

Underscores ("_") in the subject will be replaced by spaces.    

**IMPORTANCE:**  
_Importance defines the type of message that will be sent._    


**0** - Only display to opers upon oper-up.  
**1** - Only display to users upon connect.  
**2** - Send a notice to all users now.  
**3** - Display message to all users upon connect AND send a notice to all users now.  
**4** - Send a privmsg/query to all users now. _(It is important to note that this may annoy users and should only be used when absolutely necessary.)_    

Syntax: ``POST <importance> <subject> <message>``    

**Example:**  
``/msg InfoServ POST 2 Info1 Some important information for users.``  
``/msg InfoServ POST 1 Multi_Word_Subject Some more information.``