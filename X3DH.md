### Introduction

At its core, Libsignal uses the Extended Triple Diffie-Hellman (X3DH) procedure to establish an, asymmetric, authenticated shared-secret based connection between two parties. X3DH provides forward secrecy and cryptographic deniability.[0]

[0]:https://signal.org/docs/specifications/x3dh/#introduction
[1]:https://signal.org/docs/specifications/x3dh/#x3dh-parameters
[2]:https://moderncrypto.org/mail-archive/curves/2015/000648.html

The implementation used in Libsignal uses [curve25519][1] but curve448 can also be used in its stead. curve448 is claimed to be cryptographically stronger due to using a larger prime and resulting larger keys with 32 Octets for curve25519 and 56 Octets for curve448.[2]

### Theory links

curve25519 security is claimed to be *good enough* [7] and was verified by [Dan Bernstein][8] in his paper. Its use can be attributed to a missing curve448 implementation, but this fact has no bearing on Libsignal X3DH strength as both curves are considered adequate by the Crypto community and curve25519 being designated as a safe curve.[6] 

A more in depth inspection of Elliptic Curves can be found in [RFC7748][4], [RFC5903][3] and [RFC8031][5]

[3]:https://www.heise.de/netze/rfc/rfcs/rfc5903.shtml
[4]:https://tools.ietf.org/html/rfc7748
[5]:https://www.heise.de/netze/rfc/rfcs/rfc8031.shtml
[6]:http://safecurves.cr.yp.to/
[7]:https://fossil.net2o.de/net2o/wiki?name=curve25519
[8]:http://cr.yp.to/papers.html#curve25519



