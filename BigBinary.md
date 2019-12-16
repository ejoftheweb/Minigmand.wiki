`uk.co.platosys.minigma.BigBinary` is a class that wraps a byte array in an object.

Crypto is all about big numbers. Some of them are really massive - for example a 4096-bit asymmetric key.  Mostly  we are using shorter numbers such as 256-bit AES symmetric keys  or SHA digests. 

Inside PGP itself these big numbers are called multi-precision integers (MPI). 

Numbers are numbers, the base we use to represent them - binary, octal, decimal, hex or whatever - is just for convenience. Inside the computer everything is binary bits anyway. But our transmission networks, including email and http:// are built around using text, computer text, using various coding methods such as ASCII and nowadays mostly UTF-8 (but in olden times there were other competing coding systems). So it is often more reliable to transmit text than it is a lot of binary data. PGP has its own way of transmitting binary data as text, called ASCII-Armor. ASCII-Armor represents big numbers not in binary (base 2), decimal (base 10) or hex (base 16) but in Base 64, using upper and lower case letters, numbers and a few symbols to make up a set of 64 digits so that each character in a string encodes exactly 6 bits of data, and then wraps the resulting string with some delimiting headers  so the system knows what is coming. 

BigBinary has a "toString()" method which outputs a Base64 string, without the Ascii-Armor headers. However, all the OpenPGP-compatible objects have methods to encode themselves as Ascii-armored character streams. 
There is also a constructor that takes a String argument so you can instantiate a BigBinary object from a String of permitted Base 64 characters. 

There is a slight problem with Base64, and that is that the standard alphabet includes characters that are  used as delimiters or escape characters in some file-systems and in particular in http:// URLs. This means that you can't safely use Ascii-armored strings, with or without the headers, as the query portion of a GET http:// request where it is carried in the URL. *However*, you CAN use BigBinary's String representation, because it uses a slightly different Base64 alphabet which **IS** url-safe. 