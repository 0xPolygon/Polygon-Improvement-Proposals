---
PIP: To be assigned
Title: Deprecate PIP-15 Conditional Transactions
Description: Removes bor_sendRawTransactionConditional, the conditional transaction endpoint introduced by PIP-15, from Bor.
Author: Pratik Patil (@pratikspatil024)
Discussion: TBD
Status: Draft
Type: Interface
Date: 2026-12-10
---

## Abstract

[PIP-15](https://github.com/0xPolygon/Polygon-Improvement-Proposals/blob/main/PIPs/PIP-15.md) added `bor_sendRawTransactionConditional` to Bor so that ERC-4337 bundlers could attach inclusion conditions (a block number range, a timestamp range, and expected storage of `knownAccounts`) to a transaction. Conditional transactions are never gossiped, so they can only be included when they are sent directly to the node that produces the next block.

Since [PIP-64](https://github.com/0xPolygon/Polygon-Improvement-Proposals/blob/main/PIPs/PIP-64.md) (VEBloP), block production is handled by a small set of elected block producers whose RPC endpoints are not public, so there is no node a bundler can send a conditional transaction to that would include it. The feature has been dormant since Bor v2.11.0, which turned the endpoint off by default. This PIP removes the dormant code from Bor to reduce maintenance.

## Motivation

PIP-15 relied on a bundler being directly connected to the block producer, with each trusting the other. That was workable when any validator could produce blocks and a bundler could peer with one. Under VEBloP it no longer is:

- Only elected block producers build blocks, and their RPC endpoints are not exposed. A conditional transaction sent to any other node stays in that node's pool until it expires and is never included.
- The main risk PIP-15 addressed for bundlers in practice is frontrunning between simulation and inclusion. Polygon now offers a private transaction submission endpoint that routes transactions directly to block producers without exposing them to the public mempool, which removes that risk without requiring a direct connection to a block producer.
- Since Bor v2.11.0, `txpool.conditional` defaults to `false`, and the endpoint refuses requests unless an operator opts in. On an opted-in node that is not a block producer, the transactions are accepted but never included.

Dormant code still has a cost. The conditions travel alongside the transaction in the pool but are not part of it on the wire, which requires Bor-specific handling in the transaction pool, gossip, rebroadcast, local transaction tracking and block building. Each upstream go-ethereum merge has to carry and test that code, for a feature that is off by default and cannot be used under VEBloP.

## Specification

Bor removes:

- The `bor_sendRawTransactionConditional` JSON-RPC method. Calls return the standard "method not found" error (`-32601`).
- Transaction pool and block building support for conditional transactions, including the `knownAccounts`, block number range and timestamp range checks.

For one release, the following settings are still accepted so existing command lines and config files keep working. They have no effect, and setting them logs a warning at startup:

- `txpool.conditional`
- `txpool.conditionallifetime`
- `txpool.conditionalslots`

They are removed in a later release.

## Rationale

Leaving the endpoint off by default (the state since Bor v2.11.0) avoids the transaction pool risk on most nodes, but keeps the code and its upstream merge cost, and still lets an operator enable a feature that cannot work under VEBloP unless the node is an elected block producer.

Keeping the endpoint and serving it through the private transaction relay was considered. The relay already forwards transactions to block producers over RPC, so it could forward conditional transactions too, but that would mean enabling conditional transactions on every block producer and accepting their transaction pool cost there, for a use case that has no current demand. If revert protection beyond frontrunning is needed later, it can be designed as a feature of the relay, with its own limits and pricing.

## Backwards Compatibility

This PIP has no effect on consensus. Blocks, transactions and their encoding are unchanged.

Clients that call `bor_sendRawTransactionConditional` receive a "method not found" error instead of the "conditional transactions are disabled on this node" error returned since Bor v2.11.0. Such clients should submit through `eth_sendRawTransaction`, or through the private transaction endpoint if they need protection from frontrunning.

Node operators do not need to change their configuration. The deprecated settings are ignored with a warning for one release.

## Test Cases

Not applicable. This PIP removes an interface and does not change consensus.

## Reference Implementation

- Bor pull request: TBD

## Security Considerations

Removing the feature removes transaction pool state that was attached to, but not encoded in, transactions, and the per-block state reads it required during block building. It does not add new behavior.

Bundlers that relied on conditional inclusion to avoid paying for reverted bundles lose that option. Under VEBloP it was only available to clients that can reach a block producer's RPC directly, which public clients cannot. Protection from frontrunning is available through private transaction submission. It does not protect against a bundle reverting because an honest transaction changed the same state first, which conditional transactions did.

## Copyright

All copyrights and related rights in this work are waived under [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/legalcode).
