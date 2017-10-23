A libsignal session is established by first using a session record from a retrieved Bundle. This record would choose one preKey from the ones retrieved. For test purposes, it could also be generated on the fly locally.

A session key is the result of [X3DH](https://signal.org/docs/specifications/x3dh/) exchange, we will go into more detail in upcoming chapters. For now it is enough to know that the initial session key is used to bootstrap the double ratchet, where through applying KDFs, a root-key and a message-key chain are seeded so they may be advanced as the session progresses. A visual representation in that chapter will make things more clear. We refer to this step as *priming the chains* as it is the first step in the X3DH exchange which is only completed on receiving the initial message, and the execution of a X3DH step on the receiver's end to establish a connection with a shared key on both ends.
 
[0]:https://signal.org/docs/specifications/x3dh/

Before we go into programmatic details, a short description of the process:

1. Assume a private local bundle exists
2. Assume a *public* remote bundle was retrieved from a PEP node.
3. Extract session record from retrieved bundle
4. Construct a local libsignal SessionBuilder and process their key information
5. Use the resulting session cipher to encrypt a message and send it
6. Recipient receives the libsignal message and decrypts it, completing session establishment.
7. Double ratchet is ready to proceed.

The first message that gets sent is a **PreKeyWhisperMessage** which includes the senders public key data, this includes the identity key and ephemeral key used, as well as the prekey Id of the recipient. Messages sent using the initial session cipher address object is constructed for the receiver is constructed from his bundle information.

The initial session key is specified in the X3DH documentation which will be discussed in a later chapter.

Psuedocode in JSON format for clarity:

**Sender retrieves public record from a stored bundle (retrieved over XMPP or otherwise)**
This could be an Omemo bundle from a PEP, in which case a single PreKey has to be chosen by whatever function is used to construct this *PreKey* public bundle.
```
receiver.jid = theirJid <-- retrieved either from local book keeping information, or Omemo message to="" field.

receiver.kbundle =  {
          RegistrationId: <-- RegistrationId in libsignal, Device Id in omemo
          IdentityKey: pubKey,
          SignedPreKey: {
            keyId     : keyId,
            publicKey : pubKey,
            signature : signature
          },
          PreKey: {
            keyId     : keyId,
            publicKey : pubKey
          }
        }
```

**Sender Constructs Address Object:**
```
receiverAddress = new SignalProtocolAddress(receiver.jid, receiver.RegistrationId)
```
**Sender Instantiates Libsignal Object by calling SessionBuilder, proceeding to process the Record:**
```
SenderSession = new libsignal.SessionBuilder(SenderStore, receiverAddress).processPreKey(receiver.kbundle)
```
SenderStore is a local store populated with the Sender's own key. It's used to retrieve the sender's Identity and Signed Keys in order to perform an initial X3DH step that primes the process.

**From SenderSession, we now have the ability to call SessionCipher and use it to encrypt out initial PreKeyWhisperMessage:**

```
SenderSession.SessionCipher.encrypt(text)
```

The resulting object is a PreKeyWhisperMessage, which a body that includes all information needed to establish a Session on the receiver's end, it's the message.body that also gets sent to the receiver at the Omemo layer. In order to decrypt the first message, the receive must establish the session on their end via the followings steps:

Instantiate a SessionCipher using the sender's address. This first requires a libsignal address object, followed by SessionCipher instantiation: (note: Libsignal code is Promise based. Proper use of the functions is exemplified in the Usage Chapter)

```
senderAddress = new SignalProtocolAddress(senderJid, senderRegistrationId)
receiverSession = new libsignal.SessionCipher(receiverStore, SenderAddress)
MsgArrayBuffer = receiverSession.decryptPreKeyWhisperMessage(body, 'binary')
Print(bufferToString(MsgArrayBuffer))
```

After which, the receiver decrypts the body of the first message, or messages if there were multiple "initial" messages from the sender, this is done with little interaction from the user as the library takes care of this step internally, using receiverSession.decryptPreKeyWhisperMessage(body, 'binary') goes on to internally establish the session by executing X3DH on the key material embedded within the body, thus finalizing session establishment.

Once both parties have their Session Key, all other messages would be decrypted using 
**receiverSession.decryptWhisperMessage** and **senderSession.decryptWhisperMessage**.

Baring book keeping considerations such as key store security and session-restoration that require serialization, this concludes session creation and initial message exchange.