## ChanServ CLEAR    

### CLEAR BANS  
Clear bans will remove all bans found in a specific channel. If your ircd supports other lists associated with a channel (e.g. ban exceptions), you can clear these by specifying the mode letters. Specify an asterisk to clear all lists.    

Syntax: ``CLEAR <#channel> BANS [types]``  

**Examples:**  
``/msg ChanServ CLEAR #support BANS``    

Clears #support ban list.    

``/msg ChanServ CLEAR #support BANS eI``    

Removes all ban and invite exceptions on #support (if your ircd supports them).    

``/msg ChanServ CLEAR #support BANS *``    

Clears all lists of #support.    

``/msg ChanServ CLEAR #support BANS +``    

Shows the possible letters.    

### CLEAR FLAGS  
CLEAR FLAGS will kick remove all flags from all users (or groups) with channel access on the channel specified except for users who are channel founders.    

This command can only be used by channel founders.    

Syntax: ``CLEAR <#channel> FLAGS``  

**Examples:**  
``/msg ChanServ CLEAR #atheme FLAGS``    

### CLEAR USERS  
Clear users will kick all users out of the channel, except you. The channel will be cycled (recreated) if you are not on it.    

If a reason is specified, it will be included in the kick message.    

Syntax: ``CLEAR <#channel> USERS [reason]``  

**Examples:**  
``/msg ChanServ CLEAR #ChatZone USERS``    

### 