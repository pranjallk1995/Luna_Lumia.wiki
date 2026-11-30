![Docker required](https://img.shields.io/badge/Docker-required-2496ED?logo=docker&logoColor=white)
![Docker Compose v2](https://img.shields.io/badge/Docker_Compose-v2-2496ED?logo=docker&logoColor=white)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![Luna Sentia required](https://img.shields.io/badge/Luna_Sentia-required-6C5CE7?logo=docker&logoColor=white)
![PostgreSQL in Luna Sentia](https://img.shields.io/badge/PostgreSQL-in_Luna_Sentia-4169E1?logo=postgresql&logoColor=white)
![Status: v1.3](https://img.shields.io/badge/Status-v1.3-2EA043)

## Control, Automate, and Manage your Smart Lights using LLMs

> Luna Lumia is a local-first and desktop-first smart-light controller.

Luna Lumia combines React, FastMCP, PostgreSQL (in Luna Sentia), and direct local WiZ control. It runs beside [Luna Visia](https://github.com/pranjallk1995/Luna_Visia) and [Luna Vita](https://github.com/pranjallk1995/Luna_Vita) on the shared private Docker network created by [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) while keeping its services, ports, and database separate.

> **Requires Luna Sentia, running and healthy:** Luna Lumia keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Lumia/wiki/Getting-Started#start).

<p align="center">
  <img src="https://github.com/pranjallk1995/Luna_Lumia/raw/main/docs/images/showcase.png" alt="Luna Lumia dashboard controlled from a chat assistant">
  <img src="https://github.com/pranjallk1995/Luna_Lumia/raw/main/docs/images/showcase-rooms.png" alt="Luna Lumia rooms with their lights playing the Candle light scheme">
</p>

Lumia discovers compatible bulbs, stores their IP and normalized MAC addresses, and controls power, brightness, RGB color, and white temperature. Rooms, groups, schemes, transitions, schedules, and alarms persist in PostgreSQL and are available to MCP clients. The initial `Living room light` is seeded at `192.168.1.8`.

## Current features

### The page

- **Home**: a Now bar (the whole house, what is playing, the next schedule, weather and music automation, and the PC's fan mode), compact room tiles that glow in their lights' real colors, groups as short cards, every light with its own switch, and one control panel for what you select. On phones the panel is a bottom sheet and the tabs move to a bar along the bottom.
- **Schemes** plays on Home's selection, with the weather and music automations beside the library. **Schedules** edits in a panel beside its list. **PC** paints keyboards and case parts, sets the PC's fans, and holds shortcuts and hotkeys. **Devices** holds setup: adding and finding lights, rooms and groups with their pictures, and every light in one table.

### Lights and network discovery

- Discover WiZ bulbs without adding them automatically.
- Persist IP and normalized MAC addresses so known bulbs can be reconciled after DHCP changes.
- After a router restart, **Find moved lights** on the Devices tab follows every bulb (by MAC) and PC (by its devices) to its new address, and says which lights did not answer.
- Rename, delete, and refresh lights on demand.
- Control one light, a room/group, or all lights.
- Set power, brightness, RGB color, or white temperature from 2200-6500 K.
- Apply UI changes immediately. Lumia does not continuously poll bulbs in the background.
- Drive PC RGB devices through [OpenRGB](https://openrgb.org) (such as motherboards) or
  Corsair iCUE (keyboards and mice): each device becomes a light that shows one color, so
  schemes, schedules, weather and music work on it too.

### PC: keyboards key by key, case parts LED by LED

The **PC** tab customises PC lights apart from the room lights, one device at a time: pick it from the strip at the top (hover a device for its program, model, zone and LEDs; its dot shows its color while it is on).

- **Keyboard:** drawn from its keys' real places and widths, as iCUE reports them, as keycaps on a keyboard deck. Painted keys glow in their color, with labels that stay readable on light and dark keys. Press and drag across keys to paint them. Under the keyboard, **Paint** chips (**All keys** first, then Letters, Numbers, F-keys, WASD, Arrows, Numpad, ..., and your shortcut keys, dashed) paint many at once. **Saved** lists your per-key schemes as tiles with their colors: play one on this device (the one playing is outlined), open it with the pencil, or delete it with the bin (**Undo** brings it back).
- **Opens on what it shows:** the per-key scheme playing on the device, or the keys you last painted, which Lumia keeps on the light until it gets a single color.
- **Case parts and the mouse:** a row of large LED bubbles in chain order, painted the same way (**All LEDs** paints every one); a lit LED glows past its bubble.
- **Live** sits beside the device's name, with how many keys are painted: each stroke reaches the device a moment later. Turn it off to paint first, then **Show**.
- **The brush panel:** the big swatch is the brush, and clicking it picks any color; twelve bright RGB colors sit under it, and the eraser paints keys back to the unpainted color. **Whole keyboard** sets the unpainted color and brightness, and has **Fill**, **Rainbow** (every hue across the keys) and **Clear**.
- **Effect** (folded until opened, and open while one plays) makes the painted keys, every key, or a group blink, strobe, breathe, glow, or cycle hues, with **Chase** to run it across them as a wave; the keyboard on screen previews it. **Save as a scheme** keeps the pattern and its effect as a per-key scheme to play again from this tab, Schemes, a room, a schedule, or a hotkey.
- **Shortcut keys and hotkeys** fold away under the keyboard.

### Shortcut keys and hotkeys

- **Shortcut keys** are your own named sets of keys ("Copy" for Ctrl and C): **Save painted keys** on the PC tab. They show as dashed chips beside WASD and Arrows, and their names work in schemes and effects.
- **Hotkeys** are key combinations pressed anywhere on the PC. One opens an app on that PC (Ubuntu, VS Code, Edge, File Explorer, PowerShell as admin, Calculator, Sticky Notes, ...), plays a scheme (press again to stop it), stops what plays, or turns lights off. Record one by pressing the keys. The keyboard's Fn key never reaches Windows, so use Ctrl, Alt, Shift, or Win. They need the iCUE bridge on the PC: see [PC RGB lights](PC-RGB-Lights#hotkeys).

A light can be **part of an OpenRGB device**: one zone (a motherboard's ARGB header) or a range of its LEDs, such as one banner in a chain of case parts. Parts of one device keep each other's colors, so the banners and the fans on one header can each play their own scheme. When several fans hang off one hub, the hub copies one signal to all of them: they share LED numbers, so they take colors together, and only LEDs that some parts have and others lack (a longer fan's last LEDs) can tell them apart.

An assistant can do the same and more: `list_light_leds` gives every key's or LED's name and place, `set_light_leds` colors them now, and `create_key_scheme` saves still or animated per-key schemes (a wave, a ripple from a key), which fade key by key. Keyboards need the iCUE bridge from this release on the PC (`bridge/install.ps1`).

### PC fans

- **Fan modes:** **Silent**, **Standard**, **Turbo**, and **Full** (full speed), in a Fans box beside the PC tab's devices and in Home's Now bar.
- **Fan speeds** (on the PC tab, folded until opened): an **All fans** bar with 25 / 50 / 75 / 100% steps, and a tile per motherboard fan whose icon turns with its speed. A change becomes that mode's speed, so each mode is your own preset (35%, 55%, 80%, and 100% to start). No fan goes below 25%, so none stops, the CPU fan included; the graphics card's fans stay with its driver.
- An assistant can do the same: `get_fan_mode`, `set_fan_mode`, and `set_fan_speed` ("set fan 3 to 60%").

Lumia drives the fans through [FanControl](https://getfancontrol.com) on the PC, since ASUS boards refuse fan changes from software. Setting it up: [PC RGB lights, Fan modes](PC-RGB-Lights#fan-modes).

### Rooms, groups, and images

- Put each light in at most one room and in multiple reusable groups.
- Add or remove memberships without deleting lights.
- Rename rooms and groups with validated names up to 30 characters.
- Display Luna Visia images through immutable public URLs.
- Infer images from room or member-light names while preserving the available image scheme.
- Set and clear light or room image overrides through MCP tools.
- Add a picture from the page: **Add image** on a room or group's photo band, and on a light under **Adjust**, stores it in Luna Visia (tagged `luna lumia`, the kind, and the name) and shows it on that card. A card without a picture of its own shows the room catalog's picture for its kind of room, and offers to add one; once it has its own, the button reads **Change image**, and renaming a light keeps it.

### Schemes and transitions

- Create solid RGB or white-temperature schemes.
- Build 2-24 step sequences with brightness, hold times, transitions, and optional looping.
- Give any step an **effect** while it holds: blink, strobe, breathe, glow, or rainbow, with a speed and an optional second color. One step with an effect is a scheme on its own (**Effect** in New scheme), and plays until stopped. Bulbs dim rather than show dark colors; a blink's dark half switches them off.
- Apply schemes to all lights, one light, or a room/group. A per-key scheme gives lights without its keys (bulbs, the mouse, case LEDs) its main key color rather than its background; schemes that name LEDs ("LED 1", ...) color them one by one.
- A name already in use is said plainly, before saving.
- Protect built-in presets while allowing user schemes and transitions to be edited or deleted.

Built-in solids: Focus, Daylight, Reading, Bedtime, Warm evening, Night light. Built-in sequences: Pulse, Candle light, Fireplace, Party, Ocean, Sunrise. Built-in transitions: Instant, Flicker, Quick fade, Smooth, Slow fade, Long fade.

### Weather

- An internet-connected LLM looks up the forecast and stores the day's weather as
  periods (start time + condition, with optional temperature, rain chance, cloud
  cover, humidity, wind, and description).
- 14 built-in `Weather · …` schemes cover clear, partly cloudy, cloudy, fog, rain,
  thunderstorm, and snow, by day and by night. Day and night follow sunrise and
  sunset at the saved location, or 06:00-18:00 without one.
- Any scheme can replace a built-in for a condition; the Library shows a
  **Weather** badge on schemes in use for the weather.
- Optional automation applies the matching scheme each time the weather or
  day/night changes. By default it only changes lights that are already on.

### Music

- The lights follow the music [Luna Vibia](https://github.com/pranjallk1995/Luna_Vibia)
  plays on the host's speakers: each track's mood picks a scheme. Lumia reads the
  playing track's tags and caption from Vibia over `luna_sentia_network`.
- Eight moods, checked in this order (tags first, then the caption): sleep,
  energetic, romantic, upbeat, melancholic, cozy, focus, and calm, which is also
  the fallback. A night loop tagged "sleep" stays sleep even when a track is also
  tagged "melancholic" or "focus".
- 8 built-in `Music · …` schemes. Quiet moods are dim with long, smooth fades
  (**Sleep**: soft light blues drifting over minutes; **Calm**: teal and lavender;
  **Melancholic**: deep blues); **Cozy** and **Romantic** are warm amber and rose;
  **Focus** is a steady 4000 K white; **Upbeat** and **Energetic** are brighter and
  change faster. Any scheme can replace a built-in; the Library shows a **Music**
  badge on schemes in use for the music.
- Optional automation applies the mood's scheme each time the mood changes (a
  playlist of sleep tracks keeps one scheme playing). By default it only changes
  lights that are already on. While it lights the room for music, weather
  automation waits; when the music stops the lights stay as they are and the
  weather takes over again.
- Vibia's `energy` and tempo are not used: energy measures loudness and reads high
  even for quiet music, and the tempo of slow pieces is often doubled.
- **Beat pulses** (optional, with the automation): the lights move with the music in
  real time. Vibia works out each track's beat times and strengths once (from the
  whole track) and reports when the playing track started; Lumia plays the mood
  scheme's colors as a pulse on every beat (brightness jumps, then falls away
  before the next), timed by that clock rather than by listening, so it never
  drifts. Colors move on every bar of four beats.
- How hard the lights pulse depends on the mood: energetic and upbeat strongly,
  cozy and romantic gently, calm and melancholic barely; **sleep and focus never
  pulse** and keep their smooth schemes. A strength setting (0-2) scales them all.
- An offset (default 300 ms) delays the pulses to match a Bluetooth speaker's lag;
  if the lights flash before the beat, raise it. Bulbs usually answer in a few
  milliseconds but sometimes stall for hundreds, so each bulb is sent its frames
  on its own: a stalled bulb skips a pulse rather than delaying the others.

### Schedules and alarms

- Create recurring or one-time on, off, or scheme actions; a one-time schedule
  runs on its date and then switches itself off.
- Target all lights, one light, or a room/group.
- Select weekdays and pause schedules without deleting them.
- Run at fixed times or relative to sunrise or sunset using a saved location.
- Use `Asia/Kolkata` by default.

### Responsive and authenticated interface

- Shared Luna styling, header geometry, typography, and navigation.
- Icon-only navigation and sign-out controls on mobile.
- Google sign-in through Luna Sentia, with separate data for each person.
- Independent bearer authentication for private UI-to-service REST calls.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Lumia/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Lumia/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Lumia/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Lumia/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Lumia/wiki/Development)
- [PC RGB Lights](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights)
