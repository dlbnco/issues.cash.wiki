# GitHub Integration

issues.cash integrates with GitHub via a GitHub App that handles webhooks for issues, comments, and pull requests.

## Installing the App

1. Go to https://github.com/apps/issues-cash
2. Click **Install**
3. Select the account/organization
4. Choose repositories:
   - **All repositories** - Enable bounties on all repos
   - **Only select repositories** - Pick specific repos

## Permissions

The app requests these permissions:

| Permission | Access | Purpose |
|------------|--------|---------|
| Issues | Read & Write | Read issue content, post bounty comments |
| Pull requests | Read & Write | Detect merges, post claim confirmations |
| Metadata | Read | Access repository information |

## Events

The app subscribes to:

- **Issue comments** - Detect `/bounty` commands
- **Issues** - Detect when issues are closed (for refunds)
- **Pull requests** - Detect `/claim` commands and merges

## Network Configuration

By default, bounties use **mainnet**. To use testnet:

1. Go to your repository's **Settings**
2. Navigate to **Secrets and variables** → **Actions** → **Variables**
3. Add a new variable:
   - Name: `BCH_NETWORK`
   - Value: `testnet3`

The bot reads this variable to determine which network to use for that repository.

## How It Works

### Bounty Creation

1. You comment `/bounty 1.0 --refund bitcoincash:q...` on an issue
2. GitHub sends a webhook to issues.cash
3. The bot verifies you're a maintainer
4. A smart contract is deployed
5. The bot replies with funding instructions

### Funding Detection

A background job checks pending bounties every few minutes:
1. Queries the blockchain for contract balance
2. When funds arrive, updates status to ACTIVE
3. Posts an update comment on the issue

### PR Merge (Payout)

1. A contributor's PR with `/claim` is merged
2. GitHub sends a webhook
3. The oracle verifies the merge
4. Signs a transaction to the contributor's address
5. Broadcasts the transaction
6. Posts a confirmation comment

### Issue Closed (Refund)

1. You close the issue without merging a claiming PR
2. GitHub sends a webhook
3. The oracle verifies no solution was merged
4. Signs a refund transaction to your address
5. Broadcasts the transaction
6. Posts a confirmation comment

## Bot Comments

The bot posts comments for:

| Event | Comment |
|-------|---------|
| Bounty created | Funding instructions with contract address |
| Bounty funded | Status update showing active bounty |
| Claim registered | Confirmation of contributor's claim |
| PR merged | Payout details and transaction link |
| Issue closed | Refund details and transaction link |
| Bounty cancelled | Confirmation of cancellation |
| Errors | Error message explaining what went wrong |

## Troubleshooting

### "Not a maintainer"

Only users with OWNER, MEMBER, or COLLABORATOR association can create bounties. Check your repository permissions.

### Bot not responding

1. Verify the app is installed on the repository
2. Check that the app has the required permissions
3. Ensure the issue/PR is in a repository where the app is active

### Wrong network

If you created a bounty on the wrong network:
1. Cancel the unfunded bounty with `/bounty cancel`
2. Update the `BCH_NETWORK` variable
3. Create a new bounty

## Uninstalling

1. Go to https://github.com/settings/installations
2. Find "issues-cash"
3. Click **Configure**
4. Click **Uninstall** at the bottom

**Note:** Uninstalling doesn't affect existing funded bounties. They remain on the blockchain and can still be completed, refunded, or timed out.

## See Also

- [[GitLab Integration]] - Alternative platform setup
- [[Creating Bounties]] - Command reference
- [[Self Hosting]] - Run your own instance
