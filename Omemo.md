Omemo wraps around libsignal and utilizes its forward secrecy attribute. On top of libsignal, Omemo specifies the following functional requirements:

## Functional Requirements
* Omemo specifies libsignal to encrypt a symmetric message key and sends that to the receiver alongside an AEAD encrypted payload. Effectively adding the attribute of Authenticity.
* Omemo specifies a lower bound on the amount of PreKeys in that storage. (#Key < 20)
* Omemo specifies a rule for Key material transport which allows file-transfer and other services via XMPP and libsignal. (prekeymessage without a payload)
* Omemo introduces a rule for Key storage on an XMPP server
* Omemo specifies XML formatting for XMPP verbs (message formatting below)

Furthermore, Omemo is XMPP specific, as in, it specifies XML to send messages over XMPP.

While libsignal allows all this as its use is open for the user, the creators of Omemo specify this and enshrine it as a XEP. Libsignal is primarily a forward secrecy protocol, while Omemo's contribution is Authenticated encryption.

To reiterate and make clear, functionally, Omemo's main contribution is encrypting a message using AES-GCM with a symmetric key, which introduces authentication to messages sent using libsignal, as libsignal on its own is a double ratchet that focuses on forward secrecy. This makes Omemo a protocol that offers Authenticated Forward Secrecy.

Omemo's interaction with an XMPP capable server are yet to implemented pending a rework of the existing code, the nature of the work is specified in the Future Work chapter. This comment will be modified accordingly when changes are made.

Below are Omemo's Message formats with annotations to each one. 

Publishing a bundle to an XMPP server, this should be the first step performed after a Bundle is created. This step is followed by announcing support by adding an own device Id to the devices namespace.
```
<iq from='juliet@capulet.lit' type='set' id='announce2'>
  <pubsub xmlns='http://jabber.org/protocol/pubsub'> <-- XMPP pubsub verb
    <publish node='eu.siacs.conversations.axolotl.bundles:31415'> <-- publish bundle for device 31315
      <item>
        <bundle xmlns='eu.siacs.conversations.axolotl'> <-- Omemo top namespace
          <signedPreKeyPublic signedPreKeyId='1'>
            BASE64ENCODED...
          </signedPreKeyPublic>
          <signedPreKeySignature>
            BASE64ENCODED...
          </signedPreKeySignature>
          <identityKey>
            BASE64ENCODED...
          </identityKey>
          **<prekeys>**
            <preKeyPublic preKeyId='1'>
              BASE64ENCODED...
            </preKeyPublic>
            <preKeyPublic preKeyId='2'>
              BASE64ENCODED...
            </preKeyPublic>
            <preKeyPublic preKeyId='3'>
              BASE64ENCODED...
            </preKeyPublic>
            <!-- ... -->
          </prekeys>
        </bundle>
      </item>
    </publish>
  </pubsub>
</iq>
```

Anouncing support to an XMPP server by issuing a pubsub for a device ID to the namespace eu.siacs.conversations.axolotl.devicelist, concatenting its entry to an existing list if one exists, or creating a new one.

The example below adds a new device entry to the namespace:
```
<iq from='juliet@capulet.lit' type='set' id='announce1'>
  <pubsub xmlns='http://jabber.org/protocol/pubsub'>
    <publish node='eu.siacs.conversations.axolotl.devicelist'>
      <item>
        <list xmlns='eu.siacs.conversations.axolotl'>
          <device id='12345' />
        </list>
      </item>
    </publish>
  </pubsub>
</iq>
```

Adding a device to an existing list is similar to the above code, we merely re-publish a new XML, adding a device entry to the list:

```
<iq from='juliet@capulet.lit' type='set' id='announce1'>
  <pubsub xmlns='http://jabber.org/protocol/pubsub'>
    <publish node='eu.siacs.conversations.axolotl.devicelist'>
      <item>
        <list xmlns='eu.siacs.conversations.axolotl'>
          <device id='12345' />
          <device id='31415' /> <---- new device, whose bundle was pushed to the PEP node.
        </list>
      </item>
    </publish>
  </pubsub>
</iq>
```