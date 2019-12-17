In crypto, big numbers are the order of the day.

Java itself has different types of integer: 8-bit **byte**, 16-bit **short**, 32-bit **int** and 64-bit **long**. For more precision, there is the java.math class BigInteger.

Minigma has two further number types of number: **Fingerprint** and **BigBinary**. Both classes have some convenience methods for easy String representation: BigBinary as a Base64 String, and Fingerprint as a series of dictionary words.

A Fingerprint is a 160-bit number.

A BigBinary can be any length. 

Locks and Keys are best identified by their Fingerprints, but can also be identified by a keyID, which is a **long** (a 64-bit number). The keyID is the 8 most significant bytes of the 20-byte Fingerprint. There is a substantially greater risk of a collision using **long** keyIDs, and it also opens up the theoretical possibility of a series of hard but conceivable attacks on the integrity of the system. However, **long** keyIDs are the PGP standard. Earlier versions used 4-byte keyIDs, but this practice is deprecated. 