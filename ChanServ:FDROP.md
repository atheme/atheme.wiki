## ChanServ FDROP
FDROP allows dropping any registered channel, provided it is not set held (see help on [[ChanServ:HOLD]]).  _This command is available to Services Operators with the **chan:admin** privilege._    

Once you FDROP a channel all of the data associated with it (access lists, etc) are removed and cannot be restored.    

Syntax: ``FDROP <#channel>``  

**Examples:**  
``/msg ChanServ FDROP #foo``  