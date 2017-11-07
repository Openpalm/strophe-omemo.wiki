## Glossary of terms used in this wiki:

|     Term       |                     Definition                     |
|:----------------|:----------------------------------------------------|
| KeyPair        | A 32/32 byte priv/pub curve25519-donna KeyPair     |
| X3DH           | Extended Deffie Hellman, more at https://signal.org/docs/specifications/x3dh/ |
| ECDH           | Elliptic Curve Deffie Hellman                      |

| XEdDSA         | Signing function using Deffie Hellman keys, more at https://signal.org/docs/specifications/xeddsa/        |

| RootKey        | A 32 byte key derived from a shared secret, used to derive the ChainKey |

| ChainKey       | A 32 byte key derived from a RootKey secret, Used to encrypt/send decrypt/receive Libsignal messages       |

| Session Key    | Result of X3DH, shared secret                      |
| KDF            | Key Derivation Function, Used in Libsignal to derive RootKeys and ChainKeys |
| IdentityKey    | A long term KeyPair used to authentication a device|
| SignedKey      | A long term KeyPair used in authentication a device|
| Signature      | The result of signing a *SignedKey* with an IdentityKey, XEdDSA output |
| PreKey         | A KeyPair used in session instantiation, Ephemeral and Session Specific, deleted after use |
| ChainKey       | A KeyPair derived from a RootKey                   |
| MessageKey     | AES-256 Key used in AES-GCM                        |
| Ephemeral Key  | A randomly generated KeyPair used in X3DH          |
| KeyId          | an integer identifying a KeyPair                   |
| RegistrationId | Registration ID required by Libsignal, an integer. |
| DeviceID       | Device ID as specified in XEP 0384                 |
| JID            | Jabber Identifier                                  |
| A \|\| B       | A concatenation of byte sequences A and B.         |
| Store          | A JSON object which is used to store keys          |
| Bundle         | A record containing keys                           |
| Public Bundle  | A record containing the public parts of keys       |
| PEP            | Key-Value store on an XMPP server, XEP-016         |

                                                          
If while reading you encounter any terms you think should be included in this glossary, please open an issue.