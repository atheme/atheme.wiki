## ChanServ SET PREFIX
PREFIX allows you to customize the channel fantasy trigger for your channel. This is particularly useful if you have channel bots that conflict with ChanServ's default fantasy prefix. Providing no prefix argument (or DEFAULT) resets the channel fantasy prefix to the network default prefix.    

Syntax: ``SET <#channel> PREFIX [prefix]``  

**Examples:**  
``/msg ChanServ SET #foo PREFIX``  
``/msg ChanServ SET #foo PREFIX '``  
``/msg ChanServ SET #c PREFIX %``  
``/msg ChanServ SET #c PREFIX default``  