## Encryption Algorithms
Another thing we had to do was to write multiple encryption algorithms. Here is their description.

### RSA
RSA is one of the most popular encryption algorithms with asymmetric keys.

Advantages of RSA:
It is very easy to implement RSA algorithm.
RSA algorithm is safe and secure for transmitting confidential data.
Cracking RSA algorithm is very difficult as it involves complex mathematics.
Sharing public key to users is easy.

Disadvantages of RSA:
It may fail sometimes because for complete encryption both symmetric and asymmetric encryption is required and RSA uses symmetric encryption only.
It has slow data transfer rate due to large numbers involved.
It requires third party to verify the reliability of public keys sometimes.
High processing is required at receiver’s end for decryption.

This is the algorithm that we used in our chat to secure texting.

### DSA


### Rabin Cryptosystem
The Rabin cryptosystem is an asymmetric cryptographic technique.

Advantages:
For encryption, a square modulo n must be calculated (in this aspect is more efficient than RSA).
It has been proven that decoding the Rabin cryptosystem is equivalent to the integer factorization problem, which grants its security.

Disadvantages:
Decrypting produces three false results in addition to the correct one, so that the correct result must be defined by further verification.
Disambiguation introduces additional computational costs.
Is insecure against a chosen ciphertext attack.

### El-Gamal


### ECC
