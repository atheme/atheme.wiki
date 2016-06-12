## OperServ CLEARCHAN

CLEARCHAN allows operators to clear a channel in one of three ways: _KICK_, which kicks all users from the channel, _KILL_, which kills all users in the channel off the network, or _AKILL_, which sets a one week network ban against the hosts of all users in the channel.    

This command should not be used lightly.    

Syntax: ``CLEARCHAN KICK|KILL|AKILL <#channel> <reason>``  

**Example:**  
``/msg OperServ CLEARCHAN KICK #warez warez is bad, mk?``  
``/msg OperServ CLEARCHAN AKILL #warez you were warned!``  