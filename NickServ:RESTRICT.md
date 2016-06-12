## NickServ RESTRICT

RESTRICT allows operators to restrict what an account can and can not do. It will currently block a user from grouping nicks, registering a channel, requesting a vhost or taking an OFFERed vhost.    

_This is particularly useful if a user starts abusing these commands._    

Syntax: ``RESTRICT <nickname> ON|OFF <reason>``  

**Examples:**  
``/msg NickServ RESTRICT game_boy ON Abusing vhost requests``  
``/msg NickServ RESTRICT somenick OFF``  