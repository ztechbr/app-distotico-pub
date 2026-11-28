# Data Model
| Entity | Key | Essential fields |
|---|---|---|
| Network | networkId | rootPublicKey, name, genesisEventId |
| Group | networkId + groupId | name, creatorId, accessPolicy, status, keyEpoch |
| Peer | networkId + peerId | publicKeys, nickname, trust, lastSeen |
| Membership | networkId + groupId + peerId | role, status, grantEvent |
| AdminCredential | networkId + serial | subjectKey, scopes, expiry, issuerSignature |
| GovernanceEvent | networkId + eventId | issuer, counter, causalRefs, type, payload, signature |
| Revocation | networkId + serial | eventId, issuer |
| Message | networkId + messageId | sender, recipient/group, ciphertext, expiry, status |
| RelayQueue | networkId + messageId | remainingHops, nextAttempt, expiry |
| DeliveryReceipt | networkId + messageId + recipient | signature, status |

Unique indices for deduplication; transactional event append and projection rebuild; bounded quarantine for missing dependencies. Never store raw administrative passwords. Sensitive history encrypted at rest; keys protected by Keystore. Group keys separated by epoch. Room migrations and deletion/retention tests required.
