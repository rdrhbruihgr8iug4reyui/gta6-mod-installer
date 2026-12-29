# GTA6 模组安装助手 v1.6.1（Windows + Linux）

**当前最新版本：v1.6.1（Windows 版 v1.6.1 + Linux 版 v1.6.1-Linux）**

给玩家用的本地 GTA6 MOD 安装与管理工具：自动识别 GTA6 游戏目录和常见启动器，安装并校验 ViceHook 官方前置，导入并安装 MOD，按需卸载，删除启动器时保留存档。

## 当前版本与下载

| 平台 | 下载文件 | 版本 | 大小 | SHA-256 |
| --- | --- | --- | --- | --- |
| Windows 10/11 64 位 | `GTA6ModInstaller.exe` | v1.6.1 | 8.9 MB（9,307,136 字节） | `579bbc03d95f09dd2fde75f57486565281a78e2d97cc6ea1cf2d436d4090a4fb` |
| Linux x86_64 | `GTA6ModInstaller-linux-amd64.tar.gz` | v1.6.1-Linux | 3.2 MB（3,316,922 字节） | `e53e073ba30fa62ad6a8d4e10f7c80848446e2b1f58087847e0796f4f5a06bfe` |

- 发布页：<https://github.com/rdrhbruihgr8iug4reyui/gta6-mod-installer/releases/latest>
- Windows 版是桌面程序，下载 `GTA6ModInstaller.exe` 双击运行；Linux 版是单文件命令行程序，解压后启动，界面在本机浏览器中打开，详细用法见 [`README-Linux.md`](README-Linux.md)。
- 两个平台均在同一个 `v1.6.1` Release 中，功能对齐；当前仓库与 Release 只有 v1.6.1 这一个版本。

v1.6.1 更新（安装前冲突分级预检 + MOD 写入失败回滚）：

1. **安装前冲突预检（严重冲突直接拦截，轻微冲突提醒后可继续）**：
   - `appcore/conflicts.go:153` 新增 `AnalyzeInstallConflicts`：安装/只装 MOD 前，先把选中的 MOD 之间、以及 MOD 与目标 mods 目录已有文件逐一按目标路径和 SHA-256 比对。
   - **严重冲突**（`appcore/conflicts.go:36` `HasSevere` / `:39` `BlockingError`）：两个不同 MOD 要写同一个目标文件且内容哈希不同；或 MOD 会覆盖目标目录已有且内容不同、又不属于同一 MOD 更新流程的文件。此时返回明确清单并取消安装，**不下载、不写入任何文件**；Windows `main_windows.go:1495` 弹错误框并返回，Linux `webapi_linux.go:1667` 安装启动接口直接返回 `ok:false` 拦截，页面 `web_linux/index.html` 的 `prepareInstall` 也会先弹红字弹窗「发现严重冲突，已取消安装」。
   - **轻微冲突/提醒**（`appcore/conflicts.go:56` `LightText`）：`.ini` 保留旧配置不覆盖、重复文件内容相同会跳过、MOD 已全部存在、同一 MOD 更新自己的旧文件。不会阻止安装，只弹「安装前有提醒（可以继续）」，点「知道了，继续」才进入下一步；取消则返回修改勾选。
   - 后端兜底：`appcore/install.go:269`（只装 MOD）与 `:443`（安装主流程）在下载前再次调用冲突预检，即使绕过界面直接调用接口也会被严重冲突拦住。
2. **MOD 写入失败自动回滚**：
   - `appcore/install.go:859` 安装单个 MOD 前先建临时备份目录，把将要覆盖的旧文件逐个备份；`appcore/install.go:900` 记录每个写入文件的原状态。
   - 任一文件写入/读取失败时，自动删除本次新写入的文件并把已覆盖的旧文件恢复原样，返回「写入 xxx 失败（已回滚本次 MOD 写入，旧文件已恢复）」；全部成功后才清理临时备份目录（`:863`）。备份辅助函数 `appcore/install.go:943` `copyFileForBackup`。
   - 说明：此回滚只针对「MOD 写入阶段失败」；用户主动点「取消安装」仍是中止下载并清理 `.part`，不会回滚已成功写入 MOD 的文件。
3. 测试：`appcore/conflicts_test.go` 覆盖严重/轻微冲突、同 MOD 更新、写入失败回滚；Linux 页面已用无头浏览器实测严重冲突拦截、轻微提醒继续弹前置框，以及直接调用启动接口被拦截。

v1.6.0 更新（模型/角色资源包与单文件支持 + 额外插件在线可选）：

1. **支持模型 / 角色 / 捏脸资源包与单文件**：
   - `appcore/mod.go:666` 新增模型/贴图资源识别（`.ytd/.yft/.ydd/.ypt/.ybn/.ycd/.zdd/.zdr/.ztd/.zfx/.zft/.gtex/.dgtex/.xtx/.dds/.awc` + `.rpf` + `stream/` + `dlcmanifest.xml`）；`analyzeModPackage`（`:402`）不再把这些包判为“不支持”，而是归为「模型 / 角色资源包（ViceHook + vicerpf）」并标记 `RequiresVicerpf`。
   - `Mappings`（`:699`）把模型/角色/资源文件按 `loose/<MOD 名>/...` 写入 mods（不再散落到 mods 根目录），由 `vicerpf_mods.dll` 加载；包内若有作者要求的特定 DLC/RPF 路径，仍会提示以作者说明为准。
   - `IsSupportedSingleModFile`（`:673`）支持直接导入/拖入单个 `.asi`、`.js`、`.lua`、`.luau`、`.rpf`、模型资源文件（以及单文件 `.dll`）；`IsScannableSingleModFile`（`:686`）让「扫描下载目录」也能识别 `.asi` / 脚本 / `.rpf` / 模型资源单文件，不会把普通 `.dll`/`.txt` 当 MOD。Windows `main_windows.go:942` 导入框、Linux `webapi_linux.go:1186` `handleModImport` 与前端拖放/选择都已放开这些格式（`.7z/.rar` 仍提示先解压）。
2. **一键安装 / 只装前置弹窗先选组件，避免自动乱装冲突**：
   - 弹窗仍按核心 + 可选组件逐项勾选；核心加载器为 ViceHook（VH），所有额外插件默认不勾，只有你勾了才会从官方源下载。
   - 新增可选 `Kerosene 菜单`（每次从 GitHub `ACDevkit/Kerosene` 官方最新版实时下载，自动匹配 larp / victory-darner 版本，并用官方 SHA256SUMS 校验）；新增可选 `WorldSmith 修改器`（每次从 GitLab 官方最新版实时下载并校验包内容）。两者都不内置旧包（`appcore/extras.go:227` `DownloadExtras`、`:433` `installKeroseneToTarget`、`:531` `installWorldSmithToTarget`）。
   - **Kerosene 与 ViceMenu 互斥**：弹窗里勾一个自动取消另一个，后端也会在下载前拦截（`appcore/install.go:430`），避免两个游戏内菜单互相冲突。
   - Windows 弹窗 `ui_dialogs_windows.go:18`（`choosePrereqComponents`，高度调整为 690×700）、Linux 弹窗 `webapi_linux.go:1538`（`buildPrereqDialog`）/ `web_linux/index.html:1353`（`openPrereqModal` 自动互斥）。
   - 下载进度映射调整为 ViceHook 2–50%、loader 50–58%、额外插件 58–76%、目标文件安装 78–99%；取消仍会中止全部请求并清理 `.part` 临时文件。
3. **能力边界说明（不吹 99%）**：这一版补上了角色/模型资源包、单文件导入和 Kerosene / WorldSmith 在线可选，但 VISE、ScriptHook VI、Menyoo 等其它加载器/修改器尚未接入，不能保证“市面所有 MOD 都能一键装完不冲突”；遇到它们时工具不会假装支持，仍按包内识别结果和提示处理。

## 玩家怎么用（Windows 版 v1.6.1）

1. 双击 `GTA6ModInstaller.exe`。
2. 第 1 步（选择 GTA VI 游戏目录）：点「选择目录…」选游戏根目录（里面有 `game_scarlett_master.exe`；完整的大葱哥/Cyberleek Xbox 版也认），或点「自动查找」扫描全部固定磁盘（含 C 盘；只认完整 GTA6 游戏目录，跳过 AppData 启动器残留和只有 `mods` 的文件夹，最多向下 4 层）。也可以把游戏目录或 MOD 的 `.zip` 直接拖进窗口。选好后只在所选游戏目录里识别启动器并跳到下一步。
3. 第 2 步（确认启动器）：识别出来的启动器 / MOD 文件夹以卡片行列出，每行有勾选框和行尾「删除」按钮。
   - 工具会自动给缺 `mods` 的启动器创建目录。
   - 用哪个就勾哪个；这次不想动某个启动器，取消左边的勾即可，不会删任何文件。
   - 确实要连启动器一起删掉：点那一行右边的「删除」，弹窗里点「是」才会从硬盘删除（普通启动器删整个启动器文件夹；ReVIctory 在游戏根目录时只删 `victory.exe`，不删游戏本体），点「否」不动。
   - 启动器没被认出来时，点下方「手动指定 MOD 文件夹…」选它的 `mods` 目录。
   - 默认勾选识别到的启动器；VODKA 上检测到 VISE 时默认不勾选并给出提示。
4. 第 3 步（导入并勾选 MOD）：把 `.zip` 拖进窗口、点「导入 MOD 压缩包…」，或点「扫描下载目录」（只列出可识别的，不会替玩家勾选）。
   - 导入成功后自动勾选；只安装列表里**勾选**的 MOD；没导入 / 没勾的 MOD 不会自动下载。
   - 没勾选任何可识别 MOD（或没勾启动器）时，「一键安装」按钮是灰的，点不了；没选 MOD 也可以到第 4 步点「只装前置」（只需勾了启动器）；以后导入 MOD 勾上，可点「只装 MOD」或「一键安装」。
   - 每个 MOD 行会显示类型胶囊（ASI 插件 / ViceHook / Kerosene / 脚本 / 资源包等）和目标目录里是否已有同名 MOD；已有同名 MOD 时安装会跳过、不重复覆盖。
5. 第 4 步（安装与卸载）：顶部提示条会写明当前下一步，点蓝色「一键安装」。工具会联网获取 ViceHook 官方最新版，校验整包大小与 SHA-256，再按每个启动器各自的目录写入前置、loader（需要时）和已勾选的 MOD。
   - 如果想先不装 MOD、只补前置：看按钮区下方新增的「分开装」卡片，点蓝色描边的「只装前置」。只要第 2 步勾了启动器就能点，按所选启动器写入整套官方前置（含 `vicerpf_mods.dll`）和所需 loader，不导入/不勾选 MOD 也行，也不会写入任何 MOD。
   - 如果之前已经点过「只装前置」，以后自己找到 MOD、拖进工具并在第 3 步勾上，回第 4 步点同一张卡片右边的「只装 MOD」即可：它只写入已勾选的 MOD，不重新联网下载或覆盖前置。缺核心前置、loader 或所需的 `vicerpf_mods.dll` 时会明确提示先用「只装前置」或「一键安装」。
   - 安装中显示 8px 细圆角进度条、百分比和当前阶段；完成后弹结果汇总，下方「已安装内容」同步刷新。
6. 安装完成后按提示启动游戏 / 启动器即可。

安装和卸载前请关闭游戏和启动器（工具会检查常见进程名并阻止操作）。

## 卸载说明

第 4 步按钮区原有三个按钮：左「一键安装」、中「一键卸载」、右「卸载选中」；它们下面是一张「分开装」卡片，里面有两个蓝色描边按钮：左「只装前置」（不选 MOD 也能用）、右「只装 MOD」（前置就绪后只写已勾选 MOD）。

### 一键卸载（清空所选 mods 文件夹）

1. 先弹确认框，列出本次勾选的启动器及其 `mods` 文件夹，并写明「会删除 / 不会删除」；点「是」才执行。
2. 清空每个所选启动器的整个 `mods` 文件夹：
   - 官方前置（`ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi`、`ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll` 等）；
   - 所有 MOD，以及玩家手动放入或旧版残留的 MOD、子文件夹、配置和日志（例如 `Kerosene` 文件夹、`Kerosene.asi`、`ViceHook.ini`、`*.log`、`loose\...` 等）；
   - 清空后变空的子文件夹会一并删除。
3. 加载器 `xinput1_4.dll`（在启动器目录，如 LARP 的 `bin` 或 VODKA 根目录）：只有安装 manifest 或旧安装日志里登记过时才删；未登记的 pre-existing / 来源不明 loader 不会被一键卸载擅自动。启动器主程序和 `mods` 所在上级目录不动。
4. 保留（不删）：
   - `mods` 根目录本身；
   - 存档类目录：`save`、`saves`、`savegame`、`savegames`、`savedata`、`saved games`、`profile`、`profiles`、`documents`、`appdata`（不管在 `mods` 哪一层，整棵子树跳过）；
   - 存档类文件：`.sav`、`.save`、`.sg`、`.savgame`、`.profile` 扩展名，以及无扩展名的 `save*` 文件；
   - 链接 / 重解析点（只跳过并提示，不跟进去删）。
5. 清理的是 `mods` 文件夹内部，不是按 manifest 挑着删——旧版残留、玩家手动放的 MOD 也会一起清掉。只想删某一个 MOD 或只删前置，用「卸载选中」。
6. 清理后重新扫描目录复查残留：正常时日志和提示框显示「MOD 文件夹已清空，没有残留」；仍有删不掉的文件时列出残留并警告。
7. 完成后进度条在关闭汇总弹窗后自动隐藏，「已安装内容」刷新。

### 卸载选中（只删勾选项）

1. 「已安装内容」框会按第 2 步勾选的启动器分组，每个启动器先显示名称和 `mods` 路径（只有一个启动器也显示），再列：
   - 「前置 · 官方核心文件」：列出磁盘上实际存在的官方核心文件；有记录在案的 loader 时带「含加载器」标签；
   - 中间灰色虚线「已安装的 MOD」；
   - MOD 项：manifest 里记录的 MOD，加上扫描真实文件夹得到的目录项/文件项（如 `Kerosene（修改器）`、`loose（资源目录）`、独立 `.asi`）；
   - 「其他 · 日志与配置」：散落在 `mods` 顶层的 `.log` / `.txt` / `.ini`。
   - 支持右上「全选」、每行单独勾选，以及「刷新列表」重新扫描磁盘。
2. 点「卸载选中」，确认框只列出将删除的项目和文件数，并说明未勾选的内容、存档、游戏本体不会动；点「是」执行。
3. 只删勾选项：
   - 只勾某个 MOD → 只删这个 MOD 的文件（目录项会递归删掉文件夹内文件并清理空文件夹），**不会连带删前置**，其他 MOD、未勾选文件、存档都不动；
   - 只勾前置 → 只删该组前置文件（以及记录在案的 loader），MOD 保留；
   - 只勾「日志与配置」→ 只删 `.log/.txt/.ini`，前置和 MOD 保留；
   - 全选再点「卸载选中」= 只删当前列表里列出的项。
4. 完成后弹结果汇总，列表自动刷新，进度条隐藏。

## 支持的启动器

按 ViceHook 官方文档自动识别：

- VODKA（所选游戏目录里的 VODKA 文件夹，含 Vodka-RDNA、Kovak）
- LARP / LARP（Nerr）/ CNF-Larp-Community / larp-more-better / CNF-Larp-AMD / MiniXS
- GIMZZY LARP、原版 CNF-Larp（需补装官方 loader `xinput1_4.dll`，放在对应启动器目录）
- VIctory、Bogdy's VIctory、ReVIctory（含游戏根目录 `mods`）
- darner、AmericasLauncher、VILauncher 构建的启动器
- 手动指定任意 MOD 文件夹

不同启动器的安装方法差异已经内置在 `appcore/launcher.go` 与 `appcore/install.go` 中：每个目标有自己的 `ModsDir`（没有会创建），需要 `NeedsLoader` 的启动器会把官方 `xinput1_4.dll` 放到它的 `LoaderDir`（通常是启动器 `bin` 目录）；一键安装按各自目标写入，卸载按各自的目录清理，不会混装到同一个目录。

启动器只在用户选定的游戏目录里识别，不会自动扫描 C 盘 AppData 的启动器残留目录；「自动查找」会扫描全部固定磁盘，但只认完整 GTA6 游戏目录；游戏目录内发现 Vesper / Kelvaroq / Leonida 时只给提示，不会乱改它们的配置。游戏目录内发现 Vesper / Kelvaroq / Leonida 时只给提示，不会乱改它们的配置。

## 支持的 MOD 格式

- `.zip` 或已解压文件夹；`.7z` / `.rar` 会提示先解压（不内置 7z 解压器）
- ASI 插件（`.asi`）、菜单（Kerosene / ViceMenu）、Lua / JS 脚本、loose 资源、`data/` 资源
- 带 `vicemod.json` 的官方打包格式（`asi/`、`scripts/`、`data/` → `loose/<id>/`）
- 自动剥离 `mods/`、`VODKA/mods/`、单一顶层文件夹、`bin/`、`plugins/` 等外层包装
- 包内自带的旧前置会被跳过并警告（核心前置统一用官方最新版）
- 带 `data/vicerpf-mod.json` 的 RPF 重建数据包**不支持**自动安装，会在列表里被禁用
- 不复制 `__MACOSX` 等垃圾文件；拒绝不安全路径

安装保护：

- 不动游戏本体；不碰玩家已有的 `.ini`（目标已存在时保留并记录）；不碰 `Kerosene.asi`
- 不覆盖被 `.off` / `.disabled` 禁用的 ViceHook 文件
- 不自行新增 `ViceMenu.asi`（玩家原有才保留/刷新）
- 文件逐个原子写入（先写 `.part` 再替换）
- 目标已有不同 `xinput1_4.dll` 时不覆盖并警告
- 目标目录里已有同名 MOD（包内目标文件都已存在）时跳过该 MOD、不覆盖，并在结果和日志里提示

## 官方前置来源

只使用 ViceHook 官方发布的文件；为了国内下载速度，会同时从官方源、官方项目页和公共 GitHub 加速前缀并发下载同一文件，但每个文件都必须通过官方 bundle 的 SHA-256 校验：

- 版本索引：`https://vicehook.com/releases/`（失败回退 GitHub latest bundle）
- 官方包与 bundle：`https://vicehook.com/releases/v<ver>/...`
- GitHub 官方 Release：`https://github.com/0x000NULL/vicehook`（`releases/latest/download/vicehook-bundle.json`）
- 官方项目镜像：`https://projects.ethanaldrich.net/vicehook/releases/v<ver>/...`
- 公共 GitHub 加速前缀（只做传输加速，不提供文件）：`https://ghproxy.net/`、`https://gh-proxy.org/`、`https://gh-proxy.com/` + GitHub 官方 Release 地址
- 下载方式：对每个不同主机的候选地址同时完整下载，首个通过 SHA-256 校验的源胜出，其余请求立即取消并清理 `.part*`；单源 15 秒无数据自动放弃
- 校验：整包 size + SHA-256，再逐项核对 bundle 的 `files` 和必要核心文件
- 缓存：`%LOCALAPPDATA%\GTA6ModInstaller\cache`（校验通过后复用）
- 日志：`%LOCALAPPDATA%\GTA6ModInstaller\last-install.log`
- 安装清单：`%LOCALAPPDATA%\GTA6ModInstaller\manifests\<sha256(modexed mods dir) 前 24 位 hex>.json`
- 设置：`%LOCALAPPDATA%\GTA6ModInstaller\settings.json`

## 源码结构与关键功能位置（v1.6.1）

Go + `github.com/lxn/walk` 原生 Windows GUI；核心逻辑（`appcore`）纯 Go，可在 Linux 跑单测，最终用 `GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-H windowsgui -s -w"` 交叉编译，版本资源用 `go-winres make --in winres/winres.json --arch amd64 --out rsrc` 生成。

| 关键功能 | 文件:行号 |
|---|---|
| **v1.6.1 安装前冲突分级预检** | `appcore/conflicts.go:153`（`AnalyzeInstallConflicts`）、`:36`（`HasSevere`）、`:39`（`BlockingError`）、`:56`（`LightText`）、`appcore/install.go:269`（只装 MOD 预检）、`:443`（安装主流程预检）、`webapi_linux.go:1617`（prepare 返回 conflicts）、`:1667`（启动接口同步拦截）、`web_linux/index.html` `prepareInstall`（严重弹窗 / 轻微确认）、`main_windows.go:1495`（Windows 冲突拦截/提醒框） |
| **v1.6.1 MOD 写入失败回滚** | `appcore/install.go:859`（临时备份目录）、`:868`（回滚函数）、`:900`（逐文件备份）、`:943`（`copyFileForBackup`） |
| **v1.6.0 模型/角色/资源包解析与 loose 映射** | `appcore/mod.go:666`（`modelResourceExts`）、`:402`（`analyzeModPackage` 识别模型资源与 `.rpf`）、`:699`（`Mappings` 写入 `loose/<slug>/...`） |
| **v1.6.0 单个 MOD 文件支持** | `appcore/mod.go:673`（`IsSupportedSingleModFile`）、`:686`（`IsScannableSingleModFile`）、`appcore/settings.go:41`（扫描下载目录）、`webapi_linux.go:1186`（Linux 导入接口）、`main_windows.go:942`（Windows 导入框） |
| **v1.6.0 Kerosene / WorldSmith 官方源实时下载** | `appcore/extras.go:227`（`DownloadExtras` GitHub/GitLab 版本查询 + 多源下载 + 校验）、`:433`（`installKeroseneToTarget`）、`:531`（`installWorldSmithToTarget`）、`appcore/install.go:493`（前置流程调用）、`:725`（写入目标目录） |
| **v1.6.0 加载器/插件勾选与菜单冲突拦截** | `appcore/install.go:20`（`PrereqSelection` 新增 `Kerosene` / `WorldSmith`）、`:430`（Kerosene 与 ViceMenu 互斥报错）、`ui_dialogs_windows.go:18`（Windows 弹窗）、`webapi_linux.go:1538`（Linux 弹窗 JSON）、`web_linux/index.html:1353`（弹窗自动互斥） |
| **前置组件勾选弹窗（只装前置 / 一键安装）** | `ui_dialogs_windows.go:18`（`choosePrereqComponents`）、`main_windows.go:1500`（调用）、`main_windows.go:1574`（传入 `Prereqs`）、`appcore/install.go:20`（`PrereqSelection`）、`appcore/install.go:420`（按勾选过滤组件/loader/vicerpf） |
| **删除启动器弹窗（勾选、确认、保留存档执行）** | `main_windows.go:264`（第 2 步「删除启动器…」按钮）、`main_windows.go:923`（行尾删除/统一确认执行）、`ui_dialogs_windows.go:173`（`openLauncherDeleteDialog`）、`:318`（`confirmLauncherDelete`）、`:343`（`executeLauncherDeletes`） |
| **启动器删除计划/识别列表/存档保护** | `appcore/launcher_delete.go:23`（`LauncherDeletePlan`）、`:35`（`PlanLauncherDelete`）、`:133`（`ExecuteLauncherDelete` 递归删除但跳过存档）、`:207`（`ListRemovableLaunchers`）、`:232`（`isProtectedLauncherSaveDir`）、`:257`（`isProtectedLauncherSaveFile`）、`:273`（`inspectLauncherDeletePath`） |
| **Kovak AppData 程序目录识别** | `appcore/launcher.go:322`（`%LOCALAPPDATA%\app.kovak` / `%APPDATA%\app.kovak` 的 `kovak.exe` 目标） |
| 完整 GTA6 游戏目录识别（含大葱哥/Cyberleek 版完整文件组合；排除启动器残留/单独 mods） | `appcore/launcher.go:695`（`GameDirEvidence`）、`appcore/launcher.go:759`（`DiscoverGameDirs` 全盘扫描 4 层，含 C 盘）、`appcore/launcher.go:843`（`LooksLikeGameDir`） |
| 启动器识别入口：只扫描用户选定的游戏目录（不扫 C 盘 AppData） | `appcore/launcher.go:380`（`DetectLaunchersInDir`）→ `appcore/launcher.go:356`（`scanSelectedGameDir`）；`main_windows.go:675`（`setGameDir` 调用） |
| 旧版全量识别（保留给核心兼容测试，不用于界面） | `appcore/launcher.go:165`（`DetectLaunchers`，仍可按 Env 扫描 AppData，单测用） |
| Vesper 识别（从所选游戏目录里识别） | `appcore/launcher.go:542`（`vesper.exe` 目标：`NeedsLoader=true`、loader 放 `vesper.exe` 旁、mods 在 `vesper\mods`） |
| 真实扫描 `mods` 文件夹（顶层文件配对同名目录、递归收集文件、日志配置单独成组、存档跳过） | `appcore/inventory_scan.go:82`（`scanModsDirInventory`）、`appcore/inventory_scan.go:44`（`collectScannedDir`）、`appcore/inventory_scan.go:17`（`friendlyModName`） |
| 已安装内容清单（manifest/旧日志 + 真实扫描合并、前置/目录/独立文件/日志分类） | `appcore/selective.go:48`（`ListInstalledTargets`）、`appcore/selective.go:255`（`SelectiveSelection` 含 `RemoveItemIDs`） |
| 卸载选中后端（按勾选项删文件、已删除扫描项的递归清理与空目录清理） | `appcore/selective.go:299`（`UninstallSelected`）、`appcore/selective.go:356`（`uninstallSelectedFromTarget`）、`appcore/selective.go:597`（`cleanupEmptyParentDirs`）、`appcore/selective.go:626`（`SummaryText`） |
| **一键卸载 = 清空整个 mods 文件夹 + 残留复查** | `appcore/uninstall.go:40`（`UninstallAll`）→ `appcore/uninstall_wipe.go:18`（`uninstallFromTargetWipe`）→ `appcore/uninstall_wipe.go:132`（`wipeModsDirContents`）→ `appcore/uninstall_wipe.go:105`（`listResidualEntries` 清理后残留复查）→ `appcore/uninstall.go:211`（`SummaryText` 显示清空/残留） |
| 存档保护规则 | `appcore/uninstall_wipe.go:195`（`isProtectedDirName`）+ `appcore/uninstall.go:131`（`isProtectedUninstallPath`） |
| MOD 压缩包 / 文件夹解析与类型识别 | `appcore/mod.go:82`（`LoadModPackage`）、`appcore/mod.go:652`（`(*ModPackage).Mappings`） |
| ViceHook 官方版本解析 / 下载 / 校验 / loader | `appcore/vicehook.go:301`（`FetchLatest`）、`appcore/vicehook.go:692`（`DownloadRelease`）、`appcore/vicehook.go:785`（`DownloadLoader`） |
| **多源并发竞速下载、单源超时与临时文件清理** | `appcore/vicehook.go:529`（`raceDownloadToFile` 同时下载所有不同主机、胜者通过 SHA-256 后才改名正式文件、取消/失败源 `.part*` 清理）、`appcore/vicehook.go:384`（`downloadAttempt` 单源下载 + 15s 空闲看门狗 + 大小/SHA-256 校验）、`appcore/vicehook.go:443`（`downloadToFile` 单源封装）、`appcore/vicehook.go:461`（`distinctHostCount`）、`appcore/vicehook.go:475`（`downloadSequential` 同主机顺序回退）、`appcore/vicehook.go:621`（`fileCandidates` 候选顺序：GitHub → vicehook.com → 官方项目页 → 3 个公共加速前缀）、`appcore/vicehook.go:39`（`defaultGitHubAccelPrefixes`） |
| 安装中途取消（后端） | `appcore/install.go:391` / `:459` / `:525` / `:580` / `:621` / `:650`（下载后、解压前、每个目标/文件/MOD 写入前检查 `ctx.Err()`，取消立即返回） |
| 一键安装 / 只装前置 / 只装 MOD 主流程 | `appcore/install.go:208`（`InstallAll`）、`appcore/install.go:214`（`InstallPrereqOnly` 只装前置）、`appcore/install.go:221`（`InstallModsOnly` 只装 MOD）、`appcore/install.go:309`（`validateModsOnlyPrereqs` 只装 MOD 的前置/loader/vicerpf 校验）、`appcore/install.go:345`（共用 `install`）、`appcore/install.go:671`（`installModToDir`）、`appcore/install.go:771`（`SummaryText`） |
| 卸载清单读写 / 已有 MOD 判定 | `appcore/manifest.go:50`（`ManifestPath`）、`appcore/manifest.go:57`（`loadManifest`）、`appcore/manifest.go:77`（`saveManifest`）、`appcore/manifest.go:127`（`IsModInstalledInDir`） |
| 下载目录扫描 / 设置 / 日志 | `appcore/settings.go:16`（`LoadSettings`）、`appcore/settings.go:41`（`ScanDownloads`）、`appcore/settings.go:87`（`SaveInstallLog`） |
| 主窗口 / 四页构建 / 切页与重排 | `main_windows.go:122`（`main`）、`main_windows.go:137`（`build`）、`main_windows.go:187` / `:228` / `:262` / `:297`（四页构建）、`main_windows.go:434`（`relayoutWindow`）、`main_windows.go:445`（`showPage`） |
| 侧栏计数（紧凑显示前置/MOD）与提示条 | `main_windows.go:478`（`updateSidebar`）、`ui_sidebar_windows.go:21`（`newSidebar`）、`ui_kit_windows.go:409`（`newNoticeBar`） |
| 已安装内容自绘清单（启动器标题恒显、前置/MOD/其他分组、文件预览截断汇总） | `installed_windows.go:257`（`newInstalledListWidget`）、`installed_windows.go:363`（`paint`）、`installed_windows.go:499`（`summarizeInstalledFiles`）、`installed_windows.go:605`（`updateInstalledSummary`）、`installed_windows.go:693`（`rebuildInstalledRows`） |
| 卸载选中 UI 流程（勾选项写入 `RemoveMods` / `RemoveLegacyMods` / `RemoveItemIDs`） | `installed_windows.go:776`（`startSelectiveUninstall`）、`installed_windows.go:872`（`finishSelectiveUninstall`） |
| 8px 圆角进度条（关闭弹窗后隐藏；只在右侧画唯一百分比） | `installed_windows.go:136`（`newProgressWidget`）、`installed_windows.go:169`（`paint`）、`installed_windows.go:532`（`beginProgress`）、`installed_windows.go:549`（`setProgress`）、`installed_windows.go:553`（`finishProgress`）、`installed_windows.go:575`（`hideProgress`） |
| **进度百分比去重 + 取消按钮显隐** | `installed_windows.go:515`（`progressPctTextRe`）、`installed_windows.go:517`（`cleanProgressText` 剥掉文案内嵌百分比）、`installed_windows.go:522`（`setInstallCancelVisible`）、`main_windows.go:316`（`progressRow` 进度行 HBox）、`main_windows.go:325`（进度条右侧「取消」按钮 `cancelInstallFlow`） |
| 刷新列表有提示 | `main_windows.go:1392`（`refreshInstalledWithFeedback`） |
| 一键安装 / 只装前置 / 只装 MOD / 一键卸载 UI 流程 | `main_windows.go:1486`（`startInstall`）、`main_windows.go:1487`（`startPrereqOnly`）、`main_windows.go:1488`（`startModsOnly`）、`main_windows.go:1490`（`startInstallFlow`，创建 20 分钟超时 context 并保存 cancel）、`main_windows.go:1598`（`cancelInstallFlow` 调用 cancel 并立即收起进度条）、`main_windows.go:1613`（`finishInstall`，区分 `context.Canceled`）、`main_windows.go:1739`（`startUninstall`）、`main_windows.go:1796`（`finishUninstall`，含残留判断）、`main_windows.go:1249`（`updateActionState` 安装中副标题提示可取消）；第 4 步「分开装」卡片（只装前置 + 只装 MOD）在 `main_windows.go:297`（`buildInstallPage`）；描边按钮样式在 `ui_kit_windows.go:520`（`btnOutline`） |
| 第 2 步「删除」启动器：弹是/否确认 → 真实删除硬盘上的启动器 | `main_windows.go:897`（`deleteLauncher`：确认框与删后刷新）→ `appcore/launcher_delete.go:31`（`PlanLauncherDelete` 生成删除计划/文件数）→ `appcore/launcher_delete.go:73`（`launcherDeleteRoot`：LARP 的 `bin` 布局删 `Larp` 根目录）→ `appcore/launcher_delete.go:125`（`ExecuteLauncherDelete`）→ `appcore/launcher_delete.go:146`（`unsafeLauncherDeleteReason` 拒绝删游戏目录/上级目录/用户目录/盘符根） |
| 导入 MOD / 下一步提示 | `main_windows.go:976`（`importPaths`）、`main_windows.go:1249`（`updateActionState`）、`main_windows.go:1351`（`updateNextStep`） |
| 系统现代文件夹选择框（任意磁盘可选） / 自动查找动态枚举全盘（C 盘也扫）并显示识别依据 | `folder_picker_windows.go:129`（`chooseFolderNative`，`IFileOpenDialog` + `FOS_PICKFOLDERS`）、`:111`（`setPickerInitialFolder` 只定位不锁根）、`main_windows.go:745`（`chooseGameDir` 选择游戏目录）、`main_windows.go:814`（`chooseManualModsDir` 手动指定 MOD 文件夹）、`appcore/drives_windows.go:12`（`listFixedDriveRoots` 动态枚举固定磁盘）、`main_windows.go:764`（`autoFindGameDir`）、`appcore/launcher.go:759`（`DiscoverGameDirs`） |
| 图标 / 清单 / 版本信息 | `winres/icon.ico`、`winres/winres.json`（1.6.1.0；`CompanyName` = `GTA VI 查询站`）、`rsrc_windows_amd64.syso` |

目录：

```
GTA6ModInstaller/
├── main_windows.go       Windows 主窗口、四页构建、状态与安装/卸载流程
├── folder_picker_windows.go  系统现代文件夹选择框（不锁盘）
├── ui_kit_windows.go     主题/字体/GDI 绘制 helper、提示条、按钮
├── ui_sidebar_windows.go 深色侧栏
├── ui_layout_windows.go  卡片/标题块/竖向滚动区 helper
├── ui_rows_windows.go    启动器行 / MOD 行自绘控件（缩放重绘）
├── ui_icons_windows.go   GDI 自绘提醒图标 / 盾牌 / 地球 / 外链 / 行走小人
├── ui_site_windows.go    侧栏「工具提供入口」卡片绘制与打开浏览器（位于安全提示上方）
├── ui_dialogs_windows.go 前置组件勾选弹窗 + 删除启动器弹窗/确认/执行（已全量存档保护）
├── installed_windows.go  进度条、已安装清单、卸载选中流程（小人行走动画 + 缩放重绘）
├── main_other.go         非 Windows 占位
├── appcore/              核心逻辑与单元测试
│   ├── inventory_scan.go 真实 mods 目录扫描/分类
│   ├── drives_windows.go 动态枚举本机所有固定磁盘（drives_other.go 为非 Windows 占位）
│   ├── uninstall_wipe.go 一键卸载清空 + 残留复查
│   ├── uninstall.go      一键卸载入口 / 旧日志兜底 / 存档路径判断
│   ├── selective.go      清单合并 + 选择性卸载
│   ├── manifest.go       安装清单读写 / 已有 MOD 判定
│   ├── launcher.go       启动器识别（界面只用 DetectLaunchersInDir 扫所选游戏目录；全盘自动查找含 C 盘，按完整游戏文件识别 GTA6 目录）
│   ├── launcher_delete.go 启动器删除计划 + 安全校验 + 真实删盘
│   ├── launcher_delete_test.go 只扫所选目录、防 C 盘误检、删盘与危险路径测试
│   ├── launcher_delete_save_test.go 删除启动器保留全部存档、识别多种启动器
│   ├── prereq_selection_test.go 前置组件勾选安装与 loose MOD 缺 vicerpf 报错
│   ├── mod.go            MOD 解析与映射
│   ├── install.go        安装主流程
│   ├── vicehook.go       官方前置解析 / 下载 / 校验
│   └── *_test.go         单元测试（含 inventory_scan_test.go）
├── winres/               winres.json（1.6.1.0）、icon
├── rsrc_windows_amd64.syso  已嵌入图标、DPI 清单、版本信息（1.6.1，公司/版权均为 GTA VI 查询站）
├── dist/GTA6ModInstaller.exe
├── dist/使用说明.txt
└── GitHub Release 提供 Windows 与 Linux 两个平台的下载文件
```

## 测试记录

- `go test ./appcore -count=1`、Windows 目标 `go vet ./...` 通过；`appcore/conflicts_test.go` 覆盖严重冲突拦截、轻微冲突继续、同一 MOD 更新和 MOD 写入失败回滚。
- Linux 页面已用无头浏览器实测：严重冲突弹窗拦截、轻微提醒后可继续进入前置组件弹窗、直接调用安装启动接口也会被严重冲突拦截；`README-Linux.md` 记录了 Linux 实机验收流程。
- 本工具只使用 ViceHook 官方发布的文件并做 SHA-256 校验；不保证支持所有第三方加载器或所有 MOD，识别不了时会明确提示而不会假装安装成功。
