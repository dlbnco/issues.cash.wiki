# FAQ

Frequently asked questions about issues.cash.

## General

### What are the minimum bounty amounts?

| Network | Minimum |
|---------|---------|
| Mainnet | 0.001 BCH |
| Testnet | 0.0001 BCH |

---

## Creating Bounties

### Who can create bounties?

Only repository maintainers with OWNER, MEMBER, or COLLABORATOR association can create bounties.

### Can I create multiple bounties on the same issue?

No, only one active bounty per issue is allowed. Complete, refund, or cancel the existing bounty first.

### What happens if I send the wrong amount?

The contract accepts any amount. If you send more than specified:
- The extra funds are included in the payout
- The contributor receives the full contract balance (minus fees)

If you send less:
- The bounty will not be considered active
- Send additional funds to reach the intended amount

### Can I increase a bounty amount?

Yes, you can send additional funds to the same contract address. The contract supports multiple UTXOs and will pay out the total balance.

---

## Claiming Bounties

### Can multiple people claim the same bounty?

Yes, multiple contributors can submit PRs with `/claim`. However, only **one PR** can be merged and paid. The maintainer decides which solution to accept.

### What if my PR is closed without merging?

Your claim is rejected and no payment is made. The bounty remains active for other contributors.

### When do I get paid?

Payment is triggered immediately when your PR is merged.

### Can I change my payout address?

Update the `/claim` command in your PR description before it's merged. Once merged, the address used at merge time receives payment.

---

## Refunds

### How do I get a refund?

Close the issue without merging a claiming PR. The oracle will automatically refund to your `--refund` address.

### Why is my refund blocked?

Refunds are blocked if there are open PRs claiming the bounty. This protects contributors who are actively working. Close or merge those PRs first.

### What if the oracle is offline?

After the expiry date (default: 90 days), anyone can trigger the contract's `timeout()` function to return funds. No oracle needed.

---

## Security

### Who controls the funds?

Funds are held in a CashScript smart contract on the Bitcoin Cash blockchain. The contract can only be spent in three ways:

1. **Complete** - Requires oracle signature (PR was merged)
2. **Refund** - Requires oracle signature (issue was closed)
3. **Timeout** - After expiry, anyone can trigger (no signature needed)

### What if the oracle is compromised?

The oracle can only:
- Pay to a contributor who registered a claim
- Refund to the maintainer's address (locked at creation)

### What if issues.cash shuts down?

Your funds are safe. After the expiry date, you can recover funds using the `timeout()` function directly on the blockchain. The contract parameters are stored on-chain.

### Are the smart contracts audited?

The contracts are open source and can be reviewed:

Source: [DynamicBounty.cash](https://github.com/dlbnco/issues.cash/blob/main/contracts/DynamicBounty.cash)

---

## Technical

### What address format should I use?

Use **CashAddress format**:
- Mainnet: `bitcoincash:qp...` or `bitcoincash:pp...`
- Testnet: `bchtest:qp...` or `bchtest:pp...`

Legacy addresses (starting with 1 or 3) are not supported.

### How does the oracle verify events?

1. GitHub/GitLab sends a webhook when events occur
2. The webhook is verified using HMAC signatures
3. The oracle checks the event type (merge, close, etc.)
4. If valid, signs a message authorizing the transaction
5. Broadcasts the transaction to the BCH network

---

## Troubleshooting

### The bot isn't responding to my command

1. Verify the app/webhook is installed on the repository
2. Check you're using the correct command format
3. Ensure you have maintainer permissions (for `/bounty`)
4. Try re-commenting the command

### "Invalid address format"

Use CashAddress format. Convert legacy addresses at: https://cashaddr.bitcoincash.org/

### "Amount too small"

Check the minimum amounts:
- Mainnet: 0.001 BCH
- Testnet: 0.0001 BCH

### My bounty shows "Pending Funding" but I sent the funds

1. Wait a few minutes (funding is checked periodically)
2. Verify you sent to the correct address
3. Check the transaction confirmed on a block explorer
4. Contact support if the issue persists

### Transaction is stuck

BCH transactions typically confirm in 10 minutes. If delayed:
1. Check the transaction on a block explorer
2. Verify it has confirmations
3. The payout confirmation will appear after the transaction is broadcast

---

## Platform

### Is there a fee?

The platform may charge a commission on successful completions (when a PR is merged). Refunds and expired bounties have no commission.

See [[Commission]] for details.

### Can I run my own instance?

Yes, issues.cash is open source. See [[Self Hosting]] for deployment instructions.

### How do I report issues?

Open an issue at: https://github.com/dlbnco/issues.cash/issues

---

## See Also

- [[Getting Started]] - Quick start guide
- [[Creating Bounties]] - Full command reference
- [[Claiming Bounties]] - Contributor guide
- [[Smart Contract]] - Technical details
