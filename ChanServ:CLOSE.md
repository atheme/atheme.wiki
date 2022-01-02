## ChanServ CLOSE  
CLOSE prevents a channel from being used. Anyone who enters is immediately kickbanned. The channel cannot be dropped and foundership cannot be transferred. _This command is available to Services Operators with the **chan:admin** privilege._

Enabling CLOSE will immediately kick all users from the channel.    

Use CLOSE OFF to reopen a channel.    

_While closed, channels will still expire._    

Syntax: ``CLOSE <#channel> ON|OFF [reason]``    

**Examples:**  
``/msg ChanServ CLOSE #lamers ON spamming``   
``/msg ChanServ CLOSE #spiderslair OFF``  
