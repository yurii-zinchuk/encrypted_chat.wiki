# Digital Signature Algorithm
DSA is a Federal Information Processing Standard for digital signatures, based on the mathematical concept of modular exponentiation and the discrete logarithm problem. The algorithm is a special case of ElGamal digital signature (ElGamal) and was introduced as FIPS PUB 186-94 (DSS).
## How to use:
If you want to use DSA in your chats, your messages should "go through" this algorithm. First of all, before sending message, you should create a signature by "encode" function. Just put your message in:
~~~python
from dsa import encode
message_to_send = encode('Hello world!")
~~~
It will create you a package(tuple) with all needed data.
After that, just send this package.
Then the receiver has to check signature, using "check_signature" function.
~~~python
from dsa import check_signature
received message = check_signature(received_message)
~~~
This function will check whether signature is valid. If it is, you will receive your message in string format.

## Example
There is also "DSA_example" function which will imitate sending your message and showing how it works. Just open [DSA](dsa.py) and run it. Or  you can check it in your program:
~~~python
from dsa import DSA_example
DSA_example()
~~~

