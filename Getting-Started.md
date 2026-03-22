# Getting Started

This guide will help you create or claim your first bounty on issues.cash.

## For Maintainers

### 1. Install the Integration

**GitHub:**
1. Install the GitHub app: https://github.com/apps/issues-cash
2. Select the repositories where you want to enable bounties

**GitLab:**
1. See [[GitLab Integration]] for webhook setup

### 2. Create Your First Bounty

On any open issue, comment:

```
/bounty 0.1 --refund bitcoincash:qp...your-address...
```

The bot will reply with:
- A contract address to fund
- The amount to send
- Expiry date

### 3. Fund the Bounty

Send the exact amount to the contract address using any BCH wallet. Once funded, the bounty becomes active and visible to contributors.

### 4. Wait for Solutions

Contributors will submit pull requests claiming the bounty. When you merge a PR that solves the issue, the contributor automatically receives the funds.

---

## For Contributors

### 1. Find a Bounty

Look for issues with bounty comments from the bot showing "Status: Active".

### 2. Work on the Solution

Fork the repository and implement your fix or feature.

### 3. Claim the Bounty

Create a pull request and include the claim command in the PR description:

```
/claim 42 --address bitcoincash:qp...your-address...
```

Replace `42` with the issue number your PR solves.

### 4. Get Paid

When the maintainer merges your PR, the oracle verifies the event and sends the bounty to your address.

---

## Choosing a Network

By default, bounties use **mainnet** (real BCH). For testing:

**GitHub:** Set repository variable `BCH_NETWORK=testnet3` in Settings → Secrets and variables → Actions → Variables

**GitLab:** Set CI/CD variable `BCH_NETWORK=testnet3` in Settings → CI/CD → Variables

See [[GitHub Integration]] or [[GitLab Integration]] for details.

---

## Next Steps

- [[Creating Bounties]] - Full command reference for maintainers
- [[Claiming Bounties]] - Detailed guide for contributors
- [[FAQ]] - Common questions and troubleshooting
