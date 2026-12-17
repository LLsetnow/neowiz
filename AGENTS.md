# Neowiz 工作区协作与版本更新总指南

本仓库对应本地工作区根目录 `F:\Neowiz`（远程：`https://github.com/LLsetnow/neowiz`），作为 Brown Dust 2（棕色尘埃 2）各独立子仓库与游戏版本更新流程的总入口。

## 目录与仓库边界

- 本仓库采用白名单 `.gitignore`，**只跟踪**根目录的 `.gitignore`、`.gitattributes`、`README.md`、`AGENTS.md` 与官方游戏下载器 `BD2StarterSetup.exe`。
- `Browndust2/`、`mods/`、`releases/` 以及各子仓库（`BrownDustPlugin/`、`Brown-Dust-2-Asset/`、`BD2ModManager/`、`BD2ModPreview/`、`modder/`）均为独立目录或独立 Git 仓库，切勿纳入本仓库跟踪。

## 每次游戏版本更新的标准流程

每次 BrownDust2 发布新版本后，按以下依赖顺序依次完成更新，每一步以对应子仓库的维护文档为准：

### 0. 更新独立 PC 游戏客户端与游戏资源

- **首选方式（通过 `BD2ModManager` 内置更新器）**：
  1. 确保 BrownDust II 游戏进程与官方启动器均已关闭。
  2. 打开 `BD2ModManager`，进入 **「设置 → 更新」→「游戏客户端与资源更新」**（默认独立 PC 渠道 `10000002`，Google Play 版可切换 `10000001`）。
  3. **更新客户端本体**：点击「检查更新」，发现新官方补丁后点击「更新客户端」。管理器会自动下载并校验官方完整包，将变更/移除的原文件备份到 `F:\Neowiz\Browndust2\.bd2-backups\<渠道编号>\`，完成替换后同步启动器注册表版本。
  4. **刷新目录并预下载游戏内资源**：客户端升级完成后，先启动一次游戏进入下载确认页，让游戏刷新本地 `com.unity.addressables` 资源目录与缓存标记，再关闭游戏；随后回到 `BD2ModManager` 的 **「设置 → 更新」**，将 **「配音语言」设为「全部配音（日语 + 韩语）」**，点击「检查更新」→「补齐资源」，将缺失的共享资源及日/韩双语配音 Unity 资源包多线程断点续传并 MD5 校验至共享缓存 `F:\Gamfs_BrownDust II`（独立 `GameData` 与后续热更新在下次进入游戏主页时由游戏自动补齐）。
- **备用方式（官方下载器）**：如遇首次全新安装或注册表缺失，可运行官方安装器将客户端安装至 `F:\Neowiz\Browndust2\BrownDust2_10000002`。

### 1. 更新 `BrownDustPlugin`（统一维护全部 3 个游戏内插件）

- 本地文档：[BrownDustPlugin/README.md](./BrownDustPlugin/README.md)、[BrownDustPlugin/plugins/BrownDustX/docs/game-update-guide.md](./BrownDustPlugin/plugins/BrownDustX/docs/game-update-guide.md)
- 云端文档：https://github.com/LLsetnow/BrownDustPlugin/blob/main/README.md
- 包含的 3 个插件：
  - `plugins/BrownDustX`：BepInEx 模组加载插件（标签 `v<版本>`，标记为仓库 Latest Release）。
  - `plugins/BD2PreviewInteractions`：约会互动插件（标签 `dating-v<版本>`，`--latest=false`）。
  - `plugins/BD2CostumeSkins`：服装皮肤映射插件（标签 `skins-v<版本>`，`--latest=false`，内置 `costume-skins-default.json`）。
- 核心事项：
  1. **BrownDustX**：确认新游戏版本与 `Assembly-CSharp.dll` 混淆符号是否变化；优先同步社区新版，或在社区未发版时使用 `plugins/BrownDustX/tools/Port.cs` 迁移。同步更新 DLL 的 Windows PE `FileVersion`、`AssemblyVersion` 与 `version.txt`，实测 `BepInEx/LogOutput.log` 无报错后运行 `plugins/BrownDustX/scripts/package.ps1` 打包并发布 `v<版本>` Release。
  2. **BD2PreviewInteractions / BD2CostumeSkins**：在目标客户端验证约会奖励钩子与皮肤映射兼容性，更新 `plugin-versions.json` 及对应插件版本号，使用 `scripts/package-plugin.ps1` 打包并用与 `plugin-signing.pub` 匹配的密钥签名（`.sig`）后上传至对应 Release。

### 2. 更新 `Brown-Dust-2-Asset`（美术素材、音频与目录清单）

- 本地文档：[Brown-Dust-2-Asset/docs/game-update-asset-refresh-guide.md](./Brown-Dust-2-Asset/docs/game-update-asset-refresh-guide.md)
- 云端文档：https://github.com/LLsetnow/Brown-Dust-2-Asset/blob/master/docs/game-update-asset-refresh-guide.md
- 配套专题文档：
  - 运行时目录清单：[Brown-Dust-2-Asset/docs/runtime-catalogs.md](./Brown-Dust-2-Asset/docs/runtime-catalogs.md)
  - 约会 Prefab 解包：[Brown-Dust-2-Asset/docs/dating-prefab-unpack.md](./Brown-Dust-2-Asset/docs/dating-prefab-unpack.md)
  - 约会表与原生入口插件：[Brown-Dust-2-Asset/docs/dating-native-entries-unpack-and-plugin.md](./Brown-Dust-2-Asset/docs/dating-native-entries-unpack-and-plugin.md)
  - 立绘与技能音频解包：[Brown-Dust-2-Asset/docs/character-illustration-skill-audio-unpack.md](./Brown-Dust-2-Asset/docs/character-illustration-skill-audio-unpack.md)
- 核心事项：
  1. 按当期 Addressables `catalog` 与设计表解包新增/变动角色立绘、头像、Spine、背景、约会场景 JSON 及音频。
  2. 导出 ModPreview 可读技能演出视觉时间轴、动态背景与带 `visualSignature` 的播放音频清单，并在 `modpreview.json` 登记修订号。
  3. 更新 `characters.json`（含 `dating` 与服装行 `dating_id`）、`modmanager.json`、`modpreview.json` 并运行 `scripts/update-catalog-manifest.mjs` 重建 `catalog-manifest.json` SHA-256 清单后发布。

### 3. 更新 `BD2ModManager`（皮肤映射、约会互动与内置插件）

- 本地文档：[BD2ModManager/docs/game-update-modmanager-guide.md](./BD2ModManager/docs/game-update-modmanager-guide.md)
- 云端文档：https://github.com/LLsetnow/BD2ModManager/blob/main/docs/game-update-modmanager-guide.md
- 协作与发版规则：[BD2ModManager/AGENTS.md](./BD2ModManager/AGENTS.md)
- 核心事项：
  1. 以 `Brown-Dust-2-Asset` 已确认的数据为输入，同步 `src-tauri/data/`（`characters.json`、`modmanager.json`），并按需更新 `costume-skins-default.json` 默认皮肤映射。
  2. 针对目标客户端 `F:\Neowiz\Browndust2\BrownDust2_10000002` 验证 `BD2PreviewInteractions`（特别检查 `SpineInteractionActionController` 原生约会奖励钩子混淆名）与 `BD2CostumeSkins` 兼容性，重建插件并运行 C# / Rust 回归测试。
  3. 需要发版时在独立 Git worktree 中开发、通过 PR 合并到 `main`（带 `[skip ci]`），**在本地构建**并签名 Windows x64 安装包（NSIS、MSI、`.sig`）、便携版与 `latest.json`，直接上传 GitHub Release 并校验 `releases/latest/download/latest.json` 可访问且签名有效。

## 验收清单

- [ ] 游戏客户端已通过 `BD2ModManager`（「设置 → 更新」）更新至目标版本，并已完成首次启动目录刷新与日/韩双语配音 Unity 资源预下载校验。
- [ ] `BrownDustPlugin` 中的 `BrownDustX`（以及按需更新的 `BD2PreviewInteractions`、`BD2CostumeSkins`）已在客户端实测加载并发布至 `LLsetnow/BrownDustPlugin` GitHub Release。
- [ ] `Brown-Dust-2-Asset` 已更新素材、目录 JSON 与 `catalog-manifest.json` 并推送。
- [ ] `BD2ModManager` 已同步皮肤映射、约会互动与插件钩子，完成本地构建与发布校验（如需要发版）。
