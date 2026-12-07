---
PIP: 95
Title: Recovery of Funds Held in Blocked Addresses Following the Polymarket and Binance Incidents
Description: The Salvador hardfork installs a fixed, sweep-only contract at five blocked attacker-controlled addresses so that anyone can send their native POL, in an ordinary transaction, to a recovery address verified by Polymarket or Binance
Author: Binance & Polymarket, presented by Polygon Labs
Discussion: https://forum.polygon.technology/t/pip-proposal-recovery-of-funds-held-in-blocked-addresses-following-the-polymarket-and-binance-incidents/22497
Status: Draft
Type: Accepted
Date: 2026-11-04
---

## Abstract

On 29 and 30 October 2026, Polymarket and Binance each dealt with a separate, publicly acknowledged security incident. In both cases, stolen funds in native POL arrived at addresses on Polygon PoS. At the request of the affected parties, all Polygon PoS block producers added those addresses to the Bor transaction block list.

Five attacker-controlled addresses hold about 70.49M POL: about 23.86M POL (4 addresses) from the Polymarket incident and about 46.63M POL (1 address) from the Binance incident. The funds cannot move, but nothing in the current setup lets them be returned either.

This proposal specifies a coordinated hardfork, named Salvador. At the activation block, Bor installs a small contract, the Sweeper, as the code of each of the five addresses. The Sweeper has a single action, `sweep()`, which any account can call in an ordinary transaction and which sends the address's entire native POL balance to one recovery address written into the contract code: Polymarket's for its four addresses and Binance's for its one. No balance is changed by the fork itself, nothing in the contract can be redirected or changed afterwards, and once the code is installed the attacker's key can no longer send transactions from these addresses.

The change is limited to native POL held by the five addresses listed in this PIP. It is an extreme action that should not be reproduced commonly. Section 5 of the Specification and the Rationale state the conditions under which it is justified here.

## Motivation

### The incidents

**Polymarket.** On 29 October 2026, about 28M POL was involved in the Polymarket incident on Polygon PoS. At 18:30:34 and 18:35:59 UTC, 3,282,275.71 POL went from 0xe4C4…1EC6 to 0x3f70…1Ffa in two native transfers. All validator-elected block producers blocked the four addresses in Table 2.1, which hold about 24M of the roughly 28M POL involved. Polymarket's own account of the incident is in its post-mortem.

**Binance.** Late on 29 October 2026, Binance was hacked, and on 30 October it asked all validator-elected block producers to block 0x5227…2f8c. In block 96,406,484, a Binance hot wallet had sent that address 46,626,589.6 POL (native) and 6,185,900.1 USDT. Tether has since frozen the USDT, which leaves the native POL as the balance still at risk. Binance later supplied further addresses to block (Class B below). Binance's own account is in its post-mortem.

### Why a block list is not enough

The block producers' block list stopped the funds from moving, and no bypass has been found, but it is a stopgap. Each block producer reads its list only at startup, so every change needs a deployment and a Bor restart or span rotation. Entries have no automatic expiry. The filter also covers only outer senders and EIP-7702 authorities, so it is not a complete asset freeze. The attacker keeps trying: a pending transaction paying a fee of about 219,450 POL (10.45 POL per gas) was observed on 30 October, and the attacker has contacted validators offering cash payment in exchange for assistance to unblock a transaction. Polymarket has also opened a recovery channel to the attacker on-chain through the SEAL Safe Harbor Recovery safe without receiving any response. Leaving 70M POL locked indefinitely is neither a stable end-state nor a return of funds to their owners.

### Why this is not a random demand for funds

This proposal relies on the following conditions. Each is checkable, and the evidence is listed in the References.

| Condition | Status | Evidence |
| --- | --- | --- |
| The hacks are publicly acknowledged by the victims | Met | Polymarket and Binance post-mortems (links below); independent public reporting of the Binance incident |
| Every block producer has blocked the addresses | Met | Block lists updated and deployed on all block producers |
| The sum is meaningful | Met | About 70.49M POL (indicatively US$6.5M at US$0.0924 per POL, spot on 29 Oct 2026) |
| The funds trace to known, reputable victim(s) | Met | On-chain transfers from the victims' wallets to the listed addresses, set out in the tables below, and Polymarket and Binance are well known, reputable actors |
| The affected parties request the remedy | Met | Polymarket and Binance are the presenters of this PIP |
| After public statements, no potential party having a right to the funds has contested the circumstances of the incident | Met | The event has been publicly stated, and no party has come forward with any alternative description of the events |

### Scope and precedent

Polygon PoS validators are not asked to adjudicate disputes or to freeze or move funds in general. They are asked to approve one fork with a closed list of addresses, specified in advance and tied to two incidents that meet the conditions above. The fork adds no general power to Bor: each of the five addresses gets fixed code that can only pay one named recovery address, and any future case would need its own PIP and its own hardfork. This should not be reproduced commonly (see Rationale).

## Specification

### 1. Parameters

| Item | Value |
| --- | --- |
| Network | Polygon PoS mainnet (Bor); rehearsed first on Amoy |
| Asset in scope | Native POL balance (the gas token, also exposed as an ERC-20 at `0x0000000000000000000000000000000000001010`). Other tokens are out of scope; the USDT at 0x5227…2f8c is already frozen by Tether |
| Fork name | Salvador (`SalvadorBlock` in the Bor chain configuration) |
| Mainnet activation block | 99,034,200 (expected around 14 December 2026, 14:00 UTC) |
| Amoy activation block | 54,483,500 (activated on 3 December 2026 at 13:58:32 UTC) |
| Polymarket recovery address | [`0x4dF687032B087e3e922d7cbBA38aF4FbB026EEDC`](https://polygonscan.com/address/0x4dF687032B087e3e922d7cbBA38aF4FbB026EEDC): a Safe v1.4.1 multisig, 3-of-7, deployed at the same address on mainnet and Amoy |
| Binance recovery address | [`0xd9fD39103674Cb061D64D9c3b73b878dBe610B80`](https://polygonscan.com/address/0xd9fD39103674Cb061D64D9c3b73b878dBe610B80) |
| Client release | Bor v2.13.0 |
| Fork ID from the activation block | Mainnet `0xf97dd23d`, Amoy `0xdbfe071c` |

The Polymarket recovery address replaces the one in the original forum post (`0x3dcE0a29139A851Da1dFCa56Af8e8a6440b4D952`), as Polymarket stated in the discussion thread on 17 November 2026. The new Safe has the same signers as the old one.

### 2. Addresses

The Class A addresses below are the only accounts the fork changes. The same five addresses are configured on Amoy, where they hold test POL sent for the rehearsal.

#### 2.1 Polymarket: blocked addresses

Reference balances were read at mainnet block 96,399,251 (29 October 2026) and again at block 98,336,678 (2 December 2026). The fork does not snapshot an amount: `sweep()` moves whatever native balance the address holds when it is called.

| # | Address | Native POL at block 96,399,251 | Native POL at block 98,336,678 | Notes |
| --- | --- | --- | --- | --- |
| 1 | [`0xe4C4C39C1733e1C7c06B79f97ED442B68Df41EC6`](https://polygonscan.com/address/0xe4C4C39C1733e1C7c06B79f97ED442B68Df41EC6) | 15,331,308.29 | 15,331,308.31 | Largest holder; source of the onward transfers to 0x3f70…1Ffa |
| 2 | [`0x5392587814Ce8c6af6789764f88e5e9AB0b9962C`](https://polygonscan.com/address/0x5392587814Ce8c6af6789764f88e5e9AB0b9962C) | 4,295,442.00 | 4,295,442.03 | |
| 3 | [`0xc91ee0574a14446DE200923729c349B9CAE19b60`](https://polygonscan.com/address/0xc91ee0574a14446DE200923729c349B9CAE19b60) | 4,235,982.73 | 4,235,982.76 | Received POL after the first block request |
| 4 | [`0x3f7019221a925537dC20767C38e80A7127fb1Ffa`](https://polygonscan.com/address/0x3f7019221a925537dC20767C38e80A7127fb1Ffa) | 3.05 | 3.05 | Received 3,282,275.71 POL from #1 in two transfers; now holds little |
| | **Total** | **23,862,736.07** | **23,862,736.15** | |

#### 2.2 Binance: blocked address

| # | Address | Native POL at block 96,413,185 | Native POL at block 98,336,678 | Notes |
| --- | --- | --- | --- | --- |
| 1 | [`0x5227f603C1eE34CE3C06eFe6477003BDfCCB2f8c`](https://polygonscan.com/address/0x5227f603C1eE34CE3C06eFe6477003BDfCCB2f8c) | 46,626,593.27 | 46,626,826.40 | Recipient of the drained funds (46,626,589.6 POL plus 6,185,900.1 USDT from Binance hot wallet 0xe7804c37…e245 in block 96,406,484). USDT frozen by Tether. Class A |

Small increases since October come from third parties sending POL to the addresses, which the block list does not prevent. Binance's Class B addresses are not part of this fork.

### 3. State transition at the fork block

#### 3.1 Code installation at block F

Let F be the activation block for the network (`SalvadorBlock`). When Bor finalizes block F, after every transaction in F has executed, it sets the code of each Class A address to the Sweeper runtime bytecode for that address's recovery address:

| Addresses | Recovery address (`RECOVERY`) | Runtime size | keccak256 of the runtime |
| --- | --- | --- | --- |
| Table 2.1, #1 to #4 | `0x4dF687032B087e3e922d7cbBA38aF4FbB026EEDC` | 344 bytes | `0xf1be1a0e9dd8b22cf38727e936da88a1270530fd70443a4572bacf904402d15f` |
| Table 2.2, #1 | `0xd9fD39103674Cb061D64D9c3b73b878dBe610B80` | 344 bytes | `0x85d2aee9a1b2d3ba68352643c1dc58c83647dd375a29aa64520a9fe15e310f29` |

The install uses Bor's existing `BlockAlloc` mechanism, which Bor has used before to replace system-contract code at a fixed height. The rules are:

1. Only the code of the five Class A addresses changes. Their balances and nonces are left as they are.
2. No balance moves at block F, and no other account, contract or storage slot is touched. Total supply is unchanged.
3. Because the code is written after F's transactions, it is in effect from the first transaction of block F+1.
4. Heimdall, the StakeManager and the bridge contracts are not changed.

The exact bytecode for both networks is in the Bor chain presets (`params/config.go`, `internal/cli/server/chains/{mainnet,amoy}.go`) and the packaged genesis files (`builder/files/genesis-{mainnet-v1,amoy}.json`), which carry the same height and code.

#### 3.2 The Sweeper contract

The runtime bytecode is the compiled form of the following contract, constructed once per recovery address. The source, a reproducible build script and the tests are published at [github.com/0xPolygon/sweeper](https://github.com/0xPolygon/sweeper) (solc 0.8.30, optimizer 200 runs, no metadata hash).

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @notice Lets anyone send this address's native balance to RECOVERY.
contract Sweeper {
    address public immutable RECOVERY;

    event Swept(uint256 amount);

    error ZeroRecovery();
    error SweepFailed();

    constructor(address recovery) {
        if (recovery == address(0)) revert ZeroRecovery();
        RECOVERY = recovery;
    }

    /// @notice Sends the full native balance to RECOVERY. No-op on zero balance.
    function sweep() external {
        uint256 amount = address(this).balance;
        if (amount == 0) return;
        (bool ok,) = RECOVERY.call{value: amount}("");
        if (!ok) revert SweepFailed();
        emit Swept(amount);
    }
}
```

`RECOVERY` is an immutable, so the recovery address is embedded in the runtime bytecode and nothing can change it. The contract has no owner, no admin, no upgrade path, no storage writes, no `delegatecall` and no `selfdestruct`. It exposes two functions: `sweep()` (selector `0x35faa416`) and the getter `RECOVERY()` (selector `0x78ed5d81`). Any other call reverts.

#### 3.3 Behaviour from block F+1

From block F+1, for each Class A address:

1. **Anyone can sweep.** Any account can call `sweep()` in an ordinary transaction. It sends the address's full native balance to `RECOVERY` and emits `Swept(amount)`. The caller pays the gas (about 38,000 gas when `RECOVERY` is the Polymarket Safe) and cannot direct the funds anywhere else. Further calls find a zero balance and do nothing. If the recovery address ever rejected the transfer, `sweep()` would revert and the balance would stay where it is.
2. **The private key can no longer act.** Under EIP-3607, which Bor enforces, an account that has code cannot originate a transaction, so a transaction signed by the attacker's key for one of these addresses is invalid. An EIP-7702 authorization signed by that key is skipped, because the account already holds code that is not a delegation, so the key cannot replace the Sweeper either.
3. **Native POL sent to the address reverts.** The Sweeper has no `receive` or fallback function, so plain transfers, transfers through the `0x…1010` POL token and bridge deposits to these addresses fail and move nothing. A bridge deposit to one of them after F is recorded by the state receiver as a failed state sync.

The sweeps are ordinary, signed transactions with receipts and events. Polygon Labs will not submit them. Any account can call `sweep()`, and the calls are expected to come from the community, Binance or Polymarket after activation. Whoever calls it, the result is the same: the full balance goes to the recovery address in the code.

### 4. Recovery address verification

Before activation, each presenter will:

1. Provide the recovery address in the PIP discussion thread.
2. Prove control, for example with a message signed by the address or a transaction from it, confirmed by Polygon Labs.
3. Confirm in writing that the address is theirs to receive these funds.

Both presenters have proved control of their recovery addresses, Polymarket by operating its Safe on Amoy.

The recovery addresses are fixed in the client release. Changing either one after the release is tagged would need a new client release before block F.

### 5. Conditions for activation

The fork activates only if all of the following hold at the time of the final vote and at the Amoy sign-off:

1. The PIP is approved through the Polygon governance process.
2. The presenters' post-mortems remain published and consistent with the on-chain record.
3. The block lists on all block producers remain in force until the fork activates, including during block F itself.
4. The recovery addresses have been verified as set out in section 4.

### 6. Rollout and timeline

| When | Action |
| --- | --- |
| 4 November 2026 | PIP proposal posted on the Polygon forum |
| 5 November 2026, 14:30 UTC | Presentation at the Polygon Protocol Governance Call (PPGC) |
| 30 November 2026 | Bor v2.13.0-beta2 released for Amoy with Salvador at block 54,483,500 |
| 3 December 2026, 13:58:32 UTC | Fork activated on Amoy at block 54,483,500. A full recovery rehearsal followed: `sweep()` moved the test POL held at the blocked addresses to the recovery address in the code |
| 7 December 2026 | Bor v2.13.0 released, with the mainnet activation moved from block 98,803,800 to 99,034,200 so that node operators and exchanges have more time to upgrade |
| Before mainnet activation | Validators, RPC providers, exchanges and explorers notified. Polygon validator operations expects about 70 to 80% of stake to reach the required version quickly after release |
| Mainnet block 99,034,200 (around 14 December 2026, 14:00 UTC) | Fork activates on mainnet |
| After mainnet block 99,034,200 | Anyone, expected to be the community, Binance or Polymarket, calls `sweep()` on the five addresses. Block-list entries reviewed: Class A entries once the addresses are swept, Class B entries on Binance's confirmation |

The mainnet time is a projection from the block cadence (about 1.5 s per block); the block number is what the client uses.

## Rationale

**Why a hardfork.** The block list prevents movement but cannot return funds. Moving a balance without the owner's key is possible only through a consensus change, so a coordinated fork is required.

**Why now.** The funds are held in a configuration that depends on every producer restarting with an unmodified file. That is operationally fragile: the file is read once at startup, entries do not expire, and the attacker has a strong incentive to find a bypass. Installing the Sweeper ends the dependency on the block list for these five addresses, because from block F+1 the attacker's key cannot send from them at all.

**Why install code instead of moving the balance at block F.** The original forum proposal moved each balance directly to the recovery address as part of block F. The implemented design installs code and leaves the transfer to an ordinary transaction, for these reasons:

* The recovery is visible as a normal transaction with a receipt, an internal transfer and a `Swept` event. Explorers, indexers, exchanges and custodians that track native POL see it without special-casing a balance change that has no transaction, which was a concern raised in the discussion thread.
* The fork reuses a code-replacement mechanism Bor already has, so it adds no new balance-editing logic to the client. The only consensus change is new code at five addresses.
* The destination is in the bytecode and cannot be changed by anyone, including Polygon Labs, the presenters or the validators. The contract is small enough to review in full and its properties are formally checked (see Test Cases).
* The fork does not depend on a balance snapshot. Whatever POL the address holds when `sweep()` is called, including anything sent to it before block F, goes to the recovery address.

**Alternatives considered.**

* Leave the funds locked. Simplest, but it freezes about 70M POL permanently and relies on a mechanism designed as a short-term stop.
* Negotiated return through the attacker. Polymarket has tried this on-chain. It depends on the attacker's cooperation and cannot be relied on.
* A direct balance transfer at block F, of either the full balance or a fixed amount. Replaced by the Sweeper design for the reasons above.
* A general freeze-and-recover mechanism in the protocol. Rejected. It would be a permanent power over user funds.

**An extreme action.** This proposal is a response to a specific situation and should not be reproduced commonly. It relies on all of the following together: a widely acknowledged theft, a victim that presents the PIP, a block that every producer applied and validators have not lifted, an amount large enough to justify a fork, and funds traceable on-chain to the victim. A future request that does not meet them should not rely on this PIP as precedent.

## Backwards Compatibility

This is a consensus-breaking change to Bor. All validators, RPC providers, exchanges and node operators must run Bor v2.13.0 or later before block F. Nodes that do not upgrade will follow a different chain from block F, and the fork ID changes at F, so upgraded nodes stop peering with nodes that have not upgraded from that height on.

Heimdall, the StakeManager and the bridge contracts are unchanged, and no state before F is altered. The five Class A addresses have code from block F, so `eth_getCode` returns the Sweeper runtime for them and tools that classify accounts as EOAs or contracts will see them change. No balance changes without a transaction: the funds move only in the `sweep()` transactions, which ordinary transaction processing already handles.

## Test Cases

* Bor unit tests on the release branch:
  * the install at blocks F-1, F and F+1 on every finalize path, at both scheduled heights and on and off a sprint start, with balances and nonces unchanged;
  * after the install, a transaction from a Class A address fails with `sender not an eoa`, and an EIP-7702 authorization signed by its key leaves the code and nonce unchanged;
  * any caller can sweep the full balance to the recovery address, and only there, and a repeated sweep does nothing;
  * the fork height and code match across the Go chain presets and the packaged genesis files, and the fork ID checksums match.
* The Sweeper repository's tests: Foundry unit and fuzz tests, mainnet-fork tests that install the runtime at the real addresses and sweep them (including into a Safe, a reverting contract and a re-entering contract), checks that ERC-20 balances do not move and that native value sent after the install reverts, including a bridge deposit through the state receiver.
* Formal verification of the exact installed bytes with hevm: no storage writes, no `CREATE`, `DELEGATECALL`, `CALLCODE` or `SELFDESTRUCT`, and no dependence on the caller; any call with value or an unknown selector reverts; `sweep()` credits `RECOVERY` with exactly the balance; a rejecting `RECOVERY` makes `sweep()` revert; re-entry cannot change the outcome.
* The Amoy activation and full recovery rehearsal described in section 6.
* A node that has not upgraded must reject block F.

## Reference Implementation

* Bor PR [#2546](https://github.com/0xPolygon/bor/pull/2546): the Salvador hardfork (chain configuration, Sweeper runtimes and tests).
* Bor PR [#2577](https://github.com/0xPolygon/bor/pull/2577): Salvador on the v2.13.0 release branch, with the Amoy height in this PIP.
* Bor PR [#2614](https://github.com/0xPolygon/bor/pull/2614): the mainnet height in this PIP and the final v2.13.0 release.
* Sweeper contract, build script, tests and formal proofs: [github.com/0xPolygon/sweeper](https://github.com/0xPolygon/sweeper).

## Security Considerations

**Precedent and trust.** Changing what an account can do without its owner's key is the most sensitive action that can occur on a chain. The proposal is bounded: a closed list of five addresses, fixed code with one possible destination per address, a one-time change at a named block and the conditions in section 5.

**Block F itself.** The code is installed after block F's transactions, so the attacker's key can still sign transactions up to and including block F. The block lists must stay in force on every block producer through block F (section 5, condition 3).

**Sweeper code.** The contract has no owner, admin, upgrade path or storage, and its only external call sends value to the fixed recovery address. Anyone can call `sweep()`, but calling it early, late or repeatedly cannot change where the funds go; the caller only pays the gas.

**Wrong attribution.** If an address on the Class A list is not attacker-controlled, its owner loses the native balance and the ability to send from it. Each Class A address is tied to on-chain transfers in this PIP. Binance Class B addresses are not included for this reason.

**Recovery-address compromise.** A fake or compromised recovery address would send funds to the wrong party, and the address cannot be changed once installed. Section 4 requires a proof of control and written confirmation before the release, and the Polymarket recovery address is a 3-of-7 Safe. The recovery address must accept native POL; if it did not, `sweep()` would revert and the funds would stay in place rather than be lost.

**Chain-split risk.** Validators that do not upgrade will fork off. Mitigations are an Amoy rehearsal, advance notice and a release date set after stake coverage is confirmed.

**Other assets.** Only native POL is recoverable. Tokens held by the five addresses are not touched by the fork and cannot be moved by the Sweeper. The attacker's key can no longer send transactions from the addresses, but token contracts that accept off-chain signed approvals (such as EIP-2612 `permit`) still accept them from that key; token issuers' own controls, such as Tether's freeze of the USDT at 0x5227…2f8c, remain the protection there.

**Contract wallets.** Binance's Hot Wallet 34 is a smart-contract wallet and accepts ERC-4337 UserOperations, which a sender-based filter cannot stop. It is a Class B entry and is not part of this fork.

**Legal and compliance.** The proposal is not legal advice, and neither the presenters nor Polygon Labs make any promise about the outcome of the vote.

## Communications and post-mortems

| Party | Item | Link |
| --- | --- | --- |
| Polymarket | Post-mortem | [Polymarket status page post-mortem](https://status.polymarket.com/cmvvek1i90eme14ruga1z6tuj) |
| Polymarket | Public statement or X thread | [X thread](https://x.com/PolymarketTrade/status/2115874609014726842) |
| Polymarket | On-chain notice to the attacker via the SEAL Safe Harbor Recovery safe | [Polygonscan tx](https://polygonscan.com/tx/0xe605f22d25fddadaa1e729c63f09f4f24cdb6975bcc42d5944e4dd38b40c7d56) |
| Binance | Post-mortem | [X post](https://x.com/binance/status/2117626126214504729) |
| Binance | Public statement or X thread | [X thread](https://x.com/binance/status/2115993361517891592) |
| Binance | Public attack reports | [@spreekaway](https://x.com/spreekaway/status/2115904721856651382); [@Dogetoshi](https://x.com/Dogetoshi/status/2115908240789656054) |
| Binance | Transfer to 0x5227…2f8c | [Tx 1](https://polygonscan.com/tx/0x8f5c8b8a834b94396cb18ffad4483c1ae694bcd768f27a27e2bcd0f429e7b25b); [Tx 2](https://polygonscan.com/tx/0x27f8969e8c3ba27eb5cab9e139805b3618d8f4811d8686d1518e20f6e9ee38c8) |
| Polygon | PIP discussion thread | [Polygon forum](https://forum.polygon.technology/t/pip-proposal-recovery-of-funds-held-in-blocked-addresses-following-the-polymarket-and-binance-incidents/22497) |
| Polygon | Bor v2.13.0-beta2 for Amoy | [Polygon forum](https://forum.polygon.technology/t/bor-v2-13-0-beta2-for-amoy/22680) |

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/legalcode).
