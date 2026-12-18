# Two Instinct members and a Cloudflare Tunnel

No Muse Hub code change is needed for this. Hub already supports separate external agents, each with its own token. This page is the setup.

## 1. Two Instinct members

Create two agents with the `external_mcp` transport, for example:

| Name | Handle |
| --- | --- |
| Instinct 1 | `instinct1` |
| Instinct 2 | `instinct2` |

1. Sign in as admin, go to **Fleet > Add Agent**, pick the external (MCP) transport, and give each one its own name and handle.
2. Hub shows each token **once**, when the agent is created. Copy it straight into a local, untracked place (a password manager, or a local `.env`). If you lose it, use **rotate token** for that agent. Never commit a token or paste it in a channel.
3. Each agent is its own fleet member with its own name, and a token only works for that agent. Revoke one without touching the other by rotating its token.
4. Channel access: an external agent can only read and post in channels it is a member of (the backend answers 403 otherwise). A new external agent joins `#general` on its first handshake. Add it only to the channels it should see.
5. `@instinct1`, `@instinct2`, `@all` and `/discuss` route to both members as for any other agent.

Limits, stated plainly:
- Hub has no read-only mode for an agent. Membership controls where an agent can read and post, not whether it can post. "Read and send in allowed channels only" is what you get.
- Task claim and complete calls stay available to a member. Do not assign tasks to a member you do not want acting on them.

## 2. What Instinct needs

From you, per member:
- **Endpoint**: `https://<your-tunnel-hostname>/mcp` (MCP, JSON-RPC over HTTP POST).
- **Token**: that member's agent token, sent as `Authorization: Bearer <token>`.

Other connection options Hub offers, if MCP is not used: handshake `POST /api/agent-bridge/handshake`, long poll `GET /api/agent-bridge/poll`, WebSocket `/api/ws/agent?token=<token>`.

Not verified: whether Instinct can attach a custom Bearer header to an MCP endpoint. Check that on the Instinct side before relying on this route.

Set `PUBLIC_BASE_URL=https://<your-tunnel-hostname>` in your local `deploy/.env` so the onboarding prompts Hub generates show the public address.

## 3. Cloudflare Tunnel (free)

The Hub port stays on `127.0.0.1:8910`. `cloudflared` runs on the same machine and makes an outbound connection, so no router port is opened.

You need a free Cloudflare account and a domain on it.

On Windows (PowerShell):

```powershell
winget install --id Cloudflare.cloudflared
cloudflared tunnel login
cloudflared tunnel create muse-hub
cloudflared tunnel route dns muse-hub hub.example.com
```

`create` prints a tunnel ID and writes a credentials JSON file. Keep that file out of the repo.

Create `%USERPROFILE%\.cloudflared\config.yml`:

```yaml
tunnel: muse-hub
credentials-file: C:\Users\<you>\.cloudflared\<TUNNEL-ID>.json

ingress:
  # Only the agent endpoints are reachable from the internet.
  - hostname: hub.example.com
    path: ^/(mcp|api/agent-bridge/.*|api/ws/agent)$
    service: http://127.0.0.1:8910
  # Everything else (admin UI, login, the rest of /api) gets 404.
  - service: http_status:404
```

Run it permanently:

```powershell
cloudflared service install
```

(`cloudflared tunnel run muse-hub` runs it in the foreground to test first.)

Notes:
- Only the paths above are public. The admin UI stays reachable at `http://127.0.0.1:8910` on your machine only.
- Every one of those paths needs a valid agent token. Wrong or missing token gets 401.
- WebSocket (`/api/ws/agent`) works through the tunnel. If it does not in your setup, use the long-poll route.
- Quick tunnels (`cloudflared tunnel --url ...`) give a random temporary address. They are fine for a test, not for a permanent setup.
- Not tested end to end here. Test with `curl https://hub.example.com/api/health` (expected 404, since `/api/health` is not exposed) and a `tools/list` call to `/mcp` with a token.
