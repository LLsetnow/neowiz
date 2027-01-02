# Neowiz 工作区：Brown Dust 2 更新、验收与发布流程

本文件是每次游戏更新的执行顺序与验收标准。`F:\Neowiz` 是工作区根目录，远端为 `LLsetnow/neowiz`。`Brown-Dust-2-Asset`、`BrownDustPlugin`、`BD2ModManager`、`BD2ModPreview`、`modder` 以及独立的格鲁铃播放器 `BD2GluRing`（位于 `F:\neoize\BD2GluRing`，远端 `LLsetnow/BD2GluRing`）均为独立项目，游戏安装、资源缓存、临时 worktree 和构建产物不是本仓库内容。按各仓库边界分别提交，禁止将子仓库、游戏文件、缓存、日志中的敏感信息或签名密钥提交到此根仓库。

**硬性规则：自动化更新游戏走 ModManager 仓库内的更新脚本／命令行入口，不使用 ModManager 的图形界面代替自动化；Release 必须在本地打包，不用 GitHub Actions 打包。未验收、未发布、未安装是不同状态。**

## 1. 确认官方更新目标和旧版基线

- 核对官方目标版本、渠道、客户端安装目录和本机实际版本；区分「官方已发」「本机已下载」「本机已安装」。默认独立 PC 渠道 `10000002`，常用目录 `F:\Neowiz\Browndust2\BrownDust2_10000002`；Google Play Games 渠道 `10000001`，不得混用。
- 更新前记录旧游戏版本、资源标记、活动 catalog 版本/哈希和关键文件校验值，备份旧版 `Assembly-CSharp.dll`、已安装插件 DLL、版本文件及需要保留的配置。记录各相关仓库起点、未提交改动和上一可用发布包。若游戏已经更新，找已存在的旧备份；找不到就记录缺失，不以当前文件冒充旧版。
- **通过条件**：目标渠道与路径明确，旧版证据已保存或缺失已如实登记。

## 2. 通过更新 CLI 更新客户端

- 关闭游戏、启动器及其他更新进程。原 `BD2UpdateCLI` 已并入 `F:\Neowiz\BD2ModManager`；从该仓库核实当前脚本及非图形执行入口，再检查、准备并应用对应渠道的官方补丁。不要把旧独立目录或 ModManager 图形界面当作自动化入口，也不要并行运行两个更新器。只读校验不安装文件。
- 应用后重新读取目标安装目录的版本、资源标记及可用的 catalog/关键文件校验值。退出码为零、缓存有下载或启动器显示新版本，单独都不足以证明游戏已更新。发现版本、渠道或文件不一致就停止下游工作。
- **通过条件**：目标安装目录中实际生效的版本与目标一致，留下更新和核验记录。

## 3. 刷新当前资源目录，补齐共享资源和日语、韩语

- 确认当前安装所用的活动 Addressables catalog，固定本轮版本与哈希。通过 CLI 资源功能刷新/预载共享资源及 **日语、韩语** 两套配音；若需分两次预载，两次都要执行并记录。共享缓存通常在 `F:\Gamfs_BrownDust II`，以实际配置为准。
- 按目标 catalog 核对共享、JA、KO 的所需依赖、文件存在性及可用校验值；记录缺项和来源。不要拿旧缓存补作新版，也不要把日语算作韩语。若必须另行刷新活动目录而 CLI 不能完成，明确记录阻塞或实际采取的官方刷新步骤；未核实活动目录不得继续。
- **通过条件**：确认有效新 catalog，目标依赖逐类核验；缺失项不得记为通过。

## 4. 对比新旧目录，在暂存区整理资源

- 按官方 ID 对比新旧，区分真新增、复刻、特殊皮肤、预载未开放和已有资源修订。列出服装、特殊皮肤、新约会对象及涉及的资源，保留版本、来源、哈希和差异证据。
- 在独立暂存区处理可合法读取、具备发布许可的资源，不直接覆盖本地原目录。核对头像/缩略图、立绘、完整 Spine 骨骼及图集页面、技能动画和视觉时间轴、动态背景、音效和日/韩语音。立绘普通台词按对应角色和精确事件核对；技能音频与实际时间轴匹配。
- **背景以游戏原版映射为准**。从本轮可读取的官方设计数据/已验证导出取得服装 ID、立绘与背景的对应关系；如使用 `CostumeDesignTable` 与 `CostumeDesignConceptInfoTable`，按官方 ID 对照并核验目标 PNG。立绘、画廊和技能是三套用途，不能拿文件名猜映射、不能拿画廊背景冒充立绘背景；无可验证来源则标阻塞，不绕过访问保护。
- 有新增约会场景时，逐互动点整理 prefab/场景配置、骨骼、图集/贴图、动作、互动组和音频；不因场景能打开就省略互动资产。需要的内容缺失时，记录对象 ID、语言/互动点和缺项。
- **GluLink（格鲁铃）必检项**：每次游戏更新都必须主动核对 `common_v1` 中的 `GlulinkProfileTable` / `GlulinkNodeTable` / `GlulinkMessageTable` / `GlulinkSelectTable` 及新旧 Addressables 清单（`glulink`、`videocall`、`local_video`、`pack21000` 及新增同系列剧情包），与现有 `glulink/index.json` 对比是否出现新增角色或已有角色修订；本轮无变更时也必须明确记录「GluLink：已检查，本轮无变更」。有新增或修订时，按 [GluLink 解包指南](./Brown-Dust-2-Asset/docs/glulink-unpack.md) 与下方「GluLink 分支叙事与视频通话资源规范」处理：以 `CostumeDesignTable.IllustName` 权威映射视频通话与 VN 演出 Spine 4.2 骨骼（严禁凭编号猜测），提取普通日/韩语音并转码为 Ogg Vorbis（`-q:a 4`，不提取 `_r18` 语音库），再用 `Brown-Dust-2-Asset/scripts/stage-glulink-profile.py` 在独立暂存区归档并与既有索引增量合并。

## 5. 生成应用实际消费的索引

- 按仓库现有结构更新 `characters.json`、`index.json`（适用时）、`modmanager.json`、`modpreview.json`，保证服装名称、类别、ID、约会关联及游戏/资源目录版本正确。
- 核对 `illustrationBackgrounds` 中官方立绘背景绑定与实际 PNG。立绘语音登记到 `audio/char/index.json`；技能音频登记到 `audio/cutscene/index.json`，校对场景修订、图集页、动画名、时间轴与 `visualSignature`；约会资源核对 `audio/dating/index.json`、场景配置、互动点与可播放文件；GluLink 资源同步 `glulink/index.json`、`glulink/profiles/<profileId>/*`、`audio/glulink/index.json` 与 `modpreview.json` 的 `glulink` 入口。不同语言分别验证，缺项显式记录。
- 用资源仓库现有工具重建 `catalog-manifest.json`（如 `node scripts/update-catalog-manifest.mjs`），并运行 `node scripts/verify-glulink-assets.mjs` 核验所有 GluLink 角色索引、文件存在性、OGG 文件头、零本机路径残留以及旧版 `BD2ModManager` 的 `catalog-manifest.json` 路径白名单兼容性（仅允许根级主表及 `audio/`、`backgrounds/` 前缀，`glulink/` 走 `modpreview.json` 按需发现）。用各消费端解析逻辑检查暂存目录：索引能解析、路径真实存在、内容与该 ID、场景和版本相符。
- **通过条件**：文件、用途、版本和引用一致。静态通过不是实际播放通过。

## 6. 从暂存目录做 ModManager / ModPreview / BD2GluRing 验收

使用测试配置指向暂存资源，完全退出并重开应用，确认实际资源路径、版本和构建，不使用本机旧缓存冒充新版。ModManager 逐条核对新增服装的 ID、角色、名称、类别、缩略图及预览入口。这里不使用它更新游戏。

| 消费端与对象 | 必验内容 |
| --- | --- |
| ModPreview · 立绘 | 显示、骨骼/图集、原版对应背景、普通台词；日语和韩语分别播放。 |
| ModPreview · 技能 | 从头播放视觉时间轴，动画、各层背景、音效、双语音轨与相应动作对齐。 |
| ModPreview · 约会互动 | 核对每个互动所需资产、骨骼、音频和配置；逐项触发互动点，确认对应动作、声音和状态切换实际生效。只打开页面不算通过。 |
| BD2GluRing · 格鲁铃（GluLink） | 将 `BD2_ASSET_ROOT` 指向候选/暂存素材库，运行 `pnpm test`（确认真实素材库用例已执行未跳过）与 `pnpm build`；启动本地预览实机核验：节点路线与内联分支选项、五种语言文本、VN 角色 Spine 与时间轴/动画曲线/特效层、全部视频通话 Spine 4.2、日/韩普通语音 OGG、PC 横屏与手机竖屏布局；存在多角色时须执行**新旧角色反复切换与刷新浏览器回归**，确认 `gluring.progress.<profileId>` 已读、选择与进度互不覆盖。 |

逐项区分「文件缺失」「索引未绑定」「应用读错版本」「加载但不能播放」。没有涉及的对象标「不适用」，没有实际执行的标「未测」。必验项失败即阻止对应发布，除非明确获准发布部分内容并记录范围。

## 7. 检查三个插件兼容性，并补齐 ModManager 内置数据

- **BrownDustX**：锁定目标客户端和插件版本，优先使用可信维护者的兼容版本；核对受影响类型及成员引用、版本字段、插件加载日志和已启用功能。用隔离测试验证普通立绘、特殊立绘、约会场景等实际结果。编译成功、日志无错误、事件已注册与功能通过分别记录；不迁移绕过保护或操纵在线规则的功能。
- **BD2PreviewInteractions**：每次都验新版兼容性，并独立对比新旧约会对象。新增对象按官方场景 ID、服装 ID、头像补进 ModManager；验证能查到、配置能保存、旧设置不丢。如项目支持旧素材回退，验证 `_v3 → _v2 → 基础版`。ModPreview 的素材播放仍按第 6 步，不等于插件兼容验证。
- **BD2CostumeSkins**：即使近几次没有兼容性问题，也要在目标新版回归。按官方「基础服装 ID → 特殊皮肤 ID」整理新增映射，补进 ModManager 的 `src-tauri/data/costume-skins-default.json` 等实际消费处，确认 ID 保留前导零、对应同一角色、无重复或循环；已有开关与有效选择不被覆盖，新映射不擅自选中新皮肤。
- 按实际需要同步 ModManager 的 `src-tauri/data/characters.json`、`modmanager.json` 和其他内置数据。分别记录插件兼容性、新约会对象/新皮肤的发现和收录情况。兼容未受影响且无需改二进制，不为凑版本而重发插件。

## 8. 分仓开 PR、核验最终提交并合并

- 从各自正确远端的最新 `main/master` 建干净分支/worktree；保留用户未提交工作。素材与索引进资源仓库，Manager 内置数据进 Manager，只有 Preview 或插件的实现/内置内容变化才另开对应 PR。遵循各仓库现有测试和分支规则。
- PR 列出游戏版本、资源目录版本、对象 ID、依赖及验收结果，明确未测/缺项。消费端依赖资源新版本时，先合并资源 PR，再用最终合并的资源版本跑消费端检查。检查实际将被合并的提交、清单和哈希、自动测试及应用验收证据，不夹带无关改动。
- 合并后核对远端目标分支的实际提交。再将各仓库 **本地原目录** 同步到正确远端的最新 `main/master`，优先仅快进，核对本地 HEAD 和远端提交一致。保留不重叠的已有改动；如文件冲突、分叉或远端归属不清，则停下处理，禁止用强制重置或覆盖清理。临时 worktree 在第 10 步清理。

## 9. 本地打包并发布对应 Release

**不新建、修改或触发 GitHub Actions 来打包。** Release 从包含正确版本号的最终合并提交，在干净工作区本地构建并签名；Windows 产物在 4070 Windows 打包，发布 macOS 产物时在 Mac 单独构建与验收。PR 检查不是 Release 打包。GitHub 只托管已经本地验过的成品、标签和发布说明。

| 哪些内容变了 | 仓库和发版规则 |
| --- | --- |
| 素材、背景、音频、约会配置或资源索引 | `Brown-Dust-2-Asset`：更新主分支的素材、目录版本和 SHA-256 清单。应用若直接消费主分支清单，不另发安装包，也不为资产更新强发其他仓库 Release。 |
| Manager 内置约会对象、默认皮肤映射、内置配置/插件入口或程序逻辑 | `BD2ModManager`：发新版 Manager。按既有发行规格上传 Windows x64 便携版、NSIS EXE、MSI、所需 `.sig`、更新包和 `latest.json`。即使只改内置数据也需要发 Manager 新版。 |
| Preview 的解析、渲染、播放或随程序内置的数据与配置 | `BD2ModPreview`：只发受影响且实际本地打包、验证的平台包，带该平台约定的签名及更新元数据。外部资源变化且已发布版本能正确加载，不发 Preview。 |
| 格鲁铃独立播放器代码、角色兼容映射或测试 | `BD2GluRing`（`F:\neoize\BD2GluRing`）：仅在播放器源码/兼容逻辑变化时另开 PR 合并到 `main` 并同步本地目录、重启本地预览服务；若只新增或修订素材库中的 `glulink/` 数据且现有播放器通过 `glulink/index.json` 正常加载并通过联动回归，不为凑版本强开 `BD2GluRing` 代码 PR 或发版。 |
| BrownDustX 代码、适配或随包内容 | `BrownDustPlugin`：单独发布 BrownDustX ZIP、版本、兼容说明和现行要求的签名/校验文件；按仓库惯例用 `v<版本>`，作为该仓库 Latest Release。 |
| 约会插件自身代码、兼容性或随包配置 | `BrownDustPlugin`：单独发 `dating-v<版本>`，上传约会插件 ZIP 和对应签名，保持非 Latest。若只改 Manager 的约会对象目录，不发插件。 |
| 皮肤插件自身代码、兼容性或随包配置 | `BrownDustPlugin`：单独发 `skins-v<版本>`，上传皮肤插件 ZIP 和对应签名，保持非 Latest。若只改 Manager 的映射且原插件能处理，不发插件。 |
| ModManager 仓库内的更新器或脚本 | 在 `BD2ModManager` 维护。如果变更随 Manager 分发，发新版 Manager；如果只改内部自动化脚本且不进发行包，不因此发新的应用 Release。只使用脚本执行当次更新，不重发。 |

- 先验后传：核对标签、二进制版本和更新清单；验解包/干净安装、从上一公开版升级、配置保留、哈希及签名。插件按各自文档同步版本文件及适用的 `plugin-versions.json`，使用仓库既有本地打包脚本和受授权签名方式。Manager 验 `latest.json` 的平台链接、下载包及签名能配套使用。不得上传签名私钥。
- 上传已验成品后，从正式 Release 再下载；核对附件、哈希、签名、更新清单与实际入口。保留上一可用包和资源清单用于回退；出错不悄悄覆盖已发布的同版本包，修复后升版、重新本地打包和复验。

## 10. 原目录和正式包复验、清理、结案

1. 从**已同步的本地原目录**和用户实际会拿到的**正式发布包**复验，不再读暂存目录。完全退出重开 Manager/Preview（以及正在运行的 `BD2GluRing` 本地预览服务），确认实际资源库、版本及已安装二进制；源码同步不等于应用或插件已安装。项目无需发版时，用仍受支持的上一正式版验证新资源。
2. 从上一公开版实际走一次自动更新入口（若提供），验证取得正确新包、用户设置保留、资源及插件版本正确。复查 Manager 的新约会对象和皮肤映射、Preview 的立绘/技能/约会互动、以及 `BD2GluRing` 的格鲁铃角色切换/进度隔离/双语语音与视频通话，并抽查旧对象。失败先分清是读错旧目录、更新失败，还是发布包或正式索引缺项。修复并重测，不能用私下补本机文件替代发布修复。
3. 原目录确认同步之后，只清理**本次创建、干净、成果已进入远端目标分支、且无人使用**的临时 worktree 和对应已合并的本地分支。先确认路径、工作区状态与合并证据；含未提交改动、未合并成果或他人正在使用的保留。不强制清理，不误删原目录。
4. 归档更新日志：游戏渠道/版本、catalog 与资源版本、各仓库提交/PR、应用与插件版本及 Release、原目录同步和 worktree 清理结果；按对象、场景和语言记验收证据、缺项及回退点。区分「已合并」「已发布」「已安装」和「通过／失败／未测／不适用／无需发版」。保留新基线供下轮比较；一次性任务结束后停止对应定时检查。未通过项保留未完成，获准部分发布则注明范围。

## BD2ModPreview 网页版（`online`）更新和部署

1. 网页版和桌面 `main` 独立维护，线上地址为 [BD2ModPreview 网页版](https://bd2modpreview.akai.ink/)。先核对资源仓库当前发布版本、主分支和网页实际使用的 CDN。网页优先读取 CDN 的 `characters.json`、`modpreview.json` 与约会配置；CDN 不可用时，角色列表读取本站的 `public/data/characters.json`。只更新资源时，不把桌面 `main` 整支合到 `online`。
2. 角色目录变更后，把经验证的资产仓库 `characters.json` 原样同步到 `online` 的 `public/data/characters.json`。核对文件哈希、版本、首次读取及 CDN 不可用时的备用行为；逐项检查新增服装 ID、`dating` 与 `dating_id` 的对应关系。需要修网页功能时只移植必要改动，保留网页特有的浏览器适配、`CNAME` 和发布设置。
3. 从当前 `online` 开独立分支，先在本地运行 `pnpm install --frozen-lockfile` 和网页生产构建 `pnpm build`（`VITE_BASE_PATH=/`），核对 `dist/data/characters.json` 等于候选源文件。经 PR 合并到 `online` 后，核对既有 GitHub Pages 工作流是否部署了该合并提交。Pages 仅发布静态网页，不打桌面或插件 Release；不要更改桌面本地打包规则。
4. 在正式域名重新拉取页面及 `/data/characters.json`，核对内容哈希、目录版本和新增对象。分别验立绘背景及点按语音、技能演出及音效、约会互动骨骼/配置和逐互动点回放；静态文件可下载不等于播放通过。如出现 GitHub 源和 CDN 同版本内容不同，先核对哈希和缓存，再检查资源分发；不要在网页代码里另硬编码一份原版映射。归档网页部署提交、线上版本和仍未验证的项；网页单独更新不发桌面 Release。

## GluLink 分支叙事与视频通话资源规范

GluLink 是独立于普通立绘/技能/约会的分支叙事与视频通话玩法域。每次游戏更新如新增或修订 `GlulinkProfileTable` / `GlulinkNodeTable` / `GlulinkMessageTable` / `GlulinkSelectTable`、对应剧情包（如 `pack21000`）VN Prefab 或视频通话资源，均按以下目录边界归档到 `Brown-Dust-2-Asset`：

| 资源类型 | 仓库归档路径 | 规则与验收要点 |
| --- | --- | --- |
| GluLink 总索引与 Profile 结构化数据 | `glulink/index.json`、`glulink/profiles/<profileId>/{route.json,timeline-visual.json,animation-curves.json,audio.json,catalog.json}` | 记录 `gameVersion`、`catalogVersion`、节点/消息/分支表、VN 布局与视觉时间轴、动画曲线与资产映射；所有资产路径必须使用仓库内相对正斜杠路径，严禁写入本机绝对路径、临时解包脚本或日志。 |
| 多语言文本 | `glulink/profiles/<profileId>/text/{ko-KR,zh-CN,zh-TW,en-US,ja-JP}.json` | 按语言拆分为独立 JSON，包含 `story`、`quest`、`names`，避免消费端单次拉取数 MB 的全语言合并包。 |
| 视频通话 Spine 4.2 骨骼 | `spine-4.2/videocall/<stem>/` | 存放 `videocall_char*`、`videocall_npc*` 完整 `.skel`/`.atlas`/图集 PNG，不混入普通立绘 `spine-4.2/char/` 或 `spine-4.2/illust/`。 |
| 普通日/韩语音 | `audio/glulink/{ja-JP,ko-KR}/<profileId>/<clip>.ogg` 与 `audio/glulink/index.json` | 仅提取普通语音库（如 `local_video*.bytes`），**不提取 `_r18` 语音库**；统一压缩为 Ogg Vorbis（`-q:a 4`，保留 24kHz 单声道），严禁直接提交未压缩 WAV；日语与韩语分别核验条目数、时长和可解码性。 |
| GluLink 专属 UI 与 VN 特效层 | `ui/glulink/` | 存放 `glulink_*.png` UI 贴图及 `vn-*.png`（遮罩/叠加/眨眼层等）特效图。 |
| 复用既有公共视觉与骨骼目录 | `ui/novel_background/`、`ui/spec_illust/`、`ui/illust/illust_face/`、`ui/illust/illust_npc/`、`spine-4.2/char/`、`spine-4.2/npc/` | 与仓库 `HEAD` 逐字节去重：已有相同文件直接引用既有路径；仅补齐缺失文件或确属官方新版升级的骨骼（如带新增 VN 表情动画的 `char003303`）。预载未实装服装（如 `003383`）可放骨骼供 GluLink 引用，但仍不写入 `characters.json`。 |

- **每次版本更新固定检查与可复现执行顺序**（详细表字段、命令与 2.42.10 Profile 1 基线见 [GluLink 解包指南](./Brown-Dust-2-Asset/docs/glulink-unpack.md)）：
  1. **必检与差异比对**：只读解析当前 `common_v1` 的 `GlulinkProfileTable` / `GlulinkNodeTable` / `GlulinkMessageTable` / `GlulinkSelectTable` 并对照现有 `glulink/index.json` 与 `route.json`；按关键字 `glulink`、`videocall`、`local_video`、`pack21000`（及新增剧情包）比对新旧 Addressables manifest 哈希与缓存完整性。无变更须显式记「已检查，本轮无变更」。
  2. **剧情、骨骼与动画提取**：解析对应剧情包（如 `pack21000`）的对话表与五语 `StoryTextTable`/`QuestTextTable`；**以 `CostumeDesignTable.IllustName` 权威映射视频通话与 VN Spine 4.2 骨骼**（严禁凭编号猜测，防止出现如 `3393001`/`3393002` 编号交叉错配），校验全部请求动作 0 缺失；校验 bundle MD5 后从 `PlayableDirector` / `AnimationClip` 解码视觉时间轴、动画曲线与 `Screen`/`eye` 特效层级。
  3. **双语普通语音转码**：提取日语与韩语普通语音库（`local_video*.bytes`，**严禁提取 `_r18`**），经 `vgmstream-cli` 与 `ffmpeg -c:a libvorbis -q:a 4` 转码为 OGG，并双向核对日/韩条目集合与时长。
  4. **暂存归档与静态校验**：运行 `python Brown-Dust-2-Asset/scripts/stage-glulink-profile.py ...` 增量合并多角色索引、与 `HEAD` 去重并审计零本机路径残留；复制到目标分支后运行 `node scripts/update-catalog-manifest.mjs` 与 `node scripts/verify-glulink-assets.mjs`。
  5. **`BD2GluRing` 联动验收与多角色回归**：在 `F:\neoize\BD2GluRing` 配置 `BD2_ASSET_ROOT` 指向候选/已同步素材库，运行 `pnpm test`（确认真实素材库用例未跳过）和 `pnpm build`，重启本地预览实机核对五语文本、双语语音、VN 动画曲线、视频通话、横竖屏布局及多角色切换刷新后的 `gluring.progress.<profileId>` 进度隔离。
- **索引与兼容约束**：在 `modpreview.json` 登记 `glulink: { index, audioIndex }`，并将 `audio/glulink/index.json` 纳入 `scripts/update-catalog-manifest.mjs` 与 `catalog-manifest.json`。因既有 `BD2ModManager` 的 `catalog-manifest.json` 路径白名单仅放行根级主表及 `audio/`、`backgrounds/` 前缀，在旧版兼容期内**不得**将 `glulink/*` 直接写入 `catalog-manifest.json`，而由应用按 `modpreview.json` 按需加载。
- **合规与边界**：不得绕过游戏解锁、付费或分级保护，不修改高阶游戏解锁状态，不提交敏感凭证或临时解包产物。

## 操作细节索引（按步骤查阅）

以下相对链接以 `F:\Neowiz` 工作区的 `AGENTS.md` 为起点。它们分属独立仓库，不要求纳入根仓库。子项目文档有历史实现或旧版本记录时，用于理解所在模块；**自动化只走 CLI、只在本地打包、验收和发布顺序以本文件为准**。

| 对应步骤                             | 详细文档                                                                                        | 查什么                                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 第 1、7、9 步：插件备份、游戏版本适配、本地验收与发布    | [BrownDustX 维护与发布指南](./BrownDustPlugin/plugins/BrownDustX/docs/game-update-guide.md)        | 旧版基线、版本和引用审核、实测、压缩包检查与回退。                                                                                |
| 第 3–4 步：资源差异、来源与发布前检查            | [资源刷新指南](./Brown-Dust-2-Asset/docs/game-update-asset-refresh-guide.md)                      | 来源、资源分类、落盘位置、约会资源及更新验收。                                                                                  |
| 第 4–5 步：立绘、Spine、技能及音轨           | [角色资源与技能音频指南](./Brown-Dust-2-Asset/docs/character-illustration-skill-audio-unpack.md)       | 素材结构、时间轴及音频核验；再对照 [技能音频清单格式](./Brown-Dust-2-Asset/audio/cutscene/README.md)。                             |
| 第 4–6 步：约会场景和逐互动点验收              | [约会 Prefab 与交互点说明](./Brown-Dust-2-Asset/docs/dating-prefab-unpack.md)                       | 以 Group / Point 字段、Spine 与音频校验为准，核对动作、区域、骨骼和声音引用。                                                        |
| 第 4–6、10 步：格鲁铃必检、解包与联动回归          | [GluLink 解包指南](./Brown-Dust-2-Asset/docs/glulink-unpack.md)                                 | 新旧角色差分、表与动画曲线提取、权威骨骼映射、双语 OGG 转码、`stage-glulink-profile.py` 与 `verify-glulink-assets.mjs`。            |
| 第 6、8、10 步：独立格鲁铃播放器维护与回归          | [BD2GluRing 协作与回归规则](https://github.com/LLsetnow/BD2GluRing/blob/main/AGENTS.md)              | 独立仓库 `F:\neoize\BD2GluRing` 的边界、`pnpm test`/`pnpm build`、多角色切换与 `gluring.progress.<profileId>` 进度隔离；另见 [新增角色指南](https://github.com/LLsetnow/BD2GluRing/blob/main/docs/profiles.md)。 |
| 第 5 步：消费者索引、清单与校验                | [运行时资产目录](./Brown-Dust-2-Asset/docs/runtime-catalogs.md)                                    | 确认 Manager、Preview、BD2GluRing 分别读哪些清单，及其版本、哈希和约会/GluLink 配置字段。                                                |
| 第 4–6 步：立绘的原版背景                  | [ModPreview 立绘背景映射](./BD2ModPreview/docs/illustration-backgrounds.md)                       | 参考「数据来源」「行为」中的官方字段、映射关系和显示规则，只使用已授权读取或已验证导出的数据。                                                          |
| 第 6 步：立绘点按与语音                    | [ModPreview 立绘互动](./BD2ModPreview/docs/standing-interactions.md)                            | 核对点按触发、音频身份、切换语言和停止播放的行为。                                                                                |
| 第 6 步：技能实际播放                     | [ModPreview 技能音频](./BD2ModPreview/docs/skill-cutscene-audio.md)                             | 参考 Asset layout、Playback、Verification，检查时间轴加载、音频和视觉版本对应。                                                 |
| 第 6、10 步：应用使用与本机复验               | [Manager 使用、配置和素材库](./BD2ModManager/README.md)                                              | 定位皮肤/约会设置与资源库；另见 [Preview 使用、播放版本与本地素材库](./BD2ModPreview/README.md)。                                     |
| 第 7–9 步：Manager 新增约会对象、皮肤映射和发版   | [ModManager 维护指南](./BD2ModManager/docs/game-update-modmanager-guide.md)                     | 按约会互动、皮肤映射、是否发版及上线验收等章节执行；不把 Manager 当自动游戏更新器。                                                           |
| 第 7 步：约会插件兼容与回归                  | [BD2PreviewInteractions README](./BrownDustPlugin/plugins/BD2PreviewInteractions/README.md) | 本地更新、配置、验收、异常定位与构建检查，含旧场景 V3 动画缺失案例。                                                                     |
| 第 7 步：皮肤映射插件兼容与回归                | [BD2CostumeSkins README](./BrownDustPlugin/plugins/BD2CostumeSkins/README.md)               | 固定映射、设置文件、资源接入和构建验证。                                                                                     |
| 第 8–10 步：Manager 分支、worktree 与发布 | [ModManager 协作与发布规则](./BD2ModManager/AGENTS.md)                                             | 对齐远端、PR 规则、应用内更新公告与 Tauri 自动更新附件。                                                                        |
| 第 9 步：插件本地构建、签名与标签               | [BrownDustPlugin 本地构建与发布](./BrownDustPlugin/README.md)                                      | 插件发布标签、打包和签名入口；BrownDustX 安装和本地打包另见 [BrownDustX README](./BrownDustPlugin/plugins/BrownDustX/README.md)。 |
| 第 9 步：Preview 本地打包（如需发版）         | [ModPreview README](./BD2ModPreview/README.md)                                              | 参考「macOS 版」「开发」，分别核对本地 DMG、Windows Tauri 构建，再按本总流程核验正式包。                                                 |
| 仅 Modder 自身有改动时                  | [Modder 开发和构建](./modder/ModStudio-electron/README.md)                                       | 启动、导出和本地 Windows/macOS 构建；例行游戏更新不自动发 Modder。                                                             |

### 尚未找到可引用的细则

- **第 2–3 步的非图形入口**：已核实 ModManager 中的 [客户端更新实现](./BD2ModManager/src-tauri/src/updater/game_client.rs)、[资源预载实现](./BD2ModManager/src-tauri/src/updater/game_resources.rs) 和 [Tauri 调用层](./BD2ModManager/src-tauri/src/updater/commands.rs)。这些源码说明实现位置，不等于可直接调用的 CLI 手册。本机当前检出的源码尚未核实独立可执行的脚本文件名与参数；自动化执行前须核对同版本的非图形入口，不猜参数，也不退回 GUI。
- **第 10 步的跨仓同步与结案**：子项目有发布、自动更新和 worktree 规则，但未找到覆盖所有仓库原目录同步、正式包三类复验和统一归档的单一文档。按本文件第 8–10 步执行。
