# neowiz

Brown Dust 2（棕色尘埃 2）相关工具、资源仓库、游戏更新器与版本维护流程的统一入口。

## 仓库索引

| 仓库 | 用途 | 版本更新文档 |
| --- | --- | --- |
| [BD2ModManager](https://github.com/LLsetnow/BD2ModManager) | Mod 管理、预览、同步、皮肤映射与约会互动管理工具。 | [维护指南](https://github.com/LLsetnow/BD2ModManager/blob/main/docs/game-update-modmanager-guide.md) |
| [BrownDustX](https://github.com/LLsetnow/BrownDustX) | Brown Dust 2 PC 客户端 BepInEx 模组加载插件分发与版本适配。 | [维护指南](https://github.com/LLsetnow/BrownDustX/blob/main/docs/game-update-guide.md) |
| [Brown-Dust-2-Asset](https://github.com/LLsetnow/Brown-Dust-2-Asset/tree/master) | Brown Dust 2 美术素材、技能演出时间轴与约会音频（约会场景与音频位于 `audio/dating`）。 | [刷新指南](https://github.com/LLsetnow/Brown-Dust-2-Asset/blob/master/docs/game-update-asset-refresh-guide.md) |
| [BD2ModPreview](https://github.com/LLsetnow/BD2ModPreview) | Spine 动画与 Mod 预览工具。 | — |
| [BD2Modder](https://github.com/LLsetnow/BD2Modder) | Windows 上的 Spine Mod 图集编辑器，支持贴图替换与 Mod 导出。 | — |

各项目的安装方法、使用说明和许可条款，请查看对应仓库。`Brown-Dust-2-Asset` 条目指向本账号维护的 fork；其上游由 [bruhnn](https://github.com/bruhnn) 独立维护。

## 游戏下载器 / 更新器

- [BD2StarterSetup.exe](./BD2StarterSetup.exe)：官方独立 PC 客户端下载器 / 更新器，用于将游戏安装或更新至 `F:\Neowiz\Browndust2\BrownDust2_10000002`。

## 每次游戏版本更新流程

完整跨仓库更新顺序与协作约定见 [AGENTS.md](./AGENTS.md)。约会互动配置已统一归档至 `Brown-Dust-2-Asset` 的 `audio/dating/`，本仓库不再单独保留 `mods/dating-interaction-configs/`。
