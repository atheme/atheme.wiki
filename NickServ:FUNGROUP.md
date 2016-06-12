## NickServ FUNGROUP

FUNGROUP forcefully unregisters the given nickname from the account it is registered to.  _This command is available to Services Operators with the **user:admin** privilege._    

If you are ungrouping an account name, you need to specify a new name for the account. This must be another nick registered to it. You cannot ungroup account names.    

Syntax: ``FUNGROUP <nickname>``  
Syntax: ``FUNGROUP <account> <newname>``  

**Examples:**  
``/msg NickServ FUNGROUP SomeNick``  
``/msg NickServ FUNGROUP SomeName SomeNick``  