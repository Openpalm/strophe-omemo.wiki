                                                                               
This repository contains an implementation of the OMEMO XMPP protocol as a Strophe plugin using the Libsignal library, in accordance with version 0.2 2017-06-02 of XEP-0384.[0]          
                                                                                
The Libsignal protocol was created by Moxie Marlinspike and Trevor Perrin       
at Open Whisper Systems in order to improve upon existing secure communication  
protocols such as SCIP and OTR.[1]                                              
                                                                                
Omemo was devised and developed by Andreas Straub in the autumn of 2015 and got 
accepted as XEP-0384 in December 2016.[2]     


In this document we will present the project and explain how Omemo integrates with libsignal to achieve authenticated forward secrecy.

### Glossary of terms used in this wiki:
```
+----------------+----------------------------------------------------+
|     Term       |                     Definition                     |
+----------------+----------------------------------------------------+
| KeyPair        | A 32/32 byte priv/pub curve25519-donna KeyPair     |
| X3DH           | https://signal.org/docs/specifications/x3dh/       |
| ECDH           | Elliptic Curve Deffie Hellman                      |
| RootKey        | A KeyPair derived from a shared secret             |
| Session Key    | Result of X3DH, shared secret or derived RootKey   |
| KDF            | Key Derivation Function                            |
| IdentityKey    | A KeyPair                                          |
| SignedKey      | A KeyPair                                          |
| Signature      | XEdDSA output                                      |
| PreKey         | A KeyPair                                          |
| ChainKey       | A KeyPair derived from a RootKey                   |
| MessageKey     | AES-256 Key used in AES-GCM                        |
| Ephemeral Key  | A randomly generated KeyPair used in X3DH          |
| KeyId          | an integer identifying a KeyPair                   |
| RegistrationId | Registration ID required by Libsignal, an integer. |
| DeviceID       | Device ID as specified in XEP 0384                 |
| JID            | Jabber Identifier                                  |
| A || B         | A concatenation of byte sequences A and B.         |
| Store          | A JSON object which is used to store keys          |
| Bundle         | A record containing keys                           |
| Public Bundle  | A record containing the public parts of keys       |
| PEP            | Key-Value store on an XMPP server, XEP-016         |
+----------------+----------------------------------------------------+
```

[0]:https://xmpp.org/extensions/xep-0384.html                                   
[1]:https://signal.org/docs/specifications/doubleratchet/                       
[2]:https://otr.cypherpunks.ca/otr-wpes.pdf
[3]:https://web.archive.org/web/20150402122917/https://silentcircle.com/sites/default/themes/silentcircle/assets/downloads/SCIMP_paper.pdf     
[4]:https://www.youtube.com/watch?v=kp-b8iTZqzM    
[5]:https://en.wikipedia.org/wiki/OMEMO 
[6]:https://github.com/Shokodemon/strophe-omemo/wiki/X3DH-And-the-Double-Ratchet
[7]:https://www.youtube.com/watch?v=lt7uW6vDk00                        
                                                                                
If while reading you encounter any terms you think should be included in this glossary, please open an issue.


### General Overview of the Omemo Stack

Omemo/Libsignal's draws on older protocols such as [Off The Record Messaging][2] (OTR) and [Silent Circle Instant Messaging Protocol][3] (SCIMP). It goes on to improve on the concepts introduced by these protocols to produce a more mature protocol that assures Perfect Forward Secrecy, adding Multi-device support and Offline messaging capabilities.

The motivation behind Libsignal is to disseminate security that is simple to use and that requires little interaction on the user's part.[4] [6] While Omemo adds a layer of book keeping that allows for multi-end to multi-end communication, even between offline participants.[5]

Libsignal is a Double Ratchet algorithm, meaning that at its core, there are two types of keys that govern its security, a root key, and a message key. Message keys are derived from root keys and both keys are *advanced* forward like in a ratchet, deleting older keys in the process and making sure that messages are not only encrypted, but are continuously encrypted with different keys. The fact that these keys are derived from an initial key agreement is expanded on in the [X3DH & The Double Ratchet][6] chapter.

Omemo mandates that a user publish a collection of public keys (IdentityKey, SignedKey, One-hundred Prekeys) which later enable session establishment with offline users, and sending to multiple devices.

Another concept worth mentioning now the use of a hybrid approach to establishing Asymmetric Sessions and sending symmetrically encrypted payloads. Content is encrypted once, and only have their Key encrypted and sent alongside the encrypted payload. This ensures efficiency as content does not need to be repeatedly encrypted for each target device, only its 256Bit key which is much smaller in comparison.

##### Setup And Broacasting ability

Below we give a visual representation of how Omemo and Libsignal work. We first show how participants broadcast their information, and how a single message can be exchanged between two participants. Multidevice support is a repetion of steps two and three, as alice only needs to retrieve bob's other device bundles.

1. Each party generates a 'key bundle' including

```
Device Id
Identity Key
Signed PreKey
Signature
100 PreKeys
```
The above is referred to as the bundle. The public part of each of these keys is taken, wrapped in XML and sent to a PEP node on an XMPP server. Each user can upload more than one bundle, but the arrow shown in the next graphic is for one bundle only.

It is useful to think of PreKeys as tan-number pairs, one public, one private. And to think of Identity/Signature keys as a person/credit card combination. To initiate a transaction, Alice needs Bob's credit card (device/identity), which she verifies using his signature, and moves on to initiate a session use a PreKey (or public part of a tan with id # belonging to that credit card)

![PEP broadcast](https://i.imgur.com/QHdfgJ2.png)


##### Composing and Sending First Message
![pep_fetch_compose_send](https://i.imgur.com/rjeevFx.png)



##### Receiving and Decrypying the First Message

![](https://i.imgur.com/zLKHtKu.png)