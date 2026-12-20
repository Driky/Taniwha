# Server Setup Guide

Production runs on [Coolify](https://coolify.io). It builds this repository's `Dockerfile` on the server, runs the container and routes `https://taniwha.driky.lol` to it. This page is the contract the Coolify application must honour. The server itself is documented in the private repository `Driky/homelab`.

## How a deploy happens

1. A commit lands on `main` and the `CI` workflow runs.
2. If CI is green, the `CD` workflow runs `.github/scripts/deploy.sh`. It checks that `main` still points at the tested commit, then asks Coolify's API to deploy.
3. Coolify clones `main`, builds the image, stops the old container and starts the new one.
4. The script waits for the build to finish, checks which commit Coolify deployed, then waits for `/health` to answer through the public address.

Coolify's own auto deploy stays off, because it would deploy a push before CI has passed.

### Why the old container stops first

Each container loads the users, labels and throttle settings into memory at start, and rewrites the whole file on every change. If two ran side by side, the new one could erase a passkey or label saved through the old one. So "Consistent container names" is on in Coolify, which turns rolling updates off.

The cost is a short outage at each deploy. A new container that fails its health check leaves the site down until the next good deploy, so see [Rollback](#rollback).

## Coolify settings

| Setting | Value |
|---|---|
| Repository | `https://github.com/Driky/Taniwha`, branch `main` |
| Build pack | Dockerfile, `/Dockerfile` |
| Domain | `https://taniwha.driky.lol` |
| Ports exposes | `4000` |
| Ports mappings | none: a published port would answer on the public IP without HTTPS |
| Health check | HTTP, `GET http://localhost:4000/health`, expects 200 |
| Consistent container names | on |
| Auto deploy | off |

The health check runs `curl` inside the container, which is why the image installs it. It must use `localhost`: `force_ssl` redirects other hostnames to HTTPS. `/health` answers 200 even when rtorrent is down, so restarting rtorrent does not take Taniwha out of service.

### Mounts

All three are directory mounts. The container runs as uid 1001, which is `driky` on the server. That user owns the socket and the data, so do not change the uid in the Dockerfile.

| On the server | In the container | Holds |
|---|---|---|
| `/var/run/driky` | `/var/run/rtorrent` | rtorrent's socket, `.rtorrent.sock` |
| `/srv/taniwha/data` | `/data/taniwha` | `credentials.enc`, `labels.json`, `throttle_settings.json` |
| `/home/driky/torrents/rtorrent` | `/home/driky/torrents/rtorrent` | the downloads, at the path rtorrent uses, so that "delete files" finds them |

**Mount the socket's directory, never the socket file.** rtorrent deletes its socket on exit and creates a new one at each start. A file mount would keep pointing at the deleted socket until Taniwha restarted.

If rtorrent runs under another uid, give the container the group that owns the socket with the custom Docker option `--group-add <gid>`. That group needs `g+rx` on the directory and `g+rw` on the socket. An ACL on the socket file does not work, since it is lost when rtorrent creates the socket again.

Create the data directory before the first deploy. Docker would create it as root, and Taniwha could not write to it:

```bash
sudo install -d -o 1001 -g 1001 /srv/taniwha/data
```

### Environment variables

Set them as runtime variables only: the build needs none of them.

| Variable | Value |
|---|---|
| `SECRET_KEY_BASE` | secret, 64 characters or more (`mix phx.gen.secret`) |
| `TANIWHA_API_KEY` | secret, the key API clients exchange for a token |
| `PHX_HOST` | `taniwha.driky.lol` |
| `PORT` | `4000` |
| `RTORRENT_SOCKET` | `/var/run/rtorrent/.rtorrent.sock` |
| `TANIWHA_DATA_DIR` | `/data/taniwha` |
| `TANIWHA_DOWNLOADS_DIR` | `/home/driky/torrents/rtorrent` |
| `OTEL_*` | see [OpenTelemetry configuration](#opentelemetry-configuration) |

**`PHX_HOST` must not change.** It is the WebAuthn `rp_id`, and every passkey is bound to it.

**`SECRET_KEY_BASE` must not change either.** `credentials.enc` is encrypted with it. With another key, Taniwha logs `failed to decrypt credentials file` and starts with no users, and the next account created overwrites the file. If you must rotate it, delete `credentials.enc`, restart, and create the admin account again from the setup page.

## GitHub settings

| Kind | Name | Value |
|---|---|---|
| Repository secret | `COOLIFY_DEPLOY_TOKEN` | a Coolify API token with the abilities `deploy` and `read` only |

The address of Coolify and the id of the application are not secret and are written in `.github/workflows/cd.yml`.

## Rollback

In Coolify, open the application's Rollback page and choose an earlier image that is still on the server. If it is gone, revert the commit on `main` and let CD deploy it.

## Troubleshooting

- **The deploy says "main moved on".** A newer commit arrived, and its own CD run deploys it.
- **Coolify finished but `/health` does not answer.** Read the container's log in Coolify. Traefik only routes to a container whose health check passes.
- **`/health` says `"rtorrent": "disconnected"`.** Check that rtorrent runs and that `/var/run/driky/.rtorrent.sock` exists and belongs to uid 1001.

---

## OpenTelemetry configuration

Taniwha ships with built-in OTel tracing, metrics, and structured logging. In production the OTLP exporter is active; in development the stdout exporter is used.

### Environment variables

Set these on the Coolify application:

```bash
# Required — URL of your OTLP collector (HTTP/protobuf endpoint)
OTEL_EXPORTER_OTLP_ENDPOINT=http://your-collector:4318

# Optional
OTEL_SERVICE_NAME=taniwha
OTEL_EXPORTER_OTLP_PROTOCOL=http_protobuf   # or grpc
OTEL_EXPORTER_OTLP_HEADERS=signoz-ingestion-key=<key>   # for SigNoz Cloud
OTEL_TRACES_SAMPLER=always_off              # to disable tracing
```

If `OTEL_EXPORTER_OTLP_ENDPOINT` is not set, Taniwha will warn at startup and default to `http://localhost:4318` (which will silently drop spans if no collector is running there).

### SigNoz Cloud example

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=https://ingest.us.signoz.cloud:443
OTEL_EXPORTER_OTLP_HEADERS=signoz-ingestion-key=<your-key>
OTEL_EXPORTER_OTLP_PROTOCOL=http_protobuf
```

### Verifying traces arrive

1. Start the app and make a request (e.g., `curl https://taniwha.driky.lol/health`).
2. In your backend UI (SigNoz → Traces, Jaeger UI, Grafana Explore), search for service `taniwha`.
3. You should see an HTTP span for `GET /health` with a child `taniwha.commands.system_pid` span.

For the full catalogue of custom spans and metrics see [`docs/observability.md`](observability.md).
