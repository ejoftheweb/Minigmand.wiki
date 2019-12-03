Crypto is much more useful for asserting authenticity than it is for protecting confidentiality: Discuss.

Arguably, crypto is:
*  beneficial when used for authentication and
*  harmful when used for secrecy.
 The benefit of authenticity outweighs the harm of secrecy. The closest most people come to crypto is the secure link between browser and server. PGP and Minigmand are about proving the authenticity of individuals.
To sign anything digital, you need a Key. Turn whatever you want signed into a byte array and sign it with a key. That generates a separate Signature object.  
Locks are used to verify Signatures. If a Signature is verified by a Lock, you can be pretty certain that it was signed with the corresponding Key. 