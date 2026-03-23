issues.cash works with GitLab via webhooks. This includes both gitlab.com and self-hosted GitLab instances.

## Setup Overview

Unlike GitHub (which uses an app), GitLab requires manual webhook configuration per project.

## Step 1: Create an Access Token

The token allows the bot to post comments. Skip this if you don't need bot comments.

1. Go to your project's **Settings** → **Access Tokens**
2. Create a new token:
   - Name: `issues-cash-bot`
   - Role: **Maintainer**
   - Scopes: **api**
   - Expiration: Set as needed (or no expiration)
3. Copy the token (e.g., `glpat-xxxxxxxxxxxxxxxxxxxx`)

## Step 2: Configure the Webhook

1. Go to **Settings** → **Webhooks** → **Add new webhook**

2. Configure:
   | Field | Value |
   |-------|-------|
   | URL | `https://issues.cash/api/webhooks/gitlab` |
   | Secret token | `your-secret\|glpat-xxx` (see format below) |
   | Trigger | Comments, Issues events, Merge request events |
   | SSL verification | Enable (recommended) |

3. Click **Add webhook**

### Secret Token Format

```
<secret>|<token>
```

- `secret` - A random string you create (used to verify webhooks)
- `token` - The access token from Step 1 (optional, for bot comments)

**Examples:**
```
# Without bot comments
mysecretkey123

# With bot comments
mysecretkey123|glpat-xxxxxxxxxxxxxxxxxxxx
```

## Step 3: Configure Network (Optional)

By default, bounties use **mainnet**. To use testnet:

1. Go to **Settings** → **CI/CD** → **Variables**
2. Add a variable:
   - Key: `BCH_NETWORK`
   - Value: `testnet3`
   - Protected: No
   - Masked: No

**Note:** Reading CI/CD variables requires Maintainer role. If your access token has Developer role, the bot will fall back to mainnet.

## How It Works

### Trust-On-First-Use (TOFU)

GitLab credentials are stored on the first webhook:

1. First webhook arrives with secret `mysecret|glpat-xxx`
2. issues.cash stores the project ID, secret, and token
3. Future webhooks are verified against stored secret
4. If a webhook has a new token (same secret), it's automatically updated

This allows you to rotate tokens without reconfiguring the webhook.

> **Security note:** Because the first webhook registers credentials automatically, a project slot could theoretically be claimed by a third party before you set up your webhook. This is an inherent trade-off of the TOFU model. If you run into this, see [Webhook signature verification failed](#webhook-signature-verification-failed) below.

### Events

| GitLab Event | Action |
|--------------|--------|
| Note on Issue | Parse `/bounty` command |
| Issue closed | Trigger refund |
| Merge Request opened/updated | Parse `/claim` command |
| Merge Request merged | Trigger payout |
| Merge Request closed | Reject claim |

## Commands

Same syntax as GitHub:

**Create bounty** (comment on issue):
```
/bounty <amount> --refund <address> [--expiry <days>]
```

**Claim bounty** (in merge request description):
```
/claim <issue_number> --address <your_address>
```

**Cancel bounty** (comment on issue):
```
/bounty cancel
```

## Self-Hosted GitLab

issues.cash supports self-hosted GitLab instances automatically:

1. The instance URL is extracted from the webhook payload
2. No additional configuration needed
3. Each instance+project combination is tracked separately

Example: A project at `https://gitlab.example.com/myorg/myrepo` will be stored and verified independently.

## Token Rotation

To rotate your access token:

1. Create a new token in **Settings** → **Access Tokens**
2. Update the webhook secret to include the new token:
   ```
   your-secret|glpat-new-token-here
   ```
3. Trigger any webhook event (e.g., comment on an issue)
4. The bot automatically updates the stored token

The secret part must remain the same for verification.

## Troubleshooting

### "Webhook signature verification failed"

- Verify the secret part of your webhook token is correct
- If this is the first webhook, it will be stored automatically
- Check that SSL verification is enabled if using HTTPS

**If your secret is correct but webhooks are still failing**, your project slot may have been registered under a different secret before you set up the webhook. This can happen if someone else (or a stale test webhook) triggered registration first.

To reset your project's credentials, open an issue at [github.com/dlbnco/issues.cash/issues](https://github.com/dlbnco/issues.cash/issues) with:
- Your GitLab project URL (e.g., `https://gitlab.com/myorg/myrepo`)
- Confirmation that you are a maintainer of the project

The slot will be cleared and you can re-register with your own secret.

### Bot not posting comments

1. Verify you included an access token in the webhook secret
2. Check the token has `api` scope
3. Verify the token has Maintainer role
4. Token may have expired - create a new one

### "No network configured, using mainnet"

- This is normal if you haven't set `BCH_NETWORK`
- To use testnet, add the CI/CD variable as described above
- Tokens with Developer role cannot read CI/CD variables

### Wrong network

1. Cancel the unfunded bounty with `/bounty cancel`
2. Update or add the `BCH_NETWORK` CI/CD variable
3. Create a new bounty

## Limitations

- Each project needs its own webhook configuration
- Organization-wide webhooks are not supported
- The access token is stored (encrypted) for posting comments

## See Also

- [[GitHub Integration]] - Alternative platform setup
- [[Creating Bounties]] - Command reference
- [[Self Hosting]] - Run your own instance
