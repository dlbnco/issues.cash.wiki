# Self Hosting

This guide explains how to deploy your own instance of issues.cash.

## Prerequisites

- **Node.js** 18 or later
- **PostgreSQL** 14 or later
- **Domain** with HTTPS (required for webhooks)
- **GitHub App** (for GitHub integration)

## Quick Start

```bash
# Clone the repository
git clone https://github.com/dlbnco/issues.cash.git
cd issues.cash

# Install dependencies
yarn install

# Set up environment variables
cp .env.example .env
# Edit .env with your values

# Set up database
npx prisma migrate deploy
npx prisma generate

# Build and start
yarn build
yarn start
```

## Environment Variables

### Required

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | PostgreSQL connection string |
| `BCH_NETWORK` | `mainnet` or `testnet3` |

### GitHub Integration

| Variable | Description |
|----------|-------------|
| `GITHUB_APP_ID` | Your GitHub App ID |
| `GITHUB_PRIVATE_KEY` | Base64-encoded private key |
| `GITHUB_WEBHOOK_SECRET` | Secret for webhook verification |

### GitLab Integration

GitLab uses per-project TOFU authentication. No global environment variables needed.

### Optional

| Variable | Description | Default |
|----------|-------------|---------|
| `COMMISSION_BPS` | Commission rate in basis points | `0` |
| `ZERO_COMMISSION_PROJECTS` | Comma-separated partner list | (none) |
| `NEXT_PUBLIC_BCH_NETWORK` | Network filter for website UI | `mainnet` |

## Oracle Keys

The oracle uses ECDSA keys to sign contract transactions. Keys are automatically generated on first use and stored in:

- `oracle-key-mainnet.json` - Mainnet oracle key
- `oracle-key-testnet3.json` - Testnet oracle key

**IMPORTANT:** Back up these files! If lost, existing bounty contracts cannot be completed or refunded (only timeout recovery will work).

### Key Format

```json
{
  "privateKey": "hex-encoded-32-bytes",
  "publicKey": "hex-encoded-33-bytes-compressed"
}
```

### Key Security

- Keys are automatically added to `.gitignore`
- Never commit keys to version control
- Store backups in a secure location
- Consider using environment variables for production

## Database Setup

### Create Database

```sql
CREATE DATABASE issues_cash;
```

### Run Migrations

```bash
# Development (creates migration files)
npx prisma migrate dev

# Production (applies existing migrations)
npx prisma migrate deploy
```

### Database GUI

```bash
npx prisma studio
```

## GitHub App Setup

1. Go to https://github.com/settings/apps/new

2. Configure the app:
   | Setting | Value |
   |---------|-------|
   | Name | Your app name |
   | Homepage URL | Your deployment URL |
   | Webhook URL | `https://yourdomain.com/api/webhooks/github` |
   | Webhook secret | Generate a random string |

3. Set permissions:
   - Issues: Read & Write
   - Pull requests: Read & Write
   - Metadata: Read

4. Subscribe to events:
   - Issue comment
   - Issues
   - Pull request

5. Generate a private key and download it

6. Set environment variables:
   ```bash
   GITHUB_APP_ID=123456
   GITHUB_PRIVATE_KEY=$(base64 -w0 your-app.private-key.pem)
   GITHUB_WEBHOOK_SECRET=your-webhook-secret
   ```

## Cron Jobs

Set up periodic jobs to:

### Check Pending Bounties

Detects when bounties are funded:

```bash
# Every 5 minutes
*/5 * * * * curl -X POST https://yourdomain.com/api/cron/check-pending-bounties
```

### Process Expired Bounties

Handles timeout recovery:

```bash
# Every hour
0 * * * * curl -X POST https://yourdomain.com/api/cron/process-expired-bounties
```

## Deployment Options

### Vercel

1. Connect your repository to Vercel
2. Set environment variables in project settings
3. Deploy

Note: You'll need external PostgreSQL (e.g., Supabase, Neon, Railway).

### Docker

```dockerfile
FROM node:18-alpine

WORKDIR /app
COPY . .

RUN yarn install --frozen-lockfile
RUN yarn build

EXPOSE 3000
CMD ["yarn", "start"]
```

### Traditional Server

```bash
# Install PM2
npm install -g pm2

# Start application
pm2 start yarn --name issues-cash -- start

# Save configuration
pm2 save
pm2 startup
```

## Multi-Network Deployment

To serve both mainnet and testnet:

1. Deploy two instances with different `NEXT_PUBLIC_BCH_NETWORK`:
   - `issues.cash` → `NEXT_PUBLIC_BCH_NETWORK=mainnet`
   - `testnet.issues.cash` → `NEXT_PUBLIC_BCH_NETWORK=testnet3`

2. Both can share the same database (bounties have a `network` field)

3. Both can share the same GitHub App (network is per-repository via variables)

## Monitoring

### Health Check

The application serves requests at `/` when running.

### Logs

Check application logs for:
- Webhook processing errors
- Oracle signing failures
- Database connection issues

### Blockchain

Monitor contract addresses using a BCH explorer:
- Mainnet: https://blockchair.com/bitcoin-cash
- Testnet: https://testnet.bch.loping.net

## Troubleshooting

### "Oracle keys not found"

Keys are auto-generated. If you're seeing this error:
1. Check file permissions in the working directory
2. Verify `oracle-key-{network}.json` exists
3. Try generating manually (see source code)

### Database connection failed

1. Verify `DATABASE_URL` format: `postgresql://user:pass@host:5432/db`
2. Check PostgreSQL is running
3. Verify network connectivity
4. Check SSL requirements

### Webhook signature verification failed

1. Verify `GITHUB_WEBHOOK_SECRET` matches GitHub App config
2. Check the raw request body isn't being modified
3. Verify Content-Type is `application/json`

### Contract transactions failing

1. Check oracle key is correct for the network
2. Verify contract parameters match stored values
3. Check BCH network connectivity (Electrum servers)

## See Also

- [[Smart Contract]] - How the escrow contract works
- [[GitHub Integration]] - GitHub App details
- [[GitLab Integration]] - GitLab webhook setup
- [[Commission]] - Fee configuration
