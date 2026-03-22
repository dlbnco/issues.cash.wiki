# Commission

issues.cash may charge a commission on successful bounty completions. This page explains how commissions work.

## When Commission is Charged

| Event | Commission? |
|-------|-------------|
| Bounty completed (PR merged) | Yes |
| Bounty refunded (issue closed) | No |
| Bounty expired (timeout) | No |

Commission is only charged when a contributor successfully claims a bounty.

## Commission Rate

The commission rate is configured by the platform operator:

- Rate is set in **basis points** (100 = 1%, 150 = 1.5%)
- Default rate is 0% (no commission)
- Rate applies to the funded amount minus network fees

## Founding Partners

Some projects are designated as **founding partners** with 0% commission:

- Partners are configured by the platform operator
- Format: `github:owner/repo` or `gitlab:owner/repo`
- Partner status is shown in payout messages

## Payout Display

### With Commission

```
Bounty completed!

- Bounty amount: 1.0 BCH
- Network fee: 0.00000400 BCH
- Commission: 0.015 BCH (1.5%)
- You receive: 0.98499600 BCH

Transaction: [link]
```

### Zero Commission (Founding Partner)

```
Bounty completed!

- Bounty amount: 1.0 BCH
- Network fee: 0.00000400 BCH
- Commission: 0 BCH (Founding Partner)
- You receive: 0.99999600 BCH

Transaction: [link]
```

### No Commission (Globally Disabled)

```
Bounty completed!

- Amount: 1.0 BCH
- Network fee: 0.00000400 BCH
- You receive: 0.99999600 BCH

Transaction: [link]
```

## How It Works Technically

1. When a PR is merged, the oracle calculates:
   - `contributorAmount` = fundedAmount - networkFee - commission
   - `commissionAmount` = calculated commission

2. The oracle signs a message including both amounts:
   ```
   "COMPLETE" + issueHash + contributorPKH + contributorAmount + oracleFeePKH + commissionAmount
   ```

3. The smart contract enforces exact output amounts:
   - Output 0: contributorAmount → contributor's address
   - Output 1: commissionAmount → oracle's fee address (if > 0)

4. The transaction is broadcast with these exact outputs

## Minimum Amounts

Network-specific minimums ensure bounties are economically viable:

| Network | Minimum Bounty |
|---------|----------------|
| Mainnet | 0.001 BCH |
| Testnet | 0.0001 BCH |

These minimums ensure that network fees and potential commission don't consume the entire bounty.

## Transparency

- Commission is visible in the payout message
- The exact amount is signed by the oracle
- The smart contract verifies output amounts
- Transaction is publicly visible on the blockchain

## For Self-Hosters

If running your own instance, configure commission via environment variables:

| Variable | Description |
|----------|-------------|
| `COMMISSION_BPS` | Rate in basis points (e.g., 150 = 1.5%) |
| `ZERO_COMMISSION_PROJECTS` | Comma-separated partner list |

Example:
```bash
COMMISSION_BPS=150
ZERO_COMMISSION_PROJECTS=github:myorg/core,gitlab:partner/repo
```

See [[Self Hosting]] for full deployment details.

## See Also

- [[Claiming Bounties]] - Payout process
- [[Smart Contract]] - Technical details
- [[Self Hosting]] - Running your own instance
