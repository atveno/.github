<p align="center">
  <a href="https://atveno.ai">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/atveno/.github/main/profile/assets/banner-dark.png">
      <img alt="Atveno: open infrastructure for verifiable intelligence" src="https://raw.githubusercontent.com/atveno/.github/main/profile/assets/banner-light.png" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://atveno.ai"><b>Website</b></a> ·
  <a href="https://docs.atveno.ai/en/intro"><b>Docs</b></a> ·
  <a href="https://atveno.ai/whitepaper"><b>Whitepaper</b></a> ·
  <a href="https://scan.atveno.ai"><b>Explorer</b></a> ·
  <a href="https://faucet.atveno.ai"><b>Faucet</b></a> ·
  <a href="https://discord.com/invite/aCuKY5AUte"><b>Discord</b></a> ·
  <a href="https://x.com/atveno_labs"><b>X</b></a>
</p>

Atveno is an independent Layer 1 blockchain with its own consensus, PoDW (Proof of Dyadic Work), and an EVM-compatible execution layer. Miners produce Work with TensynHash, and every full node recomputes that Work and checks each block itself.

**The public Testnet is live.** It may be upgraded or reset, and a reset sets balances to zero.

## Start here

| I want to | Go to |
| --- | --- |
| Deploy a contract | [Quickstart](https://docs.atveno.ai/en/build), then [EVM Compatibility](https://docs.atveno.ai/en/build/differences) for the compiler settings |
| Mine on a GPU or CPU | [atveno-miner](https://github.com/atveno/atveno-miner) and the [mining guide](https://docs.atveno.ai/en/nodes/atveno-miner) |
| Contribute NVIDIA GPUs | [Compute Pioneers](https://atveno.ai/pioneer/apply), a pilot program by application |
| Get test ATV | [Faucet](https://faucet.atveno.ai) |
| Look up a block or transaction | [Block explorer](https://scan.atveno.ai) |
| Understand the protocol | [Whitepaper](https://atveno.ai/whitepaper) and [Architecture Overview](https://docs.atveno.ai/en/learn) |

## Connect to the Testnet

| Field | Value |
| --- | --- |
| Network name | `Atveno Testnet` |
| RPC URL | `https://rpc-testnet.atveno.ai` |
| Chain ID | `20261117` (`0x13528fd`) |
| Currency symbol | `ATV` |
| Block explorer | `https://scan.atveno.ai` |

Check the connection:

```bash
curl -s https://rpc-testnet.atveno.ai \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
# {"jsonrpc":"2.0","id":1,"result":"0x13528fd"}
```

[Network Information](https://docs.atveno.ai/en/intro/network) always has the current values.

## How it works

- **PoDW consensus.** Nodes follow the valid chain with the most accumulated difficulty. [Consensus](https://docs.atveno.ai/en/learn/consensus)
- **TensynHash.** The work algorithm combines AI-related computation with QM5, a five-qubit circuit simulated on classical hardware. [TensynHash](https://docs.atveno.ai/en/learn/tensynhash)
- **EVM execution.** Solidity contracts, common EVM wallets and standard JSON-RPC work once they are set up for Atveno. [Build](https://docs.atveno.ai/en/build)
- **Light verification.** Headers and account, storage, transaction and receipt proofs can be verified locally. [Light Client & Proofs](https://docs.atveno.ai/en/learn/light)

## Roadmap

| Stage | Status |
| --- | --- |
| Development and testing | Completed |
| Public Testnet | In progress |
| Mainnet | Planned |

[Vision & Roadmap](https://docs.atveno.ai/en/intro/vision) lists what is implemented and what is planned.

## Community and security

Follow [X](https://x.com/atveno_labs), [Medium](https://medium.com/@atveno) and [YouTube](https://www.youtube.com/@atvenolabs), or ask questions on [Discord](https://discord.com/invite/aCuKY5AUte) and [Telegram](https://t.me/+-R7ioP6XKeRkYjc9).

Report vulnerabilities privately, as described in the [security policy](https://github.com/atveno/.github/blob/main/SECURITY.md).

> [!WARNING]
> Download Atveno software only from [github.com/atveno](https://github.com/atveno). The team will never ask for your private keys or recovery phrase, or ask you to send funds. All official channels are listed on the [community page](https://docs.atveno.ai/en/participate/community).
