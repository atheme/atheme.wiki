## HostServ OFFER

OFFER allows you to offer a list of vhosts to the users of your network that they can accept at will without needing an oper to set the vhost. The string $account in the offered vhost will be replaced by a users' account name when they [[HostServ:TAKE]] it.    

If the !group parameter is provided, only users with the +v flag in that group will be able to see it in [[HostServ:OFFERLIST]] and [[HostServ:TAKE]] it.    

Syntax: ``OFFER [!group] <vhost>``    

**Examples:**  
``/msg HostServ OFFER may.explode.on.impact``  
``/msg HostServ OFFER mynetwork.users.$account``  
``/msg HostServ OFFER !Atheme-devs $account.developers.Atheme``