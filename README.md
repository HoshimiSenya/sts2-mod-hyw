<p align="center">中文 | <a href="README.en.md">English</a></p>

<p align="center">
  <a href="https://store.steampowered.com/app/2868840"><img src="https://img.shields.io/badge/Game-Slay%20the%20Spire%202-B3202E" alt="Game"></a>
  <a href="https://godotengine.org"><img src="https://img.shields.io/badge/Godot-4.5%20%28.NET%29-478CBF?logo=godotengine&amp;logoColor=white" alt="Godot"></a>
  <a href="https://esotericsoftware.com"><img src="https://img.shields.io/badge/Spine-3.8.75%20%2F%204.2.x-FF7A00" alt="Spine"></a>
</p>

# 何忆卫模组合集

**《杀戮尖塔 2》皮肤模组的制作工程：11 个 Godot 工程 + 10 个 Spine 源文件**

> **项目状态：个人作品集，不接 PR。** 工程按实际制作状态存档，不保证每个都能直接打开。想玩模组请去创意工坊。

## 为什么用它

这里放的是**制作工程**，不是成品。如果你只想玩，去 [创意工坊](https://steamcommunity.com/profiles/76561199036683806/myworkshopfiles/?appid=2868840) 或 [Releases](https://github.com/HoshimiSenya/sts2-mod-hyw/releases) 下载。

留下这个仓库是为了两件事：

- **改美术**：Spine 源文件可以重新编辑，改完重新导出就能用
- **看实现**：每个模组怎么组织的、`pck` 怎么打包、清单怎么写，都有完整例子

**什么时候不该看这个仓库**：想学 Godot 或 Spine 的基本用法。这里假设你已经会了，只记录这个项目特有的约定和坑。

## 前提

| 项目 | 要求 | 说明 |
| --- | --- | --- |
| Godot | **4.5 .NET 版** | 普通版无法处理 C# 工程 |
| Spine | **3.8.75**（编辑源工程） | 与运行时版本不同，见下方注意事项 |
| spine-godot 扩展 | **需自装** | 仓库不含，缺了 `.skel` 导入会失败 |
| 游戏 | 杀戮尖塔 2 | 用于测试导出结果 |

## 快速开始

1. 装 **Godot 4.5 .NET 版**
2. 装 **spine-godot GDExtension**（仓库不含，见「注意事项」第 1 条）
3. 用 Godot 打开 `godot/<工程名>/project.godot`，等资源导入完成
4. 导出 `.pck`，命名为 `<模组ID>.pck`
5. 在游戏 `mods/<模组ID>/` 下放两个文件：

```text
mods/<模组ID>/<模组ID>.pck
mods/<模组ID>/<模组ID>.json
```

`.json` 清单需要自己写，仓库里没有。格式如下（以 `SilentSkin_Typhon` 为例）：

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

## 模组清单

11 个 Godot 工程，10 个有对应 Spine 源。

| # | Godot 工程目录 | 模组 ID / Spine 目录 | 游戏内名称 | 素材来源 |
|---|---|---|---|---|
| 1 | `defect-skin-goldenglow-summerflowers` | `DefectSkin_Goldenglow_SummerFlowers` | 【故障机器人皮肤】澄闪（夏卉） | 明日方舟 |
| 2 | `fool-skin-naiyu` | `FoolSkin_Naiyu` / *（无 Spine 源）* | 【愚者皮肤】奶愚 | 奶蛙 |
| 3 | `fool-skin-tocka` | `FoolSkin_Tocka` | 【愚者皮肤】冻河 | 明日方舟 |
| 4 | `ironclad-skin-erii` | `IroncladSkin_Erii` | 【铁甲战士皮肤】绘梨衣 | 卡塞尔之门 |
| 5 | `ironclad-skin-talulah` | `IroncladSkin_Talulah` | 【铁甲战士皮肤】塔露拉 | 明日方舟 |
| 6 | `ironclad-skin-talulah-fighter` | `IroncladSkin_Talulah_Fighter` | 【铁甲战士皮肤】塔露拉（斗士） | 明日方舟 |
| 7 | `ironclad-skin-talulah-operator` | `IroncladSkin_Talulah_Operator` | 【铁甲战士皮肤】塔露拉（干员） | 明日方舟 |
| 8 | `necro-skin-scene-unseenterrain` | `NecroSkin_Scene_UnseenTerrain` | 【亡灵契约师皮肤】稀音（新地形） | 明日方舟 |
| 9 | `regent-skin-rosmontis-anairydream` | `RegentSkin_Rosmontis_AnAiryDream` | 【储君皮肤】迷迭香（轻盈一梦） | 明日方舟 |
| 10 | `silent-skin-cantabile` | `SilentSkin_Cantabile` | 【静默猎手皮肤】晓歌 | 明日方舟 |
| 11 | `silent-skin-typhon` | `SilentSkin_Typhon` | 【静默猎手皮肤】提丰 | 明日方舟 |

模组 ID 同时是游戏 `mods/` 下的目录名，以及 `.pck` / `.json` 的文件名前缀。

`fool-skin-naiyu` 没有对应的 Spine 源工程，美术资源直接在 Godot 工程内。

## 目录结构

```text
Project/
├── godot/                  11 个独立的 Godot 工程，kebab-case 命名
│   └── <character>-skin-<name>/
│       ├── project.godot
│       ├── export_presets.cfg
│       ├── animations/      Spine 运行时资源（.skel / .atlas / .png）
│       ├── images/          UI 与角色立绘
│       ├── scenes/          场景（.tscn）
│       └── src/             C# 脚本
└── spine/                  10 个 Spine 源工程，PascalCase 命名
    └── <Character>Skin_<Name>/
        ├── *.spine          可编辑的 Spine 工程文件
        ├── pic/             原始切图
        └── build_pic/       导出用切图
```

`godot/` 与 `spine/` 用两套命名风格，且并非一一对应。

## 注意事项

这四条是改这个仓库最容易踩的坑，按踩到概率排序。

### 1. 需要自装 spine-godot GDExtension

仓库**不含** `spine_godot_extension.gdextension`。游戏本体自带 `libspine_godot.windows.template_release.x86_64.dll`，但 Godot 编辑器打开本工程时仍需可用的 spine-godot 插件，否则 `.skel` / `.atlas` 导入会失败：

```text
Failed to find gdextension libraries for plugin res://bin/spine_godot_extension.gdextension
```

### 2. Spine 版本需要转换

**两处目录里的 Spine 资源不是同一个版本**：

| 位置 | Spine 版本 | 说明 |
| --- | --- | --- |
| `spine/**.spine` | **3.8.75** | 可编辑的源工程，用 Spine 3.8.75 打开 |
| `godot/**.skel` `**.atlas` | **4.2.x**（多为 4.2.00） | 运行时数据，必须与游戏内置的 spine-godot 扩展匹配 |

游戏使用的 Spine 运行时是 **4.2.x**，所以完整流程是：

```text
Spine 3.8.75 编辑 .spine 工程  →  导出 .skel / .atlas
    →  转换到 4.2.x  →  放入 godot 工程使用
```

两个方向的版本错配都会失败：用新版 Spine 打开 3.8.75 的 `.spine` 会提示升级工程且不可逆，把 3.8.75 的导出结果直接丢进 Godot 则导入报错。

改完资源后，请把新的 `.spine`（3.8.75）与转换后的 `.skel` / `.atlas`（4.2.x）**成对更新**，不要只更新一边。

### 3. 部分工程脚本为占位文件

以下两个工程的 `src/**.cs` 全部为 **1 字节空文件**：

- `necro-skin-scene-unseenterrain`（8 个）
- `regent-skin-rosmontis-anairydream`（8 个）

这些工程的 `.pck` 能正常导出（脚本已在排除名单中），但在编辑器里打开场景时脚本会报错。

## 已知问题

Godot 4.4+ 的脚本 UID 在不同工程间可能重复（同名 `.cs` 被多个工程引用）。当前 11 个工程的 `.tscn` 内 UID 与本地 `.cs.uid` 已全部对齐；若本地打开时出现 uid mismatch 警告，让编辑器重写一次 UID 即可。

## 版权

- 各模组美术素材版权分别归其原作权利方所有：
  - 《明日方舟》相关素材归鹰角网络所有
  - 《卡塞尔之门》相关素材归其权利方所有
  - 奶蛙素材归其原作者所有
- 游戏本体程序集、反编译所得 C# 源码版权归 MegaCrit 所有。
- 本仓库为**二次创作与学习交流用途**，不含游戏本体内容，不用于任何商业目的。
- 如相关权利方提出异议，将立即删除相关内容。

## 许可证

本仓库**不提供开源许可**。代码与美术资源权利归属如上，除作者原创部分外不得再分发或商用。
