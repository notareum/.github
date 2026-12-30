<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" />
    <img src="https://raw.githubusercontent.com/notareum/.github/main/assets/lockup_horizontal_light.png" alt="Notareum" width="400" />
  </picture>
</p>

<h3 align="center">The Trust Layer for Web3</h3>

<p align="center">
  An open protocol for sharing blockchain resources as verified files.<br />
  One file format. Every chain. Cryptographically verifiable.
</p>

<p align="center">
  <a href="https://notareum.com">Website</a> ·
  <a href="https://app.notareum.com">App</a> ·
  <a href="https://docs.notareum.com">Docs</a> ·
  <a href="https://notareum.com/whitepaper">Whitepaper</a> ·
  <a href="https://github.com/notareum/protocol">Protocol spec</a>
</p>

---

## What is Notareum?

Sending crypto still means copying a long string from one app and pasting it into another, and trusting that nothing changed it on the way. A wrong character or a swapped address is irreversible.

Notareum replaces the copied string with a file. A **`.nota` file** is a small, portable container for a blockchain resource: a wallet address, a smart contract, a transaction, an NFT, or an IPFS CID. It carries the chain it belongs to, who issued it, and the issuer's signature, and it is recorded on-chain from the moment it is created. A wallet or exchange that receives one can check it before the user sends anything.

Notareum calls this a **Universal Transfer Interface**: one verifiable way to hand over any on-chain resource, on any chain.

## How it works

```mermaid
flowchart LR
    A[Compose] --> B[Sign<br/>EIP-712]
    B --> C{Conformance<br/>Gate}
    C -- refused --> X[No file]
    C -- minted --> D[Registered]
    D -. optional .-> E[Validators attest]
    E --> F[Socially verified]
```

1. **Mint.** An issuer composes the content and signs it. The mint transaction passes it through the on-chain Conformance Gate, which admits only content that is well formed, authentically signed, and free of deceptive constructions. What passes becomes a `.nota` file with a registry record. What fails never becomes a file.
2. **Share.** The file travels like any other: by message, email, or download.
3. **Check.** The recipient's wallet reads the file strictly, recomputes its identifiers, checks the signature, and asks the registry what it knows. It shows the user exactly what has been established and nothing more.
4. **Verify, if it matters.** An issuer can ask staked validators to attest to a file. If a quorum approves, the file is **socially verified** and becomes the canonical file for its resource. Validators who attest dishonestly can be disputed and slashed.

Registered is not verified. Every `.nota` file is registered; only a file that validators approved is verified, and readers are required to show the difference.

## Repositories

**Protocol**

| Repository | Description |
| :-- | :-- |
| [`protocol`](https://github.com/notareum/protocol) | The versioned specification. Start here for the exact rules. |
| [`contracts`](https://github.com/notareum/contracts) | Solidity contracts: registry, Conformance Gate, verification engine, staking, slashing, fees, NOTA, veNOTA. |
| [`core`](https://github.com/notareum/core) | Reference implementation of the `.nota` format in TypeScript. |

**SDKs**

| Repository | Package | Protocol |
| :-- | :-- | :-- |
| [`notareum-ts-sdk`](https://github.com/notareum/notareum-ts-sdk) | [`@notareum/sdk`](https://www.npmjs.com/package/@notareum/sdk) on npm | v1.1 |
| [`notareum-py-sdk`](https://github.com/notareum/notareum-py-sdk) | `notareum`, installed from source | v1.0 |
| [`notareum-rs-sdk`](https://github.com/notareum/notareum-rs-sdk) | `notareum`, installed from source | v1.0 |
| [`sdk`](https://github.com/notareum/sdk) | Umbrella repository linking the three as submodules | |

**Applications and docs**

| Repository | Description |
| :-- | :-- |
| [`dapp`](https://github.com/notareum/dapp) | The reference dApp at [app.notareum.com](https://app.notareum.com): `.nota` files, verification, staking, and governance. |
| [`usecases-and-examples`](https://github.com/notareum/usecases-and-examples) | Ten worked use cases, from address sharing to institutional treasuries. Written for the 1.x SDK. |
| [`docs`](https://github.com/notareum/docs) | Source of [docs.notareum.com](https://docs.notareum.com). |
| [`website`](https://github.com/notareum/website) | Source of [notareum.com](https://notareum.com). |

## Quick start

```bash
npm install @notareum/sdk ethers
```

```ts
import { Notareum, VerificationLevel } from "@notareum/sdk";

const ntm = Notareum({ provider, signer, contracts });

// Create a .nota file by minting it.
const minted = await ntm.nota.create({
  type: "address",
  chainName: "ethereum",
  chainId: 1,
  identifier: await signer.getAddress(),
  name: "Treasury",
});

// Read a file someone sent you, and learn what may be said about it.
const { file, standing } = await ntm.nota.verify(bytes);
console.log(standing.label); // "Registered. Not socially verified."

// Ask validators to attest to it.
await ntm.verification.requestVerification(minted.notaId, VerificationLevel.BASIC);
```

The [TypeScript SDK README](https://github.com/notareum/notareum-ts-sdk#readme) walks through the whole flow.

## Where things stand

| | |
| :-- | :-- |
| **Specification** | v1.1, which introduces the binary container and minting, is the active version. It supersedes v1.0. |
| **Contracts** | Implement v1.1. Deployed on [four testnets](https://docs.notareum.com/reference/contract-addresses), not on mainnet. |
| **TypeScript SDK** | 2.x implements v1.1 and is on npm. 1.x implements v1.0. |
| **Python and Rust SDKs** | Implement v1.0. Not yet ported to v1.1. |

## The NOTA token

`$NOTA` is the protocol's utility and governance token. Validators stake it to earn the right to attest, issuers pay verification and alias fees in it, and holders lock it as **veNOTA** to vote on protocol parameters. The [token page](https://notareum.com/token) and the [whitepaper](https://notareum.com/whitepaper) cover the economics.

## Contributing

Contributions are welcome in every public repository.

- Read the [protocol specification](https://github.com/notareum/protocol) to understand the system. A change to the rules starts there.
- Each repository's README has its own setup and conventions.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/).

Found a vulnerability? Please email **security@notareum.com** instead of opening an issue.

## License

The protocol, contracts, and SDKs are released under the [MIT License](https://opensource.org/licenses/MIT). See the `LICENSE` file in each repository.
