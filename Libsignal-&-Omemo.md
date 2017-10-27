Much like Http over SSL, Omemo relies on a Asymmetric Libsignal **session** to encrypt the message key of a symmetrically encrypted payload. This has the benefit of allowing cost effective multi-device communication, off line messaging and added forward secrecy achieved through key deletion rules specified in Libsignal's double ratchet implementation.[1] 

Omemo prescribes XMPP message recipes that serve as the basis for its storage format as well as message exchange. Some book keeping information can be omitted while still maintaining full functionality. In fact and in practice, some implementations omit certain pieces of information. This inconsistency is  [Richard/Lurch, citation needed]            
                                                                                
In order to allow libsignal to function, each party must generate a *bundle* containing the following information - this bundle is shared with Omemo:                                  
                                                                                
```
0. Registration Id (registrationId)        
1. Identity Key (Identifier, keyPair) <-- in omemo's case, the identifier is the jid     
2. Signed Key (keyPair, keyId, Signature)  
3. Pre Key (keyPair, keyId)                                
```                                                                             
                                                                                
Each Party generates 100 Pre Keys in order to publish them on a server to allow for sessions with multiple participants and devices. These keys are refreshed once their count gets to <20, after which the bundle is republished.[0]              
                                                                                
Parties should also re-generate a new signed Prekey and republish the bundle on a weekly basis.[3]                                                              

In Omemo, The Identifier used while generating the Identity Key is one's own JID,  while a device id translates into Libsignal's RegistrationId, otherwise these fields are left to the implementer or whichever framework libsignal is being integrated into. These two factors are important for book keeping purposes as internal sessions can be restored and are retrieved by JID.deviceId or Identifier.registrationId basis.
                                                                                
Both the Identifier and the Registration Id are used in libsignal's store for key-value retrieval. In Omemo, they're used to identify users and devices.                                                        
 
Programmatically speaking, please see this JSON formatted representation:     
                                                                         
**LibSignal Session Bundle:**

```                                                                                                                              
    {                                                                        
    registrationId:                                                          
    identityKey:     receiver.identity.public                                                          
    signedPreKey: {                                                          
      keyId     :    receiver.signedPreKey.public                                                        
      publicKey :    receiver.signedPreKey.pubKey                                                        
      signature :    receiver.signedPreKey.signature                                                     
      },                                                                     
    preKey: {                                                                
      keyId     :    receiver.preKey.keyId                                                       
      publicKey :    receiver.preKey.pubKey                                                        
      }                                                                      
    }                                                                        
```                                                                          

**Omemo PEP Bundle** as JSON for clarity. XML in Omemo chapter.
```                                 
     {                      
     deviceId:  <-- Registration Id            
     identityKey:   receiver.identity.public        
     signedPreKey: {        
       keyId     :  receiver.signedPreKey.keyId        
       publicKey :  receiver.signedPreKey.public
       signature :  receiver.signedPreKey.signature       
       },                   
     preKeys:       receiver.preKeysList            
    }                       
                            
 where preKeys:             
     {                      
      keyId:  receiver.pekey[#].keyId           
      pubKey: receiver.pekey[#].public
       },                   
      keyId:  receiver.pekey[#].keyId         
      pubKey: receiver.pekey[#].public          
       }
      keyId:  receiver.pekey[#].keyId           
      pubKey: receiver.pekey[#].public           
       },             
     .                      
     .                      
     .                      
     }

where:
   1. prekey[#] is the #-th preKey as saved in the store using 
      the prefix 25519KeypreKey and suffice #. 
   2. someKey.public is the pubKey field of a keyPair                     
 ```                        

They Key information stored locally and includes both public and private key parts, while the exported Omemo bundle only contains the public keys.

                                                      
[0]:https://xmpp.org/extensions/xep-0384.html                  
[1]:https://signal.org/docs/specifications/doubleratchet/      
[2]:https://en.wikipedia.org/wiki/OMEMO                                                                                                        
[3]:https://www.youtube.com/watch?v=7WnwSovjYMs                                 
                                                                                
