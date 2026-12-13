## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Lumia/raw/main/docs/images/luna-ecosystem.svg)

<!-- luna-models:start -->
**Which app uses which model.** All of them run on Luna Sentia, which keeps Socia's chat model on the GPU and lets the others visit; see its [Models](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#models) and [Changing a model](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#changing-a-model).

| Model | Served by | Used by | Before changing it |
| --- | --- | --- | --- |
| `huihui_ai/qwen3-vl-abliterated:8b-instruct` (Qwen3-VL 8B, uncensored) | Ollama, at 16k context for every app; in Socia's chat model's place while Luna looks at a photo | Lexia (`DOCUMENT_MODEL`), Visia (`VISION_MODEL`), Vibia (`CAPTION_MODEL`), Fiora (`OLLAMA_MODEL`), Socia's photo replies (`LUNASOCIA_VISION_MODEL`) | `model_checks/check_model.py`, then Lexia's, Visia's and Vibia's `model_evaluations/` and Socia's cat game |
| `huihui_ai/qwen3-abliterated:8b` (Qwen3 8B, uncensored) | Ollama, resident at `SENTIA_RESIDENT_CONTEXT` | Socia's chat (`LUNASOCIA_CHAT_MODEL`) | `model_checks/check_model.py --context 8192`, then Socia's `model_evaluations/` |
| `qwen3-embedding:0.6b` (Qwen3-Embedding 0.6B) | Ollama, resident beside Socia's chat model (1 GB, at 4k) | Lexia's semantic search and Scientia's search (`EMBEDDING_MODEL` in each); what Socia remembers by herself, and the lines of her memory a message is about (`LUNASOCIA_EMBED_MODEL`) | Re-embed with Lexia's `reindex_semantic_search`; train Socia's neurons again (her notebook 03, Part B) |
| Qwen-Image 2.1 Turbo (4-bit text encoder, int8 diffusion model) | Sentia's imagegen (diffusers), GPU, one picture at a time | Socia's pictures of Luna; pictures drawn on request in Vita (food), Vibia (covers), Visia (new images) and Scientia (entries) | A few pictures by hand |
| SigLIP 2 (`google/siglip2-base-patch16-224`) | Visia itself, GPU only | Visia's meaning search | Pinned in Visia's image; `backfill_metadata` re-embeds |
| CLAP (`laion/clap-htsat-unfused`) | Vibia itself, GPU or CPU | Vibia's listening and search | Pinned in Vibia's image; every track is heard again |
| Docling (layout, tables, OCR) | Lexia itself, GPU or CPU | Lexia's page reading | Pinned in Lexia's image |
| Whisper `large-v3-turbo`, Kokoro 82M | Socia itself, GPU (about 1.5 GB, and 0.2 GB for CUDA, loaded at start) or CPU | Socia's voice messages and Luna's voice (`LUNASOCIA_STT_MODEL`, `LUNASOCIA_TTS_VOICE`, `LUNASOCIA_VOICE_DEVICE`) | Listen to a few replies; downloaded on first use |
| InsightFace `buffalo_l` (SCRFD, ArcFace) | Socia itself, GPU (about 0.4 GB, loaded with the vision model for a photo) or CPU | Whose faces are in a photo, Luna's or the owner's, told to her vision model | Socia's `model_evaluations/self_recognition.py`; non-commercial licence |
<!-- luna-models:end -->

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server of its own. Each app's data lives in Sentia's PostgreSQL (Lexia's documents and their extracted details in
Sentia's Neo4j graph), people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's image service (Qwen-Image 2.1 with diffusers), which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. The rose line is lab reports: Vita reads the health reports Lexia stores,
with their results and PDFs, for its Health reports page. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. Luna Scientia keeps
chapters of AI conversations: a LangGraph workflow asks the assistant for each part over MCP, and
Sentia's embedding model makes them searchable by meaning. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow. The green line is Socia using the other apps' MCP tools (Scientia's not yet)
and Sentia's, as the owner: it signs in to them with OAuth like any MCP client, so Luna can
play music, dim the lights or find a photo from the chat.

| Component | Technology | Purpose |
| --- | --- | --- |
| UI | React + TypeScript (Vite), served by a Starlette gateway | Lights, rooms, groups, schemes, schedules, and responsive controls |
| HTTP and MCP | FastMCP custom routes + tools | UI endpoints and conversational operations |
| Devices | Python + `pywizlight` | LAN discovery and direct WiZ control |
| Playback and workers | Python services | Sequence interpolation and recurring schedules |
| Database | PostgreSQL 17 in Luna Sentia (`luna-sentia-db`) | Devices, membership, images, schemes, and schedules |
| Network | `luna_sentia_network` (external) | Private discovery shared with other Luna apps, created by Luna Sentia |

Unique aliases: `luna-lumia-mcp` and `luna-lumia-ui`.

```text
React UI (through its gateway) or MCP client
        -> Luna Lumia MCP/API
        -> application services + PostgreSQL
        -> WiZ bulbs on the local network
```

Transport handlers call the `LumiaService` facade instead of SQL or device adapters directly. Lumia's database lives in Luna Sentia's PostgreSQL, which is not published to the host.

## Data model

### Database diagram

Each person's schema (`u_<id>` in the `lunalumia` database) holds these tables, drawn from the live database. Lines are foreign keys; a table without one is joined by value (a name, a date, an ID kept as text). `PK` marks primary keys, `FK` foreign keys, `UK` unique columns.

```mermaid
erDiagram
    group_members {
        int8 group_id PK, FK
        int8 light_id PK, FK
        text membership_kind
    }
    hotkeys {
        int8 id PK
        text combo UK
        text action
        int8 scene_id FK
        text target_type
        int8 target_id
        bool enabled
        timestamptz last_pressed
        timestamptz created_at
        text app
    }
    key_groups {
        int8 id PK
        text name UK
        jsonb keys
        bpchar color
        timestamptz created_at
    }
    light_groups {
        int8 id PK
        text name UK
        timestamptz created_at
        text background_image_url
        text kind
    }
    lights {
        int8 id PK
        text name
        inet ip_address
        text protocol
        bool is_on
        int2 brightness
        bpchar color
        bool reachable
        timestamptz last_seen
        timestamptz created_at
        text mac_address
        text background_image_url
        int2 color_temp
        text device
        int4 port
        text zone
        text leds
        jsonb keys
    }
    location {
        int2 id PK
        text name
        float8 latitude
        float8 longitude
        timestamptz updated_at
    }
    music_automation {
        int2 id PK
        bool enabled
        text target_type
        int8 target_id
        text last_applied
        timestamptz updated_at
        bool beats
        int4 beat_offset_ms
        float4 beat_strength
    }
    music_schemes {
        text mood PK
        int8 scene_id FK
    }
    playing {
        int8 light_id PK, FK
        int8 scene_id FK
    }
    room_images {
        text room_key PK
        text image_url
        timestamptz updated_at
    }
    scenes {
        int8 id PK
        text name UK
        bpchar color
        int2 brightness
        text kind
        int2 color_temp
        jsonb steps
        bool loops
        bool is_preset
    }
    schedules {
        int8 id PK
        text name
        text kind
        text target_type
        int8 target_id
        text action
        int8 scene_id FK
        time run_time
        int2_array weekdays
        bool enabled
        date last_run_date
        timestamptz created_at
        text time_mode
        int2 offset_minutes
        date run_date
    }
    transitions {
        int8 id PK
        text name UK
        int4 duration_ms
        text curve
        bool is_preset
    }
    weather_automation {
        int2 id PK
        bool enabled
        text target_type
        int8 target_id
        text last_applied
        timestamptz updated_at
    }
    weather_days {
        date day PK
        text location
        text summary
        text source
        jsonb periods
        timestamptz updated_at
    }
    weather_schemes {
        text condition PK
        text daypart PK
        int8 scene_id FK
    }
    lights ||--o| group_members : "light_id"
    light_groups ||--o{ group_members : "group_id"
    scenes ||--o{ schedules : "scene_id"
    scenes ||--o{ weather_schemes : "scene_id"
    scenes ||--o{ music_schemes : "scene_id"
    scenes ||--o{ hotkeys : "scene_id"
    scenes ||--o{ playing : "scene_id"
    lights ||--o| playing : "light_id"
```

### `lights`

One row per discovered or manually added light. It stores the editable name,
IP address, optional unique MAC address, protocol (`wiz`, `openrgb` or `icue`), PC
device name (PC devices share their PC's IP), and for a part of an OpenRGB device its `zone`
and `leds` range (IP, device, zone and range together are unique), the keys or LEDs last painted on
it (`keys`, each its own color; empty once it shows one color), last known power,
brightness, RGB color, color temperature, reachability, last-seen time, creation
time, and optional background-image URL. Status refreshes update the cached
device state; the database remains the inventory source of truth.

### `light_groups` and `group_members`

`light_groups` stores both rooms and reusable groups, including their names,
kind, and optional background image. `group_members` joins lights to those
collections. `kind` and `membership_kind` distinguish exclusive room membership
from overlapping groups; a partial unique index ensures that each light belongs
to at most one room.

### `room_images`

Canonical room keys mapped to HTTP(S) Luna Visia image URLs. These defaults give
new rooms a suitable image without copying image data into Lumia. Stored light
or room overrides take priority over the canonical mapping.

### `playing`

The saved scheme playing on each light (`light_id`, `scene_id`), so it plays on after Lumia restarts. A light
painted by hand or stopped leaves it.

### `key_groups` and `hotkeys`

`key_groups` holds your own named sets of keyboard keys ("Copy" = LeftCtrl, C), each with a color, used like the
built-in groups (WASD, Arrows) when painting and in per-key schemes. `hotkeys` holds key combinations on the PC
(`combo`, unique) and what each does when pressed: play a scheme on a target (`scene_id`, `target_type`,
`target_id`), stop schemes, turn lights off, or open an app the bridge lists (`app`); `enabled` and
`last_pressed` with them.

### `scenes` and `transitions`

`scenes` stores both solid and sequence schemes. Solid rows contain color or
temperature and brightness; sequence rows keep ordered steps in JSON plus their
loop setting. `transitions` stores reusable duration and easing definitions.
Preset flags distinguish built-in definitions from user-created ones.

### `schedules` and `location`

`schedules` stores recurring schedules and alarms: target type and ID, action,
optional scheme, selected weekdays or a one-time `run_date`, enabled state, last-run date, and either a
fixed time or sunrise/sunset mode with an offset. `location` is a singleton row
containing the name and coordinates required for solar calculations.

### `weather_days`, `weather_schemes`, and `weather_automation`

`weather_days` stores one report per date: location, summary, source, and the
day's periods in JSON. `weather_schemes` maps each condition and day/night slot
to a scheme; a slot whose scheme is deleted falls back to its built-in.
`weather_automation` is a singleton holding whether automation is on, its
target, and the last weather it applied.

### `music_schemes` and `music_automation`

`music_schemes` maps each music mood to a scheme; a mood whose scheme is deleted
falls back to its built-in. `music_automation` is a singleton like
`weather_automation`; its last applied mood is cleared when the music stops. Its
`beats`, `beat_offset_ms`, and `beat_strength` columns hold the beat-pulse settings.

The idempotent schema in `mcp/app/data/database.py` applies additive upgrades at
startup.

## Users and separate storage

Each person signs in with Google and has their own space in Luna Lumia: the schema `u_<id>` in the `lunalumia` database. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your lumia MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

### The lights belong to the owner

Lights are on the owner's network, so only the owner can find or add them, and schedules and weather and music automations run for the owner alone. Nobody else can see what the lights are doing or reach the owner's network. Others keep their own schemes and settings, but a room or group needs at least one light, so they cannot create those. Consider hiding Lumia from everyone else, since they cannot use it fully.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.

