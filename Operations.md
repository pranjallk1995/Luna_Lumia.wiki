## Database UI

Lumia's database is in Luna Sentia's PostgreSQL, which is not published to the host. Inspect it with [Adminer in Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#database-ui)
at <http://127.0.0.1:19000> (System `PostgreSQL`, Server `luna-sentia-db`, Username and
Database `lunalumia`, Password your `POSTGRES_PASSWORD`), or through the container:

```sh
docker compose -f ../Luna_Sentia/docker-compose.yaml exec postgres psql -U sentia -d lunalumia
```

The owner's tables are in the schema `u_owner`, so qualify them, as in `SELECT * FROM u_owner.lights`.

The data lives in Sentia's `luna_sentia_postgres_data` volume, so it survives recreating Lumia's containers.


## Docker Swarm

Luna Lumia runs as the Docker Swarm stack `luna_lumia` (`docker-stack.yaml`): its page twice, a master and a
backup behind Luna Sentia's proxy, so updating Lumia never takes the page down, and its backend once, replacing
itself start-first, since it plays schemes, runs schedules and listens for hotkeys. `./luna.sh start lumia`
updates it; `./luna.sh status lumia` lists its services. Never `docker compose up` its `mcp` or `ui`: the proxy
holds ports 18002 and 18502. See [Docker Swarm](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#docker-swarm-updates-without-downtime) in Sentia's wiki.
