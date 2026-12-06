## MCP tools

The MCP surface exposes the same application services used by the React UI.
Tools validate names, identifiers, colors, brightness, schedules, and membership
rules before changing PostgreSQL or contacting a light. Device-control tools
return the resulting state where possible, while management tools return the
saved database record.

### Web UI

- `get_ui_link` - the link to open this app's web UI, to give the user; they sign in with their Luna account.

### Lights and inventory

- `list_lights`, `refresh_light_statuses`, `discover_lights_on_network`
- `set_light`, `set_all_lights`, `set_group`

Discovery probes the local network for compatible WiZ devices and returns their
IP and MAC addresses without automatically adding unknown devices. It also uses
MAC addresses to reconcile already-saved lights whose IP changed and backfills
missing MAC values. Refresh reads live reachability and power state. The setters
control power,
brightness, RGB color, or color temperature for one light, every light, or a
saved group. When a light misses a command from a setter or a solid scheme, Lumia
looks for it on the network the way a refresh does (by MAC for bulbs, by device
name for PC lights), moves it to its new IP, and sends it the command again, so
nobody has to ask for discovery first. A light still silent after that scan is
probably switched off, and is not scanned for again for five minutes. When the
router reshuffles several bulbs and a scan misses one, that bulb keeps its address
and so does any bulb moving into it; the others still move, and the next scan
finishes the job.

- `discover_pc_lights`
- `discover_pc_rgb_devices`, `add_pc_rgb_device` (a whole device, or one zone or LED range of it)
- `discover_icue_devices`, `add_icue_device`
- `find_moved_pc_lights`, `move_pc_lights`

These add a PC's RGB devices as lights. See [PC RGB lights](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights#pc-rgb-lights) for the setup.
The last two follow a PC whose IP changed. See [When the PC's IP changes](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights#when-the-pcs-ip-changes).

### Rooms, groups, and images

- `list_rooms`, `get_room`, `create_room`, `rename_room`, `delete_room`
- `list_groups`, `get_group`, `create_group`, `rename_group`, `delete_group`
- `add_lights_to_room`, `remove_light_from_room`
- `add_lights_to_group`, `remove_light_from_group`
- `list_room_images`, `update_room_image` (a Luna Visia picture set on a room type, room, or light is tagged `luna lumia` in Visia when `LUNAVISIA_COMPANION_TOKEN` matches Visia's; the result's `visia_tag` says how it went)
- `set_light_background_image`, `clear_light_background_image`, `set_room_background_image`
- `get_image_prompt` (`kind` and `subject`, e.g. "a smart LED bulb"): the prompt for a new device or room picture in
  Lumia's look, so an assistant's pictures match the others. Store the result with Luna Visia's `upload_image`, then
  set its `public_url` with the tools above
- `draw_image` (`kind` light, room or group, `item_id`, optional `details`) and `get_image_drawing`: for an assistant
  that cannot make images, Luna Sentia's image model draws the picture on this machine's GPU in Lumia's look, stores it
  in Luna Visia and sets it on the card. The cards' **Draw** button does the same. Needs Sentia 2.3.0 or later

Rooms enforce exclusive membership; reusable groups allow overlaps. Room and
light image tools accept HTTP(S) image URLs. Automatic room-image selection uses
the room or light name and prefers a visual scheme consistent with images
already in use.

### Schemes and transitions

- `list_schemes`
- `create_solid_scheme`, `update_solid_scheme`
- `create_sequence_scheme`, `update_sequence_scheme`: steps may carry `effects` (blink, strobe, breathe, glow, rainbow)
- `create_effect_scheme`: one color that moves on its own until stopped
- `create_key_scheme`, `update_key_scheme`: per-key and per-LED schemes, still or animated
- `list_light_leds`, `set_light_leds`: a PC light's keys or LEDs by name and place, and coloring them now
- `create_transition`, `update_transition`
- `apply_scheme`, `stop_scheme`
- `activate_scene`, `stop_scene`
- `delete_scheme`, `delete_transition`

### Shortcut keys and hotkeys

- `list_shortcuts`: your shortcut keys, hotkeys, the apps each PC can open, and whether its bridge listens
- `save_shortcut_keys`, `delete_shortcut_keys`: named sets of keys, usable wherever a key or group name is
- `set_hotkey`, `delete_hotkey`: a combination such as `Ctrl+Alt+V` that opens an app (`action: "open"`, `app: "vscode"`), plays a scheme, stops schemes, or turns lights off
- `press_hotkey`: do what a hotkey does, to try it

### PC fans

- `get_fan_mode`: each PC's fan mode, its motherboard fans, every mode's speed per fan, and the floor (25%)
- `set_fan_mode`: switch to `silent`, `standard`, `turbo`, or `full speed`
- `set_fan_speed`: set some fans (by name or number, such as `"Fan #3"` or `"3"`; all when left out) to a percent, kept as that mode's speed

Solid schemes store one color or color temperature with an optional brightness.
Sequence schemes store ordered steps and may loop. Transitions define the
duration and interpolation curve used between steps. Applying a scheme starts
playback for the chosen target; stopping it cancels active playback without
deleting the saved definition.

### Schedules, alarms, and location

- `get_location`, `set_location`
- `list_schedules`, `create_schedule`, `update_schedule`, `delete_schedule`

Weekdays use `0=Monday` through `6=Sunday`; pass `run_date` (`YYYY-MM-DD`)
instead to run once on that day. Solar schedules require a saved
location. Schedules can target a light or collection and perform power or scheme
actions at a fixed time, sunrise, or sunset, including an optional solar offset.
The background worker prevents the same schedule from running twice on one date.

### Weather

- `record_weather`, `update_weather_period`, `get_weather`, `delete_weather`
- `list_weather_schemes`, `set_weather_scheme`, `reset_weather_schemes`
- `apply_weather_scheme`, `set_weather_automation`

A typical flow: look up today's forecast, call `record_weather` with its
periods, then `apply_weather_scheme` or `set_weather_automation`. Use
`update_weather_period` when conditions change during the day. To give a
condition a new look, create a scheme with `create_solid_scheme` or
`create_sequence_scheme` and assign it with `set_weather_scheme`. Conditions are
`clear`, `partly_cloudy`, `cloudy`, `fog`, `rain`, `thunderstorm`, and `snow`;
common forecast words such as sunny, overcast, drizzle, mist, and storm are
mapped to them.

### Music

- `get_music` - what Luna Vibia plays, its mood, the words that decided it, and the scheme for it
- `list_music_schemes`, `set_music_scheme`, `reset_music_schemes`
- `apply_music_scheme`, `set_music_automation`
- `set_music_beats` - pulse on the beats (`enabled`), with `offset_ms` for the speaker's lag and `strength`

A typical flow: play a playlist with Vibia's `play_tracks`, then call
`set_music_automation` so the lights follow each track (or `apply_music_scheme`
once), and `set_music_beats` for pulses on the beats. `apply_music_scheme` with `mood` (e.g. `sleep`) lights for a mood even
when nothing plays. To give a mood a new look, create a scheme and assign it
with `set_music_scheme`.

