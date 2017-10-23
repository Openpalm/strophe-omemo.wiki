Omemo relies on a Libsignal session to encrypt a cipher text's message key, where the message key is encrypted using a shared libsignal session using its derived chain keys that act as the second layer of message encryption and provide forward secrecy. libsignal message keys get deleted on a per-message-read basis and theoir *chains* refreshed on message reply basis as the session key gets *advnaced* according to the double ratchet specification.[1]                                            
                                                                                
Omemo prescribes XMPP message recipes that serve as the basis for its storage format as well as message exchange. Some book keeping information can be omitted while still maintaining full functionality. In fact and in practice, some implementations omit certain pieces of information. [Richard/Lurch, citation needed]            
                                                                                
In order to allow libsignal to function, each party must generate a *bundle* containing the following information:                                  
                                                                                
```
0. Registration Id (registrationId)        
1. Identity Key (Identifier, keyPair) <-- in omemo's case, the identifier is the jid     
2. Signed Key (keyPair, keyId, Signature)  
3. Pre Key (keyPair, keyId)                                
```                                                                             
                                                                                
Each Party generates 100 Pre Keys in order to publish them on a server to allow for sessions with multiple participants and devices. These keys are refreshed once their count gets to <20, after which the bundle is republished.[0]              
                                                                                
Parties should also re-generate a new signed Prekey and republish the bundle on a weekly basis.[3]                                                              

In Omemo, The Identifier used while generating the IdentityKey is one's own JID.DeviceId, while deviceId translates into Libsignal's RegistrationId, otherwise these fields are left to the implementor or whichever framework libsignal is being integrated into.
                                                                                
Both the Identifier and the Registration Id are used in libsignal's store for key-value retrieval. In Omemo, they're 
used to identify users and devices.                                                        
 
Programmatically speaking, I please see this JSON formatted representation:     
                                                                         
**LibSignal Session Bundle:**

```                                                                                                                              
    {                                                                        
    registrationId:                                                          
    identityKey:                                                             
    signedPreKey: {                                                          
      keyId     :                                                            
      publicKey :                                                            
      signature :                                                            
      },                                                                     
    preKey: {                                                                
      keyId     :                                                            
      publicKey :                                                            
      }                                                                      
    }                                                                        
```                                                                          

**Omemo PEP Bundle** as JSON for clarity. XML in Omemo chapter.
```                                 
     {                      
     deviceId:  <-- Registration Id            
     identityKey:           
     signedPreKey: {        
       keyId     :          
       publicKey :          
       signature :          
       },                   
     preKeys:               
    }                       
                            
 where preKeys:             
     {                      
     keyId: {               
       pubKey              
       },                   
     keyId: {               
       pubKey              
       },                   
     keyId: {               
       pubKey              
       },                   
     .                      
     .                      
     .                      
     }                      
 ```                        

They Key information stored locally is complete, that is, it includes both the public and the private parts of a key, while the exported Omemo bundle only contains the public keys. The store Interface will shed further light on how this is done.

Moreover, the JSON outputted by the store is used to construct the XML needed for Strophe's XMPP stanzas. 
                                                      
[0]:https://xmpp.org/extensions/xep-0384.html                  
[1]:https://signal.org/docs/specifications/doubleratchet/      
[2]:https://en.wikipedia.org/wiki/OMEMO                                                                                                        
[3]:https://www.youtube.com/watch?v=7WnwSovjYMs                                 
                                                                                
