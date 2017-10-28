Much like HTTP over SSL, Omemo relies on a Asymmetric Libsignal **session** to encrypt the message key of a symmetrically encrypted payload. This has the benefit of allowing cost efficient multi-device communication, off line messaging which ensures perfect secrecy through key deletion rules specified in Libsignal's double ratchet implementation.[1]

Omemo prescribes XMPP message recipes that serve as the basis for its storage format as well as message exchange.
                                                                                
In order to allow Omemo/libsignal to function, a Libsignal session has to be first established for which each party must generate a *bundle* containing the following information:                                  
                                                                                
```
0. Registration Id (registrationId)        
1. IdentityKey (Identifier, keyPair) <-- in omemo's case, the identifier is the jid     
2. SignedKey (keyPair, keyId, Signature)  
3. PreKey (keyPair, keyId)                                
```                                                                             
                                                                                
Each Party generates 100 Pre Keys and publishes them on a server. Sessions are established by first fetching the public key bundle, and then using a selection of keys from that *bundle* to execute a Deffie Hellman key exchange. These keys are refreshed once their count gets too low, after which the bundle is republished.[0]              
                                                                                
Parties should also re-generate a new signedKey and republish the bundle on a weekly basis.[3]                                                              

On setup, Libsignal mandates a RegistrationID and an Identifier. These are analogues to deviceID and JID in Omemo.
                                                                                
Both the Identifier and the Registration Id are used in libsignal's store for key-value retrieval. In Omemo, they're used to identify users and devices.

Below is a JSON representation of the bundles:     
                                                                         
**LibSignal Session Bundle:**

```                                                                                                                              
    {                                                                        
    registrationId:                                                          
    identityKey:     receiver.identity.public                                                          
    signedPreKey: {                                                          
      keyId     :    receiver.signedKey.public                                                        
      publicKey :    receiver.signedKey.pubKey                                                        
      signature :    receiver.signedKey.signature                                                     
      },                                                                     
    preKey: {                                                                
      keyId     :    receiver.preKey.keyId                                                       
      publicKey :    receiver.preKey.pubKey                                                        
      }                                                                      
    }                                                                        
```                                                                          

**Omemo PEP Bundle:**

```                                 
     {                      
     deviceId:  <-- Registration Id            
     identityKey:   receiver.identity.public        
     signedPreKey: {        
       keyId     :  receiver.signedKey.keyId        
       publicKey :  receiver.signedKey.public
       signature :  receiver.signedKey.signature       
       },                   
     preKeys:       receiver.preKeysList            
    }                       
                            
 where preKeys:             
     {                      
      keyId:  receiver.prekey[#].keyId           
      pubKey: receiver.prekey[#].public
       },                   
      keyId:  receiver.prekey[#].keyId         
      pubKey: receiver.prekey[#].public          
       }
      keyId:  receiver.prekey[#].keyId           
      pubKey: receiver.prekey[#].public           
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

Key information stored locally and includes both public and private key parts, while the exported Omemo bundle only contains the public keys.

                                                      
[0]:https://xmpp.org/extensions/xep-0384.html                  
[1]:https://signal.org/docs/specifications/doubleratchet/      
[2]:https://en.wikipedia.org/wiki/OMEMO                                                                                                        
[3]:https://www.youtube.com/watch?v=7WnwSovjYMs                                 
                                                                                
