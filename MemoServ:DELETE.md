## MemoServ DELETE

DELETE allows you to delete memos from your inbox. You can delete all memos with the **ALL** parameter, all read memos with the **OLD** parameter, or specify a **memo number**.    

You can obtain a memo number by using the [[MemoServ:LIST]] command. _Once you delete a memo, the numbers of all subsequent memos will change._    

You can also [[MemoServ:SEND]], [[MemoServ:READ]], [[MemoServ:LIST]] and [[MemoServ:FORWARD]] memos.    

Syntax: ``DELETE ALL|OLD|<memo number>``    

**Examples:**  
``/msg MemoServ DELETE OLD``  
``/msg MemoServ DELETE 1``  