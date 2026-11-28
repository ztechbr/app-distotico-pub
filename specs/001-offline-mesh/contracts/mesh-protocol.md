# Mesh Protocol MTP/1
Full baseline: ../../../docs/SDD_MeshTalk.md.
- Discovery: dedicated service UUID, minimal rotating advertising data, no permanent MAC identity.
- GATT: RX write, TX notify/indicate, negotiated MTU, per-peer serialized operations.
- Frame: version, transferId, fragmentIndex, fragmentCount, bounded total length, fragment bytes; reject inconsistent frames and expire incomplete transfers.
- Envelope: networkId, messageId, type, senderId, recipientId/groupId, createdAt, expiresAt, maxHops, ciphertext, nonce, signature. Sign canonical immutable bytes; remainingHops separate mutable relay metadata. Cap and validate it, recognizing malicious relays can misreport hops.
- Types: HELLO, HELLO_ACK, PEER_INFO, DIRECT_MESSAGE, BROADCAST_MESSAGE, DELIVERY_ACK, INVENTORY, MESSAGE_REQUEST, HEARTBEAT, TOPOLOGY_UPDATE, ROOM_ANNOUNCEMENT, TRANSPORT_ACK.
- Governance types: NETWORK_GENESIS, MONITOR_GRANT, MONITOR_REVOKE, GROUP_CREATE, GROUP_UPDATE, GROUP_CLOSE, MEMBER_GRANT, MEMBER_REVOKE, ADMIN_TRANSFER (gated by ADR).
- HELLO authenticates session transcript; fingerprint/QR verification or clearly labeled TOFU. Validate network, identity, signature, expiry, permissions, limits before applying.
- ACK transport != ACK final; final ACK signed by recipient and bound to messageId/networkId.
- Inventory paginated and bounded; prioritize revocations; no duplicate user delivery. Use retry/backoff/jitter and per-peer quotas.
- Contract tests: invalid signature, cross-network replay, malformed CBOR, oversized fragment, expired credential, concurrent revoke, duplicate receipt, restart.
Exact UUIDs, numeric encoding and canonicalization must be frozen in ADR and golden vectors before inter-device release.
