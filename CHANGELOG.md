# 更新记录

## v2.2.0（当前最新版）

- **Windows 版：v2.2.0** — `GTA6ModInstaller.exe`，27.5 MB（28,854,784 字节，SHA-256 `daf6841c237abbece66b6d75966284330e8616b3b6430ad8a3e62b8a5a69401b`），Windows 10/11 64 位。
- **Linux 版：v2.2.0-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，21.0 MB（22,030,165 字节，SHA-256 `a560eade1249c113834f6eda52febb016659f4776c974ce9f43a730e667bd49d`），Linux x86_64。
- 100 个新热门 MOD 实测后的兼容性修复：跳过 zip/7z/rar 中 `/`、`\` 结尾的目录项；`mods/` 外层包装优先取最外层，支持嵌套 `mods/`、中文包装目录（如「放入VODKA根目录」）及保留作者子目录；修复 Vice64、enrage-vi、LeonidaFPV、LarpFPV、BluntMenu、Riptide、PoliceEcologyOptimize、ReCast 等包。
- 重写 exe / 脚本入口打分：跳过 `mods/plugins/scripts/packages/data/stream/link/shvi` 里的载荷 exe，优先作者同名安装器、根目录/顶层脚本和官方安装脚本；FishBasket、GTA6-Custom-Radio、GTA6-Director、Leonida-Exchange、Robot-VI、ViceBox、ViceNET、WebShooters、VIPT、Vehicle Workshop、MTVI、ViceWave、Florinida、Outfit-Bag、Vausito 系列等 30 多个包改走作者自己的安装程序或脚本；TwinPort、tadikwa 不再误判为 4PlayersCoop 宿主包。
- VISE 插件/脚本布局识别补全：顶层 `plugins/` 下出现 `.asi/.dll` 即按 VISE 插件包安装；带根目录主脚本（`.luau`）且 `plugins/` 只是附带插件的包不再被误判为 VISE runner；Vausito 系列、ReCast、PoliceEcologyOptimize、RealDeath、ViceEditor、ViceGarage、Leonida-Map-Tracker 等路径正确；源码头文件不再让脚本包误判成 SH。
- 混合/特殊包路径修正：`GTA6-Mods-ZH-CN-AllInOne` 汉化合集按 README 映射（HelpMe/NoHonor/LeonidaFilms/ViceLiving → `scripts/`，ModMee → `plugins/`，VISE 中文菜单 → `plugins/locales/zh-CN.json`，车行展台配置 → `mods/`，两个原地汉化脚本仍安全拦截）；AntiDajjal M0 Mod Menu 按 VODKA 共存模式映射为 `mods/M0ModMenu.dll` + `mods/M0ModMenu/trainer/{rvas,names}.json`；嵌套压缩包、根目录代理 `dxgi.dll`、第三方联机启动器补丁、Friendzone 便携整合包、Noclip 混合手动补丁 5 类包明确提示不支持自动安装并给出对应手动处理说明。
- 回归测试：新增 `appcore/round100_fix_test.go`，`go test ./... -count=1` 全部通过；版本号同步为 `v2.2.0` / `v2.2.0-Linux` / `2.2.0.0`。
- 补齐更新记录：本 Release 说明与仓库 `CHANGELOG.md` 已完整列出 v1.9.5 → v1.9.9 → v2.0.0 → v2.1.0 → v2.2.0 所有版本；旧版 v2.0.0 Release 与 tag 已清理。

## v2.1.0

- 60 个热门 MOD 实测后的兼容性修复：纯 VISE Luau 脚本包扫描 `vise.*` 调用和根级 `vmod.json`，按 `scripts/原文件名` / `scripts/伴随目录/...` 写入 VISE scripts 根目录，修复 HUD Manager、Hitman Contracts、HoloNav、Glasses Mode Switch、Traffic Plow、vente_armes、sorryofficer.luau 等 7 个包。
- 自带安装脚本的 MOD 走脚本引导安装：支持中文「一键安装.cmd」、带空格 `Install Two-Car Garages.bat`，有运行时 exe 时优先顶层 `Install.bat` 而不是 `bin/hl2-bridge.exe`，Windows 上 `.ps1` 由 PowerShell 真正执行；修复 VHB、Two-Car Garages、GTA6-HL2-Mashup、NetEase Phone。
- 目录结构自动修正：剥离 `mods/` 包装外的 `docs/`、`licenses/`、`sdk/` 和根目录说明/许可文件，同时保留包装内作者子目录（Daypack、VCPDFR）；同包多加载器变体只保留当前加载器版本并跳过可选 ReShade 目录（Simple Camera）；带 `1 - VISE (skip...)` + `2 - MOD 主体` 编号目录时自动跳过旧加载器并展开主体（The Contractor）；`shvi_core.dll` + `shvi-game-dir.txt` 双根包按 MODS 根 + 游戏目录 `shvi/natives/...` 安装/卸载，并按所选游戏目录生成 `shvi-game-dir.txt`（zVipeer's Emergency Menu）。
- 识别修正：PengVIn（`mod.toml` + `.so`）不再误判为 forge9 RPF 数据包，改为明确提示暂不支持。
- 安全边界不变：MOD 载荷里的 `.exe` 继续拦截（JaviMap 辅助 exe 暂不放行）；依赖 LuzHook 的 Luz 包仍需先安装 LuzHook；这两类不会按普通 MOD 硬装。
- 新增 11 个回归测试（`appcore/new_fixes_test.go`），`go test ./... -count=1` 全过；版本号同步为 `v2.1.0` / `v2.1.0-Linux` / `2.1.0.0`。

## v2.0.0

- **Windows 版：v2.0.0** — `GTA6ModInstaller.exe`，27.4 MB（28,762,112 字节），Windows 10/11 64 位。
- **Linux 版：v2.0.0-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，21.0 MB（21,976,831 字节），Linux x86_64。
- 新增「通用 exe / 安装器引导安装」：所有自带 `.exe / .msi`（以及普通方式装不了时的 `.bat / .cmd / .ps1` 安装脚本）的 MOD 都能走引导流程；支持直接导入单个 exe / msi；自动选择主安装器；安装前确认、解包到缓存、打开安装器、安装前后快照对比，检测到改动才登记到已安装内容。
- 普通 MOD 流程不变：载荷目录里的 exe 继续安全拦截，普通 MOD 附带的 vcredist / dxsetup / dotnet / prereq / 卸载程序不会误入引导；含 vodka-coop.exe 的宿主包除精确白名单外仍不支持自动安装。
- 原 5 个白名单包（Spotify Radio、Real Car Logos、UltraFix 2027 Fix、4PlayersCoop、GTA VI Rich Presence）继续按精确 SHA-256 走专属规则；同名改包按通用引导并提示「不是已认证原始发行包」。
- 安装监控跳过存档、savegames、profiles、.sav/.save 和 game_scarlett_master.exe；安装器无改动或取消时不登记并回滚已检测改动；卸载可删除新增文件、空目录并还原备份，安装器写到注册表/服务/任务/系统目录/其它盘时无法自动清理并明确提示。
- Linux v2.0.0-Linux 同步版本并重新构建：普通 MOD 安装、卸载、安全校验与 v1.9.9 一致；通用 exe / 官方安装器引导仅 Windows 支持，Linux / Proton 识别到会明确提示且不会运行 exe。
- 验证：`go test ./... -count=1`、Windows/Linux 交叉 `go vet` 与构建通过；通用引导 19 个测试、原 5 个白名单真实包复核、2 个非白名单真实 exe 包识别/解包/模拟安装卸载测试通过；Windows 实机 GUI 点击、UAC 和 exe 真实安装仍需在 Windows 上确认。
- 两个安装包均在同一个 v2.0.0 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.9.9

- 5 个带官方安装器 / 官方部署步骤的热门 MOD 支持通过工具引导安装：Spotify Radio v2.0.1、Real Car Logos v2.3、GTA6-UltraFix 2027 Fix、4PlayersCoop v2.2.0、GTA VI Rich Presence v2.0.3。
- 严格白名单：按原始发行包精确 SHA-256 识别，同名改包/二次打包/解压目录会明确拒绝为「不是已认证原始发行包」，不会按普通 MOD 硬装，也不会运行其中的 exe；Linux 版识别到白名单包时提示仅 Windows 支持。
- 先确认再打开官方安装器，不静默运行；安装前后快照对比，检测到真实改动才登记到「已安装内容」；支持勾选「卸载选中」或一键卸载，删除新增文件、还原被覆盖/删除的原文件备份并清理空目录，存档、游戏本体、启动器本体不动。
- 自动识别 `vodka-continued.exe` 作为 Vodka-Continued 目标；新增 14 个引导流程/安全测试，`go test ./... -count=1` 通过；版本号同步为 `v1.9.9` / `v1.9.9-Linux` / `1.9.9.0`。

## v1.9.8

- 单文件 MOD 真正可安装：直接导入单个 `.asi` / `.luau`（如 `show-me-the-logos.asi`、`nofilter.luau`）不再报「不支持的压缩包格式」，单个 `.luau` 按 VISE 规范落到 `scripts/<文件名>` 根目录。
- 自动识别 VISE 运行目录布局：包内直接带 `mods/` + `packages/`（SuperGTA）或 `mods/` + `plugins/` + `scripts/`（ViceLiving）时按原路径原样写入；`setup/`、`link/` 和非运行文档自动跳过。
- 剥掉 `files/` 包装层；单包文件数上限从 20,000 提到 50,000；根目录 `INSTALL.txt`、`SHA256SUMS`、`*.sha256` 等说明/校验文件不写入；4PlayersCoop 这类整包替换启动器的宿主包明确提示不支持自动安装。
- 重新核对 20 个真实热门包，可全自动安装并卸载的从 9 个提升到 14 个（新增 DriveHUD、SuperGTA、ViceLiving、nofilter、show-me-the-logos）；版本号同步为 `v1.9.8` / `v1.9.8-Linux` / `1.9.8.0`。

## v1.9.7

- 带密码压缩包导入时弹窗输入密码并自动解压继续导入：支持 ZIP ZipCrypto / WinZip AES（128/192/256）、7z 头加密与仅数据加密、RAR 文件加密与头加密；密码只保留在内存中，不写设置、日志或网络。
- 压缩包安全校验更严：拒绝路径穿越（`../`）、绝对路径、盘符路径、NTFS 冒号流、控制字符、Windows 末尾点/空格别名、CON/AUX/NUL/COM1 等保留设备名；拒绝 ZIP / 7z / TAR / RAR 中的符号链接、硬链接和重复或仅大小写不同的文件名。
- 拦截 Windows 可执行/快捷方式文件（`.exe / .bat / .cmd / .ps1 / .vbs / .scr / .msi / .lnk / .url / .hta / .reg / .pif / .com` 等），绝不写进游戏目录；真正 MOD 文件（`.asi / .dll / .lua / .luau / .js / .cs / .rpf` 等）不受影响；解压写入总量上限 8 GB，超限自动中止并回滚。
- 新增 `appcore/archive_password_test.go` 覆盖加密包与安全校验；版本号同步为 `v1.9.7` / `v1.9.7-Linux` / `1.9.7.0`。

## v1.9.6

- 全格式压缩包自动识别并拆包：支持 `.zip / .7z / .rar / .tar / .tar.gz / .tgz / .tar.bz2 / .tbz2 / .tbz / .tar.xz / .txz / .gz / .bz2 / .xz`，优先按文件头魔数判断，`.bin` 这类改名或无后缀的 zip 也能识别；导入即判定 VH / VISE / SH 落点。
- 加载器冲突自动切换：目标已装加载器与本次 MOD 要求不一致时，一键安装会先确认再自动卸载旧加载器和旧 MOD（保留存档、游戏本体和启动器程序），再装新加载器和 MOD。
- 同一 MOD 新版本自动覆盖升级并清理旧版残留；本地改过的文件保留并提示；不同来源严重冲突仍拦截。
- 一键卸载自动识别 VISE / SH / VH，不再弹三选一；新增自动化兼容测试，`go test ./... -count=1` 通过；版本号同步为 `v1.9.6` / `v1.9.6-Linux` / `1.9.6.0`。

## v1.9.5

- 热门 MOD 兼容性修复：自动识别 `bin/plugins` / `bin/scripts` 布局和 `.asi` 里的 `vise_core_*` / `vise_plugin_init` 标记，Vice Wars、Flying Cars 等不再误按 VH 安装。
- VISE 下的原生 DLL MOD 保留在 `mods/`（Companion Pets 等），不误塞进 `plugins/`；保留 `mods/` 外的皮肤和模型资源（SpeedForce 的 `Skin/the_flash_rigged.glb` 等）。
- VISE 安装支持「已安装内容」列表和勾选卸载：可只卸载勾选的 VISE MOD，或只卸载 VISE 前置并恢复原 `xinput1_4.dll` 备份，保留存档和未勾选 MOD。
- 新增 5 个实际热门包核对与 `appcore/popular_mod_compat_test.go`；版本号同步为 `v1.9.5` / `v1.9.5-Linux` / `1.9.5.0`。

## v1.9.4

- **Windows 版：v1.9.4** — `GTA6ModInstaller.exe`，27.0 MB（28,273,152 字节），Windows 10/11 64 位。
- **Linux 版：v1.9.4-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,859,302 字节），Linux x86_64。
- 修复切页后右侧/底部多层残影、边缘重影和重复边框：Windows 切页动画每帧、动画结束与窗口尺寸变化全部补上 `RDW_ERASE` 整窗擦除重绘；Linux 同步更新并重新打包。
- 支持中英文切换（v1.9.2 起）：默认中文，右上角 EN / 中文 按钮，Windows 原生界面与 Linux Web UI 同步，语言设置重启保留。
- 版本同步：Windows 程序、Linux 程序、侧栏版本号、Windows 版本资源、README / README-Linux / 使用说明全部更新到 v1.9.4，双平台二进制重新构建。
- 保留 v1.9.1 / v1.9.0 全部能力：未勾选「卸载选中」明确提示、卸载选中真删、已有 MOD 自动登记与同名配置/日志归组、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.9.4 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.9.1

- **Windows 版：v1.9.1** — `GTA6ModInstaller.exe`，26.9 MB（28,208,128 字节），Windows 10/11 64 位。
- **Linux 版：v1.9.1-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,836,992 字节），Linux x86_64。
- 「卸载选中」未勾选任何项目时不再静默无反应：点击后会明确弹窗提示「还没有勾选要卸载的项目」，并写明不会删除任何文件；确认后的删除仍只处理勾选项并移入回收站，前置、存档和游戏本体不动。Linux 版同步提示「请先在下方勾选要卸载的项目」。
- 左侧步骤切换加入横向滑入动画（Windows + Linux），方向随上一步切换，232ms 左右缓出；快速连点会取消旧动画，异常或超时会自动解除冻结正常显示，不影响步骤操作。
- 版本同步：Windows 程序、Linux 程序、侧栏版本号、Windows 版本资源、README / README-Linux / 使用说明全部更新到 v1.9.1，双平台二进制重新构建。
- 保留 v1.9.0 全部能力：卸载选中真删、已有 MOD 自动登记与同名配置/日志归组、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.9.1 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.9.0

- **Windows 版：v1.9.0** — `GTA6ModInstaller.exe`，26.9 MB（28,199,936 字节），Windows 10/11 64 位。
- **Linux 版：v1.9.0-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,835,853 字节），Linux x86_64。
- 修复「卸载选中」后 MOD 文件仍然残留：安装时若目标 `mods` 文件夹已有同内容文件，会逐个比对 SHA-256，把一致的文件登记到 VH / VISE / SH 各自的安装记录里，卸载选中时可以真正删除；内容不同的自定义配置不会被登记，卸载时继续保留。
- 自动识别已有 MOD 更完整：同名 `.asi` + `.ini` + `.log` 等文件会归到同一个 MOD 项，勾选卸载会一起清理；没有对应主文件的日志与配置继续单独保留，不误删。
- 版本同步：Windows 程序、Linux 程序、侧栏版本号、Windows 版本资源、README / README-Linux / 使用说明全部更新到 v1.9.0，双平台二进制重新构建。
- 保留 v1.8.4 / v1.8.3 / v1.8.2 / v1.8.1 / v1.8.0 全部能力：一键卸载前置+MOD、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.9.0 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.8.4

- **Windows 版：v1.8.4** — `GTA6ModInstaller.exe`，26.9 MB（28,253,184 字节），Windows 10/11 64 位。
- **Linux 版：v1.8.4-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,806,606 字节），Linux x86_64。
- 新增 VISE / SH 隐藏 VH 组件区后的明确提示卡片：VISE / SH 不再留白，提示「自带整套组件 / 运行库，点确定一键装全」，并说明没有复选框是正常的、VH 专属组件已隐藏避免冲突；切回 VH 自动恢复完整组件列表。
- 顶部说明同步改为对应加载器的完整说明，弹窗高度按提示卡自动适配（VISE 约 404px、SH 约 438px）。
- 包含 v1.8.3 的只装前置弹窗紧凑排版与说明折行：VISE / SH 时窗口自动收缩居中，长说明不再被右侧截断。
- 保留 v1.8.2 / v1.8.1 / v1.8.0 能力：一键卸载前置+MOD、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.8.4 GitHub Release 中提供。

## v1.8.2

- **Windows 版：v1.8.2** — `GTA6ModInstaller.exe`，26.9 MB（28,246,528 字节），Windows 10/11 64 位。
- **Linux 版：v1.8.2-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,806,555 字节），Linux x86_64。
- 新增「一键卸载前置+MOD」：不用选加载器，直接清空所选启动器 `mods` 文件夹里的前置、加载器和 MOD，同时清理 VISE / SH 记录并恢复备份；存档、游戏本体、启动器程序不动。
- 修复 Windows「只装前置」弹窗：选 VISE / SH 时隐藏 VH 组件区，不再显示灰色勾不动的 VH 核心和可选组件。
- 后缀规则：纯 `.cs` 包强判 SH；`.luau` 包排除 SH，与 SH 结构同包时判冲突拒绝。
- 保留 v1.8.1 / v1.8.0 能力：一键安装自动识别 VH / VISE / SH，ScriptHook VI 0.8.1 内嵌运行时，内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 `v1.8.2` GitHub Release 中提供。

## v1.6.1

- **Windows 版：v1.6.1** — `GTA6ModInstaller.exe`，8.9 MB，Windows 10/11 64 位。
- **Linux 版：v1.6.1-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，3.2 MB，Linux x86_64。
- 新增安装前冲突分级预检：严重冲突直接拦截且不下载、不写入；轻微提醒确认后可继续。
- 新增 MOD 写入失败自动回滚：写入前备份旧文件，失败时恢复旧文件并删除本次新写入文件。
- 保留并同步 v1.6.0 能力：模型 / 角色 / 捏脸资源包与单文件 MOD 支持、Kerosene / WorldSmith 在线可选组件、Kerosene 与 ViceMenu 互斥。
- 两个安装包均在同一个 `v1.6.1` GitHub Release 中提供。
