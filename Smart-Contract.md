# Smart Contract

issues.cash uses a CashScript smart contract to create trustless escrow for bounties. This page explains how the contract works.

## Overview

The `DynamicBounty` contract is deployed for each bounty with parameters specific to that bounty. Once funded, the contract holds BCH until one of three conditions is met:

1. **Complete** - PR merged, contributor gets paid
2. **Refund** - Issue closed, maintainer gets refund
3. **Timeout** - Expiry passed, maintainer recovers funds

## Contract Parameters

Each contract is deployed with these immutable parameters:

| Parameter | Type | Description |
|-----------|------|-------------|
| `oraclePubkey` | pubkey | Bot's public key for signature verification |
| `maintainerPKH` | bytes20 | Hash160 of maintainer's refund address |
| `issueHash` | bytes32 | SHA256 of the GitHub/GitLab issue URL |
| `locktime` | int | Unix timestamp when bounty expires |

These parameters create a **unique contract address** for each bounty.

## Execution Paths

### 1. complete()

Called when a PR is merged and the contributor should be paid.

**Parameters:**
- `contributorPKH` - Hash160 of contributor's BCH address
- `contributorAmount` - Exact amount to pay contributor (satoshis)
- `oracleFeePKH` - Hash160 of oracle's fee address
- `commissionAmount` - Commission to pay oracle (0 if none)
- `oracleSig` - Oracle's signature on the complete message

**Oracle signs:**
```
"COMPLETE" + issueHash + contributorPKH + contributorAmount + oracleFeePKH + commissionAmount
```

**Outputs:**
- If `commissionAmount > 0`: Two outputs (contributor + oracle fee)
- If `commissionAmount = 0`: One output (contributor only)

### 2. refund()

Called when an issue is closed without a merged solution.

**Parameters:**
- `amount` - Exact refund amount (satoshis)
- `oracleSig` - Oracle's signature on the refund message

**Oracle signs:**
```
"REFUND" + issueHash + amount
```

**Output:** Single output to maintainer's address

### 3. timeout()

Called after the locktime expires. No oracle signature required.

**Requirements:**
- `tx.time >= locktime` (block time must be past expiry)

**Output:** Single output to maintainer's address

This ensures funds are never permanently locked, even if the oracle goes offline.

## Trust Model

### What the oracle controls

- Deciding when a PR merge qualifies for payout
- Deciding when an issue closure qualifies for refund
- Selecting the contributor to pay (from registered claims)
- Setting the commission amount

### What the oracle cannot do

- Pay to an address other than what was signed
- Pay more than the contract holds
- Take funds without a valid reason (complete or refund)
- Change the refund address (locked at creation)
- Prevent timeout recovery after expiry

### Trustless guarantees

- **Funds are safe** - Only signed transactions can spend
- **Contributor gets exact amount** - Output values are verified
- **Refunds go to maintainer** - Address is locked in contract
- **Timeout always works** - No oracle needed after expiry

## Address Handling

### CashAddress Format

Bitcoin Cash uses CashAddress format:
- Mainnet: `bitcoincash:qp...` (P2PKH) or `bitcoincash:pp...` (P2SH)
- Testnet: `bchtest:qp...` or `bchtest:pp...`

### Internal Format (PKH)

The contract stores addresses as **Public Key Hash (PKH)**, which is:
1. Hash160 (RIPEMD160(SHA256)) of the public key
2. 20 bytes (bytes20)

Conversion is handled automatically by the application.

## Amount Handling

All amounts in the contract are in **satoshis**:
- 1 BCH = 100,000,000 satoshis
- Amounts are stored as 8-byte little-endian integers

Example conversions:
| BCH | Satoshis |
|-----|----------|
| 0.001 | 100,000 |
| 0.1 | 10,000,000 |
| 1.0 | 100,000,000 |

## UTXO Handling

The contract supports **multi-UTXO spending**:
- Multiple funding transactions can be combined
- The oracle signature commits to exact output amounts
- Bitcoin consensus prevents outputs exceeding inputs

This allows topping up a bounty with additional funds after initial funding.

## Contract Reconstruction

Since contract parameters are immutable, the contract address can be regenerated anytime using:
- Oracle public key (stored per network)
- Maintainer PKH (from refund address)
- Issue hash (from issue URL)
- Locktime (from expiry timestamp)

The database stores these values to reconstruct contracts when needed.

## Source Code

The contract is written in CashScript:

```cashscript
pragma cashscript ^0.12.0;

contract DynamicBounty(
    pubkey oraclePubkey,
    bytes20 maintainerPKH,
    bytes32 issueHash,
    int locktime
) {
    function complete(...) { ... }
    function refund(...) { ... }
    function timeout() { ... }
}
```

Full source: [contracts/DynamicBounty.cash](https://github.com/dlbnco/issues.cash/blob/main/contracts/DynamicBounty.cash)

## See Also

- [[Commission]] - How fees work
- [[FAQ]] - Common questions about security
- [[Self Hosting]] - Oracle key management
