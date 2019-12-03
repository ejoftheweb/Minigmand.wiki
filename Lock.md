Lock is the Minigma word for a PGP Public Key.  

Every Lock has a corresponding Key which unlocks any stuff that has been locked with its Lock. The Key is kept private, the Lock is kept public. 

Give every one of your users a Lock and implement a getLock() method in objects that represent them. 

Once you have Lock object, you can call its lock() method (which can take a String or a BigBinary argument, but returns a BigBinary). So you will have code that looks like:

`String cleartext;`

`Lock lock = user.getLock();`

`String ciphertext = lock.lock(cleartext).toString();`

