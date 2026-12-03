---
name: Wallet Handshake
description: How chat binds a player's wallet addresses through a one-shot loopback bridge, and the cryptography and safety rules the wallet code must keep.
tags:
  - agents/domain
  - area/wallet
related:
  - "[[api-keys]]"
  - "[[schema]]"
source-paths:
  - api/src/main/java/io/github/mcagentsmods/chat/api/wallet/
  - common/src/main/java/io/github/mcagentsmods/chat/common/wallet/
updated: 2026-12-03
---

# Wallet Handshake

Wallets are stored in `player_wallets` and `wallet_platform_addresses`. One handshake proves every address the browser shares, each over its own message and single-use nonce, and each becomes a wallet. Human explanation: `wiki/information/wallet-binding.md`.

## Rules and Invariants

- `AccountWallets` is the only way into the wallet store, and it checks that a wallet belongs to the acting account. The boundary is in the mod, never in the interface.
- `LocalWalletBridge` binds to `127.0.0.1` on an ephemeral port for one handshake and stops when a signature verifies. A fixed port, a retry loop or a cached instance is a defect.
- Keccak-256 is not SHA3-256. `common.wallet.Keccak256` exists because the JDK's SHA3-256 recovers the wrong Ethereum address. Never replace it with `MessageDigest`.
- The mod never handles a private key or a recovery phrase, in a field, a parameter or a log. Wallet code deals in public addresses and signatures over messages the mod chose.
- Tests sign with `TestSigner` in `common/src/testFixtures/`.
