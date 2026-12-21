# Changelog

## 1.0.7 — 2026-12-21
- The launcher speaks seven languages now: English, Russian, German, Spanish, Polish, Brazilian Portuguese and Simplified Chinese. It starts in the language of Windows; the switch is at the bottom left.
- When a newer version is out, the launcher shows it next to its own version number; a click opens the download page. It asks GitHub for the version number once when it opens and sends nothing about you. `"check_updates": false` in `state.json` turns it off.
- The CONTROLS page: the last row of hotbar names was cut off at the bottom of the window.
- Only the launcher changed; the in-game part is the same as 1.0.5.

## 1.0.6 — 2026-12-21
- Nothing personal in error reports any more, checked in the whole code with made-up players: names (Windows, PC, Steam, nicknames), IP addresses, Steam and other ids, mail addresses and folder paths are taken out of every text before it is sent.
- No memory dumps are sent, and the report server no longer works out a city from the sender's address.
- Before this, a report on a Minecraft crash could hold player names from Minecraft's own crash text. Please update.
- Only the launcher changed; the in-game part is the same as 1.0.5.

## 1.0.5 — 2026-12-20
- Fixed: Minecraft could freeze for a long time when a mission started or a map changed (blocks, mobs and building
  stopped; closing it in that state ended in a "Client shutdown" crash report). When Ready or Not came back from a
  loading screen, Minecraft's server could check every block between the old map and the new one. In a test with the
  link to Ready or Not simulated, 1.0.4 froze for 42 seconds; 1.0.5 answered within a second on all 8 map changes.
- The Ready or Not side and the launcher are the same as 1.0.4.

## 1.0.4 — 2026-12-07
- Better crash reports: Ready or Not's crash folders have no call stack, so the reports had nothing to go on. The
  launcher now sends the end of the game log from the crash folder instead (the error block and what happened last;
  lines that could hold names or accounts are left out), and an anonymous player number so crashes of one player
  group together. Turn reports off in SETTINGS -> "Send crash reports".
- The in-game part is the same as 1.0.1.

## 1.0.3 — 2026-12-06
- Fixed: for some players Ready or Not still closed at once ("-d3d12, -d3d11, -vulkan and -opengl are mutually
  exclusive"): Steam added the launch entry picked as the default ("Ready or Not (DirectX 12)") to BlockBreach's
  -dx11. The launcher now starts the game's exe itself, on DirectX 11, and passes your own launch options on without
  another graphics mode. Steam still shows you as playing; nothing to change in Steam.
- New: when Ready or Not crashes because one of its own mods (mod.io / ~mods) was made for an older game version
  ("Could not find SuperStruct ..."), the launcher says so after the game closes: update or turn off that mod.
- The in-game part is the same as 1.0.1.

## 1.0.2 — 2026-12-02
- Fixed: Ready or Not closed at once when its Steam launch options had another graphics mode (for example `-dx12`):
  BlockBreach starts it with DirectX 11, and the game refuses two modes. The launcher now reads those launch options and
  tells you what to remove instead of starting a game that would close.
- Crash reports and the launcher's log now say which Ready or Not version and which BlockBreach version were used.
  The in-game part is the same as 1.0.1.

## 1.0.1 — 2026-11-30
- New: crash reports. After you play, the launcher checks whether Ready or Not or Minecraft crashed and sends the author
  a short report (error text and call stack, no personal data). SETTINGS → "Send crash reports" turns it off.
- New license: all rights reserved, downloads only from GitHub and Nexus Mods. The in-game part is the same as 1.0.0.

## 1.0.0 — first release
- Minecraft Java composited into Ready or Not (DirectX 11): depth-correct, under the HUD, lighting and haze matched,
  re-projected to Ready or Not's newest camera.
- Ready or Not's floors, stairs and walls as invisible barriers in Minecraft (multi-storey probing, walls between
  cells, doorways opened where people walk); each map gets its own region of the Minecraft world.
- Build mode (NumPad 0) with the hotbar and Minecraft's creative inventory (E); placed blocks are solid in Ready or Not.
- Cross-game combat: arrows, sword, TNT, creepers, crossbow fireworks hurt Ready or Not's people; the player's guns kill
  Minecraft's mobs (headshots ×3); suspects and the SWAT squad shoot mobs (never through the player); mobs hunt
  suspects, officers and the player.
- Stability: ReShade effects off outside the game (no crash on graphics-settings changes), no Minecraft server stalls on
  map changes, mission restarts keep the ground, crash breadcrumbs + session history log.
- BlockBreach installer/launcher: finds both games, installs/repairs/uninstalls with backups, Minecraft Launcher profile,
  dedicated-GPU preference, shortcuts, Apps & features entry, settings page, EN/RU.
