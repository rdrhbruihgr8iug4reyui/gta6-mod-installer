# 更新记录

## v1.8.4（当前最新版）

- **Windows 版：v1.8.4** — `GTA6ModInstaller.exe`，26.9 MB（28,253,184 字节），Windows 10/11 64 位。
- **Linux 版：v1.8.4-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,806,606 字节），Linux x86_64。
- 新增 VISE / SH 隐藏 VH 组件区后的明确提示卡片：VISE / SH 不再留白，提示「自带整套组件 / 运行库，点确定一键装全」，并说明没有复选框是正常的、VH 专属组件已隐藏避免冲突；切回 VH 自动恢复完整组件列表。
- 顶部说明同步改为对应加载器的完整说明，弹窗高度按提示卡自动适配（VISE 约 404px、SH 约 438px）。
- 包含 v1.8.3 的只装前置弹窗紧凑排版与说明折行：VISE / SH 时窗口自动收缩居中，长说明不再被右侧截断。
- 保留 v1.8.2 / v1.8.1 / v1.8.0 能力：一键卸载前置+MOD、一键安装自动识别 VH / VISE / SH、ScriptHook VI 0.8.1 内嵌运行时、内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 v1.8.4 GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.8.2（当前最新版）

- **Windows 版：v1.8.2** — `GTA6ModInstaller.exe`，26.9 MB（28,246,528 字节），Windows 10/11 64 位。
- **Linux 版：v1.8.2-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，20.8 MB（21,806,555 字节），Linux x86_64。
- 新增「一键卸载前置+MOD」：不用选加载器，直接清空所选启动器 `mods` 文件夹里的前置、加载器和 MOD，同时清理 VISE / SH 记录并恢复备份；存档、游戏本体、启动器程序不动。
- 修复 Windows「只装前置」弹窗：选 VISE / SH 时隐藏 VH 组件区，不再显示灰色勾不动的 VH 核心和可选组件。
- 后缀规则：纯 `.cs` 包强判 SH；`.luau` 包排除 SH，与 SH 结构同包时判冲突拒绝。
- 保留 v1.8.1 / v1.8.0 能力：一键安装自动识别 VH / VISE / SH，ScriptHook VI 0.8.1 内嵌运行时，内置 vicerpf 0.17.1 支持 RPF 数据重建包。
- 两个安装包均在同一个 `v1.8.2` GitHub Release 中提供；旧版 Release 与 tag 已清理。

## v1.6.1

- **Windows 版：v1.6.1** — `GTA6ModInstaller.exe`，8.9 MB，Windows 10/11 64 位。
- **Linux 版：v1.6.1-Linux** — `GTA6ModInstaller-linux-amd64.tar.gz`，3.2 MB，Linux x86_64。
- 新增安装前冲突分级预检：严重冲突直接拦截且不下载、不写入；轻微提醒确认后可继续。
- 新增 MOD 写入失败自动回滚：写入前备份旧文件，失败时恢复旧文件并删除本次新写入文件。
- 保留并同步 v1.6.0 能力：模型 / 角色 / 捏脸资源包与单文件 MOD 支持、Kerosene / WorldSmith 在线可选组件、Kerosene 与 ViceMenu 互斥。
- 两个安装包均在同一个 `v1.6.1` GitHub Release 中提供。
