### Specifications

Omemo wraps around libsignal and utilizes its forward secrecy attribute. On top of libsignal, Omemo specifies the following specifications:

## Omemo's specifications

* Omemo specifies libsignal to encrypt a symmetric MessageKey and sends that to the receiver alongside an AEAD encrypted payload. Effectively adding the attribute of Authenticity.
* Omemo specifies a lower bound on the amount of PreKeys in that storage. (#Key < 20)
* Omemo specifies a rule for Key material transport which allows file-transfer and other services via XMPP and libsignal. (prekeymessage without a payload)
* Omemo introduces a rule for Key storage on an XMPP server
* Omemo specifies XML formatting for XMPP verbs (message formatting below)

Most of the above, bar the XML and PEP storage, are recommended usage of the libsignal library.[video link][0]

[0]:https://www.youtube.com/watch?v=7WnwSovjYMs

Furthermore, Omemo is XMPP specific, as in, it specifies XML to send messages over XMPP.

While libsignal allows all this as its use is open for the user, the creators of Omemo specify this and enshrine it as a XEP. Libsignal is primarily a forward secrecy protocol and identity/session authentication, while Omemo's contribution is Authenticated encryption for symmetric message encryption. Again, this is recommended use by [0].

To reiterate and make clear, functionally, Omemo's main contribution is encrypting a message using AES-GCM with a symmetric key, which introduces authentication to messages sent using libsignal, as libsignal on its own is a double ratchet that focuses on forward secrecy and only authenticates the recipient once upon session initiation. This makes Omemo a protocol that offers Authenticated Forward Secrecy, while maintaining deniability/repudiation, since participant signatures are only involved in the initial X3DH procedure.

### Cryptographic attributes

#### Forward Secrecy
Afforded by the Libsignal double ratchet
#### Repudiation
Non-repudiation is not a desirable attribute. For that reason signatures are only involved in the initial key agreement, and are kept out of the exchange that follows.
#### Authenticated
Afforded by GCM-AES GMAC Authenticated Encryption with Additional Data (AEAD) as recommended by libsignal and specified in Omemo. Also an attribute of Trust On First Use (TOFU), where libsignal involves the signedKey in the initial X3DH agreement to authenticate both parties to each other.

### XMPP Message Formatting

Below are Omemo's Message formats with annotations to each one. 

##### 1
The first step is publishing a bundle to an XMPP server, this step is followed by announcing support by adding an own device Id to the devices namespace.

Furthermore, we assume that users are subscribed to each other, this is needed for updates/discovery events.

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
          <prekeys>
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

##### 2 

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

##### 3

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

care must be taken when multiple devices try to add themselves to the list. updating overwrites the old XML with the published one - a device must check if its update was successful, and if not, assume a race condition and behave accordingly. (suggestion: republishing with a timer and further checks)

##### 4

Discovering support is a broadcast issued by users to their subscribed participants/friendslist.

```
<message from='juliet@capulet.lit'
         to='romeo@montague.lit'
         type='headline'
         id='update_01'>
  <event xmlns='http://jabber.org/protocol/pubsub#event'>
    <items node='eu.siacs.conversations.axolotl.devicelist'>
      <item>
        <list xmlns='eu.siacs.conversations.axolotl'>
          <device id='12345' />
          <device id='31415' /> <-- Juliet lets Romeo know she is Omemo capable, and/or she added a device.
        </list>
      </item>
    </items>
  </event>
</message>
```

NOTE: Please pay attention to the 5th line as it specifies that this message is a prekey message with <key prekey="true", this lets Juliet know which libsignal decrypt function to use in order to decrypt the message.

##### 5 

In order to Romeo to establish a Session with Juliet, he must fetch her bundle and extract a *public bundle* record to instantiate libsignal with, we only show the XMPP request here:

```
<iq type='get'
    from='romeo@montague.lit'
    to='juliet@capulet.lit'
    id='fetch1'>
  <pubsub xmlns='http://jabber.org/protocol/pubsub'>
    <items node='eu.siacs.conversations.axolotl.bundles:31415'/> <-- retrieves specific device bundle
  </pubsub>
</iq>
```

##### 6

In order to send a message, Romeo goes through the steps described above, and compiles the following XML:


```
<message to='juliet@capulet.lit' from='romeo@montague.lit' id='send1'>
  <encrypted xmlns='eu.siacs.conversations.axolotl'>
    <header sid='27183'>
      <key rid='31415'>BASE64ENCODED...</key> <-- AES-GCM Key, assumes an established session
      <key prekey="true" rid='12321'>BASE64ENCODED...</key> <-- Establishing a session with a different device Juliet may have on her list and is tagged as active.
      <!-- ... -->
      <iv>BASE64ENCODED...</iv> <-- IV used with GCM
    </header>
    <payload>BASE64ENCODED</payload> <-- The encrypted message
  </encrypted>
  <store xmlns='urn:xmpp:hints'/>
</message>
```
##### 7

Romeo might want to send a file, an image, a heartbeat, or instantiate the session on different devices that Alice my have online, after establishing a session on only one. These messages are similar to the above, but lack a GCM ciphertext payload.

```
<encrypted xmlns='eu.siacs.conversations.axolotl'>
  <header sid='27183'>
    <key rid='31415'>BASE64ENCODED...</key> 
    <key prekey="true" rid='12321'>BASE64ENCODED...</key>
    <!-- ... -->
    <iv>BASE64ENCODED...</iv>
  </header>
</encrypted>
```