Crypto is much more useful for asserting authenticity than it is for protecting confidentiality: _Discuss_.

Arguably, crypto is:
*  beneficial when used for authentication and
*  harmful when used for secrecy.

Secrecy is ultimately about deceit. It is sometimes desirable, but it keeps knowledge away from some people and in the hands of others. Nevertheless, if anyone is to have the power to keep secrets it is we the people. **We**, as individuals, have the right to know about everything that **it**, the government, corporations, authority, is doing on our behalf or with our money; and **it** has _no right_ to know about anything that **we** lawfully do in private. But we all have the right to be assured that the person who says something is the person she claims to be. Signatures build trust and inclusivity; secrecy perpetuates deception and exclusivity. 

The benefit of the authenticity that crypto brings outweighs any harm that the associated secrecy might entail, and the boring fact is that you can't have one without the other. This is an uncomfortable truth that few politicians seem to understand.

To sign anything digital, you need a Key. Turn whatever you want signed into a byte array and sign it with a Key. That generates a separate Signature object.  
Locks are used to verify Signatures. If a Signature is verified by a Lock, you can be pretty certain that it was signed with the corresponding Key. 
The Signature object has an overridden  "toString()" method that returns a Base64 representation of it, and a Signature(String) constructor that does the reverse.
Signature is an extension of the abstract BaseSignature class, as is Certificate. The difference between a Signature and a Certificate is that a Certificate is the result of signing a Lock.  