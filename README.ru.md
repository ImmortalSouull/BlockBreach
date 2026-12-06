<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="BlockBreach" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/BlockBreach/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/BlockBreach?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Ready%20or%20Not%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/readyornot/mods/9486"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · **Русский** · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · [简体中文](README.zh-CN.md)

**Minecraft Java работает рядом с Ready or Not, и его блоки, мобы и взрывы появляются прямо в кадре Ready or Not** —
на правильной глубине, под интерфейсом, с подстроенным под сцену светом. Стройте укрытия посреди штурма, натравливайте
зомби на подозреваемых, взрывайте стену динамитом.

**Скачать:** [Releases](https://github.com/ImmortalSouull/BlockBreach/releases) → `BlockBreach-1.0.3.zip` → запустите
`BlockBreach.exe`.

## Возможности
- **Minecraft в кадре.** Камера Ready or Not управляет камерой Minecraft; кадр Minecraft встраивается в кадр Ready or Not
  по буферу глубины (дополнение ReShade), с освещением и дымкой под карту.
- **Уровень Ready or Not в Minecraft.** Полы, лестницы и стены становятся невидимыми барьерами, так что мобы Minecraft
  ходят по каждой карте, поднимаются по лестницам и проходят в двери.
- **Режим стройки (NumPad 0).** Мышь, колесо и 1–9 идут в Minecraft: ставьте блоки на пол Ready or Not, используйте
  любой предмет. **E** открывает творческий инвентарь Minecraft со всеми предметами. Каждый поставленный блок — твёрдая
  стена в Ready or Not (игроки и ИИ в неё упираются, пули останавливаются).
- **Две игры воюют.** Стрелы, меч, TNT, криперы и фейерверки из арбалета ранят людей Ready or Not; ваше оружие убивает
  мобов Minecraft (выстрелы в голову засчитываются); подозреваемые и ваш отряд отстреливаются от зомби; зомби охотятся
  на подозреваемых, бойцов и на вас.
- **У каждой карты** своя часть мира Minecraft: построенное остаётся на этой карте.

## Требования
- Windows 10/11, видеокарта, которая тянет обе игры (проверено: RTX 4050 в ноутбуке, ~65–85 fps при 1920×1200).
- **Ready or Not** (Steam), проверено на сборке 133804. Только одиночная игра.
- **Minecraft: Java Edition** с официальным Minecraft Launcher (Microsoft Store / приложение Xbox или классический).
  BlockBreach использует Minecraft 26.3 с Fabric Loader 0.19.5 в своей папке игры; лаунчер сам скачает игру при первом
  запуске.

## Установка
1. Запустите **BlockBreach.exe**. Он сам найдёт Ready or Not (через Steam) и Minecraft Launcher.
2. **УСТАНОВИТЬ** — ставит всё (≈30 МБ). Файлы, которые уже были в папке Ready or Not, сохраняются в резервную копию.
3. **ГОТОВ** — открывает Minecraft Launcher с выбранным профилем *BlockBreach*: нажмите там **PLAY**. Когда Minecraft
   откроет свой мир, BlockBreach запустит Ready or Not в DirectX 11 через Steam.
4. Начните любую миссию. Minecraft появится в ней.

Windows SmartScreen может предупредить о неизвестном издателе (exe не подписан): «Подробнее → Выполнить в любом
случае». Некоторые антивирусы ругаются на `dwmapi.dll` / `dxgi.dll` (через них загружаются UE4SS и ReShade): так
устроены оба инструмента.

## Управление
| Клавиша | |
|---|---|
| NumPad 0 | Режим стройки вкл/выкл (мышь, колесо и 1–9 идут в Minecraft) |
| ЛКМ / ПКМ | Режим стройки: ломать, атаковать, стрелять из лука / поставить блок, использовать предмет |
| 1–9, колесо | Режим стройки: слот панели |
| СКМ | Режим стройки: взять блок, на который смотрите |
| E | Режим стройки: инвентарь Minecraft (E или Esc закрывает) |
| Огонь | Ваше оружие попадает и по мобам Minecraft |
| F5 | Minecraft в кадре вкл/выкл |
| F6 | Выровнять пол + тестовые блоки перед вами |
| F7 | Рисовать Minecraft под / поверх интерфейса |

Панель предметов: яйцо зомби, алмазный меч, арбалет (+ фейерверки во второй руке), лук, TNT, огниво, яйцо крипера,
блок травы, фейерверки.

## Настройки
BlockBreach → **НАСТРОЙКИ**: разрешение отрисовки Minecraft (по умолчанию 75 %: больше FPS, а пиксельные блоки
выглядят так же), охотятся ли мобы на вас, воюет ли ваш отряд с мобами. Применяется при следующем запуске Ready or Not.

**Отчёты о вылетах:** после игры лаунчер проверяет, не вылетали ли игра или Minecraft, и отправляет автору короткий отчёт (текст ошибки и стек вызовов, без личных данных). НАСТРОЙКИ → «Отправлять отчёты о вылетах» отключает.

## Удаление
BlockBreach → **УСТАНОВКА → УДАЛИТЬ** (или Windows «Приложения и возможности → BlockBreach»). Всё убирается,
сохранённые файлы возвращаются, профиль Minecraft удаляется; ваш мир Minecraft остаётся, если вы попросите.

## Если не работает
- Minecraft не видно в Ready or Not: Ready or Not должна работать в **DirectX 11** (используйте «ГОТОВ» или Steam →
  *Play Ready or Not (DirectX 11)*), и Minecraft должен открыть мир до начала миссии. F5 включает картинку.
- Другой графический режим в параметрах запуска Ready or Not в Steam (например `-dx12`) больше не мешает: с 1.0.3
  лаунчер сам запускает игру на DirectX 11 и передаёт ваши остальные параметры. Если Ready or Not падает из-за
  устаревшего мода (mod.io / ~mods), лаунчер об этом скажет.
- Журналы: `…\Ready Or Not\ReadyOrNot\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\RoNPassthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\BlockBreach\minecraft\logs\latest.log`.
- После обновления Ready or Not игра может перестать загружать UE4SS: BlockBreach → УСТАНОВКА → ПОЧИНИТЬ, и проверьте,
  нет ли обновления BlockBreach.
- Другая установка ReShade или UE4SS в той же папке сохраняется в резервную копию и заменяется, пока установлен
  BlockBreach.

## Благодарности
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT) — система скриптов для Unreal Engine.
- [ReShade](https://reshade.me) (BSD 3-Clause) от crosire — API дополнений, в котором работает компоновщик.
- [Fabric Loader и Fabric API](https://fabricmc.net) (Apache 2.0).
- Пример *mc-gta5-passthrough* от rehan (MIT) — мод передачи Minecraft и компоновщик, на которых всё построено.
- Шрифты: Oswald, Roboto Condensed, JetBrains Mono, Press Start 2P (SIL Open Font License).
- Сделано с Claude (Anthropic) в Claude Code: код, установщик, графика (процедурная) и тестирование.
- Фанатский проект. Не связан с VOID Interactive, Mojang Studios или Microsoft. *Ready or Not* и *Minecraft* —
  товарные знаки их владельцев.

## Лицензия
© 2026 ImmortalSouull. Все права защищены — это **не open source**. Мод публикуется только здесь, на GitHub, и на [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486). Можно играть, показывать мод в видео и стримах (указав название мода, автора ImmortalSouull и ссылку на страницу, откуда он скачан) и добавлять его в коллекции Nexus. Перезаливы, изменённые версии, переводы и использование кода — только с моего разрешения, Discord: **immortal_souul**. Полный текст: [LICENSE](LICENSE); чужие компоненты: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
