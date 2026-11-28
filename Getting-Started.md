## Quickstart

On one machine you need no `.env`. Clone Lumia beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Lumia.git
./Luna_Sentia/luna.sh start lumia
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Lumia. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18502> and sign in as Sentia's owner with one click. Add your bulbs from the Lights tab, which scans your network for them. Clone and name Luna Vibia too if the lights should follow its music. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build lumia`. Before giving Lumia a
public address, set your own secrets as described in [Start](https://github.com/pranjallk1995/Luna_Lumia/wiki/Getting-Started#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Lumia/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it is healthy. Sentia runs
the PostgreSQL server that holds Lumia's `lunalumia` database, serves the models,
and creates the shared `luna_sentia_network` every Luna app joins. Lumia has no
database of its own: started before Sentia is healthy, it cannot reach its
data and keeps restarting until it can.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init   # creates the lunalumia role and database
docker compose ps                       # postgres and ollama must show (healthy)
```

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#is-sentia-healthy) if they do not.

To start Sentia and every Luna app together, with or without Compose Watch, use
`../luna.sh start [--watch]`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

A fresh clone needs no `.env`: `luna.sh start` runs Lumia with localhost defaults, where only Luna Sentia's owner may use it and the UI-to-backend token is `lunalumia-dev-token-for-localhost-only`. Set your own values before giving it a public (https) address; `luna.sh start` refuses a public app that still uses the default token.

To change them, copy the example environment file and fill in the placeholders:

```sh
cp .env.example .env
```

`LUNALUMIA_API_TOKEN` is a shared secret between the UI and the MCP server, not a key issued by any service. Generate your own random value of at least 32 characters:

```sh
openssl rand -hex 32
```

For [music schemes](https://github.com/pranjallk1995/Luna_Lumia/wiki/Home#music), set `LUNAVIBIA_API_TOKEN` to the same value as in
`Luna_Vibia/.env`; `LUNAVIBIA_API_URL` defaults to Vibia's address on the shared
network (`http://luna-vibia-mcp:8000`). Left blank, music is off and `get_music`
says why.

`*` allows everyone with a Luna account; otherwise separate accounts with commas. `MCP_PUBLIC_URL` is optional and defaults to `http://localhost:18002`; set it to your public HTTPS origin when the server is exposed (plain HTTP is accepted only for localhost).

### Sign-in

Lumia signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
Lumia needs no Google client of its own. Set in `.env`:

- `LUNA_SSO_URL`: Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in
  Sentia's `.env`), for example `https://auth.lunaapps.fyi`.
- `LUNA_SSO_INTERNAL_URL`: `http://luna-sentia-auth:8000`, where Lumia checks
  sessions over `luna_sentia_network`.
- `LUNALUMIA_ALLOWED_EMAILS`: who may use Lumia among the people with a Luna account: blank
  (the default) for Sentia's owner only, `*` for everyone, or a comma-separated list. The owner always may. Checked after Sentia confirms who is signed in.

Sentia's auth service must be healthy before Lumia can sign anyone in; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on) for its setup.

Start Lumia:

```sh
docker compose up --build
```

Open:

- UI: <http://127.0.0.1:18502>
- Health: <http://127.0.0.1:18002/health>
- MCP: <http://127.0.0.1:18002/mcp> (clients sign in; see Connecting an MCP client)
- Favicon: <http://127.0.0.1:18002/favicon.ico>
- Icons: `/icons/icon-{48,96,192,512}.png`

| Setting | Default |
| --- | --- |
| Database | `lunalumia` |
| Username | `lunalumia` |
| Password | `lunalumia-dev` when unset |
| Database host | `luna-sentia-db` |
| Timezone | `Asia/Kolkata` |

The API token and email allowlist have no defaults. MCP clients must sign in through Luna Sentia.

## Codex MCP configuration (optional)

```toml
[mcp_servers.lunalumia]
url = "https://lumia-mcp.example.com/mcp"
enabled = true
required = false
startup_timeout_sec = 20
tool_timeout_sec = 60
```

Reload tasks that predate a newly added server or tool.

