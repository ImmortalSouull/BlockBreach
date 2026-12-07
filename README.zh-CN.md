<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="BlockBreach" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/BlockBreach/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/BlockBreach?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Ready%20or%20Not%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/readyornot/mods/9486"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Português (BR)](README.pt-BR.md) · **简体中文**

**下载：** [GitHub Releases](https://github.com/ImmortalSouull/BlockBreach/releases) 或 [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486) → `BlockBreach-1.0.4.zip` → 运行 `BlockBreach.exe`。

**Minecraft Java 与 Ready or Not 同时运行，它的方块、生物和爆炸会出现在 Ready or Not 的画面里**——深度正确、位于 HUD
之下、光照与场景一致。在行动中途搭建掩体，放僵尸去咬嫌犯，用 TNT 炸开墙壁。

## 功能
- **画面中的 Minecraft。** Ready or Not 的摄像机驱动 Minecraft 的摄像机；Minecraft 的画面按深度缓冲合成进来（ReShade 插件），
  光照和雾气与地图一致。
- **Minecraft 里的 Ready or Not 关卡。** 地板、楼梯和墙壁会变成看不见的屏障，让 Minecraft 的生物能走遍每张地图、上下楼梯、穿过门口。
- **建造模式（小键盘 0）。** 鼠标、滚轮和 1–9 交给 Minecraft：在 Ready or Not 的地面上放置方块、使用任何物品。**E** 打开创造模式物品栏。
  每个放下的方块在 Ready or Not 中都是一面实心墙（玩家和 AI 会撞上，子弹会被挡住）。
- **两个游戏互相战斗。** 箭、剑、TNT、苦力怕和弩射出的烟花会伤到 Ready or Not 的人；你的枪能击杀 Minecraft 的生物（爆头有效）；
  嫌犯和你的小队会射击僵尸；僵尸会追杀嫌犯、警员和你。
- **每张地图** 都有自己的一块 Minecraft 世界：你建的东西会留在那张地图上。

## 需求
- Windows 10/11，显卡能同时运行两个游戏（测试：RTX 4050 笔记本，1920×1200 下约 65–85 fps）。
- **Ready or Not**（Steam），在 build 133804 上测试。仅限单人。
- **Minecraft: Java 版** 及官方 Minecraft 启动器（Microsoft Store / Xbox 应用或经典版）。BlockBreach 在独立的游戏文件夹中使用
  Minecraft 26.3 与 Fabric Loader 0.19.5；启动器会在首次启动时自行下载游戏。

## 安装
1. 运行 **BlockBreach.exe**。它会自动找到 Ready or Not（通过 Steam）和 Minecraft 启动器。
2. **DEPLOY**——安装全部内容（约 30 MB）。Ready or Not 文件夹中原有的文件会被备份。
3. **READY**——打开已选中 *BlockBreach* 配置的 Minecraft 启动器：在那里按 **开始游戏**。Minecraft 打开世界后，BlockBreach
   会通过 Steam 以 DirectX 11 启动 Ready or Not。
4. 开始任意任务。Minecraft 会出现在其中。

Windows SmartScreen 可能会提示未知发布者（exe 没有代码签名）：*更多信息 → 仍要运行*。部分杀毒软件会标记 `dwmapi.dll` / `dxgi.dll`
（UE4SS 和 ReShade 通过它们加载）：两者本来就是这样工作的。

## 操作
| 按键 | |
|---|---|
| 小键盘 0 | 建造模式开/关（鼠标、滚轮和 1–9 交给 Minecraft） |
| 左键 / 右键 | 建造模式：挖掘、攻击、射箭 / 放置方块、使用物品 |
| 1–9、滚轮 | 建造模式：快捷栏格子 |
| 中键 | 建造模式：选取你看着的方块 |
| E | 建造模式：Minecraft 物品栏（E 或 Esc 关闭） |
| 开火 | 你的枪也能击中 Minecraft 的生物 |
| F5 | 画面中的 Minecraft 开/关 |
| F6 | 重新校准地面 + 在面前放测试方块 |
| F7 | 把 Minecraft 画在 HUD 下方 / 上方 |

## 设置
BlockBreach → **SETTINGS**：Minecraft 的渲染分辨率（默认 75%：帧数更高，像素方块看起来一样）、生物是否追杀你、你的小队是否与生物战斗。
下次启动 Ready or Not 时生效。

**崩溃报告：** 游玩结束后，启动器会检查游戏或 Minecraft 是否崩溃，并给作者发送简短报告（错误文本和调用栈，不含个人数据）。
SETTINGS →“Send crash reports”可以关闭。

## 卸载
BlockBreach → **INSTALL → UNINSTALL**（或 Windows *应用和功能 → BlockBreach*）。所有内容都会删除，备份的文件会还原，
Minecraft 配置会被移除；如果你要求，你的 Minecraft 世界会保留。

## 疑难解答
- Ready or Not 里看不到 Minecraft：Ready or Not 必须以 **DirectX 11** 运行（使用 READY，或 Steam → *Play Ready or Not (DirectX 11)*），
  并且开始任务前 Minecraft 必须已进入世界。F5 切换画面。
- Ready or Not 的 Steam 启动选项里的其他图形模式（例如 `-dx12`）不再有影响：从 1.0.3 起，启动器自己用 DirectX 11 启动游戏，并保留你的其他启动选项。如果 Ready or Not 因为过时的模组（mod.io / ~mods）而崩溃，启动器会告诉你。
- 日志：`…\Ready Or Not\ReadyOrNot\Binaries\Win64\ue4ss\UE4SS.log`、`…\ue4ss\Mods\RoNPassthrough\history.log`、`…\Win64\ReShade.log`；
  Minecraft：`%LOCALAPPDATA%\BlockBreach\minecraft\logs\latest.log`。
- Ready or Not 更新后游戏可能不再加载 UE4SS：运行 BlockBreach → INSTALL → REPAIR，并检查 BlockBreach 是否有更新。

## 致谢
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS)（MIT）、crosire 的 [ReShade](https://reshade.me)（BSD 3-Clause）、
  [Fabric Loader 与 Fabric API](https://fabricmc.net)（Apache 2.0）、rehan 的 *mc-gta5-passthrough* 示例（MIT）。
- 字体：Oswald、Roboto Condensed、JetBrains Mono、Press Start 2P（SIL Open Font License）。
- 由 Claude（Anthropic）在 Claude Code 中制作。粉丝作品，与 VOID Interactive、Mojang Studios 或 Microsoft 无关。
  *Ready or Not* 和 *Minecraft* 是其所有者的商标。

## 许可
© 2026 ImmortalSouull。保留所有权利——本模组**不是开源的**。它只发布在 GitHub 和 [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486)。你可以游玩、在视频和直播中展示（注明模组名、作者 ImmortalSouull 以及下载页面并附链接），也可以加入 Nexus Collections。重新上传、修改版本、翻译和复用代码需要我的许可——Discord：**immortal_souul**。完整条款：[LICENSE](LICENSE)；第三方部分：[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)。
