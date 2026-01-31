# SimpleX SMP Server — Self-Hosted

Self-hosted [SimpleX Chat](https://simplex.chat) SMP (SimpleX Messaging Protocol) relay server.

## What This Does

Runs an SMP server that acts as a message relay for SimpleX Chat clients. Messages are end-to-end encrypted — the server only sees encrypted blobs and cannot read message content or identify users.

## Quick Start

```bash
# 1. Clone this repo
git clone <this-repo>
cd simplex-server

# 2. Configure
cp .env.example .env
# Edit .env — set ADDR to your domain/IP, optionally set PASS

# 3. Start
docker compose up -d

# 4. Get your server address
docker compose logs smp-server | grep "Server address"
```

## Server Address

After first start, the server generates its cryptographic identity. The server address will look like:

```
smp://<fingerprint>@<your-domain>:5223
```

Find it in the logs:
```bash
docker compose logs smp-server 2>&1 | grep "Server address"
```

## Using Your Server in SimpleX Chat

1. Open SimpleX Chat app
2. Go to Settings → Network & Servers → SMP Servers
3. Add your server address
4. Optionally disable the default servers

## Requirements

- Docker + Docker Compose
- A server with a public IP or domain
- Port 5223 open (TCP)
- ~512MB RAM, ~5GB disk

## Files

```
├── docker-compose.yml   # Main compose file
├── .env.example         # Configuration template
├── data/
│   ├── config/          # Server keys and config (auto-generated)
│   └── state/           # Message logs and state
└── README.md
```

## Security Notes

- **CA private key**: After first init, back up `data/config/ca.key` securely. This key can be used to rotate server TLS credentials without changing the server identity.
- **Password protection**: Set `PASS` in `.env` to prevent unauthorized users from creating queues on your server.
- **Store log**: Enabled by default — allows server restart without losing connections.

## XFTP (File Transfer)

To enable file sharing, uncomment the `xftp-server` service in `docker-compose.yml` and ensure port 443 is available.

## Monitoring

```bash
# View logs
docker compose logs -f smp-server

# Check health
docker compose ps
```

## Updating

```bash
docker compose pull
docker compose up -d
```

## References

- [SimpleX Chat](https://simplex.chat)
- [SMP Server Docs](https://simplex.chat/docs/server.html)
- [SimpleXMQ GitHub](https://github.com/simplex-chat/simplexmq)
- [Docker Hub](https://hub.docker.com/r/simplexchat/smp-server)
