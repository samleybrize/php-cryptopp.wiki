The **php-cryptopp** extension provides an object-oriented API to use a wide variety of cryptographic algorithms based on the Crypto++ library.
The API is not strictly identical to the original Crypto++ API and has been simplified to be usable by anyone that has not any knowledge in cryptography.

Existing cryptographic extensions such as Mcrypt or OpenSSL are hard to use (unless you really know what you're doing).
Also, they only allow to encrypt/decrypt strings, which means that you have to load all data that has to be encrypted/decrypted, what can cause troubles with big files.
This extension aims to solve these problems.

## Suported algorithms

| Algorithm type                                  | Names |
|-------------------------------------------------|-------|
| [Hash functions][hash]                          | md5, sha1, sha3 (more comming soon) |
| [Message authentication codes][mac]             | HMAC, Two-Track-MAC (more comming soon) |
| [Block ciphers][block_cipher]                   | AES (more comming soon) |
| [Cipher modes of operation][cipher_mode]        | ECB, CBC, CFB, OFB, CTR |
| [Stream ciphers][stream_cipher]                 | Sosemanuk, Salsa20, XSalsa20 (more comming soon) |
| [Authenticated encryption schemes][auth_cipher] | CCM, EAX, GCM, Generic |

## Installation

Installation instructions are detailed on the [installation page](Installation).

[hash]: Hash
[mac]: MAC
[block_cipher]: BlockCipher
[cipher_mode]: CipherMode
[stream_cipher]: StreamCipher
[auth_cipher]: AuthenticatedCipher