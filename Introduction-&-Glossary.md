                                                                               
This repository contains an implementation of the OMEMO XMPP protocol as a Strophe plugin using the Libsignal library, in accordance with version 0.2 2017-06-02 of XEP-0384.[0]          
                                                                                
The Libsignal protocol was created by Moxie Marlinspike and Trevor Perrin       
at Open Whisper Systems in order to improve upon existing secure communication  
protocols such as SCIP and OTR.[1]                                              
                                                                                
Omemo was devised and developed by Andreas Straub in the autumn of 2015 and got 
accepted as XEP-0384 in December 2016.[2]     


In this document we will present the project and explain how Omemo integrates with libsignal to achieve authenticated forward secrecy.

### Glossary of terms used in this wiki:
```
+--------------------------+----------------------------------------------------+
|          Term            |                     Definition                     |
+--------------------------+----------------------------------------------------+
| X3DH                     | Extended Tripple Deffie Hellman                    |
| Key Pair/KeyPair         | a 33/32 byte priv/pub curve25519-donna keyPair     |
| IdentityKey/Identity Key | a Key Pair                                         |
| SignedKey/Signed Key     | a Key Pair                                         |
| Signature                | XEdDSA output                                      |
| PreKey                   | a Key Pair                                         |
| Ephemeral Key            | A randomly generated KeyPair used in X3DH          |
| KeyId/ Key ID            | an integer identifying a key Pair                  |
| RegistrationId           | Registration ID required by Libsignal, an integer. |
| DeviceID                 | Device ID as specified in XEP 0384                 |
| JID                      | Jabber Identifier                                  |
| A || B                   | a concatenation of byte sequences A and B.         |
| Store                    | a JSON object which is used to store keys          |
| Bundle                   | a record containing keys                           |
| Public Bundle            | a record containing the public parts of keys       |
+--------------------------+----------------------------------------------------+
```

[0]:https://xmpp.org/extensions/xep-0384.html                                   
[1]:https://signal.org/docs/specifications/doubleratchet/                       
[2]:https://en.wikipedia.org/wiki/OMEMO                                         
                                                                                
If while reading you encounter any terms you think should be included in this glossary, please open an issue.


### General Overview of the Omemo Stack

Omemo/Libsignal's draws from older protocols such as [OTR][https://otr.cypherpunks.ca/otr-wpes.pdf] and [SCIMP][https://web.archive.org/web/20150402122917/https://silentcircle.com/sites/default/themes/silentcircle/assets/downloads/SCIMP_paper.pdf]. Omemo/Libsignal in fact incorporates many concepts from OTR and SCIMP, as they do from others. Concepts such as  enable users to  Encrypting a large payload can be expensive. Files, for example, could incur a very high cost if were to repeatedly encrypt them over and over again for multiple devices.

But if we encrypt the file once, and only encrypt its key five times, and then send to five different devices, we would have spared many CPU cycles in the process.

Omemo uses AES-GCM to encrypt a message message once, and taken its key, libsignal encrypts that AES-Key five times if it is to be sent to five different devices. Given that this key is *always* 256bits, encrypting a 256bit key five times is cheaper than say, encrypting a 5MB (or 700GB) file five times.

Libsignal sessions incur a high cost on initiation due to the X3DH handshake that executes a tripple deffie hellman key agreement, followed by message and root key chain setup. But future encryption and key advancement are achieved by applying a KDF on the chains which is relatively cheap when compared to encrypting files or even messages with AES over and over again.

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

It is useful to think of PreKeys as tan-numbers. And to think of Identity/Signature keys as a person/credit card combination. To initate a transaction, Alice needs Bob's credit card (device/identity), which she verifies using his signature, and moves on to initiate a session use a prekey (or tan number belonging to that credit card)

![PEP broadcast](https://i.imgur.com/QHdfgJ2.png)


##### Composing and Sending First Message
![pep_fetch_compose_send](https://i.imgur.com/rjeevFx.png)



##### Receiving and Decrypying the First Message

![](https://i.imgur.com/zLKHtKu.png)