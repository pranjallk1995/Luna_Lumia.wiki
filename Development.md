## Project structure

The backend follows the same layered layout across all three Luna apps:

- `mcp/app/core/` - configuration, validation, and domain primitives.
- `mcp/app/data/` - database setup and repositories.
- `mcp/app/services/` - use cases and orchestration.
- `mcp/app/integrations/` - devices and peer-app integrations.
- `mcp/app/transport/` - MCP tools, HTTP routes, authentication, and branding.
- `mcp/app/main.py` - composition root.

```text
.
|-- docker-compose.yaml
|-- README.md
|-- UI_STYLE_GUIDE.md
|-- mcp/
|   |-- Dockerfile
|   |-- requirements.txt
|   |-- app/
|   |   |-- core/
|   |   |-- data/
|   |   |-- integrations/
|   |   |-- services/
|   |   |-- transport/
|   |   |-- main.py
|   |-- tests/
|-- ui/
    |-- Dockerfile
    |-- requirements.txt
    |-- assets/
    |-- config.py
    |-- gateway.py
    |-- sso.py
    |-- tests/
    |-- web/
```

The browser app in `web/` talks only to `gateway.py`, which forwards an allowlist of backend routes.

## Development workflow

```sh
docker compose up --build --watch
```

Gateway changes synchronize into `/workspace/ui` and restart it; changes under `ui/web/src` rebuild the UI image (for hot reload, run `npm run dev` in `ui/web`). MCP changes synchronize into `/workspace/mcp/app` and restart MCP. Dependency or Dockerfile changes rebuild the affected service. Named volumes are never watched. Compose Watch must remain running.

Run tests:

```sh
docker compose exec mcp python -m unittest discover -s tests
docker compose exec ui python -m unittest discover -s tests
```

### UI modules

The UI is a React and TypeScript app built with Vite. Device control and persistence
remain in MCP, so the browser app holds no backend logic.

- `ui/gateway.py` - serves the built app, reports the session and settings at
  `/auth/session`, checks the shared session and allowlist on every data request, and
  forwards an allowlist of backend routes with the private API token.
- `ui/sso.py` and `ui/config.py` - single sign-on through Luna Sentia with the
  allowlist check, and validated gateway settings, including the ones the browser
  app reads from `/auth/session`.
- `ui/web/src/App.tsx` - sign-in pages, shared header, navigation, and manual status refresh.
- `ui/web/src/api.ts` - the backend routes and hooks; light changes apply on screen
  first and roll back if the backend or a bulb refuses them.
- `ui/web/src/dashboard.ts` - pure lookups and wording: targets, membership rules,
  scheme details, and schedule times, covered by `npm test`.
- `ui/web/src/components/LightsTab.tsx` - network discovery, inventory counters, inline
  name editing, room labels, live power controls, brightness, colors, and deletion.
- `ui/web/src/components/RoomsTab.tsx` - room creation and editing, exclusive membership,
  room-level power, member status bubbles, and background images.
- `ui/web/src/components/SchemesTab.tsx` - solid and sequence scheme editors, reusable
  transitions, previews, and apply/stop actions.
- `ui/web/src/components/SchedulesTab.tsx` - saved location, fixed and solar schedules,
  alarms, weekday selection, enablement, and deletion.
- `ui/web/src/styles.css` - Luna design tokens, responsive layout, mobile icon-only
  navigation, and card and image styling.

### MCP modules

The backend is split into transport, application services, persistence, and
external integrations. HTTP routes and MCP tools are adapters over the same
`LumiaService` facade, which keeps validation and behavior consistent for the UI
and conversational clients.

- `mcp/app/main.py` - composition root that loads settings, opens and initializes
  PostgreSQL, builds integrations/services, registers transports, starts workers,
  and closes resources during shutdown.
- `mcp/app/core/config.py`, `models.py`, and `errors.py` - validated settings,
  shared domain/request models, and transport-independent application errors.
- `mcp/app/transport/http_routes.py` - authenticated REST endpoints used by the
  browser app's gateway, including health and public branding routes.
- `mcp/app/transport/mcp_tools.py` - conversational tool schemas and handlers
  that translate tool arguments into calls on the application facade.
- `mcp/app/transport/auth.py` and `branding.py` - bearer-token enforcement plus
  favicon, icon, and MCP server-brand metadata.
- `mcp/app/services/application.py` - `LumiaService` facade for inventory,
  control, rooms/groups, images, schemes, transitions, and schedules.
- `mcp/app/services/playback.py` - active sequence tasks, timing, interpolation,
  looping, and cancellation, plus beat pulses timed by a track's clock.
- `mcp/app/services/presets.py` - idempotent installation of built-in schemes and
  transitions.
- `mcp/app/services/music.py` - reading a track's mood from Luna Vibia's tags and
  caption, the mood-to-scheme slots, and the music automation.
- `mcp/app/services/sun.py` and `workers.py` - sunrise/sunset calculation and the
  background loops that run schedules and follow the weather and the music.
- `mcp/app/data/database.py` and `repositories.py` - connection-pool ownership,
  additive schema initialization, transactions, and PostgreSQL queries.
- `mcp/app/integrations/devices.py` - WiZ discovery, MAC lookup, live status, and
  device commands, isolated from database and transport code.
- `mcp/app/integrations/room_images.py` - name-based image selection and visual
  scheme matching for room and light backgrounds.
- `mcp/app/integrations/vibia.py` - Luna Vibia's playback status, read over the
  shared network.

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-lumia`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar lumia`.

