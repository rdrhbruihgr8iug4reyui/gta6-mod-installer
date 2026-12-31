# 更新记录

## v2.0.0（当前最新版）

- **Windows 版：v2.0.0** — `GTA6ModInstaller.exe`，27.4 MB（28,762,112 字节），Windows 10/11 64 位。
- **Linux 版：v2.0.0-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，21.0 MB（21,976,831 字节），Linux x86_64。
- 新增「通用 exe / 安装器引导安装」：所有自带 `.exe / .msi`（以及普通方式装不了时的 `.bat / .cmd / .ps1` 安装脚本）的 MOD 都能走引导流程；支持直接导入单个 exe / msi；自动选择主安装器；安装前确认、解包到缓存、打开安装器、安装前后快照对比，检测到改动才登记到已安装内容。
- 普通 MOD 流程不变：载荷目录里的 exe 继续安全拦截，普通 MOD 附带的 vcredist / dxsetup / dotnet / prereq / 卸载程序不会误入引导；含 vodka-coop.exe 的宿主包除精确白名单外仍不支持自动安装。
- 原 5 个白名单包（Spotify Radio、Real Car Logos、UltraFix 2027 Fix、4PlayersCoop、GTA VI Rich Presence）继续按精确 SHA-256 走专属规则；同名改包按通用引导并提示「不是已认证原始发行包」。
- 安装监控跳过存档、savegames、profiles、.sav/.save 和 game_scarlett_master.exe；安装器无改动或取消时不登记并回滚已检测改动；卸载可删除新增文件、空目录并还原备份，安装器写到注册表/服务/任务/系统目录/其它盘时无法自动清理并明确提示。
- Linux v2.0.0-Linux 同步版本并重新构建：普通 MOD 安装、卸载、安全校验与 v1.9.9 一致；通用 exe / 官方安装器引导仅 Windows 支持，Linux / Proton 识别到会明确提示且不会运行 exe。
- 验证：`go test ./... -count=1`、Windows/Linux 交叉 `go vet` 与构建通过；通用引导 19 个测试、原 5 个白名单真实包复核、2 个非白名单真实 exe 包识别/解包/模拟安装卸载测试通过；Windows 实机 GUI 点击、UAC 和 exe 真实安装仍需在 Windows 上确认。
- 两个安装包均在同一个 v2.0.0 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.9.4

- **Windows 版：v1.9.4** — `GTA6ModInstaller.exe`，27.0 MB（28,273,152 字节），Windows 10/11 64 位。
- **Linux 版：v1.9.4-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,859,302 字节），Linux x86_64。
- 修复切页后右侧/底部多层残影、边缘重影和重复边框：Windows 切页动画每帧、动画结束与窗口尺寸变化全部补上 `RDW_ERASE` 整窗擦除重绘；Linux 同步更新并重新打包。
- 支持中英文切换（v1.9.2 起）：默认中文，右上角 EN / 中文 按钮，Windows 原生界面与 Linux Web UI 同步，语言设置重启保留。
- 版本同步：Windows 程序、Linux 程序、侧栏版本号、Windows 版本资源、README / README-Linux / 使用说明全部更新到 v1.9.4，双平台二进制重新构建。
- 保留 v1.9.1 / v1.9.0 全部能力：未勾选「卸载选中」明确提示、卸载选中真删、已有 MOD 自动登记与同名配置/日志归组、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.9.4 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.9.1（当前最新版）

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
