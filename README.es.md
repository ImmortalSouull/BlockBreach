<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="BlockBreach" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/BlockBreach/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/BlockBreach?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Ready%20or%20Not%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/readyornot/mods/9486"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · **Español** · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Descarga:** [GitHub Releases](https://github.com/ImmortalSouull/BlockBreach/releases) o [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486) → `BlockBreach-1.0.4.zip` → ejecuta `BlockBreach.exe`.

**Minecraft Java funciona junto a Ready or Not, y sus bloques, criaturas y explosiones aparecen dentro de la imagen de
Ready or Not** — a la profundidad correcta, bajo el HUD, iluminados como la escena. Construye coberturas en plena
operación, suelta zombis sobre los sospechosos, vuela una pared con TNT.

## Qué hace
- **Minecraft en la imagen.** La cámara de Ready or Not mueve la de Minecraft; la imagen de Minecraft se compone según su
  búfer de profundidad (complemento de ReShade), con luz y neblina como en el mapa.
- **El nivel de Ready or Not en Minecraft.** Suelos, escaleras y paredes se vuelven barreras invisibles, así que las
  criaturas de Minecraft recorren cada mapa, suben escaleras y cruzan puertas.
- **Modo construcción (Num 0).** El ratón, la rueda y 1–9 van a Minecraft: coloca bloques en el suelo de Ready or Not, usa
  cualquier objeto. **E** abre el inventario creativo. Cada bloque colocado es una pared sólida en Ready or Not (jugadores e
  IA chocan con él, las balas se detienen).
- **Los dos juegos luchan.** Flechas, espada, TNT, creepers y fuegos artificiales de ballesta hieren a la gente de Ready or
  Not; tu arma mata criaturas de Minecraft (los disparos a la cabeza cuentan); sospechosos y tu escuadra disparan a los
  zombis; los zombis cazan a sospechosos, agentes y a ti.
- **Cada mapa** tiene su propia parte del mundo de Minecraft: lo que construyes se queda en ese mapa.

## Requisitos
- Windows 10/11 y una GPU capaz de mover ambos juegos (probado: RTX 4050 portátil, ~65–85 fps a 1920×1200).
- **Ready or Not** (Steam), probado con la build 133804. Solo un jugador.
- **Minecraft: Java Edition** con el Minecraft Launcher oficial (Microsoft Store / app de Xbox o el clásico). BlockBreach usa
  Minecraft 26.3 con Fabric Loader 0.19.5 en su propia carpeta; el launcher descarga el juego en el primer inicio.

## Instalación
1. Ejecuta **BlockBreach.exe**. Encuentra Ready or Not (a través de Steam) y el Minecraft Launcher solo.
2. **DEPLOY** — instala todo (≈30 MB). Los archivos que ya estaban en la carpeta de Ready or Not se respaldan.
3. **READY** — abre el Minecraft Launcher con el perfil *BlockBreach* elegido: pulsa **JUGAR** allí. Cuando Minecraft abra su
   mundo, BlockBreach inicia Ready or Not en DirectX 11 a través de Steam.
4. Empieza cualquier misión. Minecraft aparece en ella.

Windows SmartScreen puede avisar de un editor desconocido (el exe no está firmado): *Más información → Ejecutar de todas
formas*. Algunos antivirus marcan `dwmapi.dll` / `dxgi.dll` (UE4SS y ReShade se cargan con ellos): así funcionan ambos.

## Controles
| Tecla | |
|---|---|
| Num 0 | Modo construcción sí/no (ratón, rueda y 1–9 van a Minecraft) |
| Izq. / Der. | Construcción: romper, atacar, disparar el arco / colocar bloque, usar objeto |
| 1–9, rueda | Construcción: casilla de la barra |
| Botón central | Construcción: tomar el bloque que miras |
| E | Construcción: inventario de Minecraft (E o Esc lo cierra) |
| Disparar | Tu arma también alcanza a las criaturas de Minecraft |
| F5 | Minecraft en la imagen sí/no |
| F6 | Renivelar el suelo + bloques de prueba delante |
| F7 | Dibujar Minecraft bajo / sobre el HUD |

## Ajustes
BlockBreach → **SETTINGS**: resolución de render de Minecraft (75 % por defecto: más FPS y se ve igual con bloques
pixelados), si las criaturas te cazan, si tu escuadra lucha contra ellas. Se aplica en el siguiente inicio de Ready or Not.

**Informes de cierres:** tras jugar, el launcher comprueba si el juego o Minecraft se cerró de golpe y envía al autor un
informe breve (texto del error y pila de llamadas, sin datos personales). SETTINGS → «Send crash reports» lo desactiva.

## Desinstalar
BlockBreach → **INSTALL → UNINSTALL** (o Windows *Aplicaciones → BlockBreach*). Se quita todo, los archivos respaldados
vuelven y se borra el perfil de Minecraft; tu mundo se conserva si lo pides.

## Solución de problemas
- No se ve Minecraft en Ready or Not: Ready or Not debe ir en **DirectX 11** (usa READY, o Steam → *Play Ready or Not
  (DirectX 11)*), y Minecraft debe estar en su mundo antes de empezar una misión. F5 activa la imagen.
- Otro modo gráfico en las opciones de lanzamiento de Ready or Not en Steam (por ejemplo `-dx12`) ya no molesta: desde
  1.0.3 el launcher inicia el juego él mismo con DirectX 11 y pasa tus demás opciones. Si Ready or Not se cierra por un
  mod desactualizado (mod.io / ~mods), el launcher te lo dice.
- Registros: `…\Ready Or Not\ReadyOrNot\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\RoNPassthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\BlockBreach\minecraft\logs\latest.log`.
- Tras una actualización de Ready or Not el juego puede dejar de cargar UE4SS: BlockBreach → INSTALL → REPAIR, y busca una
  actualización de BlockBreach.

## Créditos
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) de crosire,
  [Fabric Loader y Fabric API](https://fabricmc.net) (Apache 2.0), el ejemplo *mc-gta5-passthrough* de rehan (MIT).
- Fuentes: Oswald, Roboto Condensed, JetBrains Mono, Press Start 2P (SIL Open Font License).
- Hecho con Claude (Anthropic) en Claude Code. Proyecto de fans, sin relación con VOID Interactive, Mojang Studios ni
  Microsoft. *Ready or Not* y *Minecraft* son marcas de sus dueños.

## Licencia
© 2026 ImmortalSouull. Todos los derechos reservados — este mod **no es de código abierto**. Solo se publica aquí en GitHub y en [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486). Puedes jugarlo, mostrarlo en vídeos y directos (indica el mod, su autor ImmortalSouull y la página de donde lo descargaste, con enlace) y añadirlo a Nexus Collections. Volver a subirlo, versiones modificadas, traducciones y reutilizar el código requieren mi permiso — Discord: **immortal_souul**. Condiciones completas: [LICENSE](LICENSE); partes de terceros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
