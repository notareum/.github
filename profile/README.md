<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
    <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="400" />
  </picture>
</p>

<h3 align="center">The Trust Layer for Web3</h3>

<p align="center">
  Open protocol for verified blockchain resource sharing.<br />
  One file format. Every chain. Cryptographically verifiable.
</p>

<p align="center">
  <a href="https://notareum.com">Website</a> &middot;
  <a href="https://app.notareum.com">App</a> &middot;
  <a href="https://docs.notareum.com">Docs</a> &middot;
  <a href="https://github.com/notareum/whitepaper">Whitepaper</a> &middot;
  <a href="https://github.com/notareum/protocol">Protocol Spec</a>
</p>

---

## What is Notareum?

Notareum is a **Universal Transfer Interface (UTI)** protocol that replaces error-prone copy-paste address sharing with verifiable `.nota` files: portable, cryptographically signed containers for any blockchain resource.

A `.nota` file can represent a wallet address, smart contract, transaction hash, NFT, or IPFS content identifier. It carries chain context, verification status, and a cryptographic signature that proves the resource is exactly what it claims to be.

The protocol is secured by a decentralized network of staked validators who attest to resource authenticity, governed by the **$NOTA** token.

## How it works

```
alice.nota
├── type: "address"
├── chain: { name: "ethereum", chainId: 1 }
├── resource: { identifier: "0xd8dA...6045", name: "Alice" }
├── verification: { status: "verified", level: "enhanced" }
└── signature: { algorithm: "ECDSA", ... }
```

Your wallet parses the `.nota` file, verifies the signature and on-chain attestations, and displays: **"Verified: Alice (ETH)"** before you send a single wei.

## Repositories

| Repository | Description |
|:--|:--|
| [`protocol`](https://github.com/notareum/protocol) | Versioned protocol specification (the constitution) |
| [`contracts`](https://github.com/notareum/contracts) | Solidity smart contracts (Registry, Verification Engine, Staking, Governance) |
| [`sdk`](https://github.com/notareum/sdk) | SDK umbrella linking all language implementations |
| [`notareum-ts-sdk`](https://github.com/notareum/notareum-ts-sdk) | TypeScript SDK (`@notareum/sdk`) |
| [`notareum-py-sdk`](https://github.com/notareum/notareum-py-sdk) | Python SDK (`notareum`) |
| [`notareum-rs-sdk`](https://github.com/notareum/notareum-rs-sdk) | Rust SDK (`notareum`, alpha) |
| [`dapp`](https://github.com/notareum/dapp) | Reference dApp ([app.notareum.com](https://app.notareum.com)) |
| [`docs`](https://github.com/notareum/docs) | Protocol documentation ([docs.notareum.com](https://docs.notareum.com)) |
| [`whitepaper`](https://github.com/notareum/whitepaper) | Protocol whitepaper (LaTeX) |
| [`website`](https://github.com/notareum/website) | notareum.com |

## Quick Start

**TypeScript** (protocol v1.1)
```typescript
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// Create a .nota file by minting it through the registry
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: "0x...",
});

// Ask staked validators to verify it
await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
```

**Python** (protocol v1.0)
```python
from notareum import Notareum

ntm = Notareum(provider=w3, contracts={...})

nota = ntm.nota.create(type="address", chain_id=1, chain_name="ethereum", identifier="0x...")
signed = nota.sign(private_key)
```

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   SDK Layer                      │
│  TypeScript  ·  Python  ·  Rust  ·  Go  · ...   │
├─────────────────────────────────────────────────┤
│                Smart Contracts                   │
│  Registry · Verification Engine · Staking        │
│  NOTA Token · veNOTA · Fee Manager               │
├─────────────────────────────────────────────────┤
│              Validator Network                   │
│  Staked validators attest to resource identity   │
├─────────────────────────────────────────────────┤
│              .nota File Format                   │
│  Portable · Signed · Chain-aware · Verifiable    │
└─────────────────────────────────────────────────┘
```

## SDK Coverage

Each SDK provides four core modules per the protocol specification:

1. **Parser**: read, write, and validate `.nota` files
2. **Signer**: generate and verify cryptographic signatures (EIP-712 in protocol v1.1, EIP-191 in v1.0)
3. **Verifier**: interact with on-chain verification contracts
4. **UI Components**: plug-in components for wallet and application interfaces

| SDK | Core | Clients | Tests |
|:----|:----:|:-------:|:-----:|
| TypeScript | ✅ | ✅ | 664 |
| Python | ✅ | ✅ | 189 |
| Rust | ✅ | alpha | 127 |
| Go | planned | planned | -- |
| Swift | planned | planned | -- |
| Kotlin | planned | planned | -- |

The TypeScript SDK implements protocol v1.1. The Python and Rust SDKs implement v1.0, and files do not cross between the two versions.

## Contributing

Notareum is MIT-licensed and open to contributions. Every repository accepts pull requests.

Before contributing:
- Read the [protocol specification](https://github.com/notareum/protocol) to understand the system
- Check the repository-specific README for setup instructions
- All implementations must pass cross-language test vectors for parity

## License

All Notareum repositories are released under the [MIT License](https://opensource.org/licenses/MIT).

Notareum is a public good protocol. Open source, open freedom, open everything.
