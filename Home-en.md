# Hassium

<p align="center">
  <img src="https://raw.githubusercontent.com/limuqy/Hassium/master/common/src/main/resources/assets/hassium/logo.png" alt="Hassium Logo" width="200">
</p>

**Hassium** is a high-performance chunk compression and client-side caching mod for Minecraft. It uses ZSTD to shrink world saves and network traffic, reuses local chunks, and smooths out join hitches. Covers Minecraft **1.20.1–1.21.11** on **Fabric / Forge / NeoForge**.

> Repo: [github.com/limuqy/Hassium](https://github.com/limuqy/Hassium) · [简体中文](Home)

![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)
![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1--1.21.11-green.svg)
![Loaders](https://img.shields.io/badge/Loaders-Fabric%20%7C%20Forge%20%7C%20NeoForge-orange.svg)
[![CurseForge](https://img.shields.io/badge/CurseForge-Hassium-644DF4.svg?logo=curseforge)](https://www.curseforge.com/minecraft/mc-mods/hassium)

---

## Core capabilities

| Core capability | Description |
| --- | --- |
| **Efficient storage** | Compresses world chunks with ZSTD to reduce save size while retaining the vanilla `.mca` layout |
| **Network optimization** | Compresses chunk and network data to reduce bandwidth and loading waits |
| **Chunk cache** | Reuses locally loaded chunks to avoid repeated downloads |
| **Beyond-view render** | In multiplayer, fills terrain beyond server view distance from the local cache for rendering only |
| **Lighting optimization** | Recomputes lighting when needed and reuses cached lighting data to avoid repeated work |

Feature details: [Features](Features-en).

---

## Quick start

1. Download the loader-specific JAR from [GitHub Releases](https://github.com/limuqy/Hassium/releases) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/hassium).
2. Drop it into `mods/` on client and/or server.
3. Launch the game; config files are generated under `config/hassium/`.
4. **Back up worlds before first enabling storage** (see [FAQ](FAQ-en)).

Details: [Installation](Installation-en).

---

## Docs

| Page | Content |
| --- | --- |
| [Installation](Installation-en) | Download, prerequisites, per-loader notes |
| [Configuration](Configuration-en) | Full config table and GUI paths |
| [Commands](Commands-en) | `/hassium` and `/hassiumc` reference |
| [Features](Features-en) | Feature deep-dive |
| [Beyond-View-Render](Beyond-View-Render-en) | Beyond-view render details |
| [World-Export](World-Export-en) | Cache world export |
| [Compatibility](Compatibility-en) | Multi-mod compatibility table |
| [Support-Matrix](Support-Matrix-en) | Version × loader matrix |
| [Data-Plane-and-Failover](Data-Plane-and-Failover-en) | UDP data plane + control failover (server ops) |
| [FAQ](FAQ-en) | Frequently asked questions |
| [Troubleshooting](Troubleshooting-en) | Debug paths and logs |

---

## Support matrix (summary)

| Minecraft | Fabric | Forge | NeoForge |
| --- | --- | --- | --- |
| 1.20.1 | ✅ | ✅ | ✅ |
| 1.20.2–1.20.4 | ✅ | — | ✅ |
| 1.20.5–1.20.6 | ✅ | ✅ (1.20.6 only) | ✅ |
| 1.21.1–1.21.11 | ✅ | — | ✅ |

Full nine-segment table: [Support-Matrix](Support-Matrix-en).

---

## License

 [GPL-3.0-or-later](https://github.com/limuqy/Hassium/blob/master/LICENSE)
