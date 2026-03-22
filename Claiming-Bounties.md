# Claiming Bounties

This guide covers everything contributors need to know about claiming bounties.

## Finding Bounties

Look for issues with bounty comments from the issues.cash bot. Active bounties show:
- **Status: Active**
- **Bounty amount**
- **Expiry date**

## The `/claim` Command

### Syntax

Include this in your **pull request description** (not a comment):

```
/claim <issue_number> --address <your_address>
```

| Parameter | Required | Description |
|-----------|----------|-------------|
| `issue_number` | Yes | The issue your PR solves |
| `--address` | Yes | Your BCH address for payment |

### Example

```
This PR fixes the memory leak described in issue #42.

/claim 42 --address bitcoincash:qp2p3p3p3p3p3p3p3p3p3p3p3p3p3p3p3p

## Changes
- Fixed buffer allocation
- Added cleanup on disconnect
```

### Address Format

Use **CashAddress format**:
- Mainnet: `bitcoincash:qp...` or `bitcoincash:pp...`
- Testnet: `bchtest:qp...` or `bchtest:pp...`

**Important:** The address network must match the bounty's network. A testnet bounty requires a testnet address.

## What Happens After Claiming

1. The bot validates your claim
2. Your attempt is registered in the system
3. A comment confirms your claim with the address

Multiple contributors can claim the same bounty. Only the PR that gets **merged** receives the payout.

## Getting Paid

When the maintainer **merges** your PR:

1. The oracle detects the merge event
2. Verifies the PR was linked to the bounty
3. Signs a transaction authorizing payment to your address
4. Broadcasts the transaction to the BCH network
5. You receive the funds (minus any commission)

Transactions typically confirm within 10 minutes.

## Payout Details

The bot posts a payout summary showing:

```
Bounty completed!

- Bounty amount: 1.0 BCH
- Network fee: 0.00000400 BCH
- Commission: 0.015 BCH (1.5%)
- You receive: 0.98499600 BCH

Transaction: [link]
```

See [[Commission]] for details on fees.

## Multiple Claims

- Multiple contributors can submit PRs claiming the same bounty
- Only **one PR** can be merged and paid
- If your PR is closed without merging, your claim is cancelled
- The maintainer decides which solution to accept

## Rejected Claims

If your PR is closed without merging:
- Your claim status changes to `REJECTED`
- No payment is made
- The bounty remains active for other contributors

## Tips for Contributors

1. **Check the issue carefully** - Make sure you understand what's needed
2. **Communicate early** - Comment on the issue before starting significant work
3. **Match the network** - Use the correct address type (mainnet/testnet)
4. **Include the claim in PR body** - Not in a comment
5. **Link your PR properly** - Reference the issue number
6. **Be patient** - Payment happens automatically on merge

## Troubleshooting

**"No active bounty found for this issue"**
- The bounty may not be funded yet
- Check the original bounty comment for status

**"Invalid address format"**
- Use CashAddress format (`bitcoincash:q...` or `bchtest:q...`)
- Legacy addresses are not supported

**"Address network mismatch"**
- Mainnet bounties need mainnet addresses (`bitcoincash:`)
- Testnet bounties need testnet addresses (`bchtest:`)

## See Also

- [[Creating Bounties]] - How maintainers create bounties
- [[Commission]] - Fee structure
- [[FAQ]] - Common questions
