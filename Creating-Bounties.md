# Creating Bounties

This guide covers everything maintainers need to know about creating and managing bounties.

## Requirements

- You must have **maintainer permissions** on the repository (OWNER, MEMBER, or COLLABORATOR)
- The issue must be **open**
- Only **one active bounty per issue** is allowed

## The `/bounty` Command

### Syntax

```
/bounty <amount> --refund <address> [--expiry <days>]
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `amount` | Yes | BCH amount (e.g., `0.5`, `2.35`) |
| `--refund` | Yes | Your BCH address for refunds |
| `--expiry` | No | Days until timeout (default: 90, max: 365) |

### Examples

```
# Basic bounty with 90-day expiry
/bounty 2.35 --refund bitcoincash:qp2p3p3p3p3p3p3p3p3p3p3p3p3p3p3p3p

# Custom 60-day expiry
/bounty 1.5 --refund bitcoincash:qp2p3p3p3p3p3p3p3p3p3p3p3p3p3p3p3p --expiry 60

# Short 30-day bounty
/bounty 0.5 --refund bitcoincash:qp2p3p3p3p3p3p3p3p3p3p3p3p3p3p3p3p --expiry 30
```

### Amount Limits

| Network | Minimum | Maximum |
|---------|---------|---------|
| Mainnet | 0.001 BCH | 21,000,000 BCH |
| Testnet | 0.0001 BCH | 21,000,000 BCH |

### Address Format

Use **CashAddress format**:
- Mainnet: `bitcoincash:qp...` or `bitcoincash:pp...`
- Testnet: `bchtest:qp...` or `bchtest:pp...`

## What Happens After Creating

1. The bot deploys a smart contract
2. A comment is posted with:
   - Contract address to fund
   - Exact amount to send
   - Expiry date
   - QR code (if supported)
3. Bounty status is `PENDING_FUNDING`

## Funding the Bounty

Send the **exact amount** shown to the contract address. The system checks for funding every few minutes. Once detected:

- Status changes to `ACTIVE`
- The bot updates its comment to show funded status
- Contributors can now claim the bounty

**Important:** Send exactly the amount shown. The contract expects a specific value.

## Cancelling a Bounty

If you haven't funded yet, you can cancel:

```
/bounty cancel
```

This will:
1. Delete the bounty from the system
2. Remove the bot's funding instructions comment
3. Post a confirmation message

**Note:** Funded bounties cannot be cancelled. Close the issue to trigger a refund instead.

## Refunds

### Issue Closed (Oracle Refund)

If you close the issue without merging a PR:
1. The oracle verifies no solution was merged
2. Funds are returned to your `--refund` address
3. Status changes to `REFUNDED`

**Important:** Refunds are blocked if there are open PRs claiming the bounty. Close or merge those PRs first.

### Timeout (Automatic Refund)

After the expiry date:
1. No oracle signature needed
2. Anyone can trigger the contract's `timeout()` function
3. Funds return to your `--refund` address
4. Status changes to `EXPIRED`

This protects you if the oracle ever goes offline.

## Best Practices

1. **Set realistic expiry** - Give contributors enough time to work
2. **Be specific in the issue** - Clear requirements lead to better solutions
3. **Start small** - Test with testnet or small amounts first
4. **Respond to PRs** - Let contributors know if their approach is correct
5. **Merge promptly** - Don't leave valid solutions waiting

## See Also

- [[Claiming Bounties]] - How contributors claim bounties
- [[Commission]] - Fees charged on successful completions
- [[Smart Contract]] - How the escrow works technically
