## Sending a command:
1.	Create your XML
2.	Compress it with the GZIP algorithm
3.	Encrypt it with the server public key
4.	Send the String via the Socket

## Receiving a command:
1.	Decrypt it with the client private key
2.	Decompress it with the GZIP Algorithm
3.	Parse the XML
4.	Use it!
