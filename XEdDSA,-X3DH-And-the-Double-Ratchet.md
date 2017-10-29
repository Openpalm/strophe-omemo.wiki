### X3DH
At its core, Libsignal uses the Extended Triple Diffie-Hellman (X3DH) procedure to establish an, asymmetric, authenticated shared-secret based connection between two parties. X3DH provides forward secrecy and cryptographic deniability.[0]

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

X3DH is called by processV3, which is called by both SessionBuilder and decryptPreKeyWhisperMessage, we show here only an edited and annotated snippet of the function:

``` javascript
  // A check whether we're the initiator or not.
  // to decide whether to use our ephemeral key
  // else theirSignedPubKey is set to theirEphemeralPubKey
  // which is either a Onetime Prekey, or their signedPubKey
  if (isInitiator) {
            ourSignedKey = ourEphemeralKey;
        } else {
            theirSignedPubKey = theirEphemeralPubKey;
        }
        // A check if a onetime prekey was sent. 
        // If yes: 160bytes for the shared key
        // else: 128 bytes
        if (ourEphemeralKey === undefined || 
            theirEphemeralPubKey === undefined) {
            sharedSecret = new Uint8Array(32 * 4);
        } else {
            sharedSecret = new Uint8Array(32 * 5);
        }
        // X3DH called here
        return Promise.all([
            Internal.crypto.ECDHE(theirSignedPubKey, ourIdentityKey.privKey),
            Internal.crypto.ECDHE(theirIdentityPubKey, ourSignedKey.privKey),
            Internal.crypto.ECDHE(theirSignedPubKey, ourSignedKey.privKey)
        // If we are the initiator, then ourEphemeral is always defined
        // If theirEphemeralPubKey is defined, then they're supplying
        // a one time key so we step into a fourth ECDH and
        // concat it to the result
        ]).then(function(ecRes) {
            if (ourEphemeralKey !== undefined && 
                theirEphemeralPubKey !== undefined) {
                return Internal.crypto.ECDHE(
                    theirEphemeralPubKey, ourEphemeralKey.privKey
                ).then(function(ecRes4) {
                    sharedSecret.set(new Uint8Array(ecRes4), 32 * 4);
                });
            }
```
Upon inspection of the code, we see that a check is made to see who is performing the first step. If it's the sender, then the newly generated Ephemeral Key is set as ourSignedKey = ourEphemeralKey, and the process proceeds, otherwise we are a receiver which means our signedKey was used to establish the session, and they provide an ephemeral key, thus setting theirSignedPubKey = theirEphemeralPubKey.

The buffers are instantiated, and ECDH is called. Once the intial X3DH exchange id finished, a check is made to see if a one-time PreKey is present was provided, and if it is, the extra step is taken to end up with a 160Byte shared key, otherwise the shared key has 120Bytes.

### X3DH and the Double Ratchet. (Root Keys, Chain Keys)

X3DH specifies a three way Deffie Hellman procedure. Libsignal goes on to derive a root key under which a message key chain is set, reffered to in this document as the ChainKey, which is also referred to as the sending chain ratchet in the Whispersystems documentation.

The resulting X3DH Shared Secret is passed on to an Key Derivation Function (HKDF) which outputs three arrays each of length 32 bytes, and processed to derive a Root Key, ChainKey and a possible Receiving key if we are not the initiator:

``` javascript
masterKey = Internal.HKDF(sharedSecret.buffer,
                          new ArrayBuffer(32),
                          "WhisperText")

where HKDF: 

HKDF(input, salt, info): 
 A Specific implementation of RFC 5869 that 
 only returns the first 3 32-byte chunks

```

From the result of the aforementioned KDF , the RootKey is set to masterKey\[0\], while the ChainKey is set to masterKey\[1\]. masterKey\[2\] is reserved to be used during encryption as its output is used as the encryption key for Libsignal's payload, and as such as the second or *next* chainKey. This can be seen by inspecting [libsignal-protocol.js][10] by looking for the encrypt function and seeking the "keys" array. The code will not be included here as to avoid cluttering the document.

``` javascript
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

``` javascript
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

### Signing and XEdDSA

Before X3DH is initiated, the trustworthiness of the resceiver is checked by verifying their signedkey using their identitykey. Since the identityKey and the signedKey are involved as keys for ECDH, using them for both operations presents a challenge.

Signing and ECDH keys were normally taken from two different curves, namely [X25519][12] and [ED25519][11]. In libsignal, only X25519 is used. X25519 is also known as a Montgomery curve, while ED25519 is known as an (twisted)Edwards curve.

[XEdDSA][14] was developed to enable signing and verification with X25519 keys. This is achieved by converting points on X25519 to points on ED25519, and proceeding to sign and verify as specified by their respective RFCs.[11]

XEdDSA and specified in great length in [Whispersystem's documentation][14].

### Theory links

A more in depth inspection of Elliptic Curves can be found in [RFC7748][4], [RFC5903][3] and [RFC8031][5] and [Dan Bernstein's paper][8] mentioned above. For a better look at what the code does, please look at the [libsignal js file itself.][13]


[0]:https://signal.org/docs/specifications/x3dh/#introduction
[1]:https://signal.org/docs/specifications/x3dh/#x3dh-parameters
[2]:https://moderncrypto.org/mail-archive/curves/2015/000648.html?
[3]:https://www.heise.de/netze/rfc/rfcs/rfc5903.shtml
[4]:https://tools.ietf.org/html/rfc7748
[5]:https://www.heise.de/netze/rfc/rfcs/rfc8031.shtml
[6]:http://safecurves.cr.yp.to/
[7]:https://fossil.net2o.de/net2o/wiki?name=curve25519
[8]:http://cr.yp.to/papers.html#curve25519
[9]:https://signal.org/docs/specifications/xeddsa/
[10]:https://raw.githubusercontent.com/WhisperSystems/libsignal-protocol-javascript/master/dist/libsignal-protocol.js
[11]:https://tools.ietf.org/html/rfc8032
[12]:https://tools.ietf.org/html/rfc7748
[13]:https://raw.githubusercontent.com/WhisperSystems/libsignal-protocol-javascript/master/dist/libsignal-protocol.js
[14]:https://signal.org/docs/specifications/xeddsa/


