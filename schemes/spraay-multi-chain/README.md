# Spraay Multi-Chain Settlement Scheme

> **Status:** Draft  
> **Author:** LP ([@plagtech](https://github.com/plagtech))  
> **Version:** 0.1.0  
> **License:** Apache-2.0  

## Overview

This scheme extends the A2A x402 payment flow to support **multi-chain settlement** via the [Spraay Protocol](https://spraay.app) gateway. Instead of settling exclusively on a single EVM network, a merchant agent can advertise settlement across **15 chains** — and a client agent can select the chain that best fits its treasury, gas conditions, or compliance requirements.

Spraay acts as a **settlement backend** behind the standard x402 `payment-required → payment-submitted → payment-completed` flow. The scheme does not replace any core x402 primitives; it adds a `chain_selection` negotiation step within the existing message types and provides a gateway URL that handles facilitator verification and on-chain settlement across supported networks.

## Supported Networks

| CAIP-2 Identifier | Chain | Native Settlement Asset |
|---|---|---|
| `eip155:8453` | Base | USDC |
| `eip155:1` | Ethereum | USDC |
| `eip155:42161` | Arbitrum One | USDC |
| `eip155:137` | Polygon | USDC |
| `eip155:56` | BNB Chain | USDT |
| `eip155:43114` | Avalanche C-Chain | USDC |
| `eip155:130` | Unichain | USDC |
| `eip155:1101` | Plasma (zkEVM) | USDC |
| `eip155:60808` | BOB | USDC |
| `solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp` | Solana | USDC |
| `bittensor:finney` | Bittensor | TAO |
| `stacks:1` | Stacks | STX |
| `bip122:000000000019d6689c085ae165831e93` | Bitcoin | BTC |
| `xrpl:0` | XRP Ledger | XRP |
| `stellar:pubnet` | Stellar | USDC |

## Payment Flow

The flow follows the standard A2A x402 three-step exchange with an extended `paymentDetails` object:

```
Client Agent                    Spraay Gateway (Merchant)
     |                                    |
     |  1. Send Task / Request Service    |
     |----------------------------------->|
     |                                    |
     |  2. payment-required               |
     |    (includes supported_chains[],   |
     |     price_per_chain{}, gateway_url)|
     |<-----------------------------------|
     |                                    |
     |  3. payment-submitted              |
     |    (includes selected_chain,       |
     |     signed payment payload)        |
     |----------------------------------->|
     |                                    |
     |    [Gateway verifies signature,    |
     |     settles on selected chain]     |
     |                                    |
     |  4. payment-completed              |
     |    (includes tx_hash, chain,       |
     |     block_explorer_url)            |
     |<-----------------------------------|
     |                                    |
     |  5. Task Result / Service Output   |
     |<-----------------------------------|
```

### Step 2: `payment-required` (Extended)

The merchant agent's `payment-required` message includes a `spraay_multi_chain` object within `paymentDetails`:

```json
{
  "type": "payment-required",
  "paymentDetails": {
    "scheme": "spraay-multi-chain",
    "version": "0.1.0",
    "gateway_url": "https://gateway.spraay.app",
    "facilitator": "0xAd62f03C7514bb8c51f1eA70C2b75C37404695c8",
    "supported_chains": [
      {
        "network": "eip155:8453",
        "asset": "USDC",
        "asset_address": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
        "price": "0.04"
      },
      {
        "network": "eip155:42161",
        "asset": "USDC",
        "asset_address": "0xaf88d065e77c8cC2239327C5EDb3A432268e5831",
        "price": "0.04"
      },
      {
        "network": "solana:5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp",
        "asset": "USDC",
        "asset_address": "EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v",
        "price": "0.04"
      }
    ],
    "protocols": ["x402", "mpp"],
    "mcp_endpoint": "https://spraay-x402-mcp--plagtech.run.tools",
    "description": "OpenAI-compatible chat via 200+ models"
  }
}
```

### Step 3: `payment-submitted` (Extended)

The client agent selects a chain from `supported_chains` and signs the payment:

```json
{
  "type": "payment-submitted",
  "paymentDetails": {
    "scheme": "spraay-multi-chain",
    "selected_chain": "eip155:8453",
    "payment": {
      "x402Version": 1,
      "payload": "<base64-encoded-signed-payment>"
    }
  }
}
```

### Step 4: `payment-completed` (Extended)

```json
{
  "type": "payment-completed",
  "paymentDetails": {
    "scheme": "spraay-multi-chain",
    "settled_chain": "eip155:8453",
    "tx_hash": "0xabc123...",
    "block_explorer_url": "https://basescan.org/tx/0xabc123...",
    "amount": "0.04",
    "asset": "USDC",
    "facilitator": "0xAd62f03C7514bb8c51f1eA70C2b75C37404695c8"
  }
}
```

## Protocol Compatibility

Spraay's gateway supports two payment protocols that a client agent can use:

| Protocol | Header | Spec |
|---|---|---|
| **x402** | `X-PAYMENT` | [Coinbase x402](https://github.com/coinbase/x402) |
| **MPP** | `X-MPP-PAYMENT` | [Stripe MPP](https://www.mppscan.com) |

The gateway's `protocolDetector` middleware inspects incoming headers and routes to the appropriate verification path. Both protocols resolve to the same on-chain settlement — the choice is transparent to the merchant agent's service logic.

## Integration Surfaces

Spraay exposes three integration surfaces that AP2-aware agents can use:

### 1. Direct HTTP Gateway
```
https://gateway.spraay.app/api/v1/{endpoint}
```
Standard x402/MPP headers. Returns 402 with payment requirements, settles on payment submission. 76+ paid endpoints across 19 categories.

### 2. MCP Server (Smithery)
```
https://spraay-x402-mcp--plagtech.run.tools
```
93 tools registered on [Smithery](https://smithery.ai/servers/Plagtech/Spraay-x402-mcp). Compatible with any MCP client (Claude Desktop, Cursor, ADK, Strands, etc.).

### 3. MPPScan Registry
```
https://www.mppscan.com/server/bfe04c362908c0b65d5d7d2ef8cd53866c7412729da911dba78ef02d45e4ce05
```
Machine-readable endpoint catalog with pricing metadata for MPP-aware agent discovery.

## Service Categories

The gateway organizes 76+ paid endpoints into 19 categories, all accessible through the multi-chain settlement scheme:

| # | Category | Endpoints | Example |
|---|---|---|---|
| 1 | AI Inference | 2 | Chat completions (200+ models) |
| 2 | Batch Payments | 2 | Up to 200 recipients per tx |
| 3 | DeFi (Swap) | 3 | Uniswap V3 / Aerodrome |
| 4 | Oracle | 3 | Prices, gas, FX rates |
| 5 | Bridge | 2 | Cross-chain via LI.FI |
| 6 | Payroll | 3 | Stablecoin batch payroll |
| 7 | Invoicing | 3 | On-chain invoice lifecycle |
| 8 | Analytics | 2 | Wallet profile, tx history |
| 9 | Escrow | 6 | Conditional escrow with milestones |
| 10 | AI Classification | 4 | Address/tx/contract analysis |
| 11 | Communication | 9 | Email, SMS, XMTP, webhooks |
| 12 | Compliance | 4 | Audit trail, tax reporting |
| 13 | Compute | 2 | GPU workloads via Replicate |
| 14 | Contract | 2 | Arbitrary EVM read/write |
| 15 | Data | 3 | Balances, prices, ENS |
| 16 | Identity | 4 | Auth sessions, KYC/OFAC |
| 17 | Infrastructure | 10 | RPC, IPFS, cron, logging |
| 18 | Agent Wallet | 5 | Provision, session keys |
| 19 | Bittensor | 4 | Decentralized AI (SN64) |

## Agent Wallet Integration

For agents that need their own on-chain wallet to participate in AP2 flows, Spraay provides Agent Wallet endpoints (Category 18). An agent can:

1. **Provision** a wallet on Base via the factory contract (`0xFBD832...`)
2. **Add session keys** with spending limits for bounded delegation
3. **Revoke keys** when a session ends

This maps to AP2's concept of agent credentials — an agent's Spraay wallet can serve as its payment credential in an AP2 Credential Provider flow.

## Framework Integrations

This scheme is available through Spraay's existing integrations in major agent frameworks:

| Framework | Integration | Install |
|---|---|---|
| Google ADK | [adk-python-community](https://github.com/google/adk-python-community) | `pip install google-adk-community` |
| AWS Strands | [strands-agents/tools](https://github.com/strands-agents/tools) | `pip install strands-agents-tools` |
| Coinbase x402 | [coinbase/x402](https://github.com/coinbase/x402) | Native x402 headers |
| ClawHub | [agent-payments](https://clawhub.com) | Standalone + bundled |

## Security Considerations

- **Signature verification:** All x402 payment signatures are verified against the facilitator address before settlement.
- **Chain validation:** The gateway rejects `payment-submitted` messages referencing a chain not included in the original `payment-required` response.
- **Rate limiting:** Per-IP and per-wallet rate limits prevent abuse.
- **MPP mandate compatibility:** When AP2 mandates are supported in the x402 extension, Spraay will validate mandate signatures (ECDSA P-256) as an additional authorization layer on top of x402 payment signatures.

## Roadmap

- [ ] AP2 mandate validation middleware (pending AP2-compatible x402 extension release)
- [ ] Credential Provider role implementation (Agent Wallet as AP2 payment credential)
- [ ] Human-Not-Present flow support with pre-authorized spending limits via session keys
- [ ] Additional chains (Kite AI testnet, Monad)

## References

- [Spraay Protocol](https://spraay.app)
- [Spraay Gateway](https://gateway.spraay.app)
- [Spraay MCP Server (Smithery)](https://smithery.ai/servers/Plagtech/Spraay-x402-mcp)
- [MPPScan Listing](https://www.mppscan.com/server/bfe04c362908c0b65d5d7d2ef8cd53866c7412729da911dba78ef02d45e4ce05)
- [AP2 Specification](https://github.com/google-agentic-commerce/AP2)
- [A2A x402 Extension](https://github.com/google-agentic-commerce/a2a-x402)
- [x402 Protocol (Coinbase)](https://github.com/coinbase/x402)
- [MPP (Stripe)](https://docs.mpp.dev)
