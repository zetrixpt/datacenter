# Advanced Datacenter

*por ZetrixPT*

Um mod de armazenamento digital para **Minecraft 1.21.1 (NeoForge)** com o tema de um datacenter a sério: racks de servidores com discos HDD/SSD/NVMe, cabos de fibra ótica que brilham, um controlador de rede alimentado a FE, terminais de armazenamento e um sistema de **calor e refrigeração**.

Inspirado no Applied Energistics 2, mas com identidade própria: em vez de canais, gere **energia, temperatura e fiabilidade**.

![Datacenter de dia](docs/wiki/images/screenshots/shot_front_day.png)

| Racks à noite | Terminal |
|---|---|
| ![Racks à noite](docs/wiki/images/screenshots/shot_close_night.png) | ![Terminal](docs/wiki/images/screenshots/gui_terminal.png) |

![Blocos e itens](docs/wiki/images/gallery.png)

## Descarregar

- **[CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-datacenter)**: a versão mais recente, aprovada (a app da CurseForge e o Prism Launcher instalam-na)
- **[Lançamentos no GitHub](https://github.com/zetrixpt/datacenter/releases/latest)**: o jar e o catálogo em PDF
- **[Wiki](https://github.com/zetrixpt/datacenter/wiki)** em português e inglês
- **Modpacks** feitos à volta do mod, na CurseForge: [Uptime](https://www.curseforge.com/minecraft/modpacks/uptime) e [Uptime Advanced](https://www.curseforge.com/minecraft/modpacks/uptime-advanced) ([código](https://github.com/zetrixpt/uptime))

Problemas e sugestões: [Issues](https://github.com/zetrixpt/datacenter/issues).

## O que tem a 1.0.0

A primeira versão pública num repositório novo, jogável de ponta a ponta. Os valores e as receitas continuam a ser afinados com as opiniões dos jogadores.

- **Racks de servidores** com discos HDD/SSD/NVMe, RAID, fitas e uma SAN com volumes; servidores bare metal com CPU, RAM e instalação de SO
- **Calor e refrigeração**: corredor quente/frio, contenção, cooling units, chiller e PUE; acima de 70 °C o rack abranda e a 100 °C desliga (ou corrompe dados no modo **HARDCORE**)
- **Energia própria**: geradores, banco de baterias e cabos que aceitam FE de outros mods, com prioridade para a carga do datacenter
- **Indústria à GregTech**: minérios e ligas, máquinas e multiblocos, fabrico de chips com litografia e binning
- **Autocrafting** com padrões de crafting, fundição, processamento e fluidos, e máquinas de outros mods na rede
- **Clientes com SLA e faturação**, cloud entre dimensões e o **Mainframe Exascale** como objetivo final
- **Operações**: tickets de incidente (onda de calor, disparo dos geradores, fonte avariada, fibra cortada), fases da empresa (Garagem → Colocation → Hyperscaler), o **Fornecedor de Hardware**, a classificação `/sla top` e a temperatura ambiente por dimensão
- Terminal sem fios, redstone, ecrã NOC, Jade, avanços e um guia no jogo (GuideME) com cenas 3D

## Documentação

A documentação completa está na **[wiki](docs/wiki/Home.md)**:

- [Primeiros passos](docs/wiki/Primeiros-Passos.md)
- [Blocos e itens](docs/wiki/Blocos-e-Itens.md)
- [Calor e refrigeração](docs/wiki/Calor-e-Refrigeracao.md)
- [Cloud](docs/wiki/Cloud.md)
- [Energia](docs/wiki/Energia.md)
- [Receitas](docs/wiki/Receitas.md)
- [Configuração](docs/wiki/Configuracao.md)
- [Arquitetura (dev)](docs/wiki/Arquitetura.md)
- [Desenvolvimento (dev)](docs/wiki/Desenvolvimento.md)
- [Roadmap](docs/wiki/Roadmap.md)

## Compilar

Requer **JDK 21**.

```bash
export JAVA_HOME="C:/Program Files/Android/openjdk/jdk-21.0.8"   # ou outro JDK 21
./gradlew build          # jar em build/libs/advanced-datacenter-<versão>.jar
./gradlew runClient      # abre o jogo com o mod
```

Ver [Desenvolvimento](docs/wiki/Desenvolvimento.md) para testes automáticos, geração de assets e screenshots.

## Licença

[MIT](LICENSE): podes usar, alterar e distribuir o mod (também em modpacks), desde que mantenhas o aviso de copyright.
