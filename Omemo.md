Omemo wraps around libsignal and utilizes its forward secrecy attribute. In a sense, Omemo, beyond the fact it's an XML/XMPP spec, is libsignal for XMPP with the following additions:

1. Omemo uses libsignal to encrypt a symmetric message key and sends that to the receiver alongside an AES-GCM encrypted payload. Effectively adding the attribute of authenticity.
2. Omemo introduces a rule for prekey generation and storage. (100 prekeys, PEP. Signal uses a Signal Server hosted on S3)
3. Omemo introduces a lower bound on the amount of prekeys in that storage. (refresh @ #Key < 20)
4. Omemo specifies a rule for Key material transport which allows file-transfer and other services via XMPP and libsignal. (empty payload, prekeymessage)

Furthermore, Omemo is XMPP specific, as in, it specifies XML to send messages over XMPP.

While libsignal allows all this, the creators of Omemo specify this and enshrine it as a XEP. Libsignal is primarily a forward secrecy protocol, while Omemo's contribution is Authenticated encryption.

To reiterate and make clear, functionally, Omemo's main contribution is encrypting a message using AES-GCM with a symmetric key, which introduces authentication to messages sent using libsignal, as libsignal on its own is a double ratchet that focuses on forward secrecy. This makes Omemo a protocol that offers Authenticated Forward Secrecy.

Below are Omemo's Message formats and Rules according to the current XEP verson specified in the Introduction chapter (they will be updated if future updates occur and/or code is changed):



