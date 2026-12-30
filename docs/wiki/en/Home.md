[Português](../Home.md)

# Advanced Datacenter — Wiki

Welcome to the wiki of **Advanced Datacenter** (by ZetrixPT), a digital storage mod for Minecraft **1.21.1 / NeoForge** where you build and run a datacenter: racks, drives, fiber optics, power and cooling.

![Datacenter](../images/screenshots/shot_front_day.png)

## For players

| Page | Contents |
|---|---|
| [Getting started](Getting-Started.md) | Build your first network, step by step |
| [Blocks and items](Blocks-and-Items.md) | Everything the mod adds |
| [Heat and cooling](Heat-and-Cooling.md) | Temperature, hot/cold aisle, containment, chillers, immersion, PUE |
| [Customers and billing](Customers-and-Billing.md) | Contracts with SLA, uptime and payments |
| [DataCoin](DataCoin.md) | Switched off in 0.9.0 (back in a future version) |
| [Energy](Energy.md) | FE consumption and how to power the network |
| [Servers and compute](Servers-and-Compute.md) | Chassis, motherboards, OS installation, CPU, RAM, GPU |
| [Storage Array](Storage-Array.md) | 12-drive shelves with RAID 0/1/5/6/10 |
| [SAN](SAN.md) | Volumes (LUNs) and mapping of terminals, modules and autocrafting |
| [Cloud](Cloud.md) | Terminals in any dimension, with latency |
| [Production](Production.md) | Ores, alloys, machines and simple/realistic mode |
| [Multiblocks](Multiblocks.md) | Arc furnace, crystal puller and cleanroom |
| [Chip fabrication](Chip-Fabrication.md) | From quartz to CPU: lithography and binning |
| [Autocrafting](Autocrafting.md) | Craft items from the network |
| [Import, export and machines](Import-and-Export.md) | Modules on chests, furnaces in autocrafting |
| [Recipes](Recipes.md) | How to craft every block and item |
| [Configuration](Configuration.md) | All options and what they do |

📘 **PDF catalog** (Portuguese and English), with one chapter per part of the mod and all blocks, items, recipes and blueprints: attached to every [release](https://github.com/zetrixpt/datacenter/releases/latest)

⬇️ **Download:** [CurseForge](https://www.curseforge.com/minecraft/mc-mods/advanced-datacenter) or [GitHub releases](https://github.com/zetrixpt/datacenter/releases/latest). Modpacks on CurseForge: [Uptime](https://www.curseforge.com/minecraft/modpacks/uptime) and [Uptime Advanced](https://www.curseforge.com/minecraft/modpacks/uptime-advanced) ([source](https://github.com/zetrixpt/uptime)).

## For developers

| Page | Contents |
|---|---|
| [Architecture](Architecture.md) | How the code is organized and how the network works |
| [Development](Development.md) | Build, test, generate assets and screenshots |
| [Roadmap](Roadmap.md) | What comes next |

## Current status

**Version 1.0.0** — the first public release, in a new repository ([zetrixpt/datacenter](https://github.com/zetrixpt/datacenter)). It has everything the 0.x development versions built: rack storage, bare-metal servers, heat and cooling with aisles and a chiller, own power, GregTech-style industry with chip fabrication, autocrafting with fluids, SLA customers, cross-dimension cloud, the Exascale Mainframe and *Operations* (incident tickets, company stages, the Hardware Supplier, `/sla top` and ambient temperature per dimension). Values and recipes keep being tuned with player feedback.
