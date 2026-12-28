<p align="center"><a href="https://atveno.ai">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atveno/.github/main/profile/assets/banner-dark.png">
    <img alt="Atveno" src="https://raw.githubusercontent.com/atveno/.github/main/profile/assets/banner-light.png" width="100%">
  </picture>
</a></p>

<p align="center">
  <a href="https://atveno.ai">Website</a> •
  <a href="https://docs.atveno.ai/en/intro">Docs</a> •
  <a href="https://atveno.ai/whitepaper">Whitepaper</a> •
  <a href="https://scan.atveno.ai">Explorer</a> •
  <a href="https://faucet.atveno.ai">Faucet</a>
</p>

Atveno is an independent Layer 1 blockchain with its own proof-of-work consensus, PoDW (Proof of Dyadic Work), and an EVM-compatible execution layer. The public Testnet is live.

## What makes Atveno different

- **AI computation inside the work.** The work algorithm, [TensynHash](https://docs.atveno.ai/en/learn/tensynhash), includes AI-related computation and QM5, a five-qubit circuit simulated on classical hardware.
- **Two targets per solution.** In [PoDW](https://docs.atveno.ai/en/learn/tensynhash/targets), a fixed gate screens candidates first, and only the second target follows network difficulty.
- **Every node checks everything.** Full nodes [recompute all the work](https://docs.atveno.ai/en/learn/tensynhash/verification) and execute each block themselves, and accept no intermediate result from the miner.
- **Light verification.** The [light verifier](https://docs.atveno.ai/en/learn/light) checks headers and proofs locally, and needs matching answers from at least two independent providers.
- **EVM-compatible.** Solidity contracts, common wallets and standard JSON-RPC work once they are [set up for Atveno](https://docs.atveno.ai/en/build/differences).

## Start here

| I want to | Start with | Go deeper |
| :--- | :--- | :--- |
| Deploy a contract | [Quickstart](https://docs.atveno.ai/en/build) | [EVM Compatibility](https://docs.atveno.ai/en/build/differences), [JSON-RPC](https://docs.atveno.ai/en/reference) |
| Mine on a GPU or CPU | [atveno-miner](https://github.com/atveno/atveno-miner) | [Mining Overview](https://docs.atveno.ai/en/nodes) |
| Contribute NVIDIA GPUs | [Apply to Compute Pioneers](https://atveno.ai/pioneer/apply) | [About the pilot](https://docs.atveno.ai/en/nodes/compute-pioneer) |
| Understand the protocol | [Architecture Overview](https://docs.atveno.ai/en/learn) | [Technical Design](https://docs.atveno.ai/en/intro/design), [Whitepaper](https://atveno.ai/whitepaper) |
| Build with an AI assistant | [Use the docs with AI](https://docs.atveno.ai/en/build/ai) | [llms.txt](https://docs.atveno.ai/llms.txt) |

## Testnet

| Network name | Atveno Testnet |
| :--- | :--- |
| Chain ID | `20261117` (`0x13528fd`) |
| RPC | `https://rpc-testnet.atveno.ai` |
| Currency | `ATV` |
| Block explorer | [scan.atveno.ai](https://scan.atveno.ai) |
| Faucet | [faucet.atveno.ai](https://faucet.atveno.ai) |
| Target block time | About 10.6 seconds |
| Solidity EVM version | `london` |

1. Add the network to any EVM wallet that supports custom networks.
2. Claim test ATV from the [faucet](https://faucet.atveno.ai) to pay gas.
3. Compile for `london` and deploy. The [Quickstart](https://docs.atveno.ai/en/build) covers each step.

The Testnet may be upgraded or reset, and a reset sets balances to zero. [Network Information](https://docs.atveno.ai/en/intro/network) always has the current values.

## Project status

| Stage | Status |
| :--- | :--- |
| Development and testing | Completed |
| Public Testnet | In progress |
| Mainnet | Planned |

Application-level AI services are planned and not available yet. [Vision & Roadmap](https://docs.atveno.ai/en/intro/vision) lists what is implemented today.

## Community

- **Chat:** [Discord](https://discord.com/invite/aCuKY5AUte), [Telegram](https://t.me/+-R7ioP6XKeRkYjc9)
- **Updates:** [X](https://x.com/atveno_labs), [Medium](https://medium.com/@atveno), [YouTube](https://www.youtube.com/@atvenolabs)
- **Feedback:** [Report a bug](https://docs.atveno.ai/en/participate/bug-reports), [suggest an improvement](https://docs.atveno.ai/en/participate/feedback)

## Security

Report vulnerabilities privately, as described in the [security policy](https://github.com/atveno/.github/blob/main/SECURITY.md).

Download Atveno software only from [github.com/atveno](https://github.com/atveno). The team will never ask for your private keys or recovery phrase, or ask you to send funds.
