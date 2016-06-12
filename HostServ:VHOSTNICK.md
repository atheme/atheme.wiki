## HostServ VHOSTNICK

VHOSTNICK allows operators to set a virtual host _(also known as a spoof or cloak)_ on a nick. This vhost will be set on the user immediately and each time they identify when using said nick. **If no vhost is specified, revert to the account's vhost.**    

Syntax: ``VHOSTNICK <nickname> [<vhost>]``    

**Examples:**  
``/msg HostServ VHOSTNICK spb may.explode.on.impact``  
``/msg HostServ VHOSTNICK nenolod``