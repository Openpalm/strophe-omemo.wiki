### X3DH
At its core, Libsignal uses the Extended Triple Diffie-Hellman (X3DH) procedure to establish an, asymmetric, authenticated shared-secret based connection between two parties. X3DH provides forward secrecy and cryptographic deniability.[0]

[0]:https://signal.org/docs/specifications/x3dh/#introduction
[1]:https://signal.org/docs/specifications/x3dh/#x3dh-parameters
[2]:https://moderncrypto.org/mail-archive/curves/2015/000648.html

The implementation used in Libsignal uses [curve25519][1] but curve448 can also be used in its stead. curve448 is claimed to be cryptographically stronger due to using a larger prime and resulting larger keys with 32 Octets for curve25519 and 56 Octets for curve448.[2]

curve25519 security is claimed to be *good enough* [7] and was verified by [Dan Bernstein][8] in his paper. Its use has no bearing on Libsignal X3DH strength as both curves are considered adequate by the Crypto community and curve25519 being designated as a safe curve.[6] 

### Practice

X3DH requires the following keys to generate the shared secret key used by Alice and Bob:

```
IKA	Alice's identity key
EKA	Alice's ephemeral key
IKB	Bob's identity key
SPKB	Bob's signed prekey
OPKB	Bob's one-time prekey
```

Once all keying material available, the process continues with the following calculations:

```
DH1 = DH(IKA, SPKB)
DH2 = DH(EKA, IKB)
DH3 = DH(EKA, SPKB)
SK = KDF(DH1 || DH2 || DH3)
```

where if an OPK is available, a fourth step is taken and the SK takes on the following inputs:

```
DH4 = DH(EKA, OPKB)
SK = KDF(DH1 || DH2 || DH3 || DH4)
```

where DH_i(priv_k, pub_k) is the i-th Deffie Hellman and A || B being the concatenation of key byte sequences. The first parameter being a private key and the second being a public key. The signed Prekey's signature is furthermore validated by Libsignal using [XEdDSA][9]. This acts as a mechanism for message-tampering detection, in case identity key compromise.

As discussed in previous chapters (Libsignal Session) Libsignal initialization takes care of generating Identity keys, signed prekeys and one-time keys (referred to simply as prekeys). Alice's ephemeral key is a random curve25519 keypair that's generated on-the-fly, internally, for each session shared key calculation. It is discarded after the initial key is calculated and its public part sent to the receiver as part of the initial message, hence it's designation as ephemeral. Bob's one-time prekey is discarded by Bob after he receives and processes all messages sent using the initial key. Keying material is discarded once the shared key calculation is finalized on both ends, having primed both Root and Message key chains required by the Double Ratchet.

### Libsignal Javascript Code of X3DH in action

we assume a libsignal address was created, loaded, and that a libsignal SessionBuilder object was called.

X3DH is called by processV3, which is called by both SessionBuilder and decryptPreKeyWhisperMessage, we show here only an edited snippet that exemplifies X3DH:

```
  if (isInitiator) {
            ourSignedKey = ourEphemeralKey;
        } else {
            theirSignedPubKey = theirEphemeralPubKey;
        }
        if (ourEphemeralKey === undefined || theirEphemeralPubKey === undefined) {
            sharedSecret = new Uint8Array(32 * 4);
        } else {
            sharedSecret = new Uint8Array(32 * 5);
        }
        return Promise.all([
            Internal.crypto.ECDHE(theirSignedPubKey, ourIdentityKey.privKey),
            Internal.crypto.ECDHE(theirIdentityPubKey, ourSignedKey.privKey),
            Internal.crypto.ECDHE(theirSignedPubKey, ourSignedKey.privKey)
        ]).then(function(ecRes) {
            if (ourEphemeralKey !== undefined && theirEphemeralPubKey !== undefined) {
                return Internal.crypto.ECDHE(
                    theirEphemeralPubKey, ourEphemeralKey.privKey
                ).then(function(ecRes4) {
                    sharedSecret.set(new Uint8Array(ecRes4), 32 * 4);
                });
            }
```
Upon inspection of the code, we see that a check is made to see who is performing the first step. If it's the sender, then the newly generated Ephemeral Key is set as ourSignedKey = ourEphemeralKey, and the process proceeds, otherwise it is set as theirSignedPubKey = theirEphemeralPubKey, assuming that it is has been passed in as a parameter.

The buffers are instantiated, and ECDH is called. Later a check is made to see if a one-time PreKey is present, if it is, the extra step is taken. 

### X3DH and the Double Ratchet. (Root Keys, Chain Keys)

X3DH specifies a three way Deffie Hellman procedure. Libsignal goes on to derive a root key under which a message key chain is set, also referred to as the sending chain ratchet.

The resulting X3DH Shared Secret is passed on to an Key Derivation Function (KDF) which outputs three arrays each of length 32 bytes, and processed to derive a Root Key, Sending Key and a possible Receiving key if we are not the initiator:

```
masterKey = Internal.HKDF(sharedSecret.buffer, new ArrayBuffer(32), "WhisperText")

where HKDF: 

HKDF(input, salt, info) {
            // Specific implementation of RFC 5869 that only returns the first 3 32-byte chunks
            // TODO: We dont always need the third chunk, we might skip it
            return Internal.crypto.sign(salt, input).then(function(PRK) {
                var infoBuffer = new ArrayBuffer(info.byteLength + 1 + 32);
                var infoArray = new Uint8Array(infoBuffer);
                infoArray.set(new Uint8Array(info), 32);
                infoArray[infoArray.length - 1] = 1;
                return Internal.crypto.sign(PRK, infoBuffer.slice(32)).then(function(T1) {
                    infoArray.set(new Uint8Array(T1));
                    infoArray[infoArray.length - 1] = 2;
                    return Internal.crypto.sign(PRK, infoBuffer).then(function(T2) {
                        infoArray.set(new Uint8Array(T2));
                        infoArray[infoArray.length - 1] = 3;
                        return Internal.crypto.sign(PRK, infoBuffer).then(function(T3) {
                            return [ T1, T2, T3 ];
                        });
                    });
                });
            });
        },
```

From the result of the aforementioned KDF , the internal session JSON object is instantiated:

```
session = {
       currentRatchet: {
           rootKey : masterKey[0],
           lastRemoteEphemeralKey : theirSignedPubKey,
           previousCounter : 0
        },
        indexInfo: {
           remoteIdentityKey : theirIdentityPubKey,
           closed            : -1
        },
        oldRatchetList: []
      }
```
After which the function calculateSendingRatchet(session, theirSignedPubKey) is called. 

calculateSendingRatchet() first looks at who's initiating, if it's us, then the chain has to be derived from the above keying material in the following steps:

```
1. generate a new ephemral key and set it as the current sending ratchet
2. preform ECDH(theirSignedPubKey, key from step 1.priv)
3. run the result of 2. into a KDF and designate the result as a materkey
4. using the public key from 1. as book keeping information, 
    set the message chain key to master[1] and the rootKey to master[0]
```

code:

```
calculateSendingRatchet: function(session, remoteKey) {
      var ratchet = session.currentRatchet;

      return Internal.crypto.ECDHE(
          remoteKey, util.toArrayBuffer(ratchet.ephemeralKeyPair.privKey)
      ).then(function(sharedSecret) {
          return Internal.HKDF(
              sharedSecret, util.toArrayBuffer(ratchet.rootKey), "WhisperRatchet"
          );
      }).then(function(masterKey) {
          session[util.toString(ratchet.ephemeralKeyPair.pubKey)] = {
              messageKeys : {},
              chainKey    : { counter : -1, key : masterKey[1] },
              chainType   : Internal.ChainType.SENDING
          };
          ratchet.rootKey = masterKey[0];
      });
  }

```

If we are not the initiators, then only book keeping information is set into the session object, and chain key material is derived using the function maybeStepRatchet().

### Theory links

A more in depth inspection of Elliptic Curves can be found in [RFC7748][4], [RFC5903][3] and [RFC8031][5] and [Dan Bernstein's paper][8] mentioned above. For a better look at what the code does, please look at the [libsignal js file itself.][https://raw.githubusercontent.com/WhisperSystems/libsignal-protocol-javascript/master/dist/libsignal-protocol.js]

[3]:https://www.heise.de/netze/rfc/rfcs/rfc5903.shtml
[4]:https://tools.ietf.org/html/rfc7748
[5]:https://www.heise.de/netze/rfc/rfcs/rfc8031.shtml
[6]:http://safecurves.cr.yp.to/
[7]:https://fossil.net2o.de/net2o/wiki?name=curve25519
[8]:http://cr.yp.to/papers.html#curve25519
[9]:https://signal.org/docs/specifications/xeddsa/


