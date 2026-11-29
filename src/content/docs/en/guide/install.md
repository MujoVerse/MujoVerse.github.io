---
title: Install
description: "Install the four MujoVerse mods, or download the museum pack."
---

[Watch the two tutorials in your browser](/en/guide/videos/)

## Get the ecosystem RC1

[Download the full instance (.mrpack)](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-1.21.1-rc.1.mrpack) and import it as a new instance in Prism Launcher or the Modrinth App. It includes ten mods, four playable robots, 34 exhibits and two worlds: **MujoVerse Museum** and **MujoVerse FPV Airfield**. Requires Java 21 and a Minecraft Java account.

[Manual install: ten jars](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-mods.zip) · [Ecosystem tutorial (Chinese, 108s)](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Ecosystem-Guide.zh-CN.mp4) · [Go1 tutorial (Chinese, 115s)](https://github.com/MujoVerse/ecosystem/releases/download/v1.21.1-rc.1/MujoVerse-Go1-Guide.zh-CN.mp4) · [SDK, source, optional museums and VS2](https://github.com/MujoVerse/ecosystem/releases/tag/v1.21.1-rc.1). For a manual install add Fabric API 0.116.17+1.21.1. VS2 is for a **separate 1.20.1 instance**.

T2 is available as a display exhibit. Live T2 requires the separate local-input adapter and your own compatible assets; its weights are not in this release.

## Requirements

| | |
|---|---|
| Minecraft | Java Edition **1.21.1** |
| Loader | **Fabric Loader 0.16.10** or newer |
| Dependency | **Fabric API** for 1.21.1 |
| OS | Windows x64, Linux x64, macOS (Apple silicon) |
| Memory | **4 GB** or more allocated to the game |

The physics engine and the four public robot controllers ship inside the mods.

:::caution[Windows]
The neural-network runtime used by G1, K1, T1 and Go1 needs the Microsoft Visual C++ 2015–2022 Redistributable (x64), which most PCs already have. If it is missing, the game tells you when you spawn one of those robots instead of crashing; everything else keeps working.
:::

## Option 1: mods only

1. Create a Fabric 1.21.1 instance in your launcher (official launcher, Modrinth App, Prism, …).
2. Put these jars in the instance's `mods` folder:

| Mod | Role | Required? |
|---|---|---|
| MujoCraft | physics engine | required |
| MujoBots | robot core | required (needs MujoCraft) |
| Robot packs: G1, K1, T1, Go1, exhibits | one robot or the exhibit set per pack; install what you want | at least one |
| MujoBots ONNX Runtime | neural-network runtime | needed by G1, K1, T1, Go1 |
| MinePilot | drive robots; program and AI interface | recommended |
| MineArena | robot football | optional (needs MujoBots) |
| Fabric API | dependency | required |

3. Start the game, create a **Creative** world, and open the **MujoBots** and "Tools & Utilities" creative tabs.

## Option 2: the museum

Start with the [Museum desktop preview](/en/guide/museum/). Import its `.mrpack` as a new instance to get the save and matching mods, or download the world ZIP for an instance that already has those mods installed.

## FAQ

- **The robot just stands there.** That is the default. Right-click it with the Robot Remote, or climb in and drive it with [MinePilot](/en/guide/driving/).
- **Low frame rate.** Every live robot keeps computing its physics and movement, which costs CPU. Catalogue exhibits run no physics and cost almost nothing.
