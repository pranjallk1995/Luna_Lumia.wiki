## PC RGB lights

Any Windows PC with OpenRGB, iCUE, or both can light up alongside the bulbs, and with FanControl Lumia also sets its
fans. Each device becomes a Lumia light, so schemes, schedules, weather and music work on it; keyboards are also
painted key by key and case parts LED by LED on the PC tab. White temperatures are shown as their RGB equivalent, and
brightness scales the color.

You add each PC by its IP address. Reserve that address on your router if you can. If the
PC still gets a new one, Lumia finds it by the devices it offers (see
[When the PC's IP changes](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights#when-the-pcs-ip-changes)).

| Stack | Drives | How Lumia reaches it | Port |
| --- | --- | --- | --- |
| OpenRGB | ASUS boards and [anything else OpenRGB supports](https://openrgb.org/devices.html) | OpenRGB's SDK server | 6742 |
| iCUE | Corsair keyboards and mice by default | [`bridge/icue_bridge.py`](https://github.com/pranjallk1995/Luna_Lumia/blob/main/bridge/icue_bridge.py) on the PC, because iCUE's SDK only runs on its own machine | 6743 |
| FanControl | The motherboard's fans | The fan helper beside the bridge (see [Fan modes](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights#fan-modes)) | through the bridge |

Lumia does not talk to Armoury Crate. ASUS lighting goes through OpenRGB, and the fans through FanControl.

### Software to install

| Program | Download | Lumia uses it for |
| --- | --- | --- |
| Corsair iCUE | [corsair.com/downloads](https://www.corsair.com/us/en/s/downloads) | Corsair keyboards and mice, key by key, and hotkeys |
| OpenRGB | [openrgb.org/releases](https://openrgb.org/releases.html) | Motherboard ARGB headers, case lights, and other devices |
| FanControl | [getfancontrol.com](https://getfancontrol.com), or `winget install Rem0o.FanControl` | Fan modes and speeds; it also installs the PawnIO driver |

You need only the ones for your hardware. From Lumia 3.2.0 the PC tab shows each one as **detected** or **not found** on the PC, with
what is missing.

### Give each device to one program

Programs that drive the same device overwrite each other, often with no error anywhere.
The read-back can look right while the LEDs do not, so check the hardware itself.

- **Corsair devices:** let iCUE drive them, and turn off their detectors in OpenRGB
  (*Settings → Supported Devices*), then restart OpenRGB. On one K70 RGB PRO, OpenRGB left
  half the keys dark even with iCUE closed, while iCUE lit every key.
- **ASUS boards:** let OpenRGB drive them, and turn off Armoury Crate. Otherwise the board can
  show Armoury Crate's effect while OpenRGB still reports Lumia's color. Setting only
  `LightingService` to Manual was not enough, because it came back. From an admin PowerShell:

  ```powershell
  Set-Service ArmouryCrateService -StartupType Disabled
  Set-Service LightingService -StartupType Disabled
  Disable-ScheduledTask -TaskPath '\ASUS\' -TaskName 'ArmourySocketServer'
  Stop-Service ArmouryCrateService, LightingService -Force
  ```

  Armoury Crate and Aura Sync lighting stop working until you undo this: set both services
  back (`ArmouryCrateService` to `Automatic`, `LightingService` to `Manual`) and run
  `Enable-ScheduledTask` on that task.

  iCUE also lists ASUS boards, so leave `motherboard` out of the bridge's device types.
- **Addressable headers:** OpenRGB reports them with 0 LEDs until you size them
  (*Devices → Zones → Resize*). Using more LEDs than are fitted is harmless.

### Set up OpenRGB

1. Set *Settings → Server → Default Host* to `0.0.0.0`.
2. Run the iCUE bridge's installer below, even without Corsair devices. Its keeper starts
   OpenRGB with its server and opens port 6742 in the firewall, to your local network only:
   OpenRGB's server has no password, so anyone who can reach it can change the lights.

Without the keeper, turn on *Settings → General → Start at login*, *Start minimized* and
*Start server*, and allow port 6742 through the firewall yourself. Opening OpenRGB by hand
without `--server` leaves the server off.

Avoid OpenRGB's *Rescan Devices* while using Lumia: it turns its devices off until Lumia's
next command.

### Set up iCUE

Run this from an admin PowerShell on the PC. It downloads the three files the installer
needs from this repository's `bridge` folder, without git, and runs it. Admin rights are
only needed for the firewall rules; without them, the script prints the commands for you
to run later.

```powershell
$dir = "$HOME\Downloads\lumia-bridge"
New-Item -ItemType Directory -Force $dir | Out-Null
$base = "https://raw.githubusercontent.com/pranjallk1995/Luna_Lumia/main/bridge"
foreach ($f in "install.ps1", "icue_bridge.py", "lumia_keeper.ps1") {
    Invoke-WebRequest "$base/$f" -OutFile "$dir\$f" -UseBasicParsing
}
cd $dir
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

With git, `git clone --depth 1 https://github.com/pranjallk1995/Luna_Lumia.git` and run
`.\install.ps1` the same way from `Luna_Lumia\bridge`. The installer copies what it needs
into its own folder, so the download can be deleted afterwards. To update the bridge or the
keeper, run the same again: it keeps the bridge's token.

`-AllowFrom` is the address Lumia connects from, and it may be a list. It defaults to the
PC's local subnets, which keeps working when the router gives the machine running Lumia a
new address; a single address stops working then, with the PC's firewall silently dropping
Lumia's connections. When Lumia runs in Docker on this same PC under WSL, use
`-AllowFrom <this PC's LAN IP>,172.16.0.0/12`. The installer needs no Python: it keeps its
own copy in `%LOCALAPPDATA%\LunaLumia\icue-bridge`, verifies its downloads, and adds a
keeper (`lumia_keeper.ps1`) to Windows startup. The keeper checks every 30 seconds that the
bridge and OpenRGB's server are listening and starts whichever is not, restarting an OpenRGB
opened without its server, so neither needs a reboot after it stops. With [fan modes](https://github.com/pranjallk1995/Luna_Lumia/wiki/PC-RGB-Lights#fan-modes) set up, it also restarts the fan helper's scheduled task when the helper's heartbeat is more than 90 seconds old (Lumia 3.4.1 and later). An OpenRGB that hangs while its server
still listens fools the keeper; from Lumia 3.4.0 the OpenRGB card's **Restart OpenRGB** button ends it through the
bridge (`POST /openrgb/restart`, token required; reinstall the bridge to get it), and the keeper starts it again
with its server. It logs to
`lumia_keeper.log` beside the bridge. Running iCUE is not enough on its own: Lumia talks to
the bridge, which talks to iCUE. It needs the
[Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe), which iCUE
normally brings along.

To see them in `docker ps`, set `LUNALUMIA_ICUE_WATCH` and `LUNALUMIA_OPENRGB_WATCH` in Lumia's `.env`
to the PC's address and ports; see [See them in `docker ps`](#see-them-in-docker-ps).

| Option | Default | Use |
| --- | --- | --- |
| `-Port` | `6743` | The port to listen on. For another port, add the device with the MCP tools |
| `-DeviceTypes` | `keyboard,mouse` | What the bridge controls. Also: `mousemat`, `headset`, `headset_stand`, `fan_led_controller`, `led_controller`, `memory_module`, `cooler`, `motherboard`, `graphics_card`, `touchbar`, `game_controller` |
| `-AllowFrom` | `LocalSubnet` | Who the firewall lets in |
| `-OpenRGBPath` | found by itself | OpenRGB.exe, for the keeper to start; `-NoOpenRGB` leaves OpenRGB alone |
| `-OpenRGBPort` | `6742` | OpenRGB's server port, for the keeper's check and the firewall |
| `-InstallDir` | see above | Where to install |
| `-NoFirewall`, `-NoStartup`, `-NoStart` | off | Skip that step |
| `-Uninstall` | off | Remove the bridge, the keeper's startup entry and, with admin rights, both firewall rules |

These settings land in `icue_bridge.json` beside the bridge. You can edit that file and
restart the bridge instead of reinstalling.

The installer prints a line for Lumia's `.env`. Add one entry per PC, then restart Lumia:

```sh
LUNALUMIA_ICUE_TOKENS=192.168.1.15=token-of-that-pc,192.168.1.20=token-of-that-pc
```

A token only opens its own PC. `LUNALUMIA_ICUE_TOKEN` is a fallback for any PC not listed.
While the bridge runs it holds exclusive control of its devices, so iCUE's own effects stay
hidden. They come back when the bridge stops. iCUE must be running for the bridge to work.
When iCUE drops the session, as seen around a screen saver, or restarts, the bridge
reconnects by itself and restores the last color. iCUE's own lighting can show until then.

Run only one bridge per PC. A second one exits and logs that the port is taken. To restart
it, stop the running one first; if it was started from an admin window, stop it from one too.

### Add the devices to Lumia

In the UI, open **Lights → Add lights → Add a PC's RGB devices** and enter the PC's IP. Or
call `discover_pc_lights`, then `add_pc_rgb_device` or `add_icue_device`, passing the
`port` it reports. Discovery lists each OpenRGB device's zones (ARGB headers) with their LED
counts; `add_pc_rgb_device` takes a `zone` and an `leds` range to add one part as its own light. Discovery says which stacks answered and why the others did not. It
warns about devices that two programs would both drive, and devices with no LEDs. The UI
checks the default ports only; `discover_pc_lights` takes `openrgb_port` and `icue_port`.

### When the PC's IP changes

PC lights have no MAC address, so Lumia recognises a PC by the devices it offers. When a
refresh finds a PC light silent, Lumia probes the PC lights' /24 subnets on their saved
ports. It asks every host that answers for its devices, and moves each light to the one PC
that offers its exact device name. **Find moved lights** on the Lights tab and
`find_moved_pc_lights` run the same scan on demand, and
takes a `subnet` such as `192.168.1` to look elsewhere. It reports lights that `moved`,
stayed `unchanged`, matched several PCs (`ambiguous`), or were `not_found` because
OpenRGB or the bridge is not running. `move_pc_lights` moves every light from a known old
IP to a new one. A scan that leaves a PC silent is not repeated on refresh for five minutes,
since the PC is probably off; `find_moved_pc_lights` always runs. A DHCP reservation on the router keeps the PC's IP from changing at all.
If `.env` gives iCUE bridge tokens per host in `LUNALUMIA_ICUE_TOKENS`, update that PC's
entry to its new IP too.

From Lumia 3.4.0, when nothing on the PC answers, the PC tab's software panel says **PC moved or is off** with a
**Find PC** button instead of three *not found* cards. Find PC runs the same scan and moves the lights to the new
address; the panel checks again every 15 seconds, so it clears by itself when the PC is back.

### Hotkeys

The iCUE bridge also holds Lumia's hotkeys. It registers each combination with Windows (`RegisterHotKey`), so
it works wherever it is pressed, whichever app is in front. Windows gives the combination to the bridge instead of that
app, so pick ones no app needs: `Ctrl+Alt+` and a letter works well. The keyboard's Fn key is handled inside the
keyboard and never reaches Windows, so it cannot be part of one.

- **Open an app:** the bridge opens it at once, even when Lumia is down. Apps come only from the bridge's own list:
  `ubuntu`, `vscode`, `edge`, `explorer`, `powershell`, `powershell-admin` (Windows asks to allow it), `terminal`,
  `calculator`, `sticky-notes`, `notepad`, `task-manager`, `settings`, and (from Lumia 3.4.0) `steam`, which opens
  `steam://open/main` when Steam is not in Program Files. Lumia names an app and never sends a command,
  so the bridge's token can open these and nothing else. Add your own in `icue_bridge.json` beside the bridge, then
  restart the bridge:

  ```json
  {"apps": {"discord": {"label": "Discord", "run": "%LOCALAPPDATA%\\Discord\\Update.exe", "args": "--processStart Discord.exe"}}}
  ```

  `run` is what Windows opens (a program on PATH, a full path, a `shell:` or URL target), `args` its arguments,
  `"admin": true` runs it elevated.
- **Play a scheme, stop, or turn off:** Lumia waits on the bridge for presses and does it. Pressing a scheme's hotkey
  again while that scheme plays on all its lights stops it.

A combination another program already holds is refused, and the PC tab shows why next to that hotkey.

### Fan modes

Lumia sets the PC's fans through [FanControl](https://getfancontrol.com): ASUS boards answer fan questions through
their firmware interface but refuse changes from software, and Armoury Crate's own services are not documented.

1. Install FanControl: `winget install Rem0o.FanControl`.
2. Open it once **as admin** (Start menu, right-click, Run as administrator). Let it find and calibrate the fans,
   which saves `userConfig.json` in its Configurations folder. Turn on **Start with Windows** in its settings: it
   always needs admin, and a plain double-click waits forever.
3. From an admin PowerShell, run `bridge/install_fans.ps1` (or `install.ps1 -Fans`).

That installs the fan helper (`lumia_fans.ps1`) in Program Files, where only an admin can change it, and starts it as
admin at every sign-in. A failed step (a file the bridge is reading just then, a log it cannot write) is logged and the helper carries on; if it stops or hangs anyway, the bridge's keeper restarts its task within about two minutes and notes it in `lumia_keeper.log`. Both are from Lumia 3.4.1: after updating, run `install.ps1 -Fans` again as admin so the keeper and the helper are both new. For each mode it writes a FanControl configuration (`Lumia Silent.json`, ...) from
FanControl's own, with the motherboard's fans on manual at that mode's speeds, and loads it with `FanControl.exe -c`.
The bridge, which stays unelevated, asks it through `fans_request.json` and reads `fans_state.json` in its folder, and
serves `GET`/`PUT /fans`. Speeds stay at 25% or more, so no fan stops; the graphics card's fans stay with its driver.
If the fans do not change speed, check these two things:

- **Armoury Crate's fan service** (`AsusFanControlService`) sets them back. Disable it (`Set-Service
  AsusFanControlService -StartupType Disabled` as admin); Armoury Crate's own fan modes stop working, and an Armoury
  Crate update may turn it back on.
- **ASUS 800-series boards with a Nuvoton NCT6701D** (B860, B850, Z890) lock the fan chip's I/O space again every few
  seconds, and LibreHardwareMonitor, which FanControl uses, never unlocks it on this chip
  ([issue #2613](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/issues/2613),
  [pull request #2476](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/pull/2476)). FanControl then reads
  0 RPM and its speeds are ignored. The fan helper finds the chip when it starts and clears the lock about three times
  a second, through the PawnIO driver and the signed `LpcIO` module FanControl uses (`bridge/pawnio`), holding
  LibreHardwareMonitor's bus lock so it never collides with FanControl. Its log (`lumia_fans.log` in the bridge's
  folder) says "NCT6701D found" when it does this. Lumia 3.1.0 and later; after updating, run `install_fans.ps1`
  again.

Remove it with `bridge/install_fans.ps1 -Uninstall` (as admin); FanControl keeps its last configuration.

### See them in `docker ps`

Set `LUNALUMIA_ICUE_WATCH` and `LUNALUMIA_OPENRGB_WATCH` in Lumia's `.env` to the PC's address and ports
(`192.168.1.15:6743`, `192.168.1.15:6742`). `luna.sh start` then starts `luna_lumia-corsair-1` and
`luna_lumia-pc-rgb-1`, containers that only check every 30 seconds that each port answers: healthy, or
unhealthy when the PC is off or the keeper has not restarted the bridge or OpenRGB yet. They are not waited
for, so a PC that is off never holds Lumia up. Blank addresses: they exit at once.

`luna_lumia-fancontrol-1` watches fan control: it asks the bridge for the fan state with the bridge's token,
and is healthy only while the fan helper has answered within the last minute and FanControl answers, so it
turns unhealthy when the helper stops or FanControl closes even though the bridge still runs. It uses the
bridge's address (`LUNALUMIA_FANS_WATCH`, else `LUNALUMIA_ICUE_WATCH`).

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| OpenRGB times out | Started without `--server`, or the firewall. Windows firewalls usually time out rather than refuse |
| iCUE bridge times out | The bridge is stopped, or the firewall rule is missing |
| `iCUE is not connected` | iCUE is closed. Start it and the bridge reconnects |
| `No iCUE bridge token` or `Unauthorized` | That PC's token is missing or wrong in `.env`. Compare it with `icue_token.txt` |
| Some keys dark, or flashes then reverts | Two programs drive the device. See above |
| Keyboard or mouse dark, or flashing, with several `pythonw` processes | More than one bridge is running. Stop them all and start one |
| A hotkey does nothing, or the PC tab says the bridge has no hotkeys yet | The bridge on the PC is older than Lumia 2.3.0: run `bridge/install.ps1` again |
| A hotkey shows "not available: another program already uses it" | Pick another combination, or close the program that holds it |
| Keyboard and mouse flash around a screen saver | iCUE dropped the bridge's session. They should settle by themselves within about 30 seconds |
| Board shows its own effect while OpenRGB reports Lumia's color | Armoury Crate is still running. See above |
| A device flickers | Check the scheme first: Candle light and Fireplace flicker on purpose. Stop the scheme to compare |
| Device has no LEDs | Size its zones in OpenRGB |
| OpenRGB is open and listening but the lights ignore Lumia | OpenRGB hung. Press **Restart OpenRGB** on the PC tab's OpenRGB card |
| The PC tab says "PC moved or is off" | The PC is off, asleep, or has a new IP. Press **Find PC** |
| Lights went off by themselves | OpenRGB was rescanned or restarted. Apply a scheme again |

The bridge logs to `icue_bridge.log` beside it. Run its tests on any machine, with no iCUE
needed: `cd bridge && python3 -m unittest test_icue_bridge`.

