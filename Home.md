issues.cash is a bounty platform on Bitcoin Cash that allows the creation and funding of bounties associated to issues on GitHub and GitLab.

A smart contract holds the bounty funds, which gets released when a solution is approved via pull request.

## How It Works

1. **Maintainer creates bounty** - Comment `/bounty` on an issue with an amount and refund address
2. **Smart contract deploys** - A trustless escrow contract holds the funds
3. **Contributor claims** - Open a PR with `/claim` to register your BCH address
4. **Merge triggers payout** - When the PR is merged, the oracle verifies and releases funds

## Quick Links

| I want to... | Go to |
|--------------|-------|
| Create my first bounty | [[Getting Started]] |
| Learn the `/bounty` command | [[Creating Bounties]] |
| Claim a bounty as a contributor | [[Claiming Bounties]] |
| Set up GitHub integration | [[GitHub Integration]] |
| Set up GitLab integration | [[GitLab Integration]] |
| Understand the smart contract | [[Smart Contract]] |
| Learn about fees | [[Commission]] |
| Deploy my own instance | [[Self Hosting]] |
| Troubleshoot issues | [[FAQ]] |

## Links

- **Mainnet**: https://issues.cash
- **Testnet**: https://testnet3.issues.cash
- **GitHub App**: https://github.com/apps/issues-cash
- **Source Code**: https://github.com/dlbnco/issues.cash
