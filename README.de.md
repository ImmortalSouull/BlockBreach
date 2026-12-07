<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="BlockBreach" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/BlockBreach/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/BlockBreach?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Ready%20or%20Not%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/readyornot/mods/9486"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · **Deutsch** · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Download:** [GitHub Releases](https://github.com/ImmortalSouull/BlockBreach/releases) oder [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486) → `BlockBreach-1.0.4.zip` → `BlockBreach.exe` starten.

**Minecraft Java läuft neben Ready or Not, und seine Blöcke, Mobs und Explosionen erscheinen im Bild von Ready or Not**
— in der richtigen Tiefe, unter dem HUD, passend zur Szene beleuchtet. Bau mitten im Einsatz Deckung, hetz Zombies auf
die Verdächtigen, spreng eine Wand mit TNT.

## Was die Mod macht
- **Minecraft im Bild.** Die Kamera von Ready or Not steuert die von Minecraft; das Minecraft-Bild wird anhand des
  Tiefenpuffers eingesetzt (ReShade-Add-on), Licht und Dunst passen zur Karte.
- **Das Level von Ready or Not in Minecraft.** Böden, Treppen und Wände werden unsichtbare Barrieren, damit Minecrafts
  Mobs jede Karte ablaufen, Treppen nehmen und durch Türen gehen.
- **Baumodus (Num 0).** Maus, Mausrad und 1–9 gehen an Minecraft: Blöcke auf den Boden von Ready or Not setzen, jeden
  Gegenstand benutzen. **E** öffnet Minecrafts Kreativinventar. Jeder gesetzte Block ist in Ready or Not eine feste Wand
  (Spieler und KI stoßen dagegen, Kugeln bleiben stecken).
- **Die beiden Spiele kämpfen.** Pfeile, Schwert, TNT, Creeper und Armbrust-Feuerwerk verletzen die Leute von Ready or
  Not; deine Waffe tötet Minecrafts Mobs (Kopfschüsse zählen); Verdächtige und dein Trupp schießen auf Zombies; Zombies
  jagen Verdächtige, Polizisten und dich.
- **Jede Karte** bekommt ihren eigenen Teil der Minecraft-Welt: Was du baust, bleibt auf dieser Karte.

## Voraussetzungen
- Windows 10/11, eine Grafikkarte, die beide Spiele schafft (getestet: RTX 4050 Laptop, ~65–85 fps bei 1920×1200).
- **Ready or Not** (Steam), getestet mit Build 133804. Nur Einzelspieler.
- **Minecraft: Java Edition** mit dem offiziellen Minecraft Launcher (Microsoft Store / Xbox-App oder der klassische).
  BlockBreach nutzt Minecraft 26.3 mit Fabric Loader 0.19.5 in einem eigenen Spielordner; der Launcher lädt das Spiel
  beim ersten Start selbst herunter.

## Installation
1. **BlockBreach.exe** starten. Es findet Ready or Not (über Steam) und den Minecraft Launcher selbst.
2. **DEPLOY** — installiert alles (≈30 MB). Dateien, die schon im Ready-or-Not-Ordner lagen, werden gesichert.
3. **READY** — öffnet den Minecraft Launcher mit gewähltem Profil *BlockBreach*: dort **SPIELEN** drücken. Sobald Minecraft
   seine Welt geöffnet hat, startet BlockBreach Ready or Not mit DirectX 11 über Steam.
4. Eine beliebige Mission starten. Minecraft erscheint darin.

Windows SmartScreen kann vor einem unbekannten Herausgeber warnen (die exe ist nicht signiert): *Weitere Informationen →
Trotzdem ausführen*. Manche Virenscanner melden `dwmapi.dll` / `dxgi.dll` (UE4SS und ReShade laden darüber): So funktionieren beide.

## Steuerung
| Taste | |
|---|---|
| Num 0 | Baumodus an/aus (Maus, Mausrad und 1–9 gehen an Minecraft) |
| LMT / RMT | Baumodus: abbauen, angreifen, Bogen schießen / Block setzen, Gegenstand benutzen |
| 1–9, Mausrad | Baumodus: Hotbar-Platz |
| MMT | Baumodus: angeschauten Block wählen |
| E | Baumodus: Minecrafts Inventar (E oder Esc schließt es) |
| Feuer | Deine Waffe trifft auch Minecrafts Mobs |
| F5 | Minecraft im Bild an/aus |
| F6 | Boden neu ausrichten + Testblöcke vor dir |
| F7 | Minecraft unter / über dem HUD zeichnen |

## Einstellungen
BlockBreach → **SETTINGS**: Renderauflösung von Minecraft (Standard 75 %: mehr FPS, sieht bei Pixelblöcken gleich aus), ob
Mobs dich jagen, ob dein Trupp gegen Mobs kämpft. Gilt ab dem nächsten Start von Ready or Not.

**Absturzberichte:** Nach dem Spielen prüft der Launcher, ob das Spiel oder Minecraft abgestürzt ist, und sendet dem Autor
einen kurzen Bericht (Fehlertext und Aufrufstapel, keine persönlichen Daten). SETTINGS → „Send crash reports“ schaltet das ab.

## Deinstallieren
BlockBreach → **INSTALL → UNINSTALL** (oder Windows *Apps & Features → BlockBreach*). Alles wird entfernt, gesicherte
Dateien kommen zurück, das Minecraft-Profil wird gelöscht; deine Minecraft-Welt bleibt, wenn du das willst.

## Fehlerbehebung
- Kein Minecraft in Ready or Not: Ready or Not muss mit **DirectX 11** laufen (READY benutzen oder Steam → *Play Ready or
  Not (DirectX 11)*), und Minecraft muss in seiner Welt sein, bevor du eine Mission startest. F5 schaltet das Bild um.
- Ein anderer Grafikmodus in den Steam-Startoptionen von Ready or Not (z. B. `-dx12`) stört nicht mehr: Seit 1.0.3
  startet der Launcher das Spiel selbst mit DirectX 11 und gibt deine übrigen Startoptionen weiter. Stürzt Ready or Not
  wegen eines veralteten Mods ab (mod.io / ~mods), sagt dir der Launcher das.
- Logs: `…\Ready Or Not\ReadyOrNot\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\RoNPassthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\BlockBreach\minecraft\logs\latest.log`.
- Nach einem Ready-or-Not-Update lädt das Spiel UE4SS evtl. nicht mehr: BlockBreach → INSTALL → REPAIR und nach einem
  BlockBreach-Update sehen.

## Mitwirkende
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) von crosire,
  [Fabric Loader und Fabric API](https://fabricmc.net) (Apache 2.0), das Beispiel *mc-gta5-passthrough* von rehan (MIT).
- Schriften: Oswald, Roboto Condensed, JetBrains Mono, Press Start 2P (SIL Open Font License).
- Erstellt mit Claude (Anthropic) in Claude Code. Fanprojekt, ohne Verbindung zu VOID Interactive, Mojang Studios oder
  Microsoft. *Ready or Not* und *Minecraft* sind Marken ihrer Inhaber.

## Lizenz
© 2026 ImmortalSouull. Alle Rechte vorbehalten — diese Mod ist **nicht Open Source**. Sie wird nur hier auf GitHub und auf [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486) veröffentlicht. Du darfst sie spielen, in Videos und Streams zeigen (nenne die Mod, ihren Autor ImmortalSouull und die Seite, von der du sie geladen hast, mit Link) und sie zu Nexus Collections hinzufügen. Neu-Uploads, veränderte Versionen, Übersetzungen und die Wiederverwendung des Codes brauchen meine Erlaubnis — Discord: **immortal_souul**. Vollständige Bedingungen: [LICENSE](LICENSE); Teile Dritter: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
