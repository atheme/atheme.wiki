## HostServ VHOST

VHOST allows operators to set a virtual host _(also known as a spoof or cloak)_ on an account. This vhost will be set on the user immediately and each time they identify to their account. **If no vhost is specified, it will clear all existing vhosts on the account.**    

Syntax: ``VHOST <nickname> [<vhost>]``    

**Examples:**  
``/msg HostServ VHOST spb may.explode.on.impact``  
``/msg HostServ VHOST nenolod``