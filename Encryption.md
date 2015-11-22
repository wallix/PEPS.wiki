Encryption is part of the security features of Peps.

### PEPS supports encrypted transport

All connections between client and server are encrypted using TLS.

### PEPS supports optional _client-side_ encryption of messages and files.

Encryption is transparent, and applied to all messages and files classified with an "Encrypted" class. We chose not to encrypt everything, as encryption prevents some features (full text search, deduplication, etc.). Encryption uses [TweetNaCl](https://github.com/dchest/tweetnacl-js) to implement *curve25519-xsalsa20-poly1305*.

![Screenshot of the classes definition interface, showing the encryption field. All data tagged by this class will be encrypted.](https://cloud.githubusercontent.com/assets/808274/6226992/c51135b2-b69a-11e4-9211-bfe4d855afc0.png)

Encryption relies on [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2) to derive keys from the user password. Note that if a user looses its password, encrypted content will not be recovered.

More information is available in French in the [[Chiffrement]] page.