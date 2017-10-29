### Preparation

Before implementing Omemo/Libsignal, a GCM helper Library was constructed. This was necessary because using window.subtle.crypto for AES-GCM means our the keys requires are CryptoKey objects. Key transport isn't straight forward and the key has to be set to exportable upon creation, then exported and serialized for sending, to later be restored into a CryptoKey on the receiver's end:

**Interface:**

``` javascript

function serializeKey(CryptoKeyObject: CryptoKey) {}
         returns a String

function restoreKey(k: String) {}
         returns a CryptoKey

function gettag(cipherText: ArrayBuffer, tagLength: Integer) {}
         returns an ArrayBuffer of length 16

function encrypt(key: CryptoKey, text: String) {}
         returns a tupel ( key:        CryptoKey,                          
                           cipherText: ArrayBuffer            
                           iv:         Uint8Array                     
                           aad:        Uint8Array,                          
                           tag:        ArrayBuffer)

function decrypt(key: CryptoKey, cipherText: ArrayBuffer,
                 iv: Uint8Array, aad: Uint8Array) {}
          returns an arrayBuffer

var gcm = {                                                                
  encrypt: ,                                                                   
  decrypt: ,                                                                   
  serializeKey: ,                                                                   
  restoreKey:                                                                     
}

exposes internal functions to the outside                                                                    

```