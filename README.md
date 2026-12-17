# neowiz

Brown Dust 2（棕色尘埃 2）相关工具、资源仓库、游戏更新器与版本维护流程的统一入口。

## 仓库索引

| 仓库 | 用途 | 版本更新文档 |
| --- | --- | --- |
| [BD2ModManager](https://github.com/LLsetnow/BD2ModManager) | Mod 管理、预览、同步、皮肤映射、约会互动管理，以及内置的游戏客户端与资源更新工具。 | [维护指南](https://github.com/LLsetnow/BD2ModManager/blob/main/docs/game-update-modmanager-guide.md) |
| [BrownDustPlugin](https://github.com/LLsetnow/BrownDustPlugin) | Brown Dust 2 全部 3 个游戏内 BepInEx 插件的统一维护与签名分发仓库（`BrownDustX`、`BD2PreviewInteractions`、`BD2CostumeSkins`）。 | [仓库说明](https://github.com/LLsetnow/BrownDustPlugin/blob/main/README.md) / [BrownDustX 指南](https://github.com/LLsetnow/BrownDustPlugin/blob/main/plugins/BrownDustX/docs/game-update-guide.md) |
| [Brown-Dust-2-Asset](https://github.com/LLsetnow/Brown-Dust-2-Asset/tree/master) | Brown Dust 2 美术素材、技能演出时间轴与约会音频（约会场景与音频位于 `audio/dating`）。 | [刷新指南](https://github.com/LLsetnow/Brown-Dust-2-Asset/blob/master/docs/game-update-asset-refresh-guide.md) |
| [BD2ModPreview](https://github.com/LLsetnow/BD2ModPreview) | Spine 动画与 Mod 预览工具。 | — |
| [BD2Modder](https://github.com/LLsetnow/BD2Modder) | Windows 上的 Spine Mod 图集编辑器，支持贴图替换与 Mod 导出。 | — |

### BrownDustPlugin 包含的 3 个插件

[BrownDustPlugin](https://github.com/LLsetnow/BrownDustPlugin) 统一托管并分发以下 3 个由 BepInEx 加载的游戏内插件，供 `BD2ModManager` 直接从 GitHub 安装与自动更新：

| 插件 | 目录 | 用途 | Release 标签格式 |
| --- | --- | --- | --- |
| **BrownDustX** | [`plugins/BrownDustX`](https://github.com/LLsetnow/BrownDustPlugin/tree/main/plugins/BrownDustX) | BepInEx 模组加载插件及 PC 客户端版本适配（作为仓库 Latest Release）。 | `v<版本>` |
| **BD2PreviewInteractions** | [`plugins/BD2PreviewInteractions`](https://github.com/LLsetnow/BrownDustPlugin/tree/main/plugins/BD2PreviewInteractions) | 约会互动插件，负责管理游戏内的官方原生约会入口。 | `dating-v<版本>` |
| **BD2CostumeSkins** | [`plugins/BD2CostumeSkins`](https://github.com/LLsetnow/BrownDustPlugin/tree/main/plugins/BD2CostumeSkins) | 服装皮肤映射插件，运行时替换角色外观并提供游戏内 Skin 切换按钮（随包携带默认映射清单）。 | `skins-v<版本>` |

约会与皮肤插件通过 `plugin-versions.json` 与 `plugin-signing.pub` 进行版本索引和签名校验，由 `BD2ModManager` 自动拉取并验证后部署到游戏目录。

各项目的安装方法、使用说明和许可条款，请查看对应仓库。`Brown-Dust-2-Asset` 条目指向本账号维护的 fork；其上游由 [bruhnn](https://github.com/bruhnn) 独立维护。

## 游戏客户端与资源更新

- **日常更新（推荐）**：直接打开 `BD2ModManager`，进入 **「设置 → 更新」→「游戏客户端与资源更新」**：
  - **游戏客户端**：关闭游戏和启动器后检查并应用官方完整包更新（自动备份原文件至 `F:\Neowiz\Browndust2\.bd2-backups\` 并同步注册表版本，支持独立 PC 版 `10000002` 与 Google Play 版 `10000001`）。
  - **游戏内资源**：客户端升级后先启动游戏到下载确认页刷新资源目录并退出，再回到同一面板将 **「配音语言」设为「全部配音（日语 + 韩语）」** 并点击「补齐资源」，多线程续传并 MD5 校验全部缺失的共享资源与日/韩双语配音 Unity 资源包到共享缓存 `F:\Gamfs_BrownDust II`。
- **首次安装 / 备用安装器**：[BD2StarterSetup.exe](./BD2StarterSetup.exe)（官方独立 PC 安装器，安装路径 `F:\Neowiz\Browndust2\BrownDust2_10000002`）。

## 每次游戏版本更新流程

完整跨仓库更新顺序与协作约定见 [AGENTS.md](./AGENTS.md)。约会互动配置已统一归档至 `Brown-Dust-2-Asset` 的 `audio/dating/`，本仓库不再单独保留 `mods/dating-interaction-configs/`。
