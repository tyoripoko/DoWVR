# Dawn of War VR  (unofficial VR mod, build b260)

Play *Warhammer 40,000: Dawn of War – Definitive Edition* in stereoscopic VR.
The battlefield is drawn once per eye from the game's own 3D scene, and the game is played
with two motion controllers.

[日本語版はこちら](README_ja.md)

This is an unofficial fan modification. It is not affiliated with or endorsed by Relic Entertainment,
SEGA, Games Workshop or Meta. You need to own the game on Steam.

## Requirements

| | |
|---|---|
| Game | Dawn of War: Definitive Edition (Steam), **W40k.exe version 2.11.0.4** (MD5 `10621b647df3a727c6426c70ea0d836b`) |
| Game resolution | **2560 x 1440 only**. The left-hand panels are cut from fixed screen positions |
| Game options | HUD width 100 (the default). Hotkey preset **Modern** (needed for unit cycling) |
| Headset | Developed on a Meta Quest 3 through an OpenXR runtime (Link / Air Link / Virtual Desktop). Other OpenXR headsets are untested |
| GPU | Developed on an RTX 3080 |
| Disk | Free space on the game's own drive for a second copy of the game folder. Almost all of it is hard links, so the real cost is only a few hundred MB |
| Optional | bHaptics TactVisor, with bHaptics Player running |

The mod reads and calls a few places inside `W40k.exe` by address and checks them before use.
After a game update those checks can fail; the camera and selection features that depend on them then
stop working until the mod is updated. The VR copy described below is what keeps a Steam update from
reaching the version VR runs on.

## Install

1. Set the game to 2560 x 1440 and the hotkey preset to Modern in the game's own options, then close it.
2. Copy everything in this folder into the game folder
   (`...\steamapps\common\Dawn of War Definitive Edition\`), keeping the `DoWDE\Data` sub-folder:
   - `d3d9.dll`
   - `dowvr_d3d9.ini`
   - `dowvr_launcher.exe`
   - `DoWDE\Data\camera_high.lua`
   - `dowvr_uninstall.cmd`
3. Start your OpenXR runtime and put the headset on.
4. Run `dowvr_launcher.exe` and press **PLAY IN VR**.

The first **PLAY IN VR** takes a minute while the VR copy is built. Later starts are immediate.

The launcher's **CONTROLS** button opens a one-page diagram of every control, so you can
check a binding without leaving the headset on your desk. The sheet reads in
English or Japanese — the button at its bottom right switches.

**PLAY WITHOUT VR**, or starting the game from Steam as usual, gives the flat game. VR is only switched on
when the game is started with the launcher's VR button.

Two things stay in effect even without VR while the mod is installed:

- `camera_high.lua` widens the game camera's zoom and tilt limits.
- The Steam overlay (Shift+Tab, F12 screenshots) does not attach.

Run `dowvr_uninstall.cmd` to get the stock game back.

## The VR copy of the game

This mod depends on exact addresses inside `W40k.exe`, so a Steam update can break VR overnight.
To stop that, **PLAY IN VR** does not run the game Steam manages. It runs a separate copy:

```
...\steamapps\common\Dawn of War Definitive Edition - VR frozen\
```

- The copy is made on the first VR start. Game files are hard-linked, not duplicated, so it costs
  almost no disk space and takes about a minute.
- Steam updates the folder it manages. The VR copy keeps the exe VR was built against, so VR keeps
  working while you wait for a mod update.
- Every **PLAY IN VR** re-checks the copy and refreshes the mod's own files in it, so editing
  `dowvr_d3d9.ini` in the normal game folder is still the way to change a setting.
- If Steam's version and the VR copy's version differ, the launcher says so on its status line.
- `dowvr_d3d9.log` is written inside the VR copy, not in the game folder.
- When a mod update supports the newer game version, delete the VR copy and press **PLAY IN VR**
  once to rebuild it. `dowvr_uninstall.cmd` also removes it.

## Controls

| Input | Action |
| --- | --- |
| Left stick | Move the camera over the map, in the direction you are facing |
| Left stick click | Jump back to the starting base |
| Right stick left / right | Turn the view |
| Right stick up / down | Raise / lower the camera (it stops at the ground) |
| Right stick click | Reset the view angle |
| One grip held, move the hand | Turn the world around the pivot |
| Both grips held, hands apart / together | Zoom |
| Right-hand laser + A | Select. Hold and drag for a selection box |
| B | Order (right click) |
| Right trigger | Lock the camera onto the unit in the centre of the view; again to release. The crosshair is shown while locked |
| Left trigger | Set rally point |
| X | Reinforce |
| Y | Jump to the last event |
| X + Y together | Delete the selected unit or building |
| Right grip + A | Next idle military unit |
| Right grip + B | Next builder |
| Left grip + X | Objectives screen. Press again to close |
| Left grip + Y | Diplomacy screen. Press again to close |
| Left grip + left stick up / right / left / down | Assign the selection to control group 1 / 2 / 3 / 4 |
| Right grip + right stick up / right / left / down | Recall control group 1 / 2 / 3 / 4 |
| Left menu button | Pause menu (Esc) |
| Both controllers pointed straight up | Photo mode. Right trigger = shutter |

The minimap, command panel, counters, tooltips and in-mission subtitles are attached to the left hand.
Point at them with the right-hand laser.

Menus and the title screen are shown on a flat screen: point with the right-hand laser,
**A** or right trigger = click, **B** = back. Campaign cutscenes are also shown on the flat screen.

## Settings

`dowvr_d3d9.ini` holds every setting. Most are development switches and should be left alone.
The ones worth knowing:

| Key | Meaning | Default |
|---|---|---|
| `VrTurnSpeed` | Turn speed at full stick, degrees per second | 90 |
| `VrStickYawCurve` | Turn curve. Higher = slower near the centre | 2.5 |
| `VrStickSpeed` | Camera speed at full stick, metres per second | 12 |
| `VrMaxHeight` | Highest camera position above the ground, metres | 85 |
| `VrRefreshHz` | Display rate requested from the headset | 90 |
| `VrHapNearM` | TactVisor reacts to explosions within this distance, metres | 45 |
| `VrCrosshairLockOnly` | 1 = crosshair only while locked on, 0 = always | 1 |
| `VrDragHoldMs` | Hold time before the left-hand laser starts a selection box, ms | 180 |
| `VrSkyCap` | Cover the sky dome's apex, whose texture is wrong there because the original game never let the camera look up | 1 |
| `VrSkyCapDeg` | How far the cover reaches from straight up, degrees | 90 |
| `VrSkyCapFeather` | Fraction of that which stays fully opaque; the rest fades out on a smooth curve | 0.5 |
| `VrSkyCapAuto` | 1 = take the cover's colour from the sky itself, once per map | 1 |
| `VrShotDir` | Photo-mode folder. Empty = the Steam screenshot folder, set from the launcher | |

Edit it in the normal game folder. The launcher copies it into the VR copy on every VR start.

## Known limitations

- 2560 x 1440 only; one game version only (see Requirements).
- The Steam overlay does not work while `d3d9.dll` is in the game folder.
- Numpad keys are used by development hotkeys.
- Frame rate drops in very large battles.
- "Next military unit" follows the game's own rule: only idle units are cycled.
- Multiplayer and other mods have not been tested.
- A log (`dowvr_d3d9.log`, tens of MB per session) is rewritten on every start.

## Troubleshooting

- **The game starts flat from PLAY IN VR** — the OpenXR runtime was not running or the headset was asleep.
- **The launcher says it could not prepare the VR copy** — there was not enough free space on the game's
  drive, or the game folder is on a drive that does not support hard links.
- **Anything else** — the first lines of `dowvr_d3d9.log`, inside the VR copy, say whether VR was requested,
  whether the runtime answered, and whether the game-version checks matched.

## Files the mod creates

In the game folder: `dowvr_vr.flag`, `dowvr_d3d9_real.dll` (a copy of your own Windows `d3d9.dll`).
In the VR copy: `dowvr_d3d9.log`, `dowvr_d3d9.log.old`, `dowvr_d3d9.lastvr.log`, `dowvr_frozen.txt`.
`dowvr_uninstall.cmd` removes them.

## Links

- Source and releases: https://github.com/tyoripoko/DoWVR
- Author: tyoripoko
- X: 足須男

## Credits

The skull in the launcher comes from Chuck Bauman's public-domain airbrush templates
(https://chuckbauman.com/). Everything else was made for this mod.

## Licence

See `LICENSE.txt` and `THIRD_PARTY.txt`.
