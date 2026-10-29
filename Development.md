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
    |-- .streamlit/
    |-- assets/
    |-- app.py
    |-- auth.py
    |-- config.py
    |-- styles.py
    |-- services/
    |-- domain/
    |-- views/
    |-- tests/
```

`views/` uses `services/` and `domain/`; `domain/` imports neither Streamlit nor the API client.

## Development workflow

```sh
docker compose up --build --watch
```

UI changes synchronize into `/workspace/ui`. MCP changes synchronize into `/workspace/mcp/app` and restart MCP. Dependency or Dockerfile changes rebuild the affected service. Named volumes are never watched. Compose Watch must remain running.

Run tests:

```sh
docker compose exec mcp python -m unittest discover -s tests
docker compose exec ui python -m unittest discover -s tests
```

### UI modules

The UI is intentionally thin: views render Streamlit components, the API client
performs authenticated requests, and the domain layer converts API payloads into
display-ready state. Device control and persistence remain in MCP, so rerunning
Streamlit does not duplicate backend logic.

- `ui/app.py` - composition root for sign-in, shared header, navigation, manual
  status refresh, and tab dispatch.
- `ui/sso.py` and `ui/config.py` - single sign-on through Luna Sentia with the
  allowlist check, and validated UI configuration loaded from environment variables.
- `ui/views/lights_tab.py` - network discovery, inventory counters, inline name
  editing, room labels, live power controls, brightness, colors, and deletion.
- `ui/views/rooms_tab.py` - room creation and editing, exclusive membership,
  room-level power, member status bubbles, and background images.
- `ui/views/schemes_tab.py` - solid and sequence scheme editors, reusable
  transitions, previews, and apply/stop actions.
- `ui/views/schedules_tab.py` - saved location, fixed and solar schedules,
  alarms, weekday selection, enablement, and deletion.
- `ui/views/shared.py` - reusable rendering helpers and mutation wrappers shared
  by multiple tabs.
- `ui/services/api.py` - typed authenticated HTTP client and backend error
  translation; it is the UI's only route to Lumia data and device actions.
- `ui/domain/dashboard.py` - Streamlit-free normalization, sorting, counters,
  status labels, and other dashboard presentation rules.
- `ui/styles.py` - Luna design tokens, component selectors, responsive layout,
  mobile icon-only navigation, and card/image styling.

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
  Streamlit client, including health and public branding routes.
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
