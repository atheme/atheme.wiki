## ChanFix CHANFIX

Causes ChanFix to manually start a CHANFIX on given channel.    

**Channels without ops:** If any high-scoring former ops are on the channel, ChanFix will join and op them.  
**Possibly taken over channels:** If no high-scoring ops are on the channel, ChanFix will join and remove restrictive modes _(allowing them to rejoin)_ so they can be opped.

**Examples:**  
``/msg ChanFix CHANFIX #eggdrops``  
``/msg ChanFix CHANFIX #funfactory``