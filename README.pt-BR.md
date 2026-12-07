<!-- header:start -->
<p align="center"><img src="docs/images/banner.png" alt="BlockBreach" width="100%"></p>

<p align="center">
  <a href="https://github.com/ImmortalSouull/BlockBreach/releases/latest"><img alt="Download" src="https://img.shields.io/github/v/release/ImmortalSouull/BlockBreach?style=for-the-badge&color=7a2420&label=version"></a>
  <img alt="Game" src="https://img.shields.io/badge/game-Ready%20or%20Not%20x%20Minecraft-26262c?style=for-the-badge">
  <a href="https://www.nexusmods.com/readyornot/mods/9486"><img alt="Nexus Mods" src="https://img.shields.io/badge/Nexus-Mods-26262c?style=for-the-badge"></a>
  <a href="https://github.com/ImmortalSouull"><img alt="Author" src="https://img.shields.io/badge/by-ImmortalSouull-26262c?style=for-the-badge"></a>
</p>
<!-- header:end -->

[English](README.md) · [Русский](README.ru.md) · [Polski](README.pl.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Português (BR)** · [简体中文](README.zh-CN.md)

**Download:** [GitHub Releases](https://github.com/ImmortalSouull/BlockBreach/releases) ou [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486) → `BlockBreach-1.0.4.zip` → execute `BlockBreach.exe`.

**O Minecraft Java roda ao lado do Ready or Not, e seus blocos, mobs e explosões aparecem dentro da imagem do Ready or
Not** — na profundidade certa, sob o HUD, iluminados como a cena. Construa coberturas no meio da operação, solte zumbis
nos suspeitos, exploda uma parede com TNT.

## O que faz
- **Minecraft na imagem.** A câmera do Ready or Not move a do Minecraft; a imagem do Minecraft é composta pelo buffer de
  profundidade (complemento do ReShade), com luz e névoa iguais às do mapa.
- **A fase do Ready or Not no Minecraft.** Pisos, escadas e paredes viram barreiras invisíveis, então os mobs do Minecraft
  andam por todo mapa, sobem escadas e passam por portas.
- **Modo construção (Num 0).** Mouse, roda e 1–9 vão para o Minecraft: coloque blocos no chão do Ready or Not, use
  qualquer item. **E** abre o inventário criativo. Cada bloco colocado é uma parede sólida no Ready or Not (jogadores e IA
  batem nele, as balas param).
- **Os dois jogos lutam.** Flechas, espada, TNT, creepers e fogos de besta ferem o pessoal do Ready or Not; sua arma mata
  mobs do Minecraft (tiros na cabeça contam); suspeitos e seu esquadrão atiram nos zumbis; zumbis caçam suspeitos, policiais e você.
- **Cada mapa** ganha sua própria parte do mundo do Minecraft: o que você constrói fica naquele mapa.

## Requisitos
- Windows 10/11 e uma GPU que rode os dois jogos (testado: RTX 4050 notebook, ~65–85 fps em 1920×1200).
- **Ready or Not** (Steam), testado na build 133804. Só um jogador.
- **Minecraft: Java Edition** com o Minecraft Launcher oficial (Microsoft Store / app Xbox ou o clássico). O BlockBreach usa
  Minecraft 26.3 com Fabric Loader 0.19.5 numa pasta própria; o launcher baixa o jogo no primeiro início.

## Instalação
1. Execute o **BlockBreach.exe**. Ele encontra o Ready or Not (pela Steam) e o Minecraft Launcher sozinho.
2. **DEPLOY** — instala tudo (≈30 MB). Arquivos que já estavam na pasta do Ready or Not ganham backup.
3. **READY** — abre o Minecraft Launcher com o perfil *BlockBreach* escolhido: aperte **JOGAR** ali. Quando o Minecraft abrir o
   mundo, o BlockBreach inicia o Ready or Not em DirectX 11 pela Steam.
4. Comece qualquer missão. O Minecraft aparece nela.

O Windows SmartScreen pode avisar sobre editor desconhecido (o exe não é assinado): *Mais informações → Executar assim
mesmo*. Alguns antivírus marcam `dwmapi.dll` / `dxgi.dll` (o UE4SS e o ReShade carregam por eles): é assim que funcionam.

## Controles
| Tecla | |
|---|---|
| Num 0 | Modo construção liga/desliga (mouse, roda e 1–9 vão para o Minecraft) |
| Esq. / Dir. | Construção: quebrar, atacar, atirar com o arco / colocar bloco, usar item |
| 1–9, roda | Construção: espaço da barra |
| Botão do meio | Construção: pegar o bloco para onde olha |
| E | Construção: inventário do Minecraft (E ou Esc fecha) |
| Atirar | Sua arma também acerta os mobs do Minecraft |
| F5 | Minecraft na imagem liga/desliga |
| F6 | Renivelar o chão + blocos de teste à frente |
| F7 | Desenhar o Minecraft sob / sobre o HUD |

## Configurações
BlockBreach → **SETTINGS**: resolução de renderização do Minecraft (75% por padrão: mais FPS, igual com blocos
pixelados), se os mobs caçam você, se seu esquadrão luta contra mobs. Vale no próximo início do Ready or Not.

**Relatórios de travamentos:** depois de jogar, o launcher verifica se o jogo ou o Minecraft travou e envia ao autor um
relatório curto (texto do erro e pilha de chamadas, sem dados pessoais). SETTINGS → "Send crash reports" desliga.

## Desinstalar
BlockBreach → **INSTALL → UNINSTALL** (ou Windows *Aplicativos → BlockBreach*). Tudo sai, os arquivos com backup voltam e o
perfil do Minecraft é removido; seu mundo fica, se você pedir.

## Solução de problemas
- Nada do Minecraft no Ready or Not: o Ready or Not precisa rodar em **DirectX 11** (use READY ou Steam → *Play Ready or Not
  (DirectX 11)*), e o Minecraft precisa estar no mundo antes de começar uma missão. F5 liga a imagem.
- Outro modo gráfico nas opções de inicialização do Ready or Not na Steam (por exemplo `-dx12`) não atrapalha mais:
  desde a 1.0.3 o launcher inicia o jogo ele mesmo com DirectX 11 e repassa suas outras opções. Se o Ready or Not fechar
  por causa de um mod desatualizado (mod.io / ~mods), o launcher avisa.
- Logs: `…\Ready Or Not\ReadyOrNot\Binaries\Win64\ue4ss\UE4SS.log`, `…\ue4ss\Mods\RoNPassthrough\history.log`,
  `…\Win64\ReShade.log`; Minecraft: `%LOCALAPPDATA%\BlockBreach\minecraft\logs\latest.log`.
- Depois de uma atualização do Ready or Not o jogo pode parar de carregar o UE4SS: BlockBreach → INSTALL → REPAIR e procure
  uma atualização do BlockBreach.

## Créditos
- [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS) (MIT), [ReShade](https://reshade.me) (BSD 3-Clause) de crosire,
  [Fabric Loader e Fabric API](https://fabricmc.net) (Apache 2.0), o exemplo *mc-gta5-passthrough* de rehan (MIT).
- Fontes: Oswald, Roboto Condensed, JetBrains Mono, Press Start 2P (SIL Open Font License).
- Feito com o Claude (Anthropic) no Claude Code. Projeto de fã, sem ligação com VOID Interactive, Mojang Studios ou
  Microsoft. *Ready or Not* e *Minecraft* são marcas de seus donos.

## Licença
© 2026 ImmortalSouull. Todos os direitos reservados — este mod **não é de código aberto**. Ele só é publicado aqui no GitHub e no [Nexus Mods](https://www.nexusmods.com/readyornot/mods/9486). Você pode jogá-lo, mostrá-lo em vídeos e lives (cite o mod, o autor ImmortalSouull e a página de onde baixou, com link) e adicioná-lo a Nexus Collections. Reenvios, versões modificadas, traduções e reaproveitamento do código precisam da minha permissão — Discord: **immortal_souul**. Termos completos: [LICENSE](LICENSE); partes de terceiros: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
