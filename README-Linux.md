# GTA6 模组安装助手 v2.2.0-Linux

给 Linux 玩家用的 **本地运行版 GTA6 模组安装助手**。同步升到 v2.2.0-Linux：选择 GTA VI 游戏根目录、识别游戏目录和 Wine / Proton 前缀里的启动器、导入并勾选自己的 MOD、点「一键安装 / 只装前置 / 只装 MOD」自动识别加载器并下载校验前置、一键卸载前置+MOD、一键卸载、卸载选中、删除启动器（先确认，且绝不删存档）。

> Windows v2.2.0 的「通用 exe / 安装器 / 安装脚本引导安装」（任何自带 exe / msi / 安装脚本的 MOD，以及原 5 个白名单包）**仅 Windows 原生版支持**：Linux / Proton 版识别到这类包会明确提示仅 Windows 支持，不会按普通 MOD 强行安装，也不会运行 exe。普通 MOD（不含 exe / msi / 安装脚本）的导入、安装、冲突检查、卸载流程与 v1.9.9 完全一致。


> Linux 版运行形态：一个单文件可执行程序（静态链接，不需要安装运行库），启动后在本机 `127.0.0.1` 起一个只允许本机访问的临时网页服务，并自动用默认浏览器打开界面；不需要安装 GTK / WebKit，界面内嵌在程序里，不依赖外部网页资源。关掉终端或按 `Ctrl+C` 就会退出，浏览器里的页面随之失效。

## v2.2.0-Linux 更新

- 版本号同步为 v2.2.0-Linux，核心识别与映射修复同步到 Linux 版：压缩包目录项/反斜杠目录跳过、`mods/` 外层包装与文档目录容忍、VISE 插件/脚本布局识别、引导安装入口打分、M0 共存模式映射、GTA6-Mods-ZH-CN 汉化合集路径、FishBasket 官方脚本引导，以及嵌套 zip / 根代理 DLL / 联机启动器补丁 / 便携整合包 / 混合补丁包的明确识别说明。
- 带 Windows 安装程序 / 安装脚本（exe / msi / .bat / .cmd / .ps1）的「通用引导安装」仍仅 Windows 版执行；Linux 版识别到这类包会明确提示仅 Windows 支持，不会按普通 MOD 强装，也不会运行脚本或 exe。

## v2.1.0-Linux 更新

- 版本号同步为 v2.1.0-Linux 并重新构建 Linux 二进制；核心识别与映射修复同步到 Linux 版：纯 VISE Luau 脚本识别与 `scripts/` 映射、`mods/` 包装文档/SDK 容忍与作者子目录保留、多加载器变体目录选择、编号方案目录展开、PengVIn 不再误判为 forge9、双根 shvi 宿主包识别。
- 带 Windows 安装程序 / 安装脚本（exe / msi / .bat / .cmd / .ps1）的「通用引导安装」仍仅 Windows 版执行；Linux 版识别到这类包会明确提示仅 Windows 支持，不会按普通 MOD 强装，也不会运行脚本或 exe。

## v2.0.0-Linux 更新

- 版本号同步为 v2.0.0-Linux 并重新构建 Linux 二进制；普通 MOD 安装/卸载、安全校验与 v1.9.8 / v1.9.9 一致。
- Windows v2.0.0 新增的「通用 exe / 安装器引导安装」（所有自带 exe / msi / 安装脚本的 MOD，包括单个 exe/msi 文件）仅 Windows 版提供；Linux 版识别到这类包会提示仅 Windows 支持，不会按普通 MOD 安装，也不会运行 exe。
- 原 5 个白名单包在 Linux 版继续提示仅 Windows 支持。

## v1.9.9 更新

- 版本号同步为 v1.9.9-Linux 并重新构建 Linux 二进制；普通 MOD 安装/卸载、安全校验与 v1.9.8 一致。
- 5 个官方安装器白名单包（Spotify Radio v2.0.1、Real Car Logos v2.3、UltraFix 2027 Fix、4PlayersCoop v2.2.0、GTA VI Rich Presence v2.0.3）在 Linux 版会按精确哈希识别并提示「仅 Windows 版支持引导安装」，不会被当成普通 MOD 强行解压安装，也不会运行 exe。
- 官方安装器引导安装（确认弹窗、打开官方安装器、自动检测登记到「已安装内容」、一键卸载还原备份）只在 Windows 版提供；需要安装这 5 个 MOD 请在 Windows 上使用 Windows 版。

## v1.9.8 更新

- 与 Windows v1.9.8 对齐：单个 `.asi` / `.luau` 文件可直接导入安装（不再误当压缩包）；包内 `mods/` + `packages/` 或 `mods/` + `plugins/` + `scripts/` 的 VISE 运行目录按原始路径落盘（SuperGTA、ViceLiving）；`files/` 包装层自动剥离（DriveHUD）；单包文件数上限提升到 50000；替换 Vodka-Continued 启动器的合作宿主包会明确提示不支持自动安装。
- 页面版本号更新为 v1.9.8-Linux 并重新构建 Linux 二进制。

## v1.9.7 更新

- 加密压缩包导入时自动弹出密码框，支持 ZIP（ZipCrypto 传统加密、WinZip AES 128/192/256）、7z（头加密和仅数据加密）、RAR（文件加密和头加密）；密码错误会提示重输（最多 5 次），取消即停止导入；密码只在本机内存中用于解压，不写入设置或日志。
- 安全校验升级：拒绝路径穿越、绝对路径、盘符、NTFS 冒号流、控制字符、Windows 保留设备名、符号链接/硬链接、重复或大小写冲突路径；拦截 `.exe / .bat / .cmd / .ps1 / .vbs / .scr / .msi / .lnk / .url / .hta / .reg` 等可执行/快捷方式文件，不写入游戏目录；增加实际解压字节的 8 GB 上限，超限自动回滚。
- 修复并同步 v1.9.7 页面版本号和英语翻译；已用真实加密 ZIP（ZipCrypto、AES）、7z、RAR 测试样本通过自动化测试与 Linux 本机接口端到端验证。

## 使用方法

1. 解压发行包，进入目录：

   ```bash
   tar -xzf GTA6ModInstaller-linux-amd64.tar.gz
   cd GTA6ModInstaller-linux-amd64
   chmod +x GTA6ModInstaller
   ./GTA6ModInstaller
   ```

2. 程序会打印一个本地网址（带本次随机 token），并尝试用 `xdg-open` / `gio open` / `sensible-browser` / `x-www-browser` 自动打开默认浏览器。若没有自动打开，把终端里打印的 `http://127.0.0.1:.../?t=...` 整段复制到浏览器地址栏即可。
3. 保持这个终端窗口开着；关闭窗口或按 `Ctrl+C` 即退出工具。
4. 可选参数：

   - `./GTA6ModInstaller -no-browser`：只打印本地网址，不自动弹浏览器；
   - `./GTA6ModInstaller -port 8088`：指定本地端口（默认自动挑空闲端口）。

系统要求：Linux x86_64（amd64），一个可用的现代浏览器（Chrome / Chromium / Edge / Firefox 等）。

## v1.9.6 更新

- 与 Windows v1.9.6 对齐一键流程：支持 `.zip / .7z / .rar / .tar / .tar.gz / .tgz / .tar.bz2 / .tbz2 / .tar.xz / .txz / .gz / .bz2 / .xz` 自动识别并按包内结构拆到对应加载器落点，按文件头魔数识别改名压缩包；带密码压缩包仍提示先解压。
- 已装加载器与本次 MOD 要求不一致时自动清理旧加载器与旧 MOD（保留存档）再安装；同一 MOD 新版自动覆盖并清理旧版残留文件（本地改过的文件保留并提示）。
- 「一键卸载」自动识别已装加载器，不再手选 VH / VISE / SH；未检测到加载器时明确说明按 VH 模式清空所选 mods 文件夹。
- 侧栏版本号同步为 `v1.9.6-Linux`，重新构建 Linux 二进制并内嵌最新页面；`go test ./...` 通过。

## v1.9.5 更新

- 与 Windows v1.9.5 对齐核心兼容修复：自动识别 VISE 插件（`.asi` 导入标记、`bin/plugins` + `bin/scripts` 布局），Companion Pets 这类纯 DLL MOD 在 VISE 模式下仍放 `mods/`；SpeedForce 的 `Skin/the_flash_rigged.glb` 等压缩包外层资源会保留到目标目录并提示；「已安装内容」和「卸载选中」支持 VISE 清单里的 MOD 与前置（只卸载勾选项，恢复 xinput 备份、保留存档）。
- Linux 二进制内嵌最新页面并重新构建打包，版本号同步为 `v1.9.5-Linux`；`go test ./...` 通过。

## v1.9.4 更新

- 与 Windows v1.9.4 对齐：修复窗口边缘/页面切换残影，版本号同步为 `v1.9.4-Linux`，Linux 二进制内嵌最新页面并重新构建打包。

## v1.9.2 更新

- **中英文切换（Linux Web UI 同步）：默认中文，右上角固定「EN」按钮；点击后侧栏、四步页面、弹窗、toast、目录选择框、日志全部切为英文，按钮变「中文」可切回中文。语言保存在浏览器 `localStorage` 的 `g6_linux_lang`，刷新/重开保持上次选择。
- 实现：`web_linux/index.html:373` 语言按钮（CSS `.lang-toggle`，页面标题右侧留白避让）；`:394` `EN_DICT` 精确词典 + 模板 + 长词片段；`:411` `translateCore`（含模板参数递归翻译）；`:491` `applyLang`、`:497` `toggleLanguage`；`:502` `MutationObserver` 监听运行期新增/变化的文本节点和 placeholder/title/aria-label，切换时用 WeakMap 还原中文。`#toastRoot` 下移到 64px 避免遮住按钮。
- 侧栏版本号同步为 `v1.9.2-Linux`，Linux 二进制重新构建打包；`go test ./...` 通过；Playwright 验证默认中文→英文→中文切换、刷新持久化以及日志/弹窗无残留中文。

## v1.9.1 更新

- **未勾选「卸载选中」给出提示**：按钮不再因未勾选而置灰，点击后由 `openSelectiveConfirm` 弹 toast「请先在下方勾选要卸载的项目」，不发送卸载请求；有勾选时仍只删勾选项，不连带前置。
- **步骤切换滑入动画**：`setPage` 按切换方向加 `.anim-right` / `.anim-left`，新页面约 0.24s ease-out 滑入并淡入；切换后主区域自动回到顶部。
- 侧栏版本号同步为 `v1.9.1-Linux`，Linux 二进制重新构建打包；`go test ./...` 通过。

## v1.9.0 更新

- 与 Windows v1.9.0 同步核心修复：`appcore` 共用同一套安装/卸载逻辑，导入的 MOD 若在目标目录已有同内容文件会登记为已安装，「卸载选中」可真正删除；同名 `.ini/.log` 会归到对应 MOD 一起卸载，内容不同的自定义配置仍保留。
- 侧栏版本号同步为 `v1.9.0-Linux`，Linux 二进制重新构建打包。

## v1.8.4 更新

- 同步 Windows 端 VISE / SH 隐藏区提示卡片（Windows 原生弹窗改动，Linux 浏览器界面保持原有自适应布局），版本与 Windows v1.8.4 对齐。

## v1.8.3 更新

- 版本与 Windows v1.8.3 对齐，包含 v1.8.2 的全部功能；本版布局修复集中在 Windows 原生弹窗，Linux 浏览器界面保持原有自适应布局。

## v1.8.2 更新

- **新增「一键卸载前置+MOD」**：位于「一键安装」后面的第二个按钮，真正的全部卸载：不用选加载器，直接清空所选启动器 `mods` 文件夹（VH / VISE / SH 前置、全部 MOD、配置、日志、残留），并删除本工具记录的 VISE 文件且恢复安装前的 `xinput1_4.dll` 备份、清理 SH 运行库和 SH 模式 MOD 文件；存档、游戏本体和启动器程序不动。原「一键卸载」（按加载器选择）与「卸载选中」不变。
- **Windows 只装前置弹窗修复**：选 VISE / SH 时隐藏 VH 专用组件区，不再出现灰掉勾不动的一排 VH 核心与可选组件；VH 的 3 个必装核心仍是锁定必装，其他可选组件可正常勾选。Linux 界面同步保持面板切换。
- **后缀规则**：纯 `.cs` 包强判 SH 并写入 `shvi/scripts/csharp/`；`.luau` 包排除 SH（已装 SH 时拦下并提示改用 VH / VISE，需要时回退 VH）。
- 测试覆盖全卸载（SH + 存档、VISE 恢复 xinput 备份 + 保留用户插件/存档）、`.cs` 自动 SH、`.luau` 排除 SH；Linux 版用真实接口验证 `loader:"all"` 全卸载后仅保留存档。

## v1.8.1 更新

- **一键安装自动识别加载器**：导入并勾选 MOD 后点「一键安装」不再弹加载器三选框。工具按包内真实结构（VH 的 `vicemod.json` / `vicerpf-mod.json` / `loose/` / 模型资源 / `.rpf`，SH 的 `shvi/` 或 `ScriptHookVI.dll`，VISE 的 `vise.ini` / `vise/` / `mods/stream/`）和启动器里已装的加载器自动选择 VH / VISE / SH，自动把 loader 放启动器程序目录、MOD 放进对应 mods 布局或 VISE 的 plugins/scripts；包要求冲突、已装不同加载器、多个 MOD 要求不同加载器时直接拦下并说明，绝不混装。只有普通 `.asi` / 脚本且没有加载器专属结构时按 VH 兜底，并在日志与结果里写明是兜底选择。
- **「只装前置」弹窗排版**：VH / VISE / SH 三张卡片下面加一条虚线，虚线下面每一行（说明、核心、loader、可选组件、额外插件）都单独用边框格子包起来，不再漂浮在背景上；一键卸载的加载器选择弹窗也加了虚线。
- 自动识别测试覆盖 VH（ASI + 模型/loose）、SH（`shvi/` 布局）、VISE（`vise.ini` + plugins/scripts）、通用 ASI 兜底、沿用已装 SH、已装 SH 拒绝 VH 包、混选不同加载器拒绝、自动 SH 安装落盘并保留存档。

## 四步操作

1. **选择游戏目录**：可以点「自动查找」扫描本机常见位置里的 GTA VI 游戏目录（包含 `game_scarlett_master.exe` 的完整游戏目录），也可以在文件夹选择器里自己选（可切换任意目录、输入路径、返回上一级）。工具不会把候选锁死在某个盘，也不会在没选游戏目录时乱扫 AppData 残留。
2. **确认启动器**：只在所选游戏目录里识别启动器（VODKA、LARP / CNF-Larp / GIMZZY、VIctory、ReVIctory、Bogdy's VIctory、darner 等）；Linux 上还会扫描 Wine / Proton 前缀（`$WINEPREFIX`、Steam `steamapps/compatdata/*/pfx`、Lutris、Heroic、Bottles、`~/.wine` 等）里的 `%LOCALAPPDATA%` / `%APPDATA%`，识别装在 Wine 前缀里的 Vesper、LARP、Kovak、MiniXS 等启动器。可勾选要装的启动器、手动指定 MOD 文件夹；也能点「删除启动器」。
3. **导入 MOD**：把 `.zip` / `.7z` / `.rar`、单个 `.asi / .js / .lua / .luau / .rpf` 或模型资源（`.ytd/.yft/.ydd` 等）拖进页面或点「导入 MOD / 单文件…」选择；工具把文件存到本机自己的 `imports` 目录并解析（支持 ASI 插件、Lua/JS 脚本、模型/角色资源包、loose / RPF 资源等），模型/角色/资源包按 `loose/<MOD 名>/...` 写入 mods；导入后自动勾选；也可以点「扫描下载目录」扫描 XDG 下载目录（默认 `~/Downloads`，中文系统可能是 `~/下载`，会读取 `~/.config/user-dirs.dirs`）。
4. **安装与卸载**：
   - **一键安装**：自动按包内结构和已装加载器识别 VH / VISE / SH，不再弹加载器三选框；按识别结果自动下载并校验官方前置、loader 或使用内嵌 SH 运行时，同时把勾选的 MOD 写入对应布局，严重冲突直接拦下。
   - **只装前置**：先选 VH / VISE / SH（三张卡片下面虚线、每项单独边框）。选 VISE 或 SH 时只显示该加载器自己的说明，不显示 VH 组件区，也不需要勾组件；选 VH 再弹出「选择要安装的前置组件」框：核心 `ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi` 锁定必装，`ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll` 可选（MOD 需要时锁定），`ViceMenu.asi` 默认不勾，额外可选 Kerosene 菜单 / WorldSmith 修改器。
   - **只装 MOD**：前置已就绪时只写入勾选的 MOD，不重新下载前置；如果目标启动器缺核心前置会明确报错并提示先装前置，不会假装成功。
   - **加载器（VH / VISE / SH）**：「一键安装」会自动识别，不弹三选框；「只装前置」会弹出 VH / VISE / SH 三个卡片（卡片下一条虚线，下面每项单独边框格子）。选 VISE 时从 GitHub `letilav0/VISE` 官方最新版下载 Runner Bundle，校验压缩包 SHA-256 和包内 SHA256SUMS.txt 后安装到启动器程序目录，自动备份 `xinput1_4.dll`，保留已有 `vise.ini` 和用户文件；一键安装时 MOD 按 VISE 规范写入 `plugins/`、`scripts/`、`mods/stream/`。选 **SH** 时用内嵌并校验过的 ScriptHook VI 0.8.1 运行时（无需联网），把 `ScriptHookVI.dll` 和 `shvi/` 写进启动器 mods 文件夹（进游戏按 F4 打开 trainer）；`.asi` 插件放 `shvi/plugins/`，`.lua` / `.js` / `.cs` 脚本放 `shvi/scripts/`；如果同一目标已装 VH 或 VISE 会直接拦下，避免双加载器冲突。点「一键卸载」同样先选要卸载 VH、VISE 还是 SH：VH 清空所选 mods 文件夹；VISE 只删本工具记录的 VISE 文件并恢复安装前备份；SH 只删哈希与安装记录一致的 SH 运行库和 SH 模式 MOD 文件；用户文件和存档都不动。
   - **RPF 数据重建包（vicerpf 0.17.1）**：带 `vicerpf-mod.json`（包括 ViceHook 的 `vicemod.json + data/vicerpf-mod.json` 混合包）以及 LML `install.xml`、forge9 `mod.toml`、openrage `mod.json` 数据包，会交给内嵌的官方 vicerpf 0.17.1 处理：先 `mod check --json` 不写盘预检，再 `mod install --json` 对照游戏本体把重建归档写进所选启动器的 `mods` 文件夹；必须选 **VH**、必须在第 1 步选中含 `game_scarlett_master.exe` 的游戏目录并关闭游戏，选 VISE/SH 会被明确拒绝，工具不会自动强制安装其他游戏版本的包。`.7z` / `.rar` 会先解到临时目录再交给 vicerpf。卸载选中时会调用 `vicerpf mod uninstall` 只移除对应数据包。
     - 注意：Linux 版内嵌的 vicerpf 0.17.1 官方二进制要求 glibc 2.43 或更新；系统 glibc 过旧时 RPF 数据重建会给出明确报错，其余 SH / VH / VISE 功能不受影响。
- **直接支持 .7z / .rar**：不需要本机装 7-Zip / unrar，纯 Go 读取 7z（含固实）与 RAR4/RAR5（含固实）包，和 zip 一样识别、预检、安装、回滚；带密码的包会明确提示先解压。
- **安装前冲突预检**：点「一键安装 / 只装 MOD」前会先比对选中 MOD 之间、以及与目标 mods 目录已有文件的冲突（「只装前置」不写 MOD，不涉及此类冲突）。**严重冲突**（不同 MOD 写同一路径但内容不同，或要覆盖已有不同内容的文件）直接弹「发现严重冲突，已取消安装」并阻断，不下载、不写文件；**轻微提醒**（`.ini` 保留旧配置、重复同内容文件跳过、同一 MOD 更新等）弹「安装前有提醒（可以继续）」，点「知道了，继续」才会往下走。页面弹窗只是第一道，后端在 prepare 和 start 接口也各拦一次。
- **MOD 写入失败回滚**：写入某个 MOD 前会自动备份将被覆盖的旧文件；中途读文件/写文件失败时，自动删除本次新写的文件并恢复旧文件，不会留下装了一半的残包。
- **取消安装**：进度条右侧「取消」会立刻中止全部网络请求，并删掉正在写的 `.part` 临时文件；已成功写入游戏目录的文件不会因主动取消而回滚（界面会说明）。进度条右侧只有**一个百分比**，进度条上方跟着走一个卡通小人。

- **一键卸载前置+MOD**：位于「一键安装」后面第二个按钮，真正全部卸载——清空所选启动器的 `mods` 文件夹（前置、全部加载器、全部 MOD、配置、日志），并清理本工具记录的 VISE / SH 文件、恢复 VISE 备份；存档和游戏本体不动。`一键卸载` 仍按所选 VH / VISE / SH 单独清理；`卸载选中` 只删勾选的 MOD，不连带前置。已安装清单会实时显示每组前置与 MOD。
- **删除启动器**：第 2 步的「删除启动器…」或每行「删除」会列出可删启动器、将删文件数、保留存档项；点删除必定先弹出确定 / 取消确认框，明确提示点确定会把启动器程序、配置和 `mods` 等文件从硬盘永久删除且不可恢复。**存档绝对不删**：`DATA/data`、`save/saves/savegame/savedata/profile` 等存档目录整棵子树跳过，`.sav/.save/.sg/.profile` 等存档文件以及启动器旁边的存档目录 / 其它磁盘上的存档都不会动；只扫描所选游戏目录和 Wine 前缀里识别到的启动器，不会全盘乱删。

## 数据目录与安全说明

- 本工具自己的配置、缓存、导入的 MOD 和日志放在：`$XDG_DATA_HOME/GTA6ModInstaller`（默认 `~/.local/share/GTA6ModInstaller`，即 `settings.json`、`cache/`、`imports/`、`last-install.log`）。
- 本地网页服务只监听 `127.0.0.1` 的随机端口，所有 `/api/*` 请求都要带本次启动生成的随机 token；程序退出后端口和 token 失效。
- 下载前置时仍走 ViceHook 官方版本信息 + 多源并发下载（官方镜像、GitHub 官方、公共 GitHub 加速），任一源先完成且整包 SHA-256 校验通过才采用；取消或失败会清理临时 `.part` 文件。
- 不要在游戏或启动器运行时点安装；工具会通过 `/proc` 检测常见游戏 / 启动器进程并提示先退出。
- 与 Windows 版的区别只有界面载体：Linux 版界面在默认浏览器里（本地 Web UI），不是原生 GTK 窗口；其余功能、前置校验、冲突预检、写入回滚、存档保护、删除确认与 Windows v1.9.0 一致。Linux 版不提供 Windows 的 `GTA6ModInstaller.exe`。

## 关键代码位置（Linux 适配）

- VISE 下载/校验/安装/卸载：`appcore/vise.go:150`、`:226`、`:444`、`:684`、`:712`、`:760`；安装总流程在 `appcore/install.go`。
- SH（ScriptHook VI 0.8.1）：`appcore/scripthook.go:69`（校验内嵌运行时）、`:265`（安装）、`:431`（MOD 映射）、`:523`（装 MOD）、`:580`（卸载）；Linux 加载器弹窗 `web_linux/index.html:1388`、`:1419`，卸载选择 `:1522`；接口 `webapi_linux.go:1633`、`:2085`。
- RPF 数据重建（vicerpf 0.17.1）：`appcore/rpf.go:54`（释放并校验内嵌 exe）、`:281`（`mod check` + `mod install --json`）、`:360`（`mod uninstall`）；`appcore/mod.go:407`、`:622`、`:679`（识别）；`appcore/install_rpf.go:49`（VH 安装入口）；`appcore/selective.go`（按项卸载）。
- 安装前冲突预检：`appcore/conflicts.go:153`（`AnalyzeInstallConflicts`）、`webapi_linux.go:1617`（prepare 返回 `conflicts`）、`:1667`（start 同步拦截严重冲突）、`web_linux/index.html` 的 `prepareInstall`（严重冲突红字弹窗 / 轻微提醒确认框）。
- MOD 写入备份与失败回滚：`appcore/install.go:859`（临时备份目录）、`:868`（回滚）、`:900`（逐文件备份）、`:943`（`copyFileForBackup`）。
- 程序入口、内嵌前端、自动打开浏览器、信号退出：`main_linux.go:19`（`//go:embed web_linux/index.html`）、`main_linux.go:22`（`openLinuxBrowser`）、`main_linux.go:44`（`main`，参数 `-no-browser` / `-port`）。
- Linux 后端 API 与状态管理：`webapi_linux.go:565`（`routes` 注册全部 `/api/*`）、`:473`（`buildStateLocked` 状态快照）、`:1618`（`handleInstallStart`）、`:1679`（`startInstallLocked`）、`:1804`（`handleInstallCancel`）、`:1821`（`finishInstallLocked` 结束/失败/取消与进度自动收起）、`:937/1005/1065`（删除启动器预览 / 候选 / 确认）、`:1184`（MOD 压缩包导入）、`:1442`（扫描下载目录）、`:1963`（一键卸载）、`:2079`（卸载选中）、`:2235`（刷新已安装清单）。
- Linux 启动器识别与 Wine 前缀：`appcore/env_linux.go:10`（XDG 路径、下载目录、Wine 前缀环境默认值）、`:156`（`discoverWinePrefixes` 扫描 Steam compatdata / Lutris / Heroic / Bottles / `~/.wine`）、`:217`（`wineUserAppDataPairs` 遍历前缀内每个用户的 AppData）、`appcore/launcher_linux.go:14`（`DetectLaunchersLinux` 结合游戏目录与 Wine 前缀识别启动器）、`appcore/launcher_other.go:7`（非 Linux 占位，保证 Windows 仍只扫所选游戏目录）。
- 存档保护与删除启动器核心：`appcore/launcher_delete.go:35`（`PlanLauncherDelete`）、`:133`（`ExecuteLauncherDelete` 递归删除时跳过存档目录/文件）、`:207`（`ListRemovableLaunchers`，Linux 下走 Wine 前缀候选）、`:237`（`isProtectedLauncherSaveDir`）、`:261`（`isProtectedLauncherSaveFile`）。
- Linux 进程检测：`appcore/process_linux.go:32`（读取 `/proc/<pid>/cmdline` 与 `comm` 识别运行中的游戏/启动器）。
- 界面与交互：`web_linux/index.html`（整页内嵌，无外部资源）：`:563`（四步页面渲染）、`:697`（卡通行走小人 SVG）、`:821`（第 4 步局部刷新进度/清单/日志）、`:1207`（删除启动器确认弹窗）、`:1243`（删除候选勾选弹窗）、`:1353`（前置组件勾选弹窗）、`:1416`（一键卸载确认）、`:1442`（卸载选中确认）。
- 构建（静态单文件）：

  ```bash
  CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -buildvcs=false -ldflags '-s -w' -o dist/GTA6ModInstaller-linux-amd64 .
  ```

## 已完成的 Linux 验证

- `go vet ./...`、`go test ./appcore -count=1` 通过；Windows 目标交叉编译通过（共享代码改动不影响 Windows 版）。
- 在 Linux VM 上用隔离假 HOME 实测：自动查找游戏目录 → 识别游戏目录内 VODKA 与 Wine 前缀内 Vesper（含 loader 必装项）→ 前置组件勾选弹窗 → 取消时立即中止并清理 `.part`、显示「已取消」不弹失败框 → 只装 MOD 成功写入并刷新已安装清单 → 卸载选中只删勾选 MOD 且保留前置 → 一键卸载清空 `mods` 且保留 `data` 存档与启动器程序 → 删除启动器先弹确认框，确认后删掉启动器 exe/mod 但保留 `data/keep2.sav` 存档。
- 用 Playwright 走查了全部四步页面、弹窗、文件夹选择器、进度条小人/单一百分比/取消按钮，以及 1280×860 下页面高度；无 JS 报错。