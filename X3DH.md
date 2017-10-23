At its core, Libsignal uses the Extended Triple Diffie-Hellman (X3DH) procedure to establish an, asymmetric, authenticated shared-secret based connection between two parties. X3DH provides forward secrecy and cryptographic deniability.[0]

[0]:https://signal.org/docs/specifications/x3dh/#introduction
[1]:https://signal.org/docs/specifications/x3dh/#x3dh-parameters
[2]:https://moderncrypto.org/mail-archive/curves/2015/000648.html

The implementation used in libsignal uses [curve25519][1] but curve X448 can also be used in its stead. X448 is claimed to be cryptographically stronger due to using a larger prime.[2]
