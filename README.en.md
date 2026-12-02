<p align="center"><a href="README.md">中文</a> | English</p>

<p align="center">
  <a href="https://store.steampowered.com/app/2868840"><img src="https://img.shields.io/badge/Game-Slay%20the%20Spire%202-B3202E" alt="Game"></a>
  <a href="https://godotengine.org"><img src="https://img.shields.io/badge/Godot-4.5%20%28.NET%29-478CBF?logo=godotengine&amp;logoColor=white" alt="Godot"></a>
  <a href="https://esotericsoftware.com"><img src="https://img.shields.io/badge/Spine-3.8.75%20%2F%204.2.x-FF7A00" alt="Spine"></a>
</p>

# Heyiwei Mod Collection

**Production projects for *Slay the Spire 2* skin mods: 11 Godot projects + 10 Spine sources**

> **Status: personal portfolio, no PRs accepted.** Projects are archived in their working state; not every one is guaranteed to open cleanly. To just play the mods, use the Steam Workshop.

## Why this repo

This holds the **production projects**, not finished releases. If you only want to play, grab them from the [Steam Workshop](https://steamcommunity.com/profiles/76561199036683806/myworkshopfiles/?appid=2868840) or [Releases](https://github.com/HoshimiSenya/sts2-mod-hyw/releases).

The repo exists for two things:

- **Modify the art**: Spine sources are editable; re-export after changes and you're done
- **See how it's built**: how each mod is organized, how `pck` files are packed, how the manifest is written - all with complete examples

**When this repo is not for you**: learning Godot or Spine basics. It assumes you already know them and only records the conventions and traps specific to this project.

## Requirements

| Item | Requirement | Notes |
| --- | --- | --- |
| Godot | **4.5 .NET build** | The standard build cannot handle C# projects |
| Spine | **3.8.75** (for editing sources) | Different from the runtime version - see Notes |
| spine-godot extension | **Install it yourself** | Not included; `.skel` imports fail without it |
| Game | Slay the Spire 2 | For testing exported output |

## Quick start

1. Install **Godot 4.5 .NET**.
2. Install the **spine-godot GDExtension** (not included - see Notes #1).
3. Open `godot/<project>/project.godot` in Godot and wait for asset import to finish.
4. Export a `.pck` named `<ModID>.pck`.
5. Place two files under the game's `mods/<ModID>/`:

```text
mods/<ModID>/<ModID>.pck
mods/<ModID>/<ModID>.json
```

The `.json` manifest is yours to write; the repo does not include one. Format (example: `SilentSkin_Typhon`):

```json
{
  "id": "SilentSkin_Typhon",
  "name": "【静默猎手皮肤】提丰",
  "description": "将原版静默猎手模型及部分美术资源替换为《明日方舟》中的提丰。",
  "version": "0.2.0",
  "min_game_version": "0.111.0",
  "has_pck": true,
  "has_dll": false,
  "dependencies": [],
  "affects_gameplay": false
}
```

## Mod list

11 Godot projects, 10 with a matching Spine source.

| # | Godot project directory | Mod ID / Spine directory | In-game name | Asset source |
|---|---|---|---|---|
| 1 | `defect-skin-goldenglow-summerflowers` | `DefectSkin_Goldenglow_SummerFlowers` | 【故障机器人皮肤】澄闪（夏卉） | Arknights |
| 2 | `fool-skin-naiyu` | `FoolSkin_Naiyu` / *(no Spine source)* | 【愚者皮肤】奶愚 | Milk Frog |
| 3 | `fool-skin-tocka` | `FoolSkin_Tocka` | 【愚者皮肤】冻河 | Arknights |
| 4 | `ironclad-skin-erii` | `IroncladSkin_Erii` | 【铁甲战士皮肤】绘梨衣 | The Gate of Cassell |
| 5 | `ironclad-skin-talulah` | `IroncladSkin_Talulah` | 【铁甲战士皮肤】塔露拉 | Arknights |
| 6 | `ironclad-skin-talulah-fighter` | `IroncladSkin_Talulah_Fighter` | 【铁甲战士皮肤】塔露拉（斗士） | Arknights |
| 7 | `ironclad-skin-talulah-operator` | `IroncladSkin_Talulah_Operator` | 【铁甲战士皮肤】塔露拉（干员） | Arknights |
| 8 | `necro-skin-scene-unseenterrain` | `NecroSkin_Scene_UnseenTerrain` | 【亡灵契约师皮肤】稀音（新地形） | Arknights |
| 9 | `regent-skin-rosmontis-anairydream` | `RegentSkin_Rosmontis_AnAiryDream` | 【储君皮肤】迷迭香（轻盈一梦） | Arknights |
| 10 | `silent-skin-cantabile` | `SilentSkin_Cantabile` | 【静默猎手皮肤】晓歌 | Arknights |
| 11 | `silent-skin-typhon` | `SilentSkin_Typhon` | 【静默猎手皮肤】提丰 | Arknights |

The mod ID is also the directory name under the game's `mods/` folder and the filename prefix for `.pck` / `.json`.

`fool-skin-naiyu` has no matching Spine source project; its art assets live directly inside the Godot project.

## Repository layout

```text
Project/
├── godot/                  11 standalone Godot projects, kebab-case naming
│   └── <character>-skin-<name>/
│       ├── project.godot
│       ├── export_presets.cfg
│       ├── animations/      Spine runtime assets (.skel / .atlas / .png)
│       ├── images/          UI and character art
│       ├── scenes/          Scenes (.tscn)
│       └── src/             C# scripts
└── spine/                  10 Spine source projects, PascalCase naming
    └── <Character>Skin_<Name>/
        ├── *.spine          Editable Spine project files
        ├── pic/             Original sliced images
        └── build_pic/       Sliced images for export
```

`godot/` and `spine/` use two different naming conventions and do not map one-to-one.

## Notes

Four traps, ordered by how likely you are to hit them.

### 1. Install the spine-godot GDExtension separately

This repository **does not** include `spine_godot_extension.gdextension`. The game ships `libspine_godot.windows.template_release.x86_64.dll`, but the Godot editor still needs a working spine-godot plugin to open these projects; otherwise `.skel` / `.atlas` imports fail with:

```text
Failed to find gdextension libraries for plugin res://bin/spine_godot_extension.gdextension
```

### 2. The Spine version must be converted

**The Spine assets in the two directories are not the same version**:

| Location | Spine version | Notes |
|---|---|---|
| `spine/**.spine` | **3.8.75** | Editable sources; open with Spine 3.8.75 |
| `godot/**.skel` `**.atlas` | **4.2.x** (mostly 4.2.00) | Runtime data; must match the spine-godot extension bundled with the game |

The game's Spine runtime is **4.2.x**, so the full pipeline is:

```text
Edit .spine in Spine 3.8.75  ->  export .skel / .atlas
    ->  convert to 4.2.x  ->  drop into the Godot project
```

Mismatching in either direction fails: opening a 3.8.75 `.spine` with a newer Spine prompts a one-way project upgrade, while dropping 3.8.75 export output straight into Godot breaks the importer.

After editing assets, update the new `.spine` (3.8.75) and the converted `.skel` / `.atlas` (4.2.x) **as a pair** - never just one side.

### 3. Some projects contain placeholder scripts

In the following two projects, every `src/**.cs` file is a **1-byte empty file**:

- `necro-skin-scene-unseenterrain` (8 files)
- `regent-skin-rosmontis-anairydream` (8 files)

Their `.pck` still exports fine (the scripts are on the export exclusion list), but opening scenes in the editor reports script errors.

## Known issues

Script UIDs can collide across projects in Godot 4.4+ (the same-named `.cs` is referenced by multiple projects). All 11 projects currently have their `.tscn` UIDs aligned with the local `.cs.uid` files; if a uid mismatch warning appears locally, letting the editor rewrite the UID once is enough.

## Copyright

- Art assets in each mod remain the property of their respective rights holders:
  - Assets from *Arknights* belong to Hypergryph.
  - Assets from *The Gate of Cassell* belong to their respective rights holder.
  - The Milk Frog assets belong to their original author.
- The game assembly and the decompiled C# source code belong to MegaCrit.
- This repository is for **derivative fan work and learning/exchange purposes**. It contains no game content and is not used for any commercial purpose.
- If a rights holder objects, the relevant content will be removed immediately.

## License

This repository **does not provide an open-source license**. Rights to the code and art assets are as described above; apart from the author's original work, no redistribution or commercial use is permitted.
