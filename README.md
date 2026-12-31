# GTA6 模组安装助手 v2.2.0

> **Linux 版（v2.2.0-Linux）**：已适配为 x86_64 单文件可执行程序 + 本机浏览器界面；普通 MOD（不含 exe / msi / 安装脚本）的安装、卸载与 v1.9.9 保持一致。「官方安装器 / 通用 exe / 安装脚本引导安装」仅 Windows 原生版支持，Linux / Proton 遇到带 exe / msi / 安装脚本的包会明确提示仅 Windows 支持，不会当普通 MOD 强装，也不会运行 exe。详细用法和代码位置见 [`README-Linux.md`](README-Linux.md)，发行包为 `dist/GTA6ModInstaller-linux-amd64.tar.gz`。下文为 Windows 桌面版说明。

给玩家用的 **本地 Windows 桌面工具**（不是网页）。下载 `GTA6ModInstaller.exe` 双击打开，选择 GTA VI 游戏根目录，工具会自动识别启动器 / MOD 文件夹，帮缺 `mods` 的启动器创建目录；玩家导入或拖入自己的 MOD 压缩包并勾选后，点「一键安装」会从 ViceHook 官方源下载并校验前置插件，装到对应启动器，同时只安装玩家勾选的 MOD。没导入 / 没勾选的 MOD 不会自动下载。如果暂时没有要装的 MOD，也可以在第 4 步点「只装前置」，按所选启动器单独安装官方前置和加载器；以后导入并勾选 MOD，还能点「只装 MOD」，只写入 MOD，不重新下载前置。


## v2.2.0 更新（100 个新热门 MOD 实测后的兼容性修复）

1. **压缩包目录项与 `mods/` 包装修复**：跳过 zip/7z/rar 里以 `/` 或 `\` 结尾的目录项（修复 Vice64、enrage-vi 报 not a directory）；`mods/` 外层包装优先取最外层，不再因为作者写了嵌套 `mods/.../mods/...` 或旁边带 `bin/` 加载器、`licenses/`、`docs/` 就整包拒绝；中文包装目录（如 `放入VODKA根目录/...`）可正确展开，同时保留作者自己的子目录（修复 LeonidaFPV、LarpFPV、BluntMenu、Riptide、PoliceEcologyOptimize、ReCast 等）。
2. **引导安装入口更准**：重写 exe/脚本入口打分，跳过位于 mods/plugins/scripts/packages/data/stream/link/shvi 里的载荷 exe，优先作者同名安装器、根目录/顶层脚本和官方安装脚本。FishBasket、GTA6-Custom-Radio、GTA6-Director、Leonida-Exchange、Robot-VI、ViceBox、ViceNET、WebShooters、VIPT、Vehicle Workshop、MTVI、ViceWave、Florinida、Outfit-Bag、Vausito 系列等 30 多个包现在都选到作者自己的安装程序/脚本；TwinPort、tadikwa 不再被误判为 4PlayersCoop 宿主包拒绝，而是走 `TwinPort.exe` 引导。
3. **VISE 插件/脚本布局识别补全**：顶层 `plugins/` 下出现 `.asi/.dll` 即按 VISE 插件包安装；同时收紧判断，像 FishBasket 这种根目录还有主脚本（`.luau`）而 `plugins/` 只是附带插件的包，不会再被误当成 VISE runner 整包而丢掉主脚本。Vausito 系列、ReCast、PoliceEcologyOptimize、RealDeath、ViceEditor、ViceGarage、Leonida-Map-Tracker 等 VISE 包路径正确；源码头文件不会再让脚本包误判成 SH。
4. **混合/特殊包不再装错路径**：
   - Feng-hua-A `GTA6-Mods-ZH-CN-AllInOne` 汉化合集按 README 的目标路径落位：HelpMe/NoHonor/LeonidaFilms/ViceLiving → `scripts/`，ModMee → `plugins/`，VISE 中文菜单 → `plugins/locales/zh-CN.json`，车行展台配置 → `mods/`；两个需要原版二进制才能运行的原地汉化脚本（Motels/ViceDealerships）仍按安全规则拦截并提示。
   - AntiDajjal M0 Mod Menu 手动包按官方 VODKA「共存模式」映射为 `mods/M0ModMenu.dll` + `mods/M0ModMenu/trainer/{rvas,names}.json`，不再把 `dxgi.dll` 误装进 mods 覆盖启动器代理。
   - 嵌套压缩包（FightClub-VI 外层 zip 套 LARP/VODKA 两个内层 zip）、需要放启动器根目录的代理 DLL（ViceWide 的 dxgi.dll）、第三方联机启动器补丁包（larp-coop-mod-pack）、便携整合包（Friendzone 自带 vodka.exe）、混合手动复制+exe 补丁包（Noclip-FPV 需先合并 larp 目录再跑 patcher）这 5 类包明确判为不支持自动安装并给出对应手动处理说明，不再硬装到错误目录。
5. **回归测试**：新增 `appcore/round100_fix_test.go` 覆盖 FishBasket 官方脚本引导、M0 共存映射、汉化合集路径、5 类特殊/不支持包；`go test ./... -count=1` 全过。版本号同步为 `v2.2.0` / `v2.2.0-Linux` / `2.2.0.0`。

## v2.1.0 更新（60 个热门 MOD 实测后的兼容性修复）

1. **纯 VISE Luau 脚本包不再误装到 ViceHook**：扫描 `.luau` 里的 `vise.*` 接口调用和根级 `vmod.json` 作为 VISE 信号；VISE 脚本包按 `scripts/原文件名` / `scripts/伴随目录/...` 写入 VISE runner 的 scripts 根目录。修复 HUD Manager、Hitman Contracts、HoloNav、Glasses Mode Switch、Traffic Plow、vente_armes、sorryofficer.luau 等 7 个脚本包。
2. **自带安装脚本的 MOD 正确走脚本引导安装**：除 exe/msi 外，新增结构判定识别必须运行作者安装脚本的包，支持中文「一键安装.cmd」、带空格 `Install Two-Car Garages.bat`，并在有运行时 exe 时优先选择顶层 `Install.bat` 而不是 `bin/hl2-bridge.exe`；Windows 上 `.ps1` 安装脚本改由 PowerShell 真正执行。修复 VHB、Two-Car Garages、GTA6-HL2-Mashup、NetEase Phone。
3. **目录结构自动修正**：
   - `mods/` 包装外的 `docs/`、`licenses/`、`sdk/` 和根目录说明/许可文件不再阻止剥离，同时保留包装内的作者子目录（修复 Daypack、VCPDFR；Luz 不再被压平）；
   - 同一包带 VISE / ViceHook 变体目录时只保留当前加载器匹配的版本，并跳过可选 ReShade 目录（修复 Simple Camera）；
   - 带 `1 - VISE (skip...)` + `2 - MOD 主体` 编号目录时自动跳过作者附带的旧版加载器并展开主体（修复 The Contractor）；
   - 自带 `shvi_core.dll` + `shvi-game-dir.txt` 的双根目录包，按 MODS 根目录 + 游戏目录 `shvi/natives/...` 安装，按所选游戏目录生成 `shvi-game-dir.txt`，卸载时一并清理（修复 zVipeer's Emergency Menu）。
4. **识别修正**：PengVIn 格式（`mod.toml` + `.so`）不再误判成 forge9 RPF 数据包，改为明确提示暂不支持 PengVIn。
5. **安全边界不变**：MOD 载荷里的 `.exe` 继续安全拦截（JaviMap 必需的 `javimap-raw-reader.exe` 这类辅助 exe 暂不自动放行）；依赖 LuzHook 的 Luz 包仍需先安装 LuzHook；这两类不会按普通 MOD 硬装。
6. **测试与版本**：新增 11 个回归测试（`appcore/new_fixes_test.go`），`go test ./... -count=1` 全过；版本号同步为 `v2.1.0` / `v2.1.0-Linux` / `2.1.0.0`。

## v2.0.0 更新（所有自带 exe / 安装器的 MOD 通用引导安装）

1. **不再只支持 5 个白名单，所有自带安装程序的 MOD 都能走通用引导**：
   - 任意 `.zip / .7z / .rar / 文件夹` 里只要带有真正的安装器（`.exe / .msi`，脚本安装包 `.bat / .cmd / .ps1` 仅在普通 MOD 分析装不了时兜底），就进入「通用 exe 引导」：先弹确认框 → 解包到工具缓存 → 打开安装器由你操作 → 安装前后快照对比 → 检测到本次改动才登记到「已安装内容」；之后可勾选「卸载选中」删除新增文件并还原安装前备份。
   - 直接拖入/导入**单个 `.exe` 或 `.msi` 安装器文件**也支持（不用先打包成 zip）；导入对话框和拖放都接受。
   - 原 5 个白名单包（Spotify Radio、Real Car Logos、UltraFix 2027 Fix、4PlayersCoop、GTA VI Rich Presence）仍按精确 SHA-256 优先走 v1.9.9 的专属规则；同名但哈希不对的新版/改包不再直接拒绝，而是按通用 exe 引导处理并提示「不是已认证原始发行包」。
2. **不乱抢普通 MOD**：普通 MOD（不含安装器）保持原来的自动安装/自动卸载流程不变。以下情况仍按普通 MOD 处理，不会误入通用引导：
   - 安装器候选在 `mods/`、`plugins/`、`scripts/`、`packages/`、`data/`、`stream/`、`link/`、`shvi/` 等 MOD 载荷目录里（例如 `mods/.../phone.exe`），仍由普通流程安全拦截 exe；
   - 普通 MOD 顺带打包的 `vcredist`、`dxsetup`、`dotnet`、`prereq`、卸载程序等（候选评分过滤）；
   - 4PlayersCoop 这类含 `vodka-coop.exe` 的启动器宿主包，除精确白名单 v2.2.0 外仍明确提示不支持自动安装；
   - 普通 MOD 与引导 MOD 同时勾选时，沿用提示分开安装。
3. **主安装器自动选择**：一个包里多个 exe/msi 时，优先浅层 `Setup.exe` / `Install.exe` / `Installer.exe` / `.msi`，跳过/降权卸载程序、运行库、更新器、示例工具和深层文档工具（`appcore/guided.go:250` `pickGuidedInstallerEntry`）；通用包动态 ID 为 `generic_<压缩包SHA-256前16位>`（文件夹按路径哈希），不再要求白名单哈希。
4. **监控范围与校验（能检测到才算成功）**：
   - 安装前递归快照游戏根目录、启动器目录、mods 目录（以及开始菜单启动项/程序项），跳过 `saves / savegames / profiles`、`.sav / .save` 和 `game_scarlett_master.exe`；小文件记录 SHA-256，覆盖同大小同时间戳也能识别（`appcore/guided_ops.go:805` `guidedGenericWatchSpecs`、`:786` `guidedGenericSkip`）。
   - 备份按目录限额（游戏根目录 256MB、启动器/mods 各 512MB，单文件一般 64–128MB 上限），避免 MOD 文件夹很大时无限复制；超过上限的大文件会提示「未备份」，卸载时无法还原。
   - 安装器关闭后必须检测到至少一个新增或覆盖的文件才登记（`appcore/guided_ops.go:961` `guidedVerifyInstalled`）；取消了安装、只装到未监控目录或没有任何改动都会报错、撤销已检测到的改动，不会假成功。
   - 同一包（同哈希或同名称）已登记时禁止重复安装，需先在「已安装内容」卸载旧记录。
5. **卸载与边界说明**：
   - 「已安装内容」里显示为「名称（通用 exe 引导）」，卸载会删除本次记录的新增文件/新建空目录并还原被覆盖或删除的文件备份；存档、游戏本体和未记录文件不动（`appcore/guided_ops.go:1379` `UninstallGuidedOnTarget`，`appcore/selective.go:59` `ListInstalledTargets`）。
   - 工具只能清理监控目录内的改动。安装器如果还写了注册表、系统服务、计划任务、系统目录或其它盘，**无法自动清理，做不到 100% 卸载干净**；确认弹窗和结果里都会明确提示。只在信任作者和下载来源时继续。
6. **测试与实测范围**：
   - `appcore/guided_test.go` 现有 19 个测试（新增通用识别/主安装器选择/MSI/文件夹/单 exe 安装器、快照登记与卸载还原、无改动不登记且提示监控范围外、安装器新建 mods 目录、存档与游戏本体跳过、普通 MOD 附带 vcredist 不误判等）；`go test ./... -count=1` 全过，Windows/Linux 交叉 `go vet` 与构建通过。
   - 真实包复测：原 5 个白名单 zip 逐一确认仍走精确哈希专属适配器；另外用 2 个非白名单真实 exe 包（`GTA-VI-Controller-Icons-v0.8.11-Windows-x64.zip`、`GTA6-Kurdish-Setup.exe`）核对识别、自动选中安装器、解包到缓存并用测试用假运行器完成「安装→登记→卸载还原」；没有在 Linux 构建环境里真正点击 Windows GUI/UAC 或运行这两个 exe，Windows 实机交互仍需你在 Windows 上点一遍确认。
   - 版本号同步为 `v2.0.0` / `v2.0.0-Linux` / `2.0.0.0`。

## v1.9.9 更新（官方安装器 MOD 引导安装 + 一键卸载还原）

1. **5 个带官方安装器 / 官方部署步骤的热门 MOD 现在能通过工具安装了**：

   | MOD | 版本 | 官方方式 | 工具怎么处理 |
   |---|---|---|---|
   | Spotify Radio | v2.0.1 | `SpotifyRadioSetup.exe` | 备份 runner 目录 → 打开官方安装器 → 用户选 runner 安装 → 检测 `spotifyradio` 运行文件并登记；卸载时打开官方安装器点 Uninstall，再清理记录文件并还原备份 |
   | Real Car Logos | v2.3 | `logos-installer.exe` 黑框 | 快照 `mods` 与旧 carswap 备份 → 打开官方黑框安装器 → 用户按提示输入游戏目录和 mods 目录 → 检测新生成/更新的 `carswap` 文件并登记；卸载时直接删除新增补丁并还原旧 carswap |
   | GTA6-UltraFix | 2027 Fix | 把 `.dll` / `.exe` 复制到游戏根目录，再以管理员身份运行 `UltraFix.exe` | 备份同名文件并部署到游戏根目录（拒绝覆盖游戏本体）→ UAC 提权启动 `UltraFix.exe`（不阻塞等待退出）→ 登记文件；卸载时删除新增文件并还原备份 |
   | 4PlayersCoop | v2.2.0 | 整包解压进 `Vodka-Continued` 1.1.3 目录 | 校验目录内 `vodka-continued.exe` → 整包部署到该目录（先备份同名文件，不动宿主 exe）→ 登记所有文件；提示用 `Play-Coop.cmd` 启动；卸载时完整删除部署文件并还原备份 |
   | GTA VI Rich Presence | v2.0.3 | 运行官方 `install.cmd` 黑框 | 快照本地 AppData 的 `GTA6-Discord-RPC`、开始菜单启动项/快捷方式和 VISE scripts 目录 → 打开官方黑框安装脚本 → 检测桥接文件并登记；卸载时先隐藏执行 `--stop`，删除启动项、AppData 文件、VISE 脚本并还原备份 |

2. **严格白名单，只有原始发行包才走引导**：按压缩包的精确 SHA-256 识别，5 个包的哈希内置在 `appcore/guided.go:54-172`；同名但哈希不对（改包、二次打包、解压后的文件夹）会被明确拒绝为「不是已认证原始发行包」，不会按普通 MOD 硬装，也不会运行里面的 exe。未知包/普通 MOD 的 exe 拦截规则不变；Linux 版识别到白名单包时提示仅 Windows 支持。
3. **先确认再打开官方安装器，不静默运行**：Windows 第 3 步导入白名单包会自动勾选，第 4 步点「一键安装」先弹确认框（目标目录、官方步骤、风险提示），点「是」后才启动官方安装器；普通 MOD 与引导 MOD 同时勾选会提示分开安装。官方安装器通过 Windows `ShellExecuteExW` 打开，控制台安装器有可输入的黑框；UltraFix 的 UAC 提权不会卡住安装流程。
4. **装完自动检测并登记到「已安装内容」**：安装前后对目标目录做快照对比（size / mtime / 可选 SHA-256），只有本次官方安装真正写入/更新了关键文件才认为成功（`appcore/guided_ops.go:837` `guidedVerifyInstalled`）；检测不到、用户取消安装或原本就是手动旧版不会假成功，并会自动撤销本次检测到的改动。登记的引导项会出现在「已安装内容」，Kind 为 `guided`，可勾选后点「卸载选中」。
5. **一键卸载 / 卸载选中都支持清理与还原**：`appcore/guided_ops.go:1200` `UninstallGuidedOnTarget` 删除记录的新增文件、还原被覆盖/删除的原文件备份、清理本次创建的空目录；`guidedProtectedPath` / `guidedProtectedRel` 保护 `game_scarlett_master.exe`、`.sav` / `.save` 和 saves / savegames / profiles 目录；不碰存档、启动器本体和未记录文件。Spotify Radio 卸载会打开官方安装器请用户点 Uninstall；如果用户直接关掉窗口没有点 Uninstall，工具检测到主 `.asi` 仍在会中止清理并保留记录和备份，不会删掉官方恢复清单导致电台资源还原不了；确认官方卸载完成后再清理剩余记录文件。其余 4 个直接按记录清理/还原，不要求用户手动删文件。`appcore/selective.go:59` `ListInstalledTargets` 合并引导记录并从普通 mods 扫描中隐藏重复项；`appcore/uninstall_all.go` 在清空 mods 前先卸载所有引导记录。
6. **自动识别 `vodka-continued.exe`**：第 2 步新增 Vodka-Continued 目标（`appcore/launcher.go:530/611`），供 4PlayersCoop 选择。
7. **验证与版本同步**：`go test ./... -count=1` 全部通过（新增 `appcore/guided_test.go` 共 14 个引导流程/安全测试）；5 个真实发行包已逐一核对 SHA-256、解包并验证关键安装器文件；Linux 与 Windows 交叉编译、`go vet` 通过。官方 GUI 安装器点击/UAC/启动项等 Windows 实机交互仍需在 Windows 上实际走一遍确认（本构建环境为 Linux 云主机，未做实机点击）。版本号同步为 `v1.9.9` / `v1.9.9-Linux` / `1.9.9.0`。

## v1.9.8 更新（热门 MOD 兼容性修复）

1. **单文件 MOD 真正可安装**：直接导入单个 `.asi` / `.luau`（如 `show-me-the-logos.asi`、`nofilter.luau`）不再在安装时被当成压缩包打开报“不支持的压缩包格式”；单个 `.luau` 脚本按 VISE 规范落到 `scripts/<文件名>` 根目录。关键实现：`appcore/mod.go:43` `singleFile`、`:127` 单文件加载标记、`:1308` 单 `.luau` 落点；`appcore/mod.go:226` `openSourceEntry`；`appcore/install.go:1367/1437` 单文件写入与回滚分支；`appcore/conflicts.go:83` 单文件冲突指纹；`appcore/install.go:200` 单文件 SHA-256。
2. **自动识别 VISE 运行目录布局**：包内直接带 `mods/` + `packages/`（如 SuperGTA）或 `mods/` + `plugins/` + `scripts/`（如 ViceLiving）时，按原路径原样写入，不再误改写成 `loose/...` 或 `plugins/packages/...`；包内 `setup/` 自带安装器、`link/` 示例片段和非运行文档自动跳过。关键实现：`appcore/mod.go:767` `hasViseRunnerLayout`、`:785` `analyzeViseRunnerPackage`、`:822` `viseLayoutMappings`；`appcore/vise.go:708` `ViseModMappings` 对 `vise_layout` 直接保留原映射。
3. **剥掉 `files/` 包装层、放宽大包文件数**：包内多套一层 `files/`（如 `files/drivehud.dll`）会剥到 `drivehud.dll` 并装进 `mods/drivehud.dll`；单包文件数上限从 20000 提到 50000（ViceLiving 的 20015 个文件可正常导入安装）；根目录 `INSTALL.txt`、`SHA256SUMS`、`*.sha256` 等识别为说明/校验文件不写入。关键实现：`appcore/mod.go:28` `maxModFiles`、`:528` `files` 容器剥离、`:1112` `isRootDoc`。
4. **冒充普通 MOD 的启动器宿主直接说清楚**：4PlayersCoop 这类整包替换 Vodka-Continued 启动器、需要运行 `vodka-coop.exe` 的包会明确提示不支持自动安装，不再误当 SH 包装进 `plugins/`；exe / bat / cmd / ps1 安全拦截保持不变。关键实现：`appcore/mod.go:568-576`。
5. **验证与版本同步**：`go test ./... -count=1` 全通过，新增 `appcore/vise_compat_fix_test.go`；重新下载 20 个此前实测的真实热门包逐个核对，可全自动安装并卸载的从 9 个提升到 14 个（新增 DriveHUD、SuperGTA、ViceLiving、nofilter、show-me-the-logos 5 个；14 个均通过安装→核对落盘→卸载→确认无残留）。版本号同步为 `v1.9.8` / `v1.9.8-Linux` / `1.9.8.0`。

## v1.9.7 更新（加密压缩包导入弹框输密码 / 安全校验再升级）

1. **带密码压缩包直接弹框输入，自动解压继续导入**：不需要先手动解压。导入时一旦识别到加密，Windows 会弹出密码框（密码遮罩、错误可重输、最多 5 次、可取消），Linux 网页同样弹密码框并自动重试。支持 ZIP 的 ZipCrypto 传统加密和 WinZip AES（128/192/256）、7z 的头加密与仅数据加密、RAR 的文件加密与头加密。核心实现：`appcore/archive_password.go:25` `ArchivePasswordError`、`:96` `openEncryptedZipEntry`、`:127` `openZipAESEntry`、`:252` `newZipCryptoReader`；`appcore/archive.go:404` `openModArchive`、`:524` `verifyPassword`、`:696` `openRarEntry`；`appcore/mod.go:104` `LoadModPackageWithPassword`。Windows：`ui_dialogs_windows.go:802` `askArchivePassword`、`:895` `loadImportedPackage`、`main_windows.go:1149`；Linux：`webapi_linux.go:1322` `passwordRequired` 返回、`web_linux/index.html:1464` `promptArchivePassword`、`:1504` `uploadModFiles` 自动重试。密码只保留在当前内存中的 MOD 条目里用于解压，不写入设置、不写日志、不上传网络。
2. **压缩包安全校验更严厉（直接拒绝，不再静默跳过）**：`appcore/mod.go:148` `archiveRawPathUnsafe` 拒绝路径穿越（`../`）、绝对路径、盘符路径、NTFS 冒号流、控制字符、Windows 末尾点/空格别名、CON/AUX/NUL/COM1 等保留设备名；ZIP / 7z / TAR 中的符号链接/硬链接、RAR 链接文件也直接拒绝；`appcore/mod.go:290` `loadModArchivePackage` 拒绝重复或仅大小写不同的文件名（防止大小写冲突覆盖）；`appcore/mod.go:991` `safeTargetRel` 同步收紧落点校验。
3. **拦截 Windows 可执行/快捷方式文件**：`appcore/mod.go:194` `isBlockedInstallFile` 会拦截 `.exe / .bat / .cmd / .ps1 / .vbs / .scr / .msi / .lnk / .url / .hta / .reg / .pif / .com` 等类型，绝不写进游戏目录并在导入提示里列出；如果压缩包只有这类文件，整个包直接判定为不可安装。`.asi / .dll / .lua / .luau / .js / .cs / .rpf` 等真正 MOD 文件不受影响。目录导入也会拒绝包含符号链接的文件夹。
4. **防解压炸弹**：`appcore/install.go:139` `modSizeLimitReader` 在真正解压写入时按实际字节数执行 8 GB 总上限（即使压缩包谎报元数据大小也会在超限时中止并回滚本次安装）。
5. **验证与版本同步**：新增 `appcore/archive_password_test.go`，覆盖 ZipCrypto / AES ZIP / 7z 头加密 / 7z 数据加密 / RAR 加密的无密码提示、错密码重试、正确密码导入安装，以及路径穿越、绝对路径、符号链接、大小写冲突、保留设备名、`.exe` 拦截、体积上限测试；Linux 版已实际启动并端到端验证加密包接口的「无密码→错密码→正确密码成功导入」。版本号同步为 `v1.9.7` / `v1.9.7-Linux` / `1.9.7.0`。

## v1.9.6 更新（省心一键流程：全格式压缩包自动拆包 / 自动切换加载器 / 同一 MOD 自动覆盖升级 / 一键卸载免手选）

1. **压缩包自动识别并拆到正确位置**：`appcore/archive.go:161` `detectArchiveKind`、`:364` `openModArchive` 支持 `.zip / .7z / .rar / .tar / .tar.gz / .tgz / .tar.bz2 / .tbz2 / .tbz / .tar.xz / .txz / .gz / .bz2 / .xz`，优先按文件头魔数判断，再按后缀；`.bin` 这类改名或无后缀的 zip 也能识别。`appcore/mod.go:97` `LoadModPackage` 导入即解析包内结构并自动判定落点（VH `mods/`、VISE `plugins/ scripts/ mods/stream/`、SH `shvi/plugins/ shvi/scripts/`），玩家不用手动解压或整理目录。tar/单文件压缩包采用惰性解压（只扫元数据，首次安装时解到临时目录，结束自动清理），仍保留 8 GiB 解压上限和路径穿越拦截；带密码压缩包会明确提示先解压。
2. **加载器冲突自动切换，不再让玩家先手卸**：`appcore/autoloader.go:237` `DetectInstallLoader` 返回 `AutoSwitchFrom`（`:16`）；`appcore/install.go:42` `AutoSwitchLoader`、`:604` 一键安装前若目标已装 SH / VISE / VH 与本次 MOD 要求不一致，先自动卸载旧加载器与旧 MOD（保留存档、游戏本体和启动器程序），再装新加载器和 MOD；Windows `main_windows.go:1643` `startInstallFlow` 会先弹「自动切换加载器」确认框说明将清理什么。
3. **同一 MOD 新版本自动覆盖升级，并清理旧版本残留**：`appcore/install.go:1239` `installModMappingsToDir` 按清单中的 `ModName` + `SHA256` 判断同 MOD 新版本，新版文件自动覆盖；`:1189` `removeStaleOwnedFile` 在新版装完后自动删掉旧版多出来、新版已不包含的文件（本地改过的文件保留并提示）。`appcore/conflicts.go` 中同 MOD 更新改为轻微提醒「自动更新同一 MOD」，同版本但本地被改过则提示「保留本地文件不覆盖」，不同来源严重冲突仍拦截。
4. **一键卸载自动识别加载器**：`appcore/autoloader.go:380` `AutoChooseUninstallLoader` 自动判断 VISE / SH / VH（混合或不确定时全清）；Windows `main_windows.go:2058` `startUninstall` + `:2076` `confirmAutoUninstall` 不再弹 VH/VISE/SH 三选一，只弹一次自动识别确认；未检测到加载器时会明确说明按 VH 模式清空所选 mods 文件夹。Linux `webapi_linux.go:2120` `handleUninstallAll` 支持 `loader=auto`，`web_linux/index.html:1710` `openUninstallAllConfirm` 同步改为自动确认。
5. **导入与已安装提示同步**：Windows / Linux 导入选择框、拖放提示、步骤说明都列出新增压缩包后缀；列表里已有同 MOD 的提示改为「同版本跳过，新版自动覆盖」；中英文词典同步补充。
6. **验证与版本同步**：新增 `appcore/automation_compat_test.go`（`TestLoadModPackageSupportsTarGzAndMisnamedZip`、`TestAutoUpdateSameModReplacesOldVersionFiles`（含旧版本残留自动清理断言）、`TestAutoSwitchLoaderCleansOldLoaderAndKeepsSaves`、`TestAutoChooseUninstallLoader`），`go test ./... -count=1` 全部通过；Windows / Linux 二进制重新构建。版本号同步：`main_windows.go:28`（`1.9.6`）、`webapi_linux.go:29`（`1.9.6-Linux`）、`web_linux/index.html:348`（`v1.9.6-Linux`）、`winres/winres.json`（`1.9.6.0`）。

## v1.9.5 更新（热门 MOD 兼容性：自动识别 VISE / 保留皮肤资源 / VISE 勾选卸载）

1. **VISE 插件不再漏判**：`appcore/autoloader.go:53` `captureRawLoaderHints` 新增 `bin/plugins` / `bin/scripts` 目录结构识别（`:27` `hasViseBinSubdir`、`:39` `stripOneHintTop`），并扫描 `.asi` 中的 `vise_core_*` / `vise_plugin_init` 导入标记（`appcore/mod.go:807` `packageEntryContains`）。Vice Wars（`TurfWar.asi`）和 Flying Cars（`bin/plugins` + `bin/scripts`）会自动判定为 VISE 并安装官方 VISE 与 `vise-luau`，不再误按 VH 写入导致不加载。
2. **VISE 下的原生 DLL MOD 保留在 `mods/`**：`appcore/vise.go:685` `isViseNativeDLLPackage`、`:708` `ViseModMappings` 只把 `.asi` / 脚本送进 `plugins/`、`scripts/`；像 Companion Pets 这种纯 `.dll + .ini + 数据` 的 MOD 仍写入 `mods/`，由 ViceHook 兼容层加载，不会误塞进 `plugins/`。
3. **保留 `mods/` 外的皮肤/模型资源**：`appcore/mod.go:289` `stripModsWrapper`、`:423` `analyzeModPackage` 不再把压缩包根目录外的 `.glb/.gltf/.fbx/.obj/.blend/.character` 当说明文件丢掉；SpeedForce 的 `Skin/the_flash_rigged.glb` 与 `Skin/README.md` 会保留到 `mods/speedforce-1_3/Skin/` 并在日志提示（本体的 `SpeedForce.asi/.ini/lang/sounds` 全部按 `mods/` 落点安装）。`.glb` 皮肤需按作者说明用 VicePeds Importer 转换后才会换角色，不转换不影响 MOD 主体运行。
4. **VISE 安装也支持「已安装内容」列表和「卸载选中」**：`appcore/selective.go:53` `ListInstalledTargets` 读取 VISE 清单列出前置与各 MOD（不在 folders 扫描里重复），`:438` `uninstallSelectedFromTarget` 支持只卸载勾选的 VISE MOD、或只卸载 VISE 前置并恢复原来的 `xinput1_4.dll` 备份、保留存档和未勾选 MOD。
5. **验证与版本同步**：新增 `appcore/popular_mod_compat_test.go`，覆盖 VISE 导入标记、`bin/` 布局、原生 DLL 保留在 `mods/`、SpeedForce 皮肤保留、VISE 勾选卸载与前置备份恢复；用 5 个实际压缩包（SpeedForce、Vice Wars、Companion Pets、IMZ Map Editor、Flying Cars）核对落点，`go test ./...` 通过。版本号同步：`main_windows.go:28`（`1.9.5`）、`webapi_linux.go:29`（`1.9.5-Linux`）、`web_linux/index.html:348`（`v1.9.5-Linux`）、`winres/winres.json`（`1.9.5.0`）。

## v1.9.4 更新（修复切页残影 / 边缘重叠）

1. **修复切页后右侧/底部多层残影和重复边框**：`main_windows.go` `slidePageIn` 每帧对 `ui.content` 的重绘（`:529`）、`showPage` 动画结束对主窗口的整窗重绘（`:623`）、`relayoutWindow`（`:476`）以及 `mw.SizeChanged`（`:170`）全部补上 `RDW_ERASE` 并统一为 `RDW_ERASE|RDW_INVALIDATE|RDW_ALLCHILDREN|RDW_UPDATENOW`，先擦除滑走页面留下的旧像素再重绘，打开工具和切换步骤后不再出现边缘重影。
2. **版本同步**：`main_windows.go:28`（`1.9.4`）、`webapi_linux.go:29`（`1.9.4-Linux`）、`web_linux/index.html:348`（`v1.9.4-Linux`）、`winres/winres.json`（`1.9.4.0`）、README / README-Linux / 使用说明、SHA256SUMS 全部更新；Windows 与 Linux 二进制重新构建。

v1.9.2 更新（中英文切换：默认中文，右上角 EN / 中文 按钮，Windows 原生界面 + Linux Web UI 同步）：

1. **Windows 原生界面全量中英文切换**：默认中文；右上角新增「EN」按钮（30px 高，不拉伸），点击后窗口标题、步骤标签（Step X / 4）、侧栏品牌（GTA6 Mod Tool）、四步页面标题/说明/按钮/提示、操作状态、已安装内容摘要、文件与确认弹窗、运行日志都切为英文，按钮变「中文」可切回。语言写入 `%LOCALAPPDATA%\GTA6ModInstaller\settings.json` 的 `lang` 字段，重启保持。
   - 实现：`appcore/settings.go` 新增 `Lang`；`i18n_windows.go:28` `tr()`（约 430 条精确词典 → `enTemplated` 正则模板（支持 `%s/%d/%v`）→ 长词片段替换）、`:59` `trLines`（日志按行翻译）、`:106` `msgBox`（统一翻译弹窗标题/正文）、`:117` `appBrandTitleT`、`:155` `toggleLanguage`。
   - 布局与文本：`ui_layout_windows.go:87` `newTitleBlock` 右侧语言按钮用 76px 宽的 VBox 包一层，保证固定 30px 高、不被横向布局拉成方块；`ui_kit_windows.go` `drawTextPx`/`measureTextPx` 入口统一 `tr()`；`main_windows.go:1581` `appendLogLine` 与 `refreshLogView` 使用 `trLines`；`ui_sidebar_windows.go` 品牌绘制改用 `appBrandTitleT()`；英文按钮/副标题按宽度缩短并实机核对无截断。
2. **Linux Web UI 运行期 DOM 翻译**：`web_linux/index.html:373` 右上角固定 `#langToggle`；默认中文，点击后整个页面、弹窗、toast、placeholder/title/aria-label 都切英文，`localStorage` 键 `g6_linux_lang` 持久化；`:394` `EN_DICT` 精确词典 + `EN_TEMPLATES`（模板参数递归翻译，解决 `ASI 插件（ViceHook）`、启动标题等嵌套中文）+ 长词片段替换；`:411` `translateCore`、`:491` `applyLang`、`:497` `toggleLanguage`、`:502` `MutationObserver` 自动翻译后续动态文本并可用 WeakMap 还原中文。`#toastRoot` 下移到 64px 避开右上角按钮。
3. **验证与版本同步**：Windows 实机验证中英切换、重启持久化、步骤 1→4 与日志全部英文、切回中文恢复；Linux 在 VM 用 Playwright + Chromium 全流程验证默认中文、切英文无残留中文、切回中文、刷新后保持语言。版本同步：`main_windows.go:28`（`1.9.4`）、`webapi_linux.go:29`（`1.9.4-Linux`）、`web_linux/index.html:348`（侧栏 `v1.9.4-Linux`）、`winres/winres.json`（`1.9.4.0`）、README / README-Linux / 使用说明全部更新；`go test ./...` 通过。

v1.9.1 更新（未勾选「卸载选中」必须提示 + 页面滑入动画 + 窗口图标同步）：

1. **「卸载选中」没勾选任何项目时不再静默：**
   - 以前没有勾选时按钮直接置灰，点了没反应也没提示，玩家容易以为工具坏了。现在 `main_windows.go:1472` 把按钮启用条件改为 `!busy && hasTargets`（只要求第 2 步选了启动器且已安装列表有内容），点击后由 `installed_windows.go:887` `startSelectiveUninstall` 统一校验：`len(targets)==0` 弹窗「还没有勾选启动器」，`len(rows)==0` 弹窗「还没有勾选要卸载的项目」（正文写明「没有勾选任何项目时不会删除任何文件」），直接返回，不执行删除。
   - GTA6 原本在未勾选时不会删除任何文件，本次补上明确弹窗提示；确认后的删除仍只处理勾选项并移入回收站，前置/存档/游戏本体不动。
   - Linux 版 `web_linux/index.html:893` 同步把 `#btnSelective` 的禁用条件改为 `busy || !hasTargets`，未勾选点击由 `openSelectiveConfirm`（`:1610`）弹 toast「请先在下方勾选要卸载的项目」，不发送卸载请求。
2. **左侧步骤切换加丝滑横向滑入动画（Windows + Linux）：**
   - Windows：`main_windows.go:500` `slideInPage`、`:586` `showPage`，与 RDR2 工具同构：先切可见性再冻结重绘，10ms 轮询新页面实际布局完成后按方向从右/左侧滑入，230ms ease-out cubic，结束时 `RedrawWindow(RDW_INVALIDATE|RDW_ALLCHILDREN|RDW_UPDATENOW)` 整页重绘防残影；快速连点用递增 `pageAnimSeq` 取消旧动画，超时/异常解除冻结照常显示。
   - Linux：`web_linux/index.html` 新增 `@keyframes pageSlideFromRight/pageSlideFromLeft` 与 `#page.anim-right/anim-left`（`.24s cubic-bezier(.22,1,.36,1)`），`setPage`（`:569`）按上一步方向切换 class 并重排触发动画，切换后主区域回到顶部。
3. **版本同步**：Windows `appVersion = "1.9.1"`（`main_windows.go:28`）、Linux `linuxVersion = "1.9.1-Linux"`（`webapi_linux.go:29`）、`web_linux/index.html:341` 侧栏版本号、`winres/winres.json`（`1.9.1.0`）、README / README-Linux / 使用说明全部更新；Windows 与 Linux 二进制重新构建。`go test ./...` 通过；Windows 实机验证步骤 1→3→4 切换动画和页面完整显示。

v1.9.0 更新（卸载选中的 MOD 真删干净 + 已有 MOD 自动登记 + 同名配置/日志归组）：

1. **修复「卸载选中」后 MOD 文件还在**：
   - 以前安装 MOD 时，如果目标 `mods` 文件夹里已经存在同名文件（例如玩家以前手动装过，或者工具外复制进去的），`installModMappingsToDir` 会整包判「已存在」直接跳过，但不会写入卸载记录；之后卸载只按安装记录删除，结果删 0 个文件还提示没有可删内容，文件留在目录里。
   - 现在 `installModMappingsToDir`（`appcore/install.go:1153`）在全部已存在时逐个比对 SHA-256：与安装包内容一致的文件记入 `ModInstallResult.AdoptedFiles`（`:1204` / `:1210`，字段在 `:49`），VH / VISE / SH 三条安装路径都会把它们登记到各自 manifest（`appcore/install_rpf.go`、`appcore/scripthook.go:549`、`appcore/vise.go:732`、`appcore/manifest.go:101` `hasPath`），安装结果会写明「已登记 x 个同内容文件为已安装（可勾选卸载）」。
   - 内容不同的文件（例如玩家自己改过的 `.ini` 配置）不会被登记，卸载时继续保留；相同内容的 `.asi/.ini` 等则会像正常安装的 MOD 一样被「卸载选中」删除。
2. **自动识别已有 MOD 更完整：同名配置/日志归到同一个 MOD**：
   - `appcore/inventory_scan.go:82` `scanModsDirInventory` 重写顶层文件归组：按 basename 把 `SuperMod.asi` + `SuperMod.ini` + `SuperMod.log` 这类同名文件合成一个可勾选 MOD 项（`fs:file:supermod.asi`），有同名文件夹时继续用 `fs:dir:<name>` 组合；勾选卸载会把它们一起删掉，不再把 `.ini/.log` 丢到「日志与配置」里单独留下。
   - 没有任何同名 MOD 主文件的日志/配置（如 `ViceConsole.log`、`ViceHook.ini`）仍归在「日志与配置」项，不误删。
3. **版本同步**：Windows `appVersion = "1.9.0"`（`main_windows.go:27`）、Linux `linuxVersion = "1.9.0-Linux"`（`webapi_linux.go:29`）、`web_linux/index.html` 侧栏版本号、`winres/winres.json`（`1.9.0.0`）、README / README-Linux / 使用说明全部更新；Windows 与 Linux 二进制重新构建。

v1.8.4 更新（VISE / SH 隐藏 VH 组件区后加明确提示卡片）：

1. **隐藏区改成一句人话提示**：选 VISE 或 SH 时，原来 VH 组件列表的位置不再留白，而是显示一张带边框的提示卡——标题「无需额外勾选：VISE 自带整套组件，点确定一键装全」（SH 对应「SH 自带整套运行库」），下面写明「下面没有复选框是正常的，不是用不了；VH 专属组件已隐藏避免冲突，点确定一键装全」，避免玩家误以为界面坏了或按钮用不了。
2. 顶部说明同步改为「已选择 VISE：官方完整 Runner 包，自带核心和脚本支持」/「已选择 SH：内嵌 ScriptHook VI 0.8.1，自带运行库和 trainer」；切回 VH 时提示卡自动隐藏、完整组件列表恢复。弹窗高度按提示卡自动适配（VISE 约 404px、SH 约 438px），仍保持紧凑居中。
3. 关键改动：`ui_dialogs_windows.go` `choosePrereqComponents` 新增 `wholeHint` 提示卡面板（`wholeHintTitle` / `wholeHintDesc`），`syncLoader` 切换时控制显隐与文案并把高度基数从 `270` 调为 `332`；Windows 实机验证 VISE / SH 两种提示完整显示、VH 布局保持不变，`go test ./...` 与双平台 `go vet` 通过。

v1.8.3 更新（「只装前置」弹窗紧凑排版 + 长说明完整换行）：

1. **只装前置弹窗改紧凑布局**：选 VISE / SH 时隐藏 VH 组件区后，窗口高度会按当前内容自动收缩并保持居中（VISE 约 342px、SH 约 376px，不再是固定 820px 留一大片空白）；切回 VH 自动恢复完整高度，宽度保持 700px 不变。
2. **说明文本完整显示**：底部说明和 VH 选项说明改为按显示宽度自动折行并动态调整标签高度，VISE / SH 的超长说明以及 Kerosene、WorldSmith 两行过长的说明不再被右侧截断；窗口高度计算同步计入折行后的行数，按钮不会被挤出窗口。
3. **弹窗标题更准确**：改为「选择要安装的加载器与前置组件」，VISE / SH 也能对得上。
4. 关键改动：`ui_dialogs_windows.go` 新增 `dialogNoteUnits` / `wrapDialogNote` / `dialogNoteHeight` 手动折行与高度计算，`choosePrereqComponents` 的 `resizeLoaderDialog` / `syncLoader` 动态调整窗口尺寸，`addOption` 支持选项说明折行并累计 `vhExtraHeight`；Windows 实机验证 VISE / SH / VH 三种弹窗排版正常，`go test ./...` 与双平台 `go vet` 通过。

v1.8.2 更新（「一键卸载前置+MOD」全部清掉 + 只装前置弹窗修复 + .cs / .luau 后缀规则）：

1. **新增「一键卸载前置+MOD」按钮**：放在「一键安装」后面的第二个大按钮，真正的全部卸载——不用再选 VH / VISE / SH，直接清空所选启动器 `mods` 文件夹里的前置、全部加载器和 MOD，同时清理本工具记录的 VISE 文件并恢复安装前备份、清理 SH 运行库和 SH 模式 MOD 文件；存档、游戏本体和启动器程序本身不动。原有「一键卸载」（按所选加载器清理）和「卸载选中」保持原样。
   - 核心逻辑 `appcore/uninstall_all.go`（`UninstallEverything`，通过 `UninstallAll` 传入 `Loader: appcore.UninstallLoaderAll` = `"all"` 分发）；`appcore/uninstall_wipe.go` 的 `uninstallFromTargetWipeOpts` 在 VISE 已恢复 `xinput1_4.dll` 时跳过 loader 删除，避免误删原备份；`appcore/uninstall.go:48` 注册全卸载分发。
   - Windows：`main_windows.go:328` 按钮、`:1898` `startUninstallEverything`、`:1970` 完成分支；`ui_dialogs_windows.go:655` `confirmUninstallEverything` 一个确认框列出 mods 目录和 VISE 程序目录。
   - Linux：`web_linux/index.html` 新增 `#btnFullUninstall` 和 `openUninstallEverythingConfirm`，请求 `/api/uninstall/all` 带 `loader:"all"`；`webapi_linux.go` `handleUninstallAll` / `finishUninstallAllLocked` 增加全卸载日志、完成状态和标题。
2. **修复 Windows「只装前置」弹窗勾不了**：选 VISE 或 SH 时不再把 VH 专用组件（3 个必装核心、ViceJS、ViceModSdk、Vicerpf、ViceMenu、Kerosene、WorldSmith）显示成灰色勾不动的行，而是直接隐藏整个 VH 组件区，只显示该加载器自己的说明；切回 VH 时 3 个必装核心保持锁定勾选，其余可选组件正常可勾。Linux 原本就按面板切换，保持一致。
3. **后缀规则补齐**：纯 `.cs` 包现在会被识别为脚本并强判 **SH**（写入 `shvi/scripts/csharp/`）；包含 `.luau` 的包会明确排除 SH（SH 不支持 Luau），目标已装 SH 时直接拦下并提示改用 VH / VISE；同一包同时带 SH 结构和 `.luau` 判冲突拒绝。`appcore/autoloader.go` `captureRawLoaderHints`、`appcore/mod.go` `analyzeModPackage` / `scriptExts`。
4. 测试：新增 `appcore/uninstall_all_test.go` 覆盖“SH 运行库 + 手动 MOD + 存档”全卸载保留存档、VISE 全卸载恢复原 `xinput1_4.dll` 且保留用户插件与存档；`appcore/autoloader_test.go` 新增 `.cs` 自动 SH 并落盘 `shvi/scripts/csharp`、`.luau` 排除 SH 及已装 SH 拦截；`go test ./...` 与 Linux/Windows `go vet` 通过。

v1.8.1 更新（一键安装自动识别加载器 + 前置弹窗逐行加框）：

1. **一键安装不再让玩家手动选加载器**：导入并勾选 MOD 后点「一键安装」，工具按包内真实结构和目标已装加载器自动判定 VH / VISE / SH，不再弹加载器选择框。
   - 包内有 `vicemod.json`、`vicerpf-mod.json`、`data/vicerpf-mod.json`、LML/forge9/openrage 清单、`loose/`、模型/贴图资源或 `.rpf` → 自动选 **VH**；包内有 `shvi/` 目录或 `ScriptHookVI.dll` → 自动选 **SH**；包内有 `vise.ini`、`vise_core.dll`、`vise-bundle.json`、`vise/`、`mods/stream/`、`plugins/vise-*` → 自动选 **VISE**。
   - 目标里已经装了某个加载器且和 MOD 要求一致 → 直接沿用已装布局；目标已装 VISE 却勾选了必须 VH 的 RPF 包 → 直接拒绝并提示先「一键卸载」清理旧加载器，不会混装两个加载器。
   - 勾选多个 MOD 时若分别要求不同加载器（比如一个要求 VH、一个要求 SH）→ 拒绝并提示分开安装；目标里同时检测到多个加载器也拒绝。
   - 只有一个普通 `.asi` / 脚本、没有任何加载器专属结构时 → 自动按兼容面最大的 **VH** 安装，并在日志和结果里写明这是兜底选择，不假装是精确识别。
   - 自动识别核心：`appcore/autoloader.go`（`captureRawLoaderHints` 在剥离 `mods/` 包装前记录 SH/VISE 结构、`DetectInstallLoader` 判定并做冲突拦截、`AutoPrereqSelection` 只勾核心必装组件，不会自动装 Kerosene / WorldSmith / ViceMenu）；Windows `main_windows.go:1472` `startInstallFlow`、Linux `webapi_linux.go:1652` `handleInstallStart` 和 `:1594` `handleInstallPrepare` 都已接入。前端 `web_linux/index.html` 的 `prepareInstall` 在 `needDialog:false` 时直接开始安装。
2. **「只装前置」弹窗重新排版**：VH / VISE / SH 三张卡片下面加一条虚线分隔；虚线下方每一行（说明、核心文件、loader、可选组件、额外插件、底部说明）单独一个带边框的格子，不再散着飘在背景上。Windows `ui_dialogs_windows.go:18` `choosePrereqComponents` 与卸载加载器弹窗 `:303` 同样加虚线和边框；Linux `web_linux/index.html` 的 `.prq-divider` / `.prq-row` 样式同步调整。
3. 测试：新增 `appcore/autoloader_test.go` 覆盖 VH（钢铁侠类 ASI + loose 模型资源）、SH（`shvi/` 布局）、VISE（`vise.ini` + plugins/scripts 布局）、通用 ASI 兜底 VH、已装 SH 自动沿用、已装 SH 拒绝 VH 包、不同加载器 MOD 混选拒绝、自动选择 SH 后实际安装并按 `shvi/plugins` / `shvi/scripts` 落盘且保留存档；`go test ./...`、Linux/Windows `go vet` 通过。

v1.8.0 更新（ScriptHook VI 正式接入 + 内置 vicerpf 0.17.1 支持 RPF 数据重建包）：

1. **SH（ScriptHook VI 0.8.1）正式开放，不再禁用**：
   - 运行时来自官方 0.8.1 `mods-folder` 发行包（官方 GitHub 仓库已删，采用 LibertyCity 镜像原包，哈希与第三方记录一致），剔除 `.pdb` 调试符号后压缩为 2.8 MB 内嵌进程序：`appcore/scripthook.go:26` 常量与 SHA-256、`:33` `//go:embed assets/shvi-runtime-0.8.1.zip`、`:69` `loadScriptHookPayload` 每次安装前校验整包 SHA-256 和必要文件；不再依赖任何在线下载，也不会因为官方仓库被删而装不上。
   - `appcore/scripthook.go:265` `InstallScriptHookToTarget` 把 `ScriptHookVI.dll`、`shvi/` 运行库、trainer、Lua/JS/.NET 插件写进所选启动器的 mods 文件夹；安装前若同一目标已装 VH（`ViceHook.dll` 等）或 VISE（runner 目录），会直接拒绝并提示先卸载，避免双加载器冲突；遇到别人放的不同版本 `ScriptHookVI.dll` 不覆盖，保留已有文件；失败自动回滚。
   - `appcore/scripthook.go:431` `ScriptHookModMappings` / `:523` `InstallScriptHookMod` 按 SH 规范落盘：`.asi` 插件和随附配置 → `shvi/plugins/`，`.lua` → `shvi/scripts/lua/`，`.js` → `shvi/scripts/js/`，`.cs` / `.dll` → `shvi/scripts/csharp/`；Luau 脚本跳过并提示改用 VISE；loose / RPF 资源包会警告 SH 本体不加载，建议改用 VH 或 VISE。只装前置只装 SH 本体；进游戏按 **F4** 开 trainer。
   - 卸载 `appcore/scripthook.go:580` `UninstallScriptHook`：只删除哈希仍与安装记录一致的 SH 文件，用户改过的文件、用户自己的文件、`saves/` 等存档一律保留；日志可清理，空目录才删。没有安装记录不删任何文件。
   - Windows `ui_dialogs_windows.go:18` / `:303` 和 Linux `web_linux/index.html:1389` / `:1421` / `:1524` 的三选框已全部放开 SH，安装与一键卸载都按 VH / VISE / SH 分开处理；Linux `webapi_linux.go:1652` / `:2125` 与 Windows `main_windows.go:1472` / `:1861` 的冲突预检、日志、结果提示都区分 SH（`appcore/conflicts.go:157` `AnalyzeScriptHookInstallConflicts`）。
   - 测试：`appcore/scripthook_test.go` 覆盖内嵌包校验、只装前置、重复安装幂等、SH MOD 映射、Luau 跳过、与 VH/VISE 共存拦截、严重冲突拦截、卸载保留用户文件与存档；并在 Linux 版真实启动后通过 API 走通「SH 一键安装 + MOD」和「SH 一键卸载」全流程。

2. **内置官方 vicerpf 0.17.1，支持 `vicerpf-mod.json` RPF 数据重建包（VH 模式）**：
   - 官方 `vicerpf-v0.17.1-windows-x64.zip`（SHA-256 `67faf3a5…af6aa`）与 `vicerpf-v0.17.1-linux-x64.tar.gz`（SHA-256 `67f6cfe5…4f12`）里的 `vicerpf` 主程序与 MIT 许可证分别压缩内嵌：`appcore/rpf_asset_windows.go` / `rpf_asset_linux.go` 按平台只带对应版本（Windows 压缩后约 14 MB，Linux 约 15 MB）；`appcore/rpf.go:54` `ensureVicerpfBinary` 每次释放/复用都核对未压缩 exe 的 SHA-256，不匹配就重新释放，绝不执行来路不明的构建。
   - 扩大数据包识别：`appcore/mod.go:407` `analyzeModPackage` 现在识别 `vicerpf-mod.json`（根目录 / `data/` / 单层顶层目录）、`vicemod.json` + `data/vicerpf-mod.json` 混合包（ASI/脚本走普通映射，`data/` 交给 vicerpf，不再按 loose 复制），以及官方 vicerpf 直接支持的第三方包：openrage-mod/1（`mod.json`）、LML（`install.xml`）、forge9（`mod.toml`）；Keystone/HorizonMods 不冒充支持。
   - `appcore/rpf.go:281` `InstallVicerpfMod` 先用 `vicerpf mod check --json` 做不写盘预检（拒绝项、清单/文件名问题、跨版本警告都会报出来），再调用 `vicerpf mod install --json <游戏目录> <包> --mods <mods目录>`；vicerpf 内部 all-or-nothing，失败会恢复 mods 文件夹；工具**不会自动加 `--force`**，包标注适配其他游戏版本时按 vicerpf 的结果拒绝并说明原因；退出码 3 明确提示先关游戏/启动器。必须选中包含 `game_scarlett_master.exe` 的游戏目录，未选好会在调用前拦下。
   - 只有 **VH（ViceHook）** 会调用 vicerpf 重建 RPF；选 VISE 或 SH 安装这类包会直接报错并提示改选 VH（`appcore/install_rpf.go:22` `rejectRPFRebuildForLoader`）。`.zip` 直接交给 vicerpf，`.7z` / `.rar` 自动解到临时目录后处理；`appcore/install_rpf.go:49` `installVHModIntoDir` 统一处理 VH 的普通包、纯 RPF 包和混合包，并在安装清单里写入 `vicerpf_mod` 记录和游戏目录。
   - 卸载选中时 `appcore/selective.go` 识别 `vicerpf_mod` 记录并调用 `vicerpf mod uninstall`（`appcore/rpf.go:360` `UninstallVicerpfMod`）只删除该数据包、重建其他归档；VH 一键卸载仍是清空所选 mods 文件夹并保留存档，用户自己的文件和存档不动。
   - 测试：`appcore/rpf_test.go` 覆盖内嵌 vicerpf 释放/哈希修复、`mod check` 拒绝时不调用 install、`--json` 成功解析、退出码 3 提示、纯 RPF 包、第三方 LML/forge9/openrage 识别、VISE/SH 拦截、清单记录与按项卸载调用 `mod uninstall`；`appcore/mod_test.go` 更新为验证 RPF 数据不按 loose 复制。

3. **诚实边界**：这两项补完后，市面上常见的 VH ASI/脚本/Menu/loose、VISE、ScriptHook VI 插件/脚本、RPF 数据重建包以及 openrage/LML/forge9 数据包都能纳入同一套安装/预检/卸载流程；但带密码的压缩包、必须用 Keystone 框架的插件、HorizonMods 包、标注其它游戏版本且作者没更新兼容的包、或需要专门手工改游戏文件的 MOD，不会被强行安装。Linux 版内置的 vicerpf 0.17.1 官方二进制要求较新的 glibc（2.43）；系统过旧时会给出明确报错，Windows 版不受此影响。

v1.7.1 更新（直接导入 .7z / .rar 压缩包）：

1. **新增 .7z / .rar 压缩包直接导入，不用再手动解压或转 zip**：
   - `appcore/archive.go:52` `openModArchive` 统一读取 `.zip`、`.7z`、`.rar`（纯 Go：`github.com/bodgit/sevenzip`、`github.com/nwaples/rardecode/v2`，不依赖系统安装 7-Zip / WinRAR，也不调用外部 exe）。
   - 支持未压缩路径安全检查、文件数上限 20000、解压总大小上限 8 GB；`.rar` 支持 RAR4 / RAR5 / 分卷与固实（solid）压缩包的顺序读取；带密码的 7z/rar 不能自动解压，会明确提示「压缩包带密码，请先解压成文件夹再导入」。
   - `appcore/mod.go:187` `loadModArchivePackage` 让 7z/rar 和 zip 走同一套 MOD 识别、包装剥离（`mods/`、单一顶层目录等）、模型/角色资源分类、`vicemod.json` 解析流程。
   - `appcore/archive.go:139` `modArchive.Open` 统一供 `vicemod.json` 读取、`appcore/conflicts.go` 的 SHA-256 冲突预检、`appcore/install.go` 的实际写入和失败回滚使用；安装、冲突检测和卸载行为与 zip 完全一致。
   - 入口全部放开：Windows 导入文件框和拖入 `main_windows.go:949`、Windows 筛选文案、Linux `webapi_linux.go:1244` 上传接口、Linux 网页文件选择 `accept` 和拖放、`appcore/settings.go:41` `ScanDownloads` 扫描下载目录，现在都能直接识别 `.7z` / `.rar`。

2. 测试：新增 `appcore/archive_test.go`，用真实 7z、RAR4、RAR5、固实 RAR、含 `vicemod.json` 的 7z/rar、密码加密 7z/rar 样本，覆盖加载、路径映射、`vicemod.json` 解析、冲突指纹、实际写入文件内容、加密包报错；`go test ./...` 与 Linux/Windows `go vet` 通过。

v1.7.0 更新（VISE 加载器接入 + VH / VISE / SH 三选一弹窗 + 按加载器卸载）：

1. **VISE（VI Script Extender）正式接入**：`appcore/vise.go`。
   - 每次安装前查询 GitHub 官方仓库 `letilav0/VISE` 最新 release（当前实测 v1.2.2），只选择 `VISE-Runner-Bundle-*-windows-x64.zip`；`appcore/vise.go:150` `DownloadViseRelease` 下载并校验 GitHub 给出的压缩包 SHA-256，同时支持 gh-proxy / ghproxy 回退。
   - `appcore/vise.go:226` `loadVisePayload` 再逐个校验包内 `SHA256SUMS.txt`（核心 DLL、profiles、plugins、scripts、tools 等），校验不通过拒绝安装；不复制 `docs/`、`optional/kerosene.zip`、安装脚本。
   - `appcore/vise.go:444` `InstallViseToTarget` 把 VISE 核心装到启动器程序目录：覆盖前备份已有 `xinput1_4.dll` 为 `xinput1_4.dll.pre-vise.bak`（`vise_core.dll` / `ViceHook.dll` 同样备份）；保留已有 `vise.ini` 和用户自己的插件/脚本，不覆盖无关文件；失败自动回滚本次写入；写入 `.gtac6modinstaller` 的 VISE 安装清单记录每个文件哈希。
   - 一键安装选 VISE 时，`appcore/vise.go:684` `ViseModMappings` 把 MOD 按 VISE 规范映射：`.asi`/配置→`plugins/`，脚本→`scripts/`，loose/流式资源→`mods/stream/`；`appcore/install.go:881` `installWithVise` 执行前置 + MOD 安装；只装 MOD 会自动识别已安装 VISE 的启动器并沿用 VISE 布局。
   - VISE 的冲突预检使用同一套哈希比对，但按 VISE 映射路径检查（`appcore/conflicts.go` `AnalyzeViseInstallConflicts`），严重冲突照样取消不写文件。

2. **一键安装 / 只装前置弹窗升级为三个加载器选项**（v1.8.1 起「一键安装」改为自动识别、不再弹加载器选择框；「只装前置」仍手动三选一）：
   - Windows `ui_dialogs_windows.go:18` `choosePrereqComponents`、Linux `web_linux/index.html:1421` `openPrereqModal` 都先显示 **VH · ViceHook**、**VISE · VI Script Extender**、**SH · ScriptHook VI（当时暂未支持，v1.8.0 已开放）** 三张卡片，三选一。
   - 选 VH：沿用原前置组件勾选；选 VISE：显示 VISE 完整 Runner 说明，只装 VISE 官方包，一键安装时再写勾选 MOD；选 SH：v1.7.0 当时暂时禁用，v1.8.0 已正式开放。
   - Linux 后端 `webapi_linux.go:1652` `handleInstallStart` 同步校验 `loaderKind`，VISE 走 VISE 冲突预检与安装，SH 在 v1.8.0 接入。

3. **一键卸载也先选加载器，VH / VISE 分开处理**：
   - Windows `ui_dialogs_windows.go:303` `chooseUninstallLoader`、Linux `web_linux/index.html:1524` `openUninstallAllConfirm` 都先弹出三选框：VH、VISE、SH（SH 在 v1.8.0 开放），并显示当前所选启动器对应要清理的目录。
   - 选 **VH**：保持原行为——清空所选启动器 `mods` 文件夹，存档和游戏本体不动。
   - 选 **VISE**：`appcore/vise.go:760` `UninstallVISE` 只删除本工具 VISE 清单里记录且内容未被用户改过的文件（核心、自带插件、脚本、本工具装的 MOD）；用户自己加的插件、脚本、改过的配置、`vise.ini` 和存档一律保留；恢复 `xinput1_4.dll.pre-vise.bak` 等安装前备份；没有清单就不乱删任何文件。
   - Linux 接口 `webapi_linux.go:2059` 接收 `loader`，Windows `main_windows.go:1823` 传入所选加载器；卸载摘要分别显示「VISE 卸载完成」或 VH 的「一键卸载完成」。

4. 测试：`appcore/vise_test.go` 覆盖官方包下载校验、坏哈希拒绝、篡改 SHA256SUMS 拒绝、VISE 安装/备份/保留用户文件/MOD 映射/卸载恢复、VISE 冲突拦截、SH 拒绝；Linux 页面无头浏览器实测了「只装前置选 VISE」「一键安装选 VISE + MOD」「一键卸载选 VISE」三条流程。Windows 完成交叉编译与 vet，未在 Windows 实机点界面。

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
   - `IsSupportedSingleModFile`（`:673`）支持直接导入/拖入单个 `.asi`、`.js`、`.lua`、`.luau`、`.rpf`、模型资源文件（以及单文件 `.dll`）；`IsScannableSingleModFile`（`:686`）让「扫描下载目录」也能识别 `.asi` / 脚本 / `.rpf` / 模型资源单文件，不会把普通 `.dll`/`.txt` 当 MOD。Windows `main_windows.go:942` 导入框、Linux `webapi_linux.go:1186` `handleModImport` 与前端拖放/选择都已放开这些格式（`.7z/.rar` 也已支持直接导入）。
2. **一键安装 / 只装前置弹窗先选组件，避免自动乱装冲突**：
   - 弹窗仍按核心 + 可选组件逐项勾选；核心加载器为 ViceHook（VH），所有额外插件默认不勾，只有你勾了才会从官方源下载。
   - 新增可选 `Kerosene 菜单`（每次从 GitHub `ACDevkit/Kerosene` 官方最新版实时下载，自动匹配 larp / victory-darner 版本，并用官方 SHA256SUMS 校验）；新增可选 `WorldSmith 修改器`（每次从 GitLab 官方最新版实时下载并校验包内容）。两者都不内置旧包（`appcore/extras.go:227` `DownloadExtras`、`:433` `installKeroseneToTarget`、`:531` `installWorldSmithToTarget`）。
   - **Kerosene 与 ViceMenu 互斥**：弹窗里勾一个自动取消另一个，后端也会在下载前拦截（`appcore/install.go:430`），避免两个游戏内菜单互相冲突。
   - Windows 弹窗 `ui_dialogs_windows.go:18`（`choosePrereqComponents`，高度调整为 690×700）、Linux 弹窗 `webapi_linux.go:1538`（`buildPrereqDialog`）/ `web_linux/index.html:1353`（`openPrereqModal` 自动互斥）。
   - 下载进度映射调整为 ViceHook 2–50%、loader 50–58%、额外插件 58–76%、目标文件安装 78–99%；取消仍会中止全部请求并清理 `.part` 临时文件。
3. **能力边界说明（不吹 99%）**：这一版补上了角色/模型资源包、单文件导入和 Kerosene / WorldSmith 在线可选，但 VISE、ScriptHook VI、Menyoo 等其它加载器/修改器尚未接入，不能保证“市面所有 MOD 都能一键装完不冲突”；遇到它们时工具不会假装支持，仍按包内识别结果和提示处理。

v1.5.0 更新（前置组件可选 + 删除启动器保留存档）：

1. **点击「一键安装」或「只装前置」先弹出组件选择框**：新增模态弹窗「选择要安装的前置组件」（`ui_dialogs_windows.go:18` `choosePrereqComponents`，690×590）。
   - 必装核心锁定勾选、不能取消：`ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi`；所选启动器需要 loader（如 Vesper / GIMZZY / 原版 CNF-Larp）时，`xinput1_4.dll` 也锁定必装并装到启动器程序目录。
   - 可选组件：`ViceJS.asi`（默认勾选）、`ViceModSdk.asi`（默认勾选）、`vicerpf_mods.dll`（默认勾选；若当前所选 MOD 带 loose / RPF 资源需要它，则锁定必装、不能取消，后端也会在下载前校验并报错）、`ViceMenu.asi`（默认不勾，检测到 `Kerosene.asi` 时会提示二选一冲突）。
   - 点「取消」不会安装任何文件；点「确定，开始安装」或「确定，只装前置」后，按所选组件把对应文件装到每个所选启动器的 `mods`（loader 装到启动器程序目录），并仍按正确顺序安装。
   - 后端：`appcore/install.go:20` 新增 `PrereqSelection` 结构体，`InstallOptions.Prereqs` 为空时保留旧版默认逻辑；`install()` 内按 `sel` 过滤可选 payload（`:420` 起），取消勾选 `ViceMenu` 时不再主动写入、保留原有 `Kerosene.asi`，`vicerpf` 未勾选且 MOD 需要时下载前直接报错。前端 `main_windows.go:1478` `startInstallFlow` 在 `:1500` 调用选择框、`:1574` 传入 `Prereqs`。「只装 MOD」模式不弹此框。
2. **新增「删除启动器…」按钮和弹窗**：第 2 步底部在「手动指定 MOD 文件夹…」右侧新增「删除启动器…」（`main_windows.go:264`）。弹窗（`ui_dialogs_windows.go:173` `openLauncherDeleteDialog`）使用 `appcore.ListRemovableLaunchers`（`appcore/launcher_delete.go:207`）扫描所选游戏目录 + 本机常见 AppData 安装位置，列出识别的启动器（VODKA、LARP / CNF-Larp / GIMZZY、VIctory、ReVIctory、Bogdy's VIctory、darner、Vesper、Kovak、MiniXS 等），每项显示将删除文件数、保留存档项数和保留路径预览，可勾选多个一起删。
   - 点「删除所选启动器」或第 2 步行尾「删除」，都会弹出「确定 / 取消」确认框（`confirmLauncherDelete`，`ui_dialogs_windows.go:318`），明确提醒：点「确定」会把启动器的程序、配置和 `mods` 等文件从电脑硬盘上**永久删除（不可恢复）**；点「取消」什么都不动。
   - **只删启动器文件、绝不动存档**：`ExecuteLauncherDelete`（`appcore/launcher_delete.go:133`）改为递归删除启动器目录时跳过受保护存档目录/文件，不再整目录 `os.RemoveAll`。受保护目录（`isProtectedLauncherSaveDir`，`:232`）：`data`、`gamedata`、`game data`、`userdata`、`save`、`saves`、`savegame`、`savegames`、`savedata`、`profile`、`profiles`、`documents`、`appdata`、`saved`、`backupsaves`、名字含「存档」/「保存数据」或前缀 `save` 的文件夹（整棵子树跳过）；受保护文件（`isProtectedLauncherSaveFile`，`:257`）：`.sav`、`.save`、`.sg`、`.savgame`、`.profile`、`.slot`、名字含「存档」、前缀 `save`/`data`/`profile` 等。启动器旁边的存档文件夹（如游戏根目录 `saves`）以及 C 盘 / D 盘 / 其它盘里的存档都不会动；只扫描所选游戏目录和常见 AppData 安装位置的启动器，不会全盘乱删。
   - 成功后面板刷新并提示：`已从硬盘删除「VODKA」：删 3 个文件，保留 4 个存档项未动。`；失败弹错误框。新增单测 `appcore/launcher_delete_save_test.go`、`appcore/prereq_selection_test.go` 全部通过。
3. **界面小修**：第 2 步底部提示条缩短（`main_windows.go:611` `refreshLauncherNotice`），新增按钮后不再出现省略号截断；删除启动器弹窗底部存档保护说明拆成 3 行、高度 56px，完整显示不被右边界裁切。
4. **Windows 实机验收（v1.5.0，隔离用户目录 `user9` + 假游戏目录 `fakegame`）**：
   - 「删除启动器」弹窗列出 VODKA（删 3 个文件、保留 4 个存档项：`data`、`savegame.sav`、`saves`、`存档`）和 Vesper（删 2 个文件、保留 1 个：`data`）；勾选 VODKA 点「删除所选启动器」弹出确定/取消确认框（写明永久删除不可恢复、明确列出不删的存档保护范围）；点确定后磁盘上 `vodka.exe`、`vodka-config.json`、`mods\demo.asi` 被删除，`VODKA\data\slot1.dat`、`VODKA\saves\slot2.sav`、`VODKA\存档\进度.dat`、`VODKA\savegame.sav` 和游戏根目录 `fakegame\saves\beside.sav` 全部保留，界面提示删 3 个文件、保留 4 个存档项未动。
   - 第 4 步点「只装前置」弹出组件选择框；取消勾选 `ViceJS.asi`、`ViceModSdk.asi`，保留 `vicerpf_mods.dll` 勾选，点「确定，只装前置」后日志记录本次勾选 `ViceHook.dll、ViceLua.asi、ViceLuau.asi`，磁盘 `VODKA\mods` 只写入这 3 个文件，没有写入被取消的组件。
   - 旧版「一键安装」「只装前置」「只装 MOD」「卸载选中」「一键卸载」流程全部保留，原有单测全部通过，Windows 目标 `go vet ./...` 通过。

v1.4.2 更新（侧栏入口卡片改为深色侧栏配色）：

1. **「工具提供入口」卡片换成深色侧栏风格**：卡片底色改为与安全提示一致的 `colSidebarCard`、边框 `colSidebarLine`，标题 `colSidebarText`、网址与地球图标 `colSidebarSub` 浅蓝、图标底 `RGB(28,45,74)`；悬停时底色 `colSidebarHover`、蓝色描边、标题和地球变白；按下时更深一档。不再有突兀的白底。
2. 位置和大小不变：仍在左侧栏安全提示卡正上方；`ui_site_windows.go:17` 的 `drawSiteEntryPx` 改为上述深色配色。

v1.4.1 更新（调整「工具提供入口」位置）：

1. **「工具提供入口」从窗口右下角挪到左侧栏、安全提示卡正上方**：卡片外观保持原样（白色圆角卡、地球图标、标题 + 蓝色网址、外链箭头、悬停/按下高亮），宽度与安全提示卡对齐（侧栏内边距 14），点击仍用默认浏览器打开 `https://gtacxz.xyz`。
2. 移走原右下角 footer 后，右侧内容区不再预留 48px 底部横条，页面底部空间相应变多；侧栏缩放时入口卡与安全提示卡一起固定在底部随窗口高度重新定位。
3. 代码位置：`ui_site_windows.go:17` 的 `drawSiteEntryPx` 绘制卡片样式；`ui_sidebar_windows.go:93` 的 `siteRectRelPx` / `:110` 的 `insideSite` 计算位置与点击命中，`:24` 的 `newSidebar` 接收 `onSite` 回调，`:226` 在侧栏 paint 里画入口卡；`main_windows.go:170` 传入 `ui.openSite`。

v1.4.0 更新（界面重绘与缩放修复、工具提供入口、图标与进度小人）：

1. **文件属性里的旧网址全部清掉**：`CompanyName` 保持「GTA VI 查询站」，`LegalCopyright` 由 `© gtacxz.xyz` 改为 `© GTA VI 查询站`；版本资源升为 1.4.0（`winres/winres.json`），窗口标题同步 v1.4.0。
2. **新增「工具提供入口」小框**（v1.4.1 起位于左侧栏安全提示卡正上方，样式不变）：显示标题和蓝色 `https://gtacxz.xyz`，带地球/外链图标与悬停高亮；点击用系统默认浏览器打开网站（`openSiteURL`，不弹黑框）。
3. **修复拖拽缩放窗口时按钮重影、安全提示卡不动或消失**：
   - `mw.SizeChanged` 时调用 `RedrawWindow(RDW_INVALIDATE | RDW_ALLCHILDREN | RDW_NOERASE)` 强制整窗子控件重绘（`main_windows.go:157`）；
   - 所有自绘控件（侧栏、提示条、按钮、启动器行、MOD 行、清单/清单行、开关、进度条、网站入口）都调用 `SetInvalidatesOnResize(true)`，窗口一缩放就整块重画自己的背景；
   - 侧栏底部安全提示卡改为每次按窗口高度重算位置（固定 `Y + H - 92 - 14`），不再停留在旧位置，拉回来也不会消失。
4. **字体加大、更清晰不僵硬**：全局字号上调一档（品牌 13、页标题 16、卡片标题 11、正文/粗体 11、小字 10、日志 10、导航标题 11），标题副说明统一用 9 号灰色副标题；缩放时由系统 ClearType 重新渲染，不再有拉伸马赛克；卡片/按钮圆角、间距和文字基线一起微调（`ui_kit_windows.go`、`ui_layout_windows.go`）。
5. **提醒条右侧加自绘小图标（不用 emoji）**（`ui_icons_windows.go:34` 的 `drawNoticeIconPx`）：成功=绿圆白勾、警告=琥珀三角白感叹号、危险=红圆白叉、信息/中性=蓝或灰圆白 i；侧栏安全卡标题旁加自绘盾牌勾，两个小圆点也改为 GDI 自绘；网站入口带地球和外链箭头，全部是矢量绘制，任意缩放不糊。
6. **进度条端点上方加行走小人**（`installed_windows.go:179` `startWalking` / `:226` `stopWalking` / `:243` `paint`）：下载/安装/只装前置/只装 MOD 时，进度条上方沿进度填充端点（夹在轨道范围内）显示 20px 高的卡通小人，深色头发、蓝外套、浅色拉链、琥珀围巾，四帧摆臂迈步循环（125ms/帧）；开始进度时按钮行原位换成进度行，取消/完成/失败时停止行走并恢复按钮行，卡片高度固定 124 不再上下跳。百分比仍只保留进度条右侧一处。
7. **长文案与按钮宽度收尾**：第 2/3/4 步的提示条缩短到能完整显示，不再末尾省略；「手动指定 MOD 文件夹…」204px、「导入 MOD 压缩包…」176px、「扫描下载目录」124px、「← 上一步：导入 MOD」190px；「只装前置」副标题改「只补前置 + 加载器」，「只装 MOD」副标题改「只写 N 个 MOD，不重下前置」。
8. **Windows 实机分区验收（v1.4.0 测试构建）**：第 1–4 页都能正常渲染；右下角入口框在所有页显示；成功/信息提醒图标、侧栏盾牌安全卡正常；用 `MoveWindow` 在 1024×800 → 1180×900 → 1020×780 反复缩放（含下载过程中缩放）无按钮重影、安全提示不残留不丢失；触发「只装前置」后进度 3%→17%→41% 时肉眼可见小人沿进度端点行走，点取消后动画立即停止、按钮行和「已取消」提示恢复，1020×780 下第 4 页全部卡片/日志/footer 都在窗内。

v1.3.9 更新：

1. **Windows 文件属性里的「公司」名称改为「GTA VI 查询站」**：版本资源 `CompanyName` 由原来的网址 `gtacxz.xyz` 改为 `GTA VI 查询站`（GTA 和 VI 之间保留空格）；文件说明、产品名称、版权等其它属性不变。
2. 功能与 v1.3.8 完全一致，仅重新生成 exe / 发布包。

v1.3.8 更新（下载取消与清理；进度百分比只留一个；ViceHook 多源并发下载加速）：

1. **进度条右侧新增「取消」按钮**：安装 / 只装前置 / 只装 MOD 时，进度条右侧显示红框「取消」。点取消后立即中止全部网络请求（并发下载的每个源都会取消），正在写的所有 `.part` / `.partN` 临时文件当场删除，进度条和取消按钮马上收起；已经校验通过放进正式缓存的安装包、以及此前已写入游戏目录的文件不会自动回滚，提示条会写明这一点。
2. **百分比只保留一处**：原来状态文案里会带一个「正在下载…29%」，进度条右侧又画一个「28%」，两边可能不一致；现在状态文案不再带百分比（`cleanProgressText` 也会剥掉历史文案中的百分比），只由进度条右侧显示唯一、准确的百分比。字节数进度仍保留在文案里（如 `6.8 / 23.4 MB`）。
3. **ViceHook 官方前置下载加速（多镜像 / 公共 GitHub 加速 + 并发竞速）**：候选源包括 GitHub 官方 Release、vicehook.com 官方镜像、projects.ethanaldrich.net/vicehook 项目页，以及 ghproxy.net / gh-proxy.org / gh-proxy.com 三个 GitHub 公共加速前缀。安装包仍用官方 bundle 公布的整包 size + SHA-256 校验，再逐项校验包内文件；镜像只加速传输，不会降低校验标准。
4. **不再用短时测速猜源，改为同时下载、先到先得**：实测公共加速源的速度波动很大（同一源前 400KB 有 200KB/s、后 2MB 可能只有 20KB/s，或者前几秒连不上），单源测速容易被瞬时速度误导。v1.3.8 改为对每个不同主机同时开始下载完整文件，哪个源先下完且通过 SHA-256 校验就采用哪个；其余源立即取消并删除各自的临时文件。某个源返回 404、HTML、半截文件或校验不通过只会淘汰它自己，不会影响其他源；每个源 15 秒收不到数据自动取消。
5. **Windows 实机实测（v1.3.8，隔离用户目录 + 假 VODKA 游戏目录）**：23.4 MB 官方包从 23:11:56 开始到 23:12:40 完成（约 44 秒，含查询最新版本、下载、SHA-256 校验、解压写入前置和 loader），过程中状态行只出现进度条右侧一个百分比；中途约 27% 时点「取消」，进度条与取消按钮立即消失，隔离缓存目录复查为 0 项，假游戏 `VODKA\mods` 仍保留取消前已写入的 6 个前置文件。此前旧构建单源下载 16 秒只下到 0.3 MB。
6. v1.3.7 及更早的全部功能保留不变（C 盘完整游戏目录自动查找、只在所选游戏目录识别启动器、删除启动器真实删盘带确认、一键卸载清空 mods、卸载选中、只装前置、只装 MOD、各启动器识别与 loader 等）。

v1.3.7 更新（C 盘恢复扫描；只认完整 GTA6 游戏目录，不把启动器残留 / 单独 mods 当游戏）：

1. **「自动查找」恢复扫描 C 盘**：不再整盘跳过 C，本机所有固定磁盘（C/D/E/…）都会扫描，最多向下 4 层；Windows、Program Files、ProgramData、AppData 等系统目录和启动器残留目录仍然跳过。
2. **按“完整 GTA6 游戏目录”识别，支持“大葱哥”/Cyberleek Xbox 版**：除了 `game_scarlett_master.exe`，还能凭完整游戏文件组合识别（如 `common.rpf` + `levels.rpf`、`gameos.xvd`、`data\common.rpf`、`appxmanifest.xml` + `MicrosoftGame.Config` Xbox 版清单等）；即使主程序缺失或被改名，只要目录里有完整游戏文件也能扫到。弹窗会显示每个目录的识别依据，并优先列出找到主程序的完整版。
3. **不把启动器残留和单独的 mods 文件夹当游戏**：C 盘 AppData 里残留的 Vesper / LARP / victory 等启动器目录不参与自动查找；只有 `mods` 文件夹、只有 GTA V 的 `common.rpf`、或没有完整游戏文件的目录都不算 GTA6 游戏目录。
4. **第 2 步仍然只在用户选定的游戏目录里识别启动器**：不会去 C 盘 AppData 里找启动器，也不会给残留目录建 mods；启动器删除“是/否”确认并真实删盘、只装前置、只装 MOD、一键卸载等原有功能不变。

v1.3.6 更新（启动器只从所选游戏目录识别；删除按钮真实删盘）：

1. **不再扫 C 盘找启动器**：第 2 步只扫描用户选定的游戏目录（含其子目录）里的启动器，完全不再读取 `C:\Users\...\AppData` 下的启动器或附加 mods 目录。C 盘 AppData 里残留的 LARP / Vesper / victory 等不会再把它们当成已安装，也不会在 C 盘给它们建 mods。游戏目录里的 VODKA、LARP、VIctory、ReVIctory、darner、Vesper 等照样按各自规则识别。
2. **「自动查找」跳过系统盘 C**：只扫描 D/E/F 等其他固定磁盘，不再进 C 盘；游戏装在 C 盘时点「选择目录…」手动选（手动选择框仍然可以选 C/D/E 任意盘）。**（v1.3.7 已恢复扫描 C 盘，但只认完整 GTA6 游戏目录，不扫 AppData 启动器残留。）**
3. **第 2 步每行「删除」现在会真实删除硬盘上的启动器**：点击先弹「是 / 否」确认框，写清将删除的启动器名称、完整路径和文件数；点「否」什么都不动，点「是」才删除并从列表移除。
   - 普通启动器（VODKA、LARP、VIctory、darner、Vesper 等）删除整个启动器文件夹；LARP 的 exe 在 `Larp\bin` 时会连同 `Larp` 根目录一起删，不留半截。
   - ReVIctory 直接放在游戏根目录时只删 `victory.exe`，绝不删游戏目录；没有程序目录、只识别到 MOD 文件夹的目标，确认后只删那个 MOD 文件夹。
4. **删除安全保护**：拒绝删除游戏目录本身、游戏上级目录、磁盘根目录、用户目录和系统目录；启动器被占用删不掉时弹错误提示并保留列表项。
5. 以上改动不影响原有安装 / 只装前置 / 只装 MOD / 一键卸载 / 卸载选中流程。

v1.3.5 更新（修复目录选择和自动查找的磁盘范围）：

1. **「选择目录…」不再被锁在单一磁盘**：旧版调用 `SHBrowseForFolder` 时把当前目录当成根节点，选择框只能浏览当前目录所在的那一个盘（比如从 D 盘目录打开就看不到 C/E 盘）。现在改用系统现代文件夹选择框（`IFileOpenDialog` + `FOS_PICKFOLDERS`）：打开时只定位到已有目录，左侧导航保留「此电脑 / 快速访问 / 所有本地磁盘」，本机有 C/D/E 或更多盘都能自由切换、直接选任意盘里的目录。
2. **「手动指定 MOD 文件夹…」同样不锁盘**：第 2 步手动指定启动器 MOD 文件夹也改用同一个系统现代选择框，任意磁盘都能选。
3. **「自动查找」改为动态枚举本机全部固定磁盘**：不再只写死探测 C~H 六个盘符，而是用 Windows API（`GetLogicalDriveStringsW` + `GetDriveTypeW == DRIVE_FIXED`）枚举实际挂载的固定磁盘，盘符到 I/Z 也能扫到；光驱、U 盘、网络映射等非固定盘自动跳过。游戏装在 D/E 等非系统盘时按实际位置查找并选中，不预设 C 盘。
4. 以上改动不影响原有安装 / 只装前置 / 只装 MOD / 卸载流程。

v1.3.4 更新：

1. **第 4 步「分开装」卡片新增「只装 MOD」按钮**：先点过「只装前置」后，以后自己找到 MOD、拖进工具并在第 3 步勾上，回到第 4 步点「只装 MOD」即可。它只把已勾选的 MOD 写入所选启动器，不会重新联网下载或覆盖前置，也不用再走一遍「一键安装」。
2. **只装 MOD 前先检查前置是否就绪**：点击时会检查所选启动器的核心前置（`ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi`）、需要 loader 的启动器是否已有 `xinput1_4.dll`，以及带 loose/rpf 资源的 MOD 所需的 `vicerpf_mods.dll`；缺哪项会直接提示先点「只装前置」或「一键安装」，不会硬装。
3. **「只装前置」补全整套前置**：现在会同时写入 `vicerpf_mods.dll`，这样之后不管导入普通 MOD 还是带 loose/rpf 资源的数据 MOD，都能直接点「只装 MOD」。
4. **原有两个按钮都保留**：「一键安装」仍然按勾选的 MOD 一次装齐（前置 + loader + 按需 `vicerpf_mods.dll` + MOD）；「只装前置」仍然不用选 MOD，按第 2 步勾选的启动器只补官方前置和 loader。第 4 步按钮区下方卡片现为左「只装前置」、右「只装 MOD」两个蓝色描边按钮。

v1.3.3 更新：

1. **新增「只装前置」卡片和按钮（第 4 步）**：不用导入或勾选任何 MOD，点「只装前置」就会按第 2 步勾选的启动器下载并写入官方 ViceHook 前置；Vesper / GIMZZY / 原版 CNF-Larp 等需要 loader 的启动器会同时把 `xinput1_4.dll` 放到对应位置。装完同样出现在「已安装内容」里，可正常「卸载选中」或「一键卸载」。
2. **原「一键安装」保留不变**：有勾选 MOD 时仍按 MOD 一起装（例如 MOD 带 `loose` / `rpf` 资源时才补 `vicerpf_mods.dll`），按 MOD 决定前置更准；「只装前置」不会安装或改动任何 MOD（v1.3.4 起只装前置还会顺带写入整套前置里的 `vicerpf_mods.dll`）。

v1.3.2 更新：

1. **Vesper 启动器支持自动补装加载器**：自动识别 `%LOCALAPPDATA%\vesper`、`%LOCALAPPDATA%\Programs\vesper`（以及游戏目录附近）里的 `vesper.exe`。Vesper 自己不带 MOD 加载器，勾选它点「一键安装」时，工具会自动从官方源下载并校验 ViceHook loader，把 `xinput1_4.dll` 放到 `vesper.exe` 旁边，把前置和勾选的 MOD 装进 `vesper\mods`；之后「已安装内容」扫描、卸载选中、一键卸载都按同一目录处理（登记过的 loader 会随一键卸载删掉）。
2. **其他启动器照旧各按各的规则**：VODKA、LARP、ReVIctory、darner 等继续按各自目录安装，不会因为 Vesper 而改它们的目录结构；Vesper 官方说明尚未在游戏里实测 ViceHook，启动后如果没生效先看 `vesper\mods\ViceHook.log` 或 `ViceHookLoader.log`。

v1.3.1 重点修复（v1.3.0 界面与「卸载选中」保留）：

1. **「已安装内容」改为扫描真实 `mods` 文件夹**：只扫描第 2 步勾选的启动器，直接看它 `mods` 文件夹里实际有什么，不再只依赖本工具的 manifest / 旧日志。比如真实 VODKA 目录会列出：
   - 前置：`ViceHook.dll`、`vicerpf_mods.dll` 等官方核心文件；
   - MOD：`Kerosene（修改器）`（自动把 `Kerosene.asi` 和 `Kerosene/` 文件夹合并成一项，递归带出里面 244 个文件）、`loose（资源目录）`（`loose/taxidriver/stream/...`）、其他独立 `.asi` 等；
   - 其他 · 日志与配置：`ViceHook.ini`、`ViceConsole.log`、`ViceHook-crash.txt` 等 `.log/.txt/.ini`；
   - 存档类路径（`saves`、`*.sav` 等）始终跳过，不列出、不删除。
   即使没有安装记录，也能勾选这些扫描项，点「卸载选中」只删勾选项；勾 MOD 不会连带删前置。
2. **修复未安装启动器误检**：VIctory / darner / LARP / ReVIctory 这类放在 `%LOCALAPPDATA%` 的启动器，现在必须真的存在启动器 exe（如 `larp.exe`）才会被识别。只残留 `%LOCALAPPDATA%\LARP\cache`、`Larp\data` 这类缓存/存档目录时不会再显示成已安装的 LARP。
3. **「一键卸载」真实清空并复查残留**：一键卸载仍然清空所选启动器整个 `mods` 文件夹（前置、所有 MOD、文件夹、日志配置，保留存档类），清理后新增一次残留复查：没有残留时明确显示「MOD 文件夹已清空，没有残留」，有文件删不掉（被占用等）时逐项列出并警告。
4. **界面细节修正**：即使只勾选一个启动器，清单上方也会显示启动器名称和实际路径；新增「其他 · 日志与配置」行；文件很多时副标题会汇总为「3 个文件：Kerosene.asi、... 等共 N 个文件」，不再把几百个文件名挤成一行；侧栏计数保持紧凑。

- 运行环境：Windows 10 / 11 x64
- 成品大小：约 8.9 MB，单文件，无需安装 (具体以实际构建为准)
- 未签名：第一次打开如果弹出「Windows 已保护你的电脑」，点「更多信息」→「仍要运行」

## 玩家怎么用

1. 双击 `GTA6ModInstaller.exe`。
2. 第 1 步（选择 GTA VI 游戏目录）：点「选择目录…」选游戏根目录（里面有 `game_scarlett_master.exe`；完整的大葱哥/Cyberleek Xbox 版也认），或点「自动查找」扫描全部固定磁盘（含 C 盘；只认完整 GTA6 游戏目录，跳过 AppData 启动器残留和只有 `mods` 的文件夹，最多向下 4 层）。也可以把游戏目录或 MOD 的 `.zip` 直接拖进窗口。选好后只在所选游戏目录里识别启动器并跳到下一步。
3. 第 2 步（确认启动器）：识别出来的启动器 / MOD 文件夹以卡片行列出，每行有勾选框和行尾「删除」按钮。
   - 工具会自动给缺 `mods` 的启动器创建目录。
   - 用哪个就勾哪个；这次不想动某个启动器，取消左边的勾即可，不会删任何文件。
   - 确实要连启动器一起删掉：点那一行右边的「删除」，弹窗里点「是」才会从硬盘删除（普通启动器删整个启动器文件夹；ReVIctory 在游戏根目录时只删 `victory.exe`，不删游戏本体），点「否」不动。
   - 启动器没被认出来时，点下方「手动指定 MOD 文件夹…」选它的 `mods` 目录。
   - 默认勾选识别到的启动器；VODKA 上检测到 VISE 时默认不勾选并给出提示。
4. 第 3 步（导入并勾选 MOD）：把 `.zip` / `.7z` / `.rar` 拖进窗口、点「导入 MOD 压缩包…」，或点「扫描下载目录」（只列出可识别的，不会替玩家勾选）。
   - 导入成功后自动勾选；只安装列表里**勾选**的 MOD；没导入 / 没勾的 MOD 不会自动下载。
   - 没勾选任何可识别 MOD（或没勾启动器）时，「一键安装」按钮是灰的，点不了；没选 MOD 也可以到第 4 步点「只装前置」（只需勾了启动器）；以后导入 MOD 勾上，可点「只装 MOD」或「一键安装」。
   - 每个 MOD 行会显示类型胶囊（ASI 插件 / ViceHook / Kerosene / 脚本 / 资源包等）和目标目录里是否已有同名 MOD；已有同名 MOD 时安装会跳过、不重复覆盖。
5. 第 4 步（安装与卸载）：顶部提示条会写明当前下一步，点蓝色「一键安装」。工具会联网获取 ViceHook 官方最新版，校验整包大小与 SHA-256，再按每个启动器各自的目录写入前置、loader（需要时）和已勾选的 MOD。
   - 如果想先不装 MOD、只补前置：看按钮区下方新增的「分开装」卡片，点蓝色描边的「只装前置」。只要第 2 步勾了启动器就能点，按所选启动器写入整套官方前置（含 `vicerpf_mods.dll`）和所需 loader，不导入/不勾选 MOD 也行，也不会写入任何 MOD。
   - 如果之前已经点过「只装前置」，以后自己找到 MOD、拖进工具并在第 3 步勾上，回第 4 步点同一张卡片右边的「只装 MOD」即可：它只写入已勾选的 MOD，不重新联网下载或覆盖前置。缺核心前置、loader 或所需的 `vicerpf_mods.dll` 时会明确提示先用「只装前置」或「一键安装」。
   - 点「只装前置」先选 VH / VISE / SH：选 VISE 或 SH 时只显示该加载器自己的说明（不再显示灰掉勾不动的 VH 组件区）；选 VH 再弹出前置组件框，3 个必装核心锁定勾选，ViceJS / ViceModSdk / vicerpf 可选，ViceMenu 与 Kerosene / WorldSmith 等额外插件按需勾选。
   - 想全部清掉：点「一键卸载前置+MOD」（见下方卸载说明）。
   - 安装中显示 8px 细圆角进度条、百分比和当前阶段；完成后弹结果汇总，下方「已安装内容」同步刷新。
   - **官方安装器 MOD（v1.9.9）**：Spotify Radio、Real Car Logos、UltraFix 2027 Fix、4PlayersCoop、GTA VI Rich Presence 这 5 个包点「一键安装」不会自动复制文件，而是先弹确认，再打开作者的官方安装器 / 按官方部署步骤处理；按弹窗说明在官方窗口里操作并关闭窗口后，工具自动检测并登记到「已安装内容」，之后可勾选点「卸载选中」一键卸载并还原备份。4PlayersCoop 需要第 2 步勾选 Vodka-Continued。
6. 安装完成后按提示启动游戏 / 启动器即可。

安装和卸载前请关闭游戏和启动器（工具会检查常见进程名并阻止操作）。

## 卸载说明

第 4 步按钮区现在有四个按钮，从左到右：**「一键安装」→「一键卸载前置+MOD」→「一键卸载」→「卸载选中」**；下面是一张「分开装」卡片，里面有两个蓝色描边按钮：左「只装前置」（不选 MOD 也能用）、右「只装 MOD」（前置就绪后只写已勾选 MOD）。

### 一键卸载前置+MOD（真正全部卸载）

1. 点「一键安装」后面的第二个红色按钮「一键卸载前置+MOD」，先弹确认框，列出本次勾选的启动器、`mods` 文件夹和将清理的 VISE 程序目录；点「是」才执行。不用再选 VH / VISE / SH。
2. 工具按顺序：先用安装记录清理 VISE 文件并恢复安装前的 `xinput1_4.dll` 备份，再按安装记录清理 SH 运行库和 SH 模式 MOD 文件，最后把每个所选启动器的整个 `mods` 文件夹清空（VH / VISE / SH 前置、全部 MOD、配置、日志、旧版残留一起清），并删除安装清单。
3. 存档类文件/文件夹、游戏本体、启动器主程序和 `mods` 上级目录全部保留，和普通「一键卸载」的存档保护规则一致；如果 VISE 恢复出了原来的 `xinput1_4.dll`，清理 mods 时不会再误删它。完成后同样会复查残留。

### 引导安装的官方安装器 MOD 怎么卸载

在「已安装内容」里勾选带「引导安装 ·」标记的项，点「卸载选中」（或直接「一键卸载前置+MOD」也会先清理全部引导记录）：

- 工具按 `%LOCALAPPDATA%\GTA6ModInstaller\guided\records\<adapter>-<hash>.json` 记录删除新增文件、还原被覆盖/被删除的原文件备份，并清理本次创建的空目录。
- Spotify Radio 会先打开官方安装器，请选同一个 runner 文件夹点 Uninstall，再关闭窗口；之后工具清理剩余记录文件并还原备份。
- 不会删除 `game_scarlett_master.exe`、存档（`.sav` / `.save` / saves / savegames / profiles）和启动器本体；未由本工具记录的手动安装文件也不会被接管或删除。

### 一键卸载（按所选加载器清理，保留原功能）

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

v1.3.6 起启动器只在用户选定的游戏目录里识别，不再自动扫描 C 盘 AppData。v1.3.7 的「自动查找」虽然恢复扫描 C 盘，也只认完整 GTA6 游戏目录，同样不会进 AppData 启动器残留目录。游戏目录内发现 Vesper / Kelvaroq / Leonida 时只给提示，不会乱改它们的配置。

## 支持的 MOD 格式

- `.zip` / `.7z` / `.rar` 压缩包或已解压文件夹；7z/rar 用纯 Go 库直接读取，不需要本机安装解压软件（带密码的压缩包请先解压）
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

只使用 ViceHook 官方发布的文件；v1.3.8 起为了国内下载速度，会同时从官方源、官方项目页和公共 GitHub 加速前缀并发下载同一文件，但每个文件都必须通过官方 bundle 的 SHA-256 校验：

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

## 源码结构与关键功能位置（v1.9.9）

Go + `github.com/lxn/walk` 原生 Windows GUI；核心逻辑（`appcore`）纯 Go，可在 Linux 跑单测，最终用 `GOOS=windows GOARCH=amd64 go build -trimpath -ldflags="-H windowsgui -s -w"` 交叉编译，版本资源用 `go-winres make --in winres/winres.json --arch amd64 --out rsrc` 生成。

| 关键功能 | 文件:行号 |
|---|---|
| **v2.0.0 通用 exe / 安装器引导安装** | `appcore/guided.go:209`（`genericGuidedID`）、`:250`（`pickGuidedInstallerEntry` 主安装器评分）、`:345`（通用说明/警告）、`:375`（`applyGenericGuidedMatch`）、`:405`（`recognizeGuidedScriptInstaller` 脚本兜底）、`:507`（`recognizeGuidedPackage` 精确白名单优先 + 通用 exe/msi 识别）、`:713`（`GuidedRecordForPackage` 同包/同名查重）、`appcore/mod.go:110/128/1208`（单个 exe/msi 直接导入 + 脚本兜底恢复条目）、`appcore/guided_ops.go:786`（`guidedGenericSkip` 跳过存档/本体）、`:805`（`guidedGenericWatchSpecs` 递归快照与备份上限）、`:961`（`guidedVerifyInstalled` 通用校验）、`:1173`（`InstallGuided` 通用流程/回滚）、`:1379`（`UninstallGuidedOnTarget`）、`appcore/selective.go:59`（已安装列表通用名称/提示）、`guided_windows.go:59`（确认/流程）、`main_windows.go:1114`（导入过滤器含 exe/msi）、`appcore/guided_test.go`（19 个测试） |
| **v1.9.9 官方安装器引导安装（历史，白名单专属规则保留）** | `appcore/guided.go`（5 个白名单 SHA-256 / 适配器）、`appcore/guided_ops.go`（前置检查、快照、差异、还原、整包部署与回滚）、`appcore/guided_run_windows.go`（ShellExecuteEx 可见/提权启动）、`guided_windows.go`（Windows 确认/结果流程）、`installed_windows.go`（卸载选中接入）、`appcore/selective.go`（已安装列表合并）、`appcore/uninstall_all.go`（一键卸载先清理引导记录）、`appcore/launcher.go:530/611`（Vodka-Continued 目标） |
| **v1.9.5 热门 MOD 兼容性** | `appcore/autoloader.go:27/39/53/151`（VISE 目录/二进制标记识别、`loaderRequirement`）、`appcore/mod.go:284/289/423/807/931`（皮肤等外部资源保留与映射）、`appcore/vise.go:685/708/747`（原生 DLL 保留在 `mods/` 的 VISE 映射）、`appcore/selective.go:53/381/438`（VISE 已安装列表与勾选卸载）、`appcore/popular_mod_compat_test.go`（回归测试） |
| **v1.9.4 中英文切换** | Windows：`i18n_windows.go:28/59/106/117/155`（`tr` / `trLines` / `msgBox` / `appBrandTitleT` / `toggleLanguage`）、`appcore/settings.go`（`Lang`）、`ui_layout_windows.go:87`（`newTitleBlock` 右上角 `EN/中文` 按钮）、`main_windows.go:1581`（`appendLogLine`）、`ui_sidebar_windows.go`（`appBrandTitleT`）；Linux：`web_linux/index.html:373/394/411/491/497/502`（按钮、词典、翻译引擎、切换、MutationObserver）；版本：`main_windows.go:28`（`1.9.4`）、`webapi_linux.go:29`（`1.9.4-Linux`）、`web_linux/index.html:348`（`v1.9.4-Linux`）、`winres/winres.json`（`1.9.4.0`） |
| **v1.9.1 未勾选提示 + 页面滑入动画** | Windows：`main_windows.go:500`（`slideInPage` 轮询布局 + 230ms ease-out 滑入 + 结束 `RedrawWindow` 整页重绘）、`:586`（`showPage` 先可见性后冻结重绘 + `pageAnimSeq`）、`:1472`（`selectiveBtn.SetEnabled(!busy && hasTargets)`）、`installed_windows.go:887/893/899`（`startSelectiveUninstall` 无启动器 / 无勾选项弹窗提示，不删文件）；Linux：`web_linux/index.html:63/65`（`pageSlideFromRight/Left`、`.anim-right/left`）、`:569`（`setPage` 方向动画）、`:893`（`btnSelective` 启用条件）、`:1610`（`openSelectiveConfirm` 未勾选 toast）；版本：`main_windows.go:28`（`1.9.1`）、`webapi_linux.go:29`（`1.9.1-Linux`）、`web_linux/index.html:341`（侧栏版本号）、`winres/winres.json`（`1.9.1.0`） |
| **v1.9.0 卸载真删 + 已有 MOD 登记 + 同名文件归组** | `appcore/install.go:49/1153/1204`（AdoptedFiles / 逐文件哈希比对 / 登记）、`appcore/install_rpf.go`、`appcore/scripthook.go:549`、`appcore/vise.go:732`、`appcore/manifest.go:101`（hasPath）、`appcore/inventory_scan.go:82/117`（同名配置日志归组）、`main_windows.go:27`（`1.9.0`）、`webapi_linux.go:29`（`1.9.0-Linux`） |
| v1.9.0（历史）窗口内部图标 + 版本同步 | `winres/icon.png` / `winres/icon.ico` / `build/icon.*`（GTA VI 官方 logo）、`winres/winres.json`（1.9.0.0）、`rsrc_windows_amd64.syso`、`ui_appicon_windows.go:13`（`initAppIcon`：`walk.NewIconFromResource("APP")`）、`:28`（`applyIconToForm`：`SetIcon`）、`main_windows.go:148`（主窗口 `SetIcon`）、`ui_sidebar_windows.go:169`（侧栏 `DrawImageStretchedPixels(appIcon, ...)` 替换蓝底 G6）、`ui_dialogs_windows.go:108/451/585`（三个弹窗设置图标）、`main_windows.go:27`（`appVersion = "1.9.0"`）、`webapi_linux.go:29`（`linuxVersion = "1.9.0-Linux"`）、`web_linux/index.html:337`（侧栏版本号 `v1.9.0-Linux`） |
| **v1.8.4 VISE / SH 隐藏区提示卡片** | `ui_dialogs_windows.go`（`choosePrereqComponents` 中新增 `wholeHint` 面板与 `wholeHintTitle` / `wholeHintDesc` 文案，`syncLoader` 根据所选加载器显示提示卡或 VH 组件区，非 VH 高度公式改为 `332 + noteH`） |
| **v1.8.3 只装前置弹窗紧凑排版与说明折行** | `ui_dialogs_windows.go`（`dialogNoteUnits` / `wrapDialogNote` / `dialogNoteHeight` 手动折行；`choosePrereqComponents` 中 `resizeLoaderDialog` 按内容动态调整高度并居中，`syncLoader` 切换 VISE / SH / VH 时更新说明与窗口高度；`addOption` 对选项说明折行并按行数累计 `vhExtraHeight`，标题改为「选择要安装的加载器与前置组件」） |
| **v1.8.2 一键卸载前置+MOD** | `appcore/uninstall_all.go:14`（`UninstallEverything`：VISE 清单卸载并恢复备份 → SH 清单按哈希卸载 → 清空每个所选 mods 文件夹且保留存档）、`appcore/uninstall.go:44`（`UninstallLoaderAll`）、`:48`（`UninstallAll` 分发）、`appcore/uninstall_wipe.go:24`（`uninstallFromTargetWipeOpts` 跳过已恢复的 xinput）、`appcore/uninstall_all_test.go`、`main_windows.go:328`（新按钮）、`:1898`（`startUninstallEverything`）、`:1970`（完成分支）、`ui_dialogs_windows.go:655`（`confirmUninstallEverything`）、`web_linux/index.html:735`（`#btnFullUninstall`）、`:1530`（`openUninstallEverythingConfirm`）、`webapi_linux.go:2125`（`handleUninstallAll` 支持 `loader:"all"`）、`:2222`（`finishUninstallAllLocked` 全卸载标题） |
| **v1.8.2 只装前置弹窗隐藏 VH 组件区** | `ui_dialogs_windows.go:18`（`choosePrereqComponents`：`vhBody` 面板装 VH 核心/可选组件，选 VISE/SH 时 `SetVisible(false)` 并切换说明；VH 下核心锁定、可选可勾）；Linux `web_linux/index.html` `openPrereqModal` 原有面板切换保持 |
| **v1.8.2 .cs / .luau 后缀规则** | `appcore/autoloader.go`（`captureRawLoaderHints`：`.cs` 强判 SH，`.luau` 标记 `autoExcludeSH` 并拦截 SH 安装）、`appcore/mod.go`（`scriptExts` 加入 `.cs`、纯 `.cs` 包支持并按 SH 脚本显示）、`appcore/autoloader_test.go`（`TestSuffixRulesCSIsSHAndLuauExcludesSH`） |
| **v1.8.1 一键安装自动识别加载器** | `appcore/autoloader.go`（`captureRawLoaderHints` 原始包结构标记、`DetectInstallLoader` 自动判定 + 多加载器/已装冲突拦截、`AutoPrereqSelection` 自动选核心前置、`HasViceHookInstalled`）、`appcore/autoloader_test.go`、`main_windows.go:1472`（Windows 一键安装跳过弹窗走自动判定）、`webapi_linux.go:1594`（`handleInstallPrepare` 返回自动判定结果）、`:1652`（`handleInstallStart` 自动构建前置选择并在日志写识别原因）、`web_linux/index.html`（`prepareInstall` 无弹窗直接启动） |
| **v1.8.1 前置弹窗虚线 + 逐行边框** | `ui_dialogs_windows.go:18`（三卡片下虚线、说明/每项/底部说明各自边框）、`:303`（卸载选择也加虚线）、`web_linux/index.html` `.prq-divider` / `.prq-row` 样式与 `loaderCardsHtml` 虚线 |
| **v1.8.0 SH（ScriptHook VI 0.8.1）** | `appcore/scripthook.go:26`（版本/哈希/嵌入常量）、`:69`（`loadScriptHookPayload` 校验内嵌运行时）、`:243`（`HasScriptHookInstalled`）、`:265`（`InstallScriptHookToTarget` 安装 + 冲突拦截 + 回滚）、`:431`（`ScriptHookModMappings` 映射到 `shvi/plugins`、`shvi/scripts/{lua,js,csharp}`）、`:523`（`InstallScriptHookMod`）、`:580`（`UninstallScriptHook` 按哈希卸载、保留文件和存档）、`appcore/conflicts.go:157`（`AnalyzeScriptHookInstallConflicts`）、`appcore/install.go`（SH 安装/只装前置/只装 MOD）、`appcore/uninstall.go:45`（SH 卸载分发） |
| **v1.8.0 vicerpf 0.17.1 RPF 数据重建** | `appcore/rpf_asset_windows.go` / `rpf_asset_linux.go`（按平台内嵌官方 exe.gz 与哈希）、`appcore/rpf.go:54`（`ensureVicerpfBinary` 释放并校验 SHA-256）、`:201`（`checkVicerpfGameDir`）、`:217`（`.7z/.rar` 解到临时目录）、`:281`（`InstallVicerpfMod`：`mod check` → `mod install --json`）、`:360`（`UninstallVicerpfMod`：`mod uninstall`）、`appcore/install_rpf.go:22`（非 VH 拦截）、`:49`（`installVHModIntoDir`）、`appcore/mod.go:407`（识别入口）、`:622`（LML/forge9/openrage 探测）、`:679`（纯 `vicerpf-mod.json` 包）、`appcore/selective.go`（`vicerpf_mod` 按项卸载） |
| **v1.8.0 三加载器界面/接口** | `ui_dialogs_windows.go:18`（安装弹窗 SH 开放）、`:303`（卸载弹窗 SH 开放）、`main_windows.go:1472`（`startInstallFlow` 按所选加载器做冲突预检并记录 SH/RPF 日志）、`:1861`（`startUninstall`）、`:1921`（`finishUninstall` 汇总 SH）、`web_linux/index.html:1389`（SH 卡片启用）、`:1421`（前置弹窗 SH 面板）、`:1524`（卸载弹窗 SH 说明）、`webapi_linux.go:1652`（`handleInstallStart` SH + RPF 分支）、`:1783`（`startInstallLocked` SH 日志/映射）、`:2125`（`handleUninstallAll` SH 分支）、`:2201`（`finishUninstallAllLocked`） |
| **v1.7.1 .7z / .rar 压缩包支持** | `appcore/archive.go:52`（打开 zip/7z/rar）、`:139`（统一读取条目）、`:197`（RAR 顺序读取，含固实包）、`appcore/mod.go:187`（加载并剥离包装）、`appcore/conflicts.go:83`（归档内文件 SHA-256 冲突比对）、`appcore/install.go:1030`（从归档写入并回滚）、`appcore/settings.go:41`（扫描下载目录）、`webapi_linux.go:1244`（Linux 上传入口）、`main_windows.go:949`（Windows 导入框）、`web_linux/index.html:365`（网页选择/拖放） |
| **v1.7.0 VISE 加载器** | `appcore/vise.go:150`（下载最新官方包并校验 SHA-256）、`:226`（校验包内 SHA256SUMS.txt）、`:327`（运行器目录解析）、`:444`（安装 VISE + 备份/回滚）、`:684`（VISE 的 MOD 路径映射）、`:712`（装 MOD 到 VISE）、`:760`（按清单卸载 VISE + 恢复备份）、`appcore/install.go:881`（`installWithVise`）、`appcore/conflicts.go`（`AnalyzeViseInstallConflicts`） |
| **v1.7.0 三加载器选择弹窗（v1.8.0 已开放 SH）** | `ui_dialogs_windows.go:18`（Windows 一键安装/只装前置弹窗）、`ui_dialogs_windows.go:303`（Windows 一键卸载选加载器）、`main_windows.go:1861`（Windows 卸载入口）、`web_linux/index.html:1389`（加载器卡片）、`:1421`（前置弹窗）、`:1524`（卸载弹窗）、`webapi_linux.go:1652`（安装接口 loaderKind）、`:2125`（卸载接口 loader） |
| **v1.6.1 安装前冲突分级预检** | `appcore/conflicts.go:153`（`AnalyzeInstallConflicts`）、`:36`（`HasSevere`）、`:39`（`BlockingError`）、`:56`（`LightText`）、`appcore/install.go:269`（只装 MOD 预检）、`:443`（安装主流程预检）、`webapi_linux.go:1617`（prepare 返回 conflicts）、`:1667`（启动接口同步拦截）、`web_linux/index.html` `prepareInstall`（严重弹窗 / 轻微确认）、`main_windows.go:1495`（Windows 冲突拦截/提醒框） |
| **v1.6.1 MOD 写入失败回滚** | `appcore/install.go:859`（临时备份目录）、`:868`（回滚函数）、`:900`（逐文件备份）、`:943`（`copyFileForBackup`） |
| **v1.6.0 模型/角色/资源包解析与 loose 映射** | `appcore/mod.go:666`（`modelResourceExts`）、`:402`（`analyzeModPackage` 识别模型资源与 `.rpf`）、`:699`（`Mappings` 写入 `loose/<slug>/...`） |
| **v1.6.0 单个 MOD 文件支持** | `appcore/mod.go:673`（`IsSupportedSingleModFile`）、`:686`（`IsScannableSingleModFile`）、`appcore/settings.go:41`（扫描下载目录）、`webapi_linux.go:1186`（Linux 导入接口）、`main_windows.go:942`（Windows 导入框） |
| **v1.6.0 Kerosene / WorldSmith 官方源实时下载** | `appcore/extras.go:227`（`DownloadExtras` GitHub/GitLab 版本查询 + 多源下载 + 校验）、`:433`（`installKeroseneToTarget`）、`:531`（`installWorldSmithToTarget`）、`appcore/install.go:493`（前置流程调用）、`:725`（写入目标目录） |
| **v1.6.0 加载器/插件勾选与菜单冲突拦截** | `appcore/install.go:20`（`PrereqSelection` 新增 `Kerosene` / `WorldSmith`）、`:430`（Kerosene 与 ViceMenu 互斥报错）、`ui_dialogs_windows.go:18`（Windows 弹窗）、`webapi_linux.go:1538`（Linux 弹窗 JSON）、`web_linux/index.html:1353`（弹窗自动互斥） |
| **v1.5.0 前置组件勾选弹窗（只装前置 / 一键安装）** | `ui_dialogs_windows.go:18`（`choosePrereqComponents`）、`main_windows.go:1500`（调用）、`main_windows.go:1574`（传入 `Prereqs`）、`appcore/install.go:20`（`PrereqSelection`）、`appcore/install.go:420`（按勾选过滤组件/loader/vicerpf） |
| **v1.5.0 删除启动器弹窗（勾选、确认、保留存档执行）** | `main_windows.go:264`（第 2 步「删除启动器…」按钮）、`main_windows.go:923`（行尾删除/统一确认执行）、`ui_dialogs_windows.go:173`（`openLauncherDeleteDialog`）、`:318`（`confirmLauncherDelete`）、`:343`（`executeLauncherDeletes`） |
| **v1.5.0 启动器删除计划/识别列表/存档保护** | `appcore/launcher_delete.go:23`（`LauncherDeletePlan`）、`:35`（`PlanLauncherDelete`）、`:133`（`ExecuteLauncherDelete` 递归删除但跳过存档）、`:207`（`ListRemovableLaunchers`）、`:232`（`isProtectedLauncherSaveDir`）、`:257`（`isProtectedLauncherSaveFile`）、`:273`（`inspectLauncherDeletePath`） |
| **v1.5.0 Kovak AppData 程序目录识别** | `appcore/launcher.go:322`（`%LOCALAPPDATA%\app.kovak` / `%APPDATA%\app.kovak` 的 `kovak.exe` 目标） |
| 完整 GTA6 游戏目录识别（含大葱哥/Cyberleek 版完整文件组合；排除启动器残留/单独 mods） | `appcore/launcher.go:695`（`GameDirEvidence`）、`appcore/launcher.go:759`（`DiscoverGameDirs` 全盘扫描 4 层，含 C 盘）、`appcore/launcher.go:843`（`LooksLikeGameDir`） |
| 启动器识别入口：只扫描用户选定的游戏目录（不扫 C 盘 AppData） | `appcore/launcher.go:380`（`DetectLaunchersInDir`）→ `appcore/launcher.go:356`（`scanSelectedGameDir`）；`main_windows.go:675`（`setGameDir` 调用） |
| 旧版全量识别（保留给核心兼容测试，不用于界面） | `appcore/launcher.go:165`（`DetectLaunchers`，仍可按 Env 扫描 AppData，单测用） |
| Vesper 识别（v1.3.6 起从所选游戏目录里识别） | `appcore/launcher.go:542`（`vesper.exe` 目标：`NeedsLoader=true`、loader 放 `vesper.exe` 旁、mods 在 `vesper\mods`） |
| 真实扫描 `mods` 文件夹（顶层文件配对同名目录、递归收集文件、日志配置单独成组、存档跳过） | `appcore/inventory_scan.go:82`（`scanModsDirInventory`）、`appcore/inventory_scan.go:44`（`collectScannedDir`）、`appcore/inventory_scan.go:17`（`friendlyModName`） |
| 已安装内容清单（manifest/旧日志 + 真实扫描合并、前置/目录/独立文件/日志分类） | `appcore/selective.go:48`（`ListInstalledTargets`）、`appcore/selective.go:255`（`SelectiveSelection` 含 `RemoveItemIDs`） |
| 卸载选中后端（按勾选项删文件、已删除扫描项的递归清理与空目录清理） | `appcore/selective.go:299`（`UninstallSelected`）、`appcore/selective.go:356`（`uninstallSelectedFromTarget`）、`appcore/selective.go:597`（`cleanupEmptyParentDirs`）、`appcore/selective.go:626`（`SummaryText`） |
| **一键卸载 = 清空整个 mods 文件夹 + 残留复查** | `appcore/uninstall.go:40`（`UninstallAll`）→ `appcore/uninstall_wipe.go:18`（`uninstallFromTargetWipe`）→ `appcore/uninstall_wipe.go:132`（`wipeModsDirContents`）→ `appcore/uninstall_wipe.go:105`（`listResidualEntries` 清理后残留复查）→ `appcore/uninstall.go:211`（`SummaryText` 显示清空/残留） |
| 存档保护规则 | `appcore/uninstall_wipe.go:195`（`isProtectedDirName`）+ `appcore/uninstall.go:131`（`isProtectedUninstallPath`） |
| MOD 压缩包 / 文件夹解析与类型识别 | `appcore/mod.go:82`（`LoadModPackage`）、`appcore/mod.go:652`（`(*ModPackage).Mappings`） |
| ViceHook 官方版本解析 / 下载 / 校验 / loader | `appcore/vicehook.go:301`（`FetchLatest`）、`appcore/vicehook.go:692`（`DownloadRelease`）、`appcore/vicehook.go:785`（`DownloadLoader`） |
| **v1.3.8 多源并发竞速下载、单源超时与临时文件清理** | `appcore/vicehook.go:529`（`raceDownloadToFile` 同时下载所有不同主机、胜者通过 SHA-256 后才改名正式文件、取消/失败源 `.part*` 清理）、`appcore/vicehook.go:384`（`downloadAttempt` 单源下载 + 15s 空闲看门狗 + 大小/SHA-256 校验）、`appcore/vicehook.go:443`（`downloadToFile` 单源封装）、`appcore/vicehook.go:461`（`distinctHostCount`）、`appcore/vicehook.go:475`（`downloadSequential` 同主机顺序回退）、`appcore/vicehook.go:621`（`fileCandidates` 候选顺序：GitHub → vicehook.com → 官方项目页 → 3 个公共加速前缀）、`appcore/vicehook.go:39`（`defaultGitHubAccelPrefixes`） |
| v1.3.8 安装中途取消（后端） | `appcore/install.go:391` / `:459` / `:525` / `:580` / `:621` / `:650`（下载后、解压前、每个目标/文件/MOD 写入前检查 `ctx.Err()`，取消立即返回） |
| 一键安装 / 只装前置 / 只装 MOD 主流程 | `appcore/install.go:208`（`InstallAll`）、`appcore/install.go:214`（`InstallPrereqOnly` 只装前置）、`appcore/install.go:221`（`InstallModsOnly` 只装 MOD）、`appcore/install.go:309`（`validateModsOnlyPrereqs` 只装 MOD 的前置/loader/vicerpf 校验）、`appcore/install.go:345`（共用 `install`）、`appcore/install.go:671`（`installModToDir`）、`appcore/install.go:771`（`SummaryText`） |
| 卸载清单读写 / 已有 MOD 判定 | `appcore/manifest.go:50`（`ManifestPath`）、`appcore/manifest.go:57`（`loadManifest`）、`appcore/manifest.go:77`（`saveManifest`）、`appcore/manifest.go:127`（`IsModInstalledInDir`） |
| 下载目录扫描 / 设置 / 日志 | `appcore/settings.go:16`（`LoadSettings`）、`appcore/settings.go:41`（`ScanDownloads`）、`appcore/settings.go:87`（`SaveInstallLog`） |
| 主窗口 / 四页构建 / 切页与重排 | `main_windows.go:122`（`main`）、`main_windows.go:137`（`build`）、`main_windows.go:187` / `:228` / `:262` / `:297`（四页构建）、`main_windows.go:434`（`relayoutWindow`）、`main_windows.go:445`（`showPage`） |
| 侧栏计数（紧凑显示前置/MOD）与提示条 | `main_windows.go:478`（`updateSidebar`）、`ui_sidebar_windows.go:21`（`newSidebar`）、`ui_kit_windows.go:409`（`newNoticeBar`） |
| 已安装内容自绘清单（启动器标题恒显、前置/MOD/其他分组、文件预览截断汇总） | `installed_windows.go:257`（`newInstalledListWidget`）、`installed_windows.go:363`（`paint`）、`installed_windows.go:499`（`summarizeInstalledFiles`）、`installed_windows.go:605`（`updateInstalledSummary`）、`installed_windows.go:693`（`rebuildInstalledRows`） |
| 卸载选中 UI 流程（勾选项写入 `RemoveMods` / `RemoveLegacyMods` / `RemoveItemIDs`） | `installed_windows.go:776`（`startSelectiveUninstall`）、`installed_windows.go:872`（`finishSelectiveUninstall`） |
| 8px 圆角进度条（关闭弹窗后隐藏；v1.3.8 只在右侧画唯一百分比） | `installed_windows.go:136`（`newProgressWidget`）、`installed_windows.go:169`（`paint`）、`installed_windows.go:532`（`beginProgress`）、`installed_windows.go:549`（`setProgress`）、`installed_windows.go:553`（`finishProgress`）、`installed_windows.go:575`（`hideProgress`） |
| **v1.3.8 进度百分比去重 + 取消按钮显隐** | `installed_windows.go:515`（`progressPctTextRe`）、`installed_windows.go:517`（`cleanProgressText` 剥掉文案内嵌百分比）、`installed_windows.go:522`（`setInstallCancelVisible`）、`main_windows.go:316`（`progressRow` 进度行 HBox）、`main_windows.go:325`（进度条右侧「取消」按钮 `cancelInstallFlow`） |
| 刷新列表有提示 | `main_windows.go:1392`（`refreshInstalledWithFeedback`） |
| 一键安装 / 只装前置 / 只装 MOD / 一键卸载 UI 流程 | `main_windows.go:1486`（`startInstall`）、`main_windows.go:1487`（`startPrereqOnly`）、`main_windows.go:1488`（`startModsOnly`）、`main_windows.go:1490`（`startInstallFlow`，创建 20 分钟超时 context 并保存 cancel）、`main_windows.go:1598`（`cancelInstallFlow` 调用 cancel 并立即收起进度条）、`main_windows.go:1613`（`finishInstall`，区分 `context.Canceled`）、`main_windows.go:1739`（`startUninstall`）、`main_windows.go:1796`（`finishUninstall`，含残留判断）、`main_windows.go:1249`（`updateActionState` 安装中副标题提示可取消）；第 4 步「分开装」卡片（只装前置 + 只装 MOD）在 `main_windows.go:297`（`buildInstallPage`）；描边按钮样式在 `ui_kit_windows.go:520`（`btnOutline`） |
| 第 2 步「删除」启动器：弹是/否确认 → 真实删除硬盘上的启动器 | `main_windows.go:897`（`deleteLauncher`：确认框与删后刷新）→ `appcore/launcher_delete.go:31`（`PlanLauncherDelete` 生成删除计划/文件数）→ `appcore/launcher_delete.go:73`（`launcherDeleteRoot`：LARP 的 `bin` 布局删 `Larp` 根目录）→ `appcore/launcher_delete.go:125`（`ExecuteLauncherDelete`）→ `appcore/launcher_delete.go:146`（`unsafeLauncherDeleteReason` 拒绝删游戏目录/上级目录/用户目录/盘符根） |
| 导入 MOD / 下一步提示 | `main_windows.go:976`（`importPaths`）、`main_windows.go:1249`（`updateActionState`）、`main_windows.go:1351`（`updateNextStep`） |
| 系统现代文件夹选择框（任意磁盘可选） / 自动查找动态枚举全盘（C 盘也扫）并显示识别依据 | `folder_picker_windows.go:129`（`chooseFolderNative`，`IFileOpenDialog` + `FOS_PICKFOLDERS`）、`:111`（`setPickerInitialFolder` 只定位不锁根）、`main_windows.go:745`（`chooseGameDir` 选择游戏目录）、`main_windows.go:814`（`chooseManualModsDir` 手动指定 MOD 文件夹）、`appcore/drives_windows.go:12`（`listFixedDriveRoots` 动态枚举固定磁盘）、`main_windows.go:764`（`autoFindGameDir`）、`appcore/launcher.go:759`（`DiscoverGameDirs`） |
| 图标 / 清单 / 版本信息 | `winres/icon.png` / `winres/icon.ico`（GTA VI 官方 logo）、`winres/winres.json`（1.9.4.0；`CompanyName` = `GTA VI 查询站`）、`rsrc_windows_amd64.syso` |

目录：

```
GTA6ModInstaller/
├── main_windows.go       Windows 主窗口、四页构建、状态与安装/卸载流程
├── folder_picker_windows.go  v1.3.5 系统现代文件夹选择框（不锁盘）
├── ui_kit_windows.go     v1.3 主题/字体/GDI 绘制 helper、提示条、按钮
├── ui_sidebar_windows.go v1.3 深色侧栏
├── ui_layout_windows.go  v1.3 卡片/标题块/竖向滚动区 helper
├── ui_rows_windows.go    v1.3 启动器行 / MOD 行自绘控件（v1.4.0 缩放重绘）
├── ui_icons_windows.go   v1.4.0 新增：GDI 自绘提醒图标 / 盾牌 / 地球 / 外链 / 行走小人
├── ui_site_windows.go    v1.4.0 新增：侧栏「工具提供入口」卡片绘制与打开浏览器（v1.4.1 移到安全提示上方）
├── ui_dialogs_windows.go v1.5.0 新增：前置组件勾选弹窗 + 删除启动器弹窗/确认/执行（已全量存档保护）
├── installed_windows.go  v1.3 进度条、已安装清单、卸载选中流程（v1.4.0 小人行走动画 + 缩放重绘）
├── main_other.go         非 Windows 占位
├── appcore/              核心逻辑与单元测试
│   ├── inventory_scan.go v1.3.1 新增：真实 mods 目录扫描/分类
│   ├── drives_windows.go v1.3.5 新增：动态枚举本机所有固定磁盘（drives_other.go 为非 Windows 占位）
│   ├── uninstall_wipe.go v1.3 新增：一键卸载清空 + v1.3.1 残留复查
│   ├── uninstall.go      一键卸载入口 / 旧日志兜底 / 存档路径判断
│   ├── selective.go      清单合并 + 选择性卸载
│   ├── manifest.go       安装清单读写 / 已有 MOD 判定
│   ├── launcher.go       启动器识别（v1.3.6 界面只用 DetectLaunchersInDir 扫所选游戏目录；v1.3.7 全盘自动查找含 C 盘，按完整游戏文件识别 GTA6 目录）
│   ├── launcher_delete.go v1.3.6 新增：启动器删除计划 + 安全校验 + 真实删盘
│   ├── launcher_delete_test.go v1.3.6 新增：只扫所选目录、防 C 盘误检、删盘与危险路径测试
│   ├── launcher_delete_save_test.go v1.5.0 新增：删除启动器保留全部存档、识别多种启动器
│   ├── prereq_selection_test.go v1.5.0 新增：前置组件勾选安装与 loose MOD 缺 vicerpf 报错
│   ├── mod.go            MOD 解析与映射
│   ├── install.go        安装主流程
│   ├── vicehook.go       官方前置解析 / 下载 / 校验
│   └── *_test.go         单元测试（含 v1.3.1 新增 inventory_scan_test.go）
├── winres/               winres.json（1.9.4.0）、icon（GTA VI 官方 logo）
├── rsrc_windows_amd64.syso  已嵌入图标、DPI 清单、版本信息（1.5.0，公司/版权均为 GTA VI 查询站）
├── dist/GTA6ModInstaller.exe
├── dist/使用说明.txt
└── dist/GTA6ModInstaller-v1.5.0.zip   给玩家的上传包
```

## 测试记录

```bash
GOPROXY=https://goproxy.cn,direct go test ./appcore
```

- 普通单测全部通过（v1.3.1 构建时运行）：在原有用例上新增并通过：
  - `TestDetectAppDataLaunchersRequiresExe`：`%LOCALAPPDATA%\larp` 只剩 cache/data、没有 `larp.exe` 时不会识别 LARP；补回 `larp.exe` 后正常识别；
  - `TestScannedModsFolderInventoryAndSelectiveRemove`：无 manifest 的 VODKA 风格目录能扫出前置、`Kerosene（修改器）`（asi + 文件夹）、`loose（资源目录）`、独立 asi、日志配置；只勾 Kerosene 只删它 3 个文件并删掉空文件夹，前置/loose/日志/存档全部保留；再分别删除 loose、前置、日志配置，存档和 mods 根目录始终保留；
  - `TestWipeModsDirReportsResidualCheck`：一键卸载清空 5 个文件、保留 `saves`，`Residual` 为空，汇总出现「MOD 文件夹已清空，没有残留」。
- v1.3.8 新增并通过：
  - `go test ./appcore -count=1`、Windows 目标 `go vet ./...` 均通过；真实网络集成测试 `go test ./appcore -tags=integration -run TestRealViceHookOfficialDownload -count=1 -v -timeout 180s` 通过（v0.37.0 官方包 + loader 下载、SHA-256 与包内文件校验均通过，耗时约 5.85 秒）。
  - `TestRaceDownloadPrefersFastSourceAndCancelsSlow`（`appcore/vicehook_mirror_test.go:21`）：快源在 600KB 完成后立即采用，慢源的请求被取消并收到 context 取消信号，目录里只剩最终文件，没有 `.partN` 残留；
  - `TestRaceDownloadIgnoresCorruptSource`（`appcore/vicehook_mirror_test.go:87`）：先下完的损坏源因 SHA-256 不匹配被淘汰且它的 `.partN` 被删除，较慢的正确源继续下载并最终成功；
  - `TestDownloadReleaseCancelRemovesPartialFile`（`appcore/vicehook_mirror_test.go:137`）：取消后返回 `context.Canceled`，缓存目录 0 项残留；
  - `TestDownloadReleaseProgressDetailHasNoPercentSign`（`appcore/vicehook_mirror_test.go:218`）：下载进度文案中不再出现 `%`，不会与右侧进度条百分比重复；
  - `TestDefaultHostsAddProjectMirrorAndAccelerators`（`appcore/vicehook_mirror_test.go:241`）：默认官方主机才追加项目镜像与三个公共加速前缀，自定义/本地主机不拉入公共源；
  - Windows 实机验收（v1.3.8 最终 exe，8,996,864 字节，SHA-256 `988feca3e8706ab676be5242714c864355fea0755bd53cedafa7b95a43ca2b2e`，隔离用户目录 `user8` + 假游戏目录 `fakegame`）：点「只装前置」后从 23:11:56 到 23:12:40 完成（约 44 秒），中途截图状态行「正在下载 ViceHook v0.37.0（9.8 / 23.4 MB）…」右侧只有进度条上的「34%」；完成后真实写入 `ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi`、`ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll` 6 个文件，缓存只留下 `ViceHook-0.37.0-windows-x64.zip`（24,582,332 字节，无 `.part`）；清空隔离缓存后再点「只装前置」，看到 27% 进度时点「取消」，约 1 秒内进度条与取消按钮消失、提示「已取消：正在下载的临时文件已清理；已写入的文件不会自动回滚。」，复查隔离缓存目录为 0 项，之前装好的 6 个前置文件保持不变。
- v1.3.7 新增并通过：
  - `TestDiscoverGameDirsRecognizesCyberleekAndSkipsLauncherLeftovers`：模拟“大葱哥”Cyberleek Xbox 版目录（没有 exe，只有 `common.rpf`、`levels.rpf`、`gameos.xvd`、`data\common.rpf`、Xbox 版清单），`GameDirEvidence` / `LooksLikeGameDir` / `DiscoverGameDirs` 均能识别，且排在有 `game_scarlett_master.exe` 的标准版之后；`AppData\Local\vesper`（带 exe + mods）、只有 `mods` 的目录、只有 GTA V `common.rpf` 的目录全部不识别；直接以所在盘根目录扫描也能找到它。
  - `go test ./appcore -count=1`、Windows 目标 `go vet ./...` 均通过；Windows 实机验收（v1.3.7，隔离用户目录 `user7`，C 盘放无 exe 的假 `C:\GTA6 大葱哥版`，隔离 AppData 放假 Vesper+mods）：点「自动查找」同时列出 `D:\GTA VI\GTA6.Xbox.v1.0.2.1-CYBERLEEK`（找到 `game_scarlett_master.exe`）和 `C:\GTA6 大葱哥版`（`GTA6 完整游戏文件：common.rpf、levels.rpf、gameos.xvd、data\common.rpf`），不再跳过 C 盘；随后第 2 步只显示所选真实游戏目录里的 VODKA，C 盘 AppData 假 Vesper 未出现。
- v1.3.6 新增并通过：
  - `TestDetectLaunchersInDirOnlyScansSelectedDir`：游戏目录放 VODKA + LARP，同时在隔离 AppData 放 victory / vesper / kovak 等假启动器；`DetectLaunchersInDir` 只识别游戏目录内的 2 个启动器，返回路径全部在游戏目录下，不出现任何 AppData 启动器；空游戏目录即使 AppData 有启动器也返回 0 个。
  - `TestPlanAndExecuteLauncherDelete`：VODKA 删除计划为整个 `VODKA` 文件夹（3 个文件），执行后目录消失、游戏本体保留；LARP 的 exe 在 `Larp\bin` 时删除计划指向整个 `Larp` 根目录；ReVIctory 的 `victory.exe` 在游戏根目录时只删该 exe，游戏目录和 `mods` 保留；游戏上级目录、用户根目录、游戏目录本身、`/` 等危险路径全部拒绝。
  - （v1.3.6 当时的 `TestExcludeSystemDrive` 已在 v1.3.7 随 C 盘恢复扫描而移除。）
  - Windows 实机验收（v1.3.6，隔离用户目录 + 假游戏目录 `D:\g6ui_test_v136\game`，C 盘 AppData 同时放假 Vesper / victory / LARP）：第 2 步只显示 D 盘游戏目录里的 VODKA、LARP 两行（C 盘假启动器均未出现）；点 LARP 行「删除」弹出确认框写明 `D:\g6ui_test_v136\game\Larp`、3 个文件；点「否」后目录和 exe 原样保留；再点「删除」→「是」后 `Larp` 整个目录从硬盘消失，列表只剩 VODKA，提示「已从硬盘删除「LARP」：…」，游戏根目录和 VODKA 文件未动。
  - （v1.3.6 当时自动查找曾跳过 C 盘；v1.3.7 已恢复 C 盘扫描，实测见上。）
- v1.3.5 新增并通过（Windows 实机验收，本机有 C / D / E 三个盘，exe SHA-256 `f57ef25311840826f2abf9c4df35b58438a7d5746124ad996881c81c7e11bbb7`）：
  - 第 1 步点「选择目录…」（原目录在 D 盘）：系统现代文件夹选择框左侧导航列出「此电脑 → Win10Pro X64 (C:)、软件 (D:)、文档 (E:)」，初始定位在 D 盘游戏目录；点 E 盘可切到 `E:\`，选中 `FeverApps` 后点「选择此目录」，主界面游戏根目录输入框回填 `E:\FeverApps` 并自动跳到第 2 步，确认跨盘选择正常。
  - 第 2 步点「手动指定 MOD 文件夹…」同样弹出系统现代选择框，左侧显示 C / D / E 三个盘，初始定位 D 盘游戏目录；按 Esc 取消不修改列表。
  - 点「自动查找」：用动态枚举出的固定磁盘（C/D/E）扫描，最终自动选中 `D:\GTA VI\GTA6.Xbox.v1.0.2.1-CYBERLEEK`，识别出该目录的 `VODKA\mods`（以及隔离测试用 Vesper），没有预设或误选 C 盘。
  - `go test ./appcore -count=1`、Windows 目标 `go vet ./...` 均通过；`folder_picker_windows.go` 走 COM vtable（`IFileOpenDialog::Show/GetResult` + `IShellItem::GetDisplayName`），`appcore/drives_windows.go` 用 `GetLogicalDriveStringsW` + `GetDriveTypeW` 只在 `DRIVE_FIXED` 时加入扫描列表。
- v1.3.4 新增并通过：
  - `TestInstallModsOnlyAfterPrereqOnlyInstallsModsWithoutDownloading`：先「只装前置」（Vesper + VODKA），再把解析器指向不可达地址只装 MOD：确认不重新下载前置（下载计数不变），只写入 MOD 的 2 个文件 × 2 个启动器，核心和 loader 不动，manifest 保留前置记录并追加 MOD 记录，汇总写「仅安装已勾选的 MOD」；
  - `TestInstallModsOnlyRequiresExistingPrereqs`：缺前置目录、缺核心文件、带 loose 资源的 MOD 缺 `vicerpf_mods.dll`、Vesper 缺 `xinput1_4.dll` 时均明确报错并提示先点「只装前置」或「一键安装」；
  - `TestInstallPrereqOnlyWithoutModsInstallsLauncherPrereqs`（v1.3.4 更新）：只装前置现在也会写入 `vicerpf_mods.dll`，保证之后任何 MOD 都能直接点「只装 MOD」；
  - Windows 实机 mock 验收（v1.3.4 最终构建，隔离用户目录，exe SHA-256 `2bb7c4bda2bfbc9e943350fdaa0094e41471d180f76e8c5e56dec2db94129569`）：
    1. 干净目录（Vesper + 缓存好的 ViceHook v0.37.0）直接点「只装前置」：真实写入 6 个核心文件（`ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi`、`ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll`）+ `vesper\xinput1_4.dll`（26,888 字节）；「已安装内容」显示「前置 1 组 · MOD 0 个 / 含加载器 / 共 7 个文件」，顶部提示「前置安装完成（ViceHook v0.37.0）。要装 MOD 就去第 3 步导入勾选，再回这里点「只装 MOD」。」完整显示、无省略号。
    2. 导入 `ModsOnlyDemo.zip`（含 `ModsOnlyDemo.asi` + `loose/modsonly/stream/test.ztd`）后自动跳到第 4 步并自动勾选，顶部提示完整显示；点「只装 MOD」只写 2 个 MOD 文件（mtime 21:36:25），7 个前置/loader 文件的 mtime 保持 21:35:43 未动，日志无下载/重写前置阶段，清单保留前置并追加 MOD；顶部提示「MOD 安装完成（写入 2 个文件，未重下前置）。还要装别的 MOD 就导入后点「只装 MOD」；下方可打勾卸载。」完整显示、无省略号。
    3. 点「一键卸载」并确认：弹窗显示「共删除 8 个文件、1 个 loader」「MOD 文件夹已清空，没有残留」；复查真实文件系统 `vesper\mods` 递归 0 项、`vesper\xinput1_4.dll` 不存在；顶部卸载完成提示完整显示。
  - 前置缺项保护（同为 v1.3.4 逻辑，前版构建实机 + 最终构建单测覆盖）：一键卸载后再点「只装 MOD」会弹出失败提示，指明缺少 `ViceHook.dll、ViceLua.asi、ViceLuau.asi`，要求先点「只装前置」或「一键安装」。
- v1.3.3 新增并通过：
  - `TestInstallPrereqOnlyRequiresTarget`：未勾选启动器时明确报错；
  - Windows 实机 mock 验收（v1.3.3，隔离用户目录）：不导入任何 MOD 进第 4 步，新增卡片和蓝色描边「只装前置」按钮可用；点击后真实装好 ViceHook v0.37.0 前置与 Vesper loader，汇总写「仅安装前置和加载器，没有安装任何 MOD」，已安装内容显示「前置 1 组 · MOD 0 个 / 含加载器」；一键卸载删除 5 个前置文件和登记的 `xinput1_4.dll`，mods 0 残留；随后导入演示 MOD 点原「一键安装」，仍正常写入前置 + 2 个 MOD 文件。
- v1.3.2 新增并通过：
  - `TestDetectLaunchers`：fixture 增加 `%LOCALAPPDATA%\vesper\vesper.exe`，确认 Vesper 被识别为 `NeedsLoader=true`、`LoaderDir` 指向 `vesper` 目录、`mods` 指向 `vesper\mods`；
  - `TestInstallAllVesperDownloadsAndPlacesLoader`：只勾 Vesper 时自动下载/校验官方 ViceHook loader，`xinput1_4.dll` 放到 `vesper.exe` 旁，`ViceHook.dll`、MOD `.asi` 和 loose 资源写入 `vesper\mods`，结果汇总含 loader 安装记录。
- Windows 实机 mock 验收（v1.3.1 最终代码，隔离用户目录）：
  - 只有 `%LOCALAPPDATA%\larp\cache` 与 `Larp\data`（无 exe）时第 2 步只显示 VODKA 1 个启动器；
  - 模拟真实 VODKA `mods`（Kerosene.asi + Kerosene 目录、loose 目录、独立 asi、日志配置、saves）第 4 步完整列出前置 / Kerosene（修改器）/ loose（资源目录）/ 其他 · 日志与配置；勾 Kerosene 点「卸载选中」只删 3 个文件和 Kerosene 空目录，其余文件与 saves 保留；再点「一键卸载」后 mods 只剩 `saves\slot1.sav`，日志显示「MOD 文件夹已清空，没有残留」。
- **真实用户环境验证（v1.3.1，本机）**：
  - 第 2 步只识别到 VODKA（`D:\GTA VI\GTA6.Xbox.v1.0.2.1-CYBERLEEK\VODKA\mods`），卸载的 LARP 只剩 `%LOCALAPPDATA%` 缓存目录，不再被列出；
  - 第 4 步从真实 mods 文件夹扫描出：前置 2 个文件（`ViceHook.dll`、`vicerpf_mods.dll`）、`Kerosene（修改器）` 245 个文件、`loose（资源目录）` 1 个文件、其他 · 日志与配置 6 个文件；
  - 点击「一键卸载」确认后真实删除 **254 个文件**（Kerosene 文件夹 244 个文件 + Kerosene.asi + 前置 + loose 资源 + 日志配置），清理全部空目录；清理后复查 `VODKA\mods` 为 0 项，结果汇总显示「MOD 文件夹已清空，没有残留」；
  - 启动器目录内未登记的 `xinput1_4.dll`（VODKA 根目录，不在 mods 内）与游戏/启动器文件未动。
