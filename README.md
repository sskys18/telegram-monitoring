# telegram-monitoring

A Bun and TypeScript Telegram user-client that monitors a curated list of broadcast channels and forwards new messages to one configured destination.

## Message flow

1. The client connects to Telegram using the account credentials and session configured locally.
2. On its first successful run, if `channels.json` does not exist, it lists the account's broadcast channels, writes them to `channels.json`, disconnects, and exits. Review the file and remove every channel that should not be forwarded before restarting.
3. While running, new messages are checked against the channel IDs in `channels.json`. Messages from unlisted chats are ignored.
4. A matching message is forwarded to `DESTINATION_GROUP_ID`. The process also logs a text preview of up to 60 characters, or `(media)` for messages without text.

## Configure and run

Install Bun, then install dependencies and prepare the local environment file:

```bash
bun install
cp .env.example .env
```

Set the values in `.env`:

| Variable | Purpose |
| --- | --- |
| `TELEGRAM_API_ID` | Telegram application ID. |
| `TELEGRAM_API_HASH` | Telegram application hash. |
| `TELEGRAM_PHONE_NUMBER` | Phone number for the Telegram account. |
| `DESTINATION_GROUP_ID` | Numeric group ID or username to receive forwarded messages. |

Start the client with:

```bash
bun run start
```

On first login, the client prompts for the Telegram login code and, if enabled, the two-factor password. It saves the authenticated session in `session.json`. After reviewing the generated `channels.json`, run the start command again to begin forwarding. The destination must be reachable by the account.

## Credentials and safe operation

There is no offline or dry-run mode. Starting the client authenticates with Telegram, and once a reviewed channel list exists, matching new messages are forwarded automatically. Do not start it unless that forwarding behavior is intended. Console output includes message previews, so handle logs as potentially sensitive data.

The repository ignores `.env`, `session.json`, and `channels.json`. Keep the API hash, login credentials, session file, and local channel configuration private. The session file grants authenticated account access and should be protected like a credential.

The optional Terraform configuration provisions an EC2 instance and writes a private SSH key to `terraform/clawdbot.pem`. Its security group currently allows SSH from `0.0.0.0/0`, and the configuration does not install or start this application. Restrict SSH ingress and protect the generated key before using that infrastructure.
