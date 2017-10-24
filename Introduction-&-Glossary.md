                                                                               
This repository contains an implementation of the OMEMO XMPP protocol as a Strophe plugin using the Libsignal library, in accordance with version 0.2 2017-06-02 of XEP-0384.[0]          
                                                                                
The Libsignal protocol was created by Moxie Marlinspike and Trevor Perrin       
at Open Whisper Systems in order to improve upon existing secure communication  
protocols such as SCIP and OTR.[1]                                              
                                                                                
Omemo was devised and developed by Andreas Straub in the autumn of 2015 and got 
accepted as XEP-0384 in December 2016.[2]     


In this document we will present the project and explain how Omemo integrates with libsignal to achieve authenticated forward secrecy.

### Glossary of terms used in this wiki:
```
+--------------------------+------------------------------------------------------------------------------------+
|          Term            |                                     Definition                                     |
+--------------------------+------------------------------------------------------------------------------------+
| X3DH                     | https://signal.org/docs/specifications/x3dh/                                       |
| IdentityKey/Identity Key | a 32/33 byte priv/pub curve25519-donna keyPair                                     |
| SignedKey/Signed Key     | a 32/33 byte priv/pub curve25519-donna keyPair                                     |
| Signature                | XEdDSA output, SHA256 digest of a signing procedure using the above keys           |
| PreKey                   | a 33/32 byte priv/pub curve25519-donna keyPair                                     |
| Ephemeral Key            | A randomly generated curve25519-donna keyPair used in X3DH                         |
| KeyId/ Key ID            | an integer identifying a key within the store or bundle                            |
| RegistrationId           | Registration ID required by Libsignal, an integer.                                 |
| DeviceID                 | Device ID as specified in XEP 0384, an integer.                                    |
| JID                      | Jabber Identifier                                                                  |
| A || B                   | a concatenation of byte sequences A and B.                                         |
| Store                    | a JSON object which is used to store and retrieve keys in libsignal                |
| Bundle                   | Record containing keys                                                                  |
| Public Bundle            | a record containing the public parts of keys                                       |
+--------------------------+------------------------------------------------------------------------------------+
```

[0]:https://xmpp.org/extensions/xep-0384.html                                   
[1]:https://signal.org/docs/specifications/doubleratchet/                       
[2]:https://en.wikipedia.org/wiki/OMEMO                                         
                                                                                
If while reading you encounter any terms you think should be included in this glossary, please open an issue.


### General Overview of the Omemo Stack


##### Setup And Broacasting ability

1. Each party generates a 'key bundle' including

```
Device Id
Identity Key
Signed PreKey
Signature
100 PreKeys
```
The above is referred to as the bundle. The public part of each of these keys is taken, wrapped in XML and sent to a PEP node on an XMPP server.

![PEP broadcast](https://i.imgur.com/QHdfgJ2.png)


##### Composing and Sending First Message
![pep_fetch_compose_send](https://i.imgur.com/rjeevFx.png)



##### Receiving and Decrypying the First Message

![](https://i.imgur.com/zLKHtKu.png)