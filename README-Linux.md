# GTA6 模组安装助手 v1.6.1-Linux

给 Linux 玩家用的 **本地运行版 GTA6 模组安装助手**。功能与 Windows v1.6.1 对齐：选择 GTA VI 游戏根目录、识别游戏目录和 Wine / Proton 前缀里的启动器、导入并勾选自己的 MOD、点「一键安装 / 只装前置 / 只装 MOD」从 ViceHook 官方源下载并校验前置、一键卸载、卸载选中、删除启动器（先确认，且绝不删存档）。

> Linux 版运行形态：一个单文件可执行程序（静态链接，不需要安装运行库），启动后在本机 `127.0.0.1` 起一个只允许本机访问的临时网页服务，并自动用默认浏览器打开界面；不需要安装 GTK / WebKit，界面内嵌在程序里，不依赖外部网页资源。关掉终端或按 `Ctrl+C` 就会退出，浏览器里的页面随之失效。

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

## 四步操作

1. **选择游戏目录**：可以点「自动查找」扫描本机常见位置里的 GTA VI 游戏目录（包含 `game_scarlett_master.exe` 的完整游戏目录），也可以在文件夹选择器里自己选（可切换任意目录、输入路径、返回上一级）。工具不会把候选锁死在某个盘，也不会在没选游戏目录时乱扫 AppData 残留。
2. **确认启动器**：只在所选游戏目录里识别启动器（VODKA、LARP / CNF-Larp / GIMZZY、VIctory、ReVIctory、Bogdy's VIctory、darner 等）；Linux 上还会扫描 Wine / Proton 前缀（`$WINEPREFIX`、Steam `steamapps/compatdata/*/pfx`、Lutris、Heroic、Bottles、`~/.wine` 等）里的 `%LOCALAPPDATA%` / `%APPDATA%`，识别装在 Wine 前缀里的 Vesper、LARP、Kovak、MiniXS 等启动器。可勾选要装的启动器、手动指定 MOD 文件夹；也能点「删除启动器」。
3. **导入 MOD**：把 `.zip`、单个 `.asi / .js / .lua / .luau / .rpf` 或模型资源（`.ytd/.yft/.ydd` 等）拖进页面或点「导入 MOD / 单文件…」选择；工具把文件存到本机自己的 `imports` 目录并解析（支持 ASI 插件、Lua/JS 脚本、模型/角色资源包、loose / RPF 资源等），模型/角色/资源包按 `loose/<MOD 名>/...` 写入 mods；导入后自动勾选；也可以点「扫描下载目录」扫描 XDG 下载目录（默认 `~/Downloads`，中文系统可能是 `~/下载`，会读取 `~/.config/user-dirs.dirs`）。
4. **安装与卸载**：
   - **一键安装**：先弹出「选择要安装的前置组件」，核心 `ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi` 锁定必装；需要 loader 的启动器（如 Vesper）会锁定 `xinput1_4.dll` 并装到启动器程序目录；`ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll` 默认勾选可取消（勾选的 MOD 需要 loose / RPF 资源时 `vicerpf_mods.dll` 会自动锁定必装）；`ViceMenu.asi` 默认不勾；额外可选 `Kerosene 菜单`（每次从 GitHub 官方源拉最新版，自动匹配 larp / victory-darner 版本，官方 SHA256 校验）和 `WorldSmith 修改器`（每次从 GitLab 官方源拉最新版），两者默认不勾，勾选才会下载；Kerosene 与 ViceMenu 自动互斥不能同时勾。点「取消」不写任何文件。
   - **只装前置**：同样弹组件勾选框，只补所选启动器的官方前置和 loader。
   - **只装 MOD**：前置已就绪时只写入勾选的 MOD，不重新下载前置；如果目标启动器缺核心前置会明确报错并提示先装前置，不会假装成功。
   - **安装前冲突预检**：点「一键安装 / 只装 MOD」前会先比对选中 MOD 之间、以及与目标 mods 目录已有文件的冲突（「只装前置」不写 MOD，不涉及此类冲突）。**严重冲突**（不同 MOD 写同一路径但内容不同，或要覆盖已有不同内容的文件）直接弹「发现严重冲突，已取消安装」并阻断，不下载、不写文件；**轻微提醒**（`.ini` 保留旧配置、重复同内容文件跳过、同一 MOD 更新等）弹「安装前有提醒（可以继续）」，点「知道了，继续」才会往下走。页面弹窗只是第一道，后端在 prepare 和 start 接口也各拦一次。
- **MOD 写入失败回滚**：写入某个 MOD 前会自动备份将被覆盖的旧文件；中途读文件/写文件失败时，自动删除本次新写的文件并恢复旧文件，不会留下装了一半的残包。
- **取消安装**：进度条右侧「取消」会立刻中止全部网络请求，并删掉正在写的 `.part` 临时文件；已成功写入游戏目录的文件不会因主动取消而回滚（界面会说明）。进度条右侧只有**一个百分比**，进度条上方跟着走一个卡通小人。
   - **卸载**：`一键卸载` 清空所选启动器的 `mods` 文件夹（保留存档和游戏本体）；`卸载选中` 只删勾选的 MOD，不连带前置。已安装清单会实时显示每组前置与 MOD。
   - **删除启动器**：第 2 步的「删除启动器…」或每行「删除」会列出可删启动器、将删文件数、保留存档项；点删除必定先弹出确定 / 取消确认框，明确提示点确定会把启动器程序、配置和 `mods` 等文件从硬盘永久删除且不可恢复。**存档绝对不删**：`DATA/data`、`save/saves/savegame/savedata/profile` 等存档目录整棵子树跳过，`.sav/.save/.sg/.profile` 等存档文件以及启动器旁边的存档目录 / 其它磁盘上的存档都不会动；只扫描所选游戏目录和 Wine 前缀里识别到的启动器，不会全盘乱删。

## 数据目录与安全说明

- 本工具自己的配置、缓存、导入的 MOD 和日志放在：`$XDG_DATA_HOME/GTA6ModInstaller`（默认 `~/.local/share/GTA6ModInstaller`，即 `settings.json`、`cache/`、`imports/`、`last-install.log`）。
- 本地网页服务只监听 `127.0.0.1` 的随机端口，所有 `/api/*` 请求都要带本次启动生成的随机 token；程序退出后端口和 token 失效。
- 下载前置时仍走 ViceHook 官方版本信息 + 多源并发下载（官方镜像、GitHub 官方、公共 GitHub 加速），任一源先完成且整包 SHA-256 校验通过才采用；取消或失败会清理临时 `.part` 文件。
- 不要在游戏或启动器运行时点安装；工具会通过 `/proc` 检测常见游戏 / 启动器进程并提示先退出。
- 与 Windows 版的区别只有界面载体：Linux 版界面在默认浏览器里（本地 Web UI），不是原生 GTK 窗口；其余功能、前置校验、冲突预检、写入回滚、存档保护、删除确认与 Windows v1.6.1 一致。Linux 版不提供 Windows 的 `GTA6ModInstaller.exe`。

## 关键代码位置（Linux 适配）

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