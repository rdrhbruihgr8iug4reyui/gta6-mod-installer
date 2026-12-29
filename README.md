# GTA6ModInstaller · GTA6 一键安装 MOD 工具

**当前最新版本：v1.5.0（Windows 版 v1.5.0 + Linux 版 v1.5.0-Linux）**

一个面向 Windows 10/11 64 位和 Linux x86_64 的 GTA6 MOD 安装与管理工具。用于自动识别 GTA6 游戏目录和常见启动器，安装官方 ViceHook 前置，导入并安装 MOD，以及按需卸载 MOD / 启动器。

> 说明：Windows 版和 Linux 版都在同一个 `v1.5.0` Release 中；Windows 版为当前最新版 **v1.5.0**，与 Linux 版处于同一发布批次；两个平台的功能说明、下载文件和校验值都以下方表格为准。

## 当前版本

- **Windows 版：v1.5.0** — Windows 10/11 64 位；文件 `GTA6ModInstaller.exe`，8.8 MB（9,175,552 字节）。
- **Linux 版：v1.5.0-Linux** — Linux x86_64；文件 `GTA6ModInstaller-linux-amd64.tar.gz`，3.1 MB（3,276,307 字节）。
- 发布页：<https://github.com/rdrhbruihgr8iug4reyui/gta6-mod-installer/releases/latest>

## 下载版本

| 平台 | 下载文件 | 版本 | 大小 | SHA-256 |
| --- | --- | --- | --- | --- |
| Windows 10/11 64 位 | `GTA6ModInstaller.exe` | v1.5.0 | 8.8 MB（9,175,552 字节） | `4e27a3ccada0ab8e93ec7fa377700c1f39d6583ba1a409a5ce2bae3b8fa3d7be` |
| Linux x86_64 | `GTA6ModInstaller-linux-amd64.tar.gz` | v1.5.0-Linux | 3.1 MB（3,276,307 字节） | `729ea277c38a17ad6947118b5ae0af6f25fd9f684514fd3aadbcf1bdbcbd801a` |

- Windows 版：单文件绿色程序，直接双击运行。
- Linux 版：x86_64 单文件静态链接程序，压缩包内含 `GTA6ModInstaller` 和 `使用说明.txt`；启动后在本机浏览器中打开操作界面，不需要安装其他运行库。

> 本工具是第三方社区工具，与 Rockstar Games、Take-Two Interactive 及其关联公司没有关系。

## Windows 版 v1.5.0：已确认功能

以下是 Windows 版 v1.5.0 已包含并进行说明的功能：

- **自动查找游戏目录**：扫描全部固定磁盘，按 `game_scarlett_master.exe`、`common.rpf`、`levels.rpf`、`gameos.xvd` 等完整游戏文件识别 GTA6 根目录，支持手动选择或拖入文件夹。
- **自动识别启动器**：支持 VODKA、LARP、larp-more-better、CNF-Larp 系列、GIMZZY LARP、VIctory、ReVIctory、Bogdy's VIctory、darner、Vesper、Kovak、MiniXS、VILauncher 等；识别不到时可手动指定 MOD 文件夹。
- **安装官方 ViceHook 前置**：自动下载并做 SHA-256 校验（首次约 24 MB，校验通过的包会复用）；安装 `ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi` 等核心组件，按需安装 `ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll`、`xinput1_4.dll`；`ViceMenu.asi` 默认不装并提示与 `Kerosene.asi` 的冲突。
- **导入并安装 MOD**：支持 `.zip` 压缩包和已解压文件夹，可拖拽、手动选择或扫描下载目录；自动识别 ViceHook MOD 包、ASI 插件、Lua/Luau 脚本、loose 资源、RPF 资源和菜单类 MOD；`.7z` / `.rar` 需先解压。
- **三种安装方式**：一键安装（前置 + MOD）、只装前置、只装 MOD（不重新下载前置；缺少核心前置时明确报错）。
- **卸载与清理**：支持「卸载选中」只删勾选项目、「一键卸载」清空所选 `mods` 文件夹、「删除启动器」删除启动器程序/配置/`mods` 文件；未勾选内容保持不动。
- **存档保护**：自动跳过 `DATA` / `data`、`save` / `saves`、`savegame`、`profile` / `存档` 等目录，以及 `.sav` / `.save` / `.sg` / `.profile` 等存档文件；不会删除游戏本体、其他启动器或存档。
- **使用体验与日志**：检测到游戏/启动器正在运行会提醒先退出；下载/安装可取消并清理临时文件；进度条显示单一准确百分比，运行日志保存在本机 `last-install.log`。

## 功能特性（Windows v1.5.0 / Linux v1.5.0-Linux）

### 1. 自动识别游戏目录与启动器

- 自动扫描全部固定磁盘（包括 C 盘）查找完整的 GTA6 游戏目录，不把单独的 `mods` 文件夹或 AppData 启动器残留当成游戏目录。
- 通过完整游戏文件识别，例如 `game_scarlett_master.exe`，或 `common.rpf`、`levels.rpf`、`gameos.xvd` 等完整游戏文件。
- 支持 GTA6 大葱哥 / Cyberleek 版等常见整合版本。
- 也支持手动选择游戏根目录，或把游戏文件夹、MOD `.zip` 直接拖进窗口。
- 自动识别本机和游戏目录中的常见启动器 / 安装位置，包括：
  - VODKA、LARP、larp-more-better、CNF-Larp / CNF-Larp-AMD / CNF-Larp-Community、GIMZZY LARP
  - VIctory、ReVIctory、Bogdy's VIctory、darner、Vesper、Kovak、MiniXS、VILauncher 等
- Linux 版还会识别 Wine / Proton 前缀里的启动器，包括 Steam `compatdata`、Lutris、Heroic、Bottles 和 `~/.wine` 中的 Vesper、LARP、Kovak、MiniXS 等。
- 未检测到启动器时，可以手动指定 MOD 文件夹；扫描结果以工具实际识别为准。

### 2. 安装 ViceHook 官方前置

- 自动查询并获取官方 ViceHook 前置安装包，下载后做 **SHA-256 校验**。
- 首次下载前置约 24 MB，需要联网；已经校验通过的安装包会被复用，不会每次重复下载。
- 必装核心组件：
  - `ViceHook.dll`
  - `ViceLua.asi`
  - `ViceLuau.asi`
- 启动器需要时自动安装加载器 `xinput1_4.dll` 到启动器程序目录。
- 可选组件：
  - `ViceJS.asi`：JavaScript 脚本支持
  - `ViceModSdk.asi`：MOD SDK 支持
  - `vicerpf_mods.dll`：loose / RPF 资源支持；导入的 MOD 需要 loose / RPF 资源时会提示必须勾选
  - `ViceMenu.asi`：游戏内菜单插件，默认不装；检测到 `Kerosene.asi` 会提醒菜单插件冲突，避免重复安装
- 安装前会弹出「选择要安装的前置组件」：核心组件和所需 loader 锁定必装，其他组件按需勾选。
- 检测到 VISE 等可能冲突的组件时会给出提示，由用户决定是否保留。

### 3. 导入和安装 MOD

- 支持 **`.zip` 压缩包**和**已解压的文件夹**。
- `.7z` / `.rar` 不支持直接导入，需要先解压成文件夹后再导入。
- 三种导入方式：
  - 点击「导入 MOD 压缩包（.zip）」选择文件
  - 把 `.zip` 或 MOD 文件夹直接拖进窗口
  - 点击「扫描下载目录」，自动发现下载目录里的 MOD 压缩包（Linux 读取 XDG 下载目录，默认 `~/Downloads`）
- 自动识别常见 MOD 类型：
  - ViceHook MOD 包（带 `vicemod.json` 等）
  - ASI 插件（`.asi`）
  - Lua / Luau 脚本 MOD
  - loose 资源目录
  - RPF 资源包
  - 菜单类 MOD
- 导入后列出可安装 MOD，自行勾选要安装的项目；不会自动下载额外 MOD，也不会替你勾选。
- 目标目录中已经存在的 MOD 或前置会跳过，不重复覆盖；如需更新，先卸载再重新安装。
- `mods` 目录外的说明文件、无法识别的文件、包内自带的前置文件等会自动跳过。
- 压缩包解压体积超过 8 GB 时会停止读取，避免异常压缩包占满磁盘。

### 4. 三种安装方式

- **一键安装**：安装已勾选的启动器所需前置，再安装已勾选的 MOD。
- **只装前置**：不选 MOD，只补装官方前置、核心组件和加载器。
- **只装 MOD**：前置已经装好时，只写入已勾选的 MOD，不重新下载前置；缺少核心前置时会明确报错。
- 适合先装前置、再分批装 MOD 的用法；后续新增 MOD 时直接使用「只装 MOD」即可。

### 5. 卸载与清理

- **卸载选中**：只删除下方勾选的前置 / MOD 项目，未勾选的项目保持不动。
- **一键卸载**：清空所选启动器的 `mods` 文件夹（包含前置、MOD 和残留内容），存档类文件和文件夹会保留。
- **删除启动器**：删除所选启动器的程序、配置和 `mods` 等文件；删除前会列出将删除的文件数和保留的存档项，再次确认后才会执行；游戏本体、其他启动器以及存档全部保留。
- 删除后会列出没有删干净的文件；如果文件被占用，关闭游戏或启动器后刷新列表重新操作即可。
- 旧版安装记录里的残留 MOD 也会按文件列表处理；卸载记录中不安全的路径会被忽略。

### 6. 存档保护

以下内容不会被卸载或清理：

- 游戏本体和游戏根目录里的其他启动器
- `DATA` / `data`、`save` / `saves`、`savegame`、`profile`、`存档` 等存档文件夹
- `.sav` / `.save` / `.sg` / `.profile` 等存档文件
- 不管存档在 C 盘、D 盘还是其他磁盘 / Wine 前缀，只要被识别为存档就会保留
- `mods` 里面的存档类文件和文件夹也会跳过
- 启动器旁边的存档也不会被删除
- 没有登记的 `xinput1_4.dll`、不相关的用户文件不会被删除

### 7. 使用体验与日志

- 操作前检测到游戏或启动器正在运行，会提示先完全退出，避免文件被占用。
- 安装、下载过程可以点击进度条右侧的「取消」；取消会立即中止下载并清理未完成的临时文件。
- 进度条右侧只显示一个准确百分比，上方有卡通行走小人；只显示关键步骤，不会刷屏。
- 已安装清单会实时列出每组前置和 MOD，可打勾后卸载。
- 运行日志会保存在本机 `last-install.log`，便于排查问题。
- Windows 版日志位于工具运行目录；Linux 版位于 `$XDG_DATA_HOME/GTA6ModInstaller`（默认 `~/.local/share/GTA6ModInstaller`）。

## Windows 版 v1.5.0 使用方法

### 第一步：下载并运行

1. 打开本仓库的 **Releases** 页面，下载最新版 `GTA6ModInstaller.exe`。
2. 建议先关闭 GTA6 游戏和所有启动器。
3. 双击 `GTA6ModInstaller.exe` 运行；如果游戏或启动器安装在 `C:\Program Files` 等受保护目录，建议右键「以管理员身份运行」。
4. 如果是第一次使用，工具会联网获取官方 ViceHook 前置并校验，首次下载约 24 MB。

### 第二步：选择 GTA6 游戏目录

1. 在左侧第 1 步点击「自动查找」，工具会扫描全部固定磁盘查找完整 GTA6 游戏目录。
2. 如果没找到，或找到了多个目录，点击「手动指定」选择 GTA6 游戏根目录。
3. 游戏根目录通常包含 `game_scarlett_master.exe`，或 `common.rpf`、`levels.rpf`、`gameos.xvd` 等完整游戏文件。
4. 也可以把游戏文件夹或 MOD `.zip` 拖进窗口，工具会自动切换目录并扫描。
5. 选好目录后，工具会自动识别启动器并进入下一步。

### 第三步：确认启动器和前置组件

1. 在第 2 步确认要操作的启动器，勾选需要的启动器；多余的启动器可以取消勾选，或点行尾「删除」。
2. 查看要安装的前置组件：
   - `ViceHook.dll`、`ViceLua.asi`、`ViceLuau.asi` 是必装核心。
   - `xinput1_4.dll` 会在启动器需要时安装到启动器目录。
   - `ViceJS.asi`、`ViceModSdk.asi`、`vicerpf_mods.dll` 按需勾选。
   - `ViceMenu.asi` 默认不装，确实需要游戏内菜单再勾；如果已有 `Kerosene.asi` 会提示冲突。
3. 如果已经装好前置、只想装 MOD，可以保持启动器勾选，直接进入第 3 步导入 MOD。

### 第四步：导入 MOD

1. 在第 3 步点击「导入 MOD 压缩包（.zip）」选择 MOD 压缩包，或把 `.zip` 拖进窗口。
2. 也可以点击「扫描下载目录」，自动发现下载目录中的 MOD 压缩包。
3. 工具会识别压缩包里的 MOD 类型并列出清单；勾选要安装的 MOD。
4. `.7z` / `.rar` 请先解压，再把解压后的文件夹拖进窗口。
5. 如果压缩包里的 MOD 需要 loose / RPF 资源，工具会提示同时勾选 `vicerpf_mods.dll`。

### 第五步：安装、更新或卸载

- **首次安装全部内容**：确认启动器和 MOD 都已勾选，点击「一键安装」。
- **只补前置**：点击「只装前置」，不安装任何 MOD。
- **前置已装好，只装新 MOD**：导入并勾选 MOD 后点击「只装 MOD」。
- 等待进度完成，启动游戏检查 MOD 是否生效。
- **卸载某个 MOD 或前置**：切到「安装与卸载」，在已安装列表中勾选要删除的项目，点击「卸载选中」。
- **清空整个 mods 文件夹**：点击「一键卸载」；存档会保留。
- **删除启动器**：在第 2 步选择对应启动器后点击删除；只会删除启动器文件，不会删除游戏本体和存档。

## Linux 版 v1.5.0-Linux 使用方法

### 第一步：下载并解压

```bash
tar -xzf GTA6ModInstaller-linux-amd64.tar.gz
cd GTA6ModInstaller-linux-amd64
```

### 第二步：添加执行权限并启动

```bash
chmod +x GTA6ModInstaller
./GTA6ModInstaller
```

- 程序会在本机 `127.0.0.1` 开一个只允许本机访问的临时界面，并自动用默认浏览器打开。
- 终端会打印带本次随机口令的网址，例如 `http://127.0.0.1:xxxxx/?t=...`；如果浏览器没有自动弹出，把整段网址复制到浏览器打开。
- 使用期间不要关闭这个终端窗口；关闭窗口或按 `Ctrl+C` 就会退出工具。

可选参数：

```bash
./GTA6ModInstaller -no-browser      # 只打印网址，不自动打开浏览器
./GTA6ModInstaller -port 8088       # 指定本地端口（默认自动选空闲端口）
```

### 第三步：在浏览器界面里操作

Linux 版界面和 Windows v1.5.0 一致，按「选择游戏目录 → 确认启动器 → 导入并勾选 MOD → 安装与卸载」操作：

1. 第 1 步：自动查找或手动选择 GTA VI 游戏根目录，可以选择任意目录。
2. 第 2 步：确认工具识别到的启动器（包括 Wine / Proton 前缀里的启动器），也可以手动指定 MOD 文件夹；需要删除启动器时，工具会先列出将删除的文件数和保留的存档项，再弹确认框。
3. 第 3 步：拖入或选择 `.zip` 压缩包导入 MOD，也可以扫描 XDG 下载目录（默认 `~/Downloads`）。
4. 第 4 步：一键安装、只装前置、只装 MOD、卸载选中或一键卸载；前置组件选择、进度显示、取消清理和存档保护与 Windows 版一致。

### Linux 版数据位置

- 工具自己的配置、缓存、导入的 MOD 和日志都放在 `$XDG_DATA_HOME/GTA6ModInstaller`（默认 `~/.local/share/GTA6ModInstaller`）。
- 排查日志：`~/.local/share/GTA6ModInstaller/last-install.log`（设置了 `XDG_DATA_HOME` 时为 `$XDG_DATA_HOME/GTA6ModInstaller/last-install.log`）。
- 界面只监听本机 `127.0.0.1`，所有接口都要带本次启动随机生成的 token；退出后 token 失效。

## 常见问题

**Q：提示找不到完整的 GTA6 游戏目录怎么办？**  
A：确认选择的是游戏根目录，而不是单独的 `mods` 文件夹或启动器缓存目录。根目录应包含 `game_scarlett_master.exe`，或 `common.rpf`、`levels.rpf`、`gameos.xvd` 等完整游戏文件。

**Q：为什么导入 MOD 时提示只支持 .zip？**  
A：工具目前只直接支持 `.zip` 和已解压文件夹。`.7z` / `.rar` 请先用解压软件解压，再把文件夹拖进工具。

**Q：安装时一直卡在获取前置 / 下载失败？**  
A：首次安装前置需要联网下载约 24 MB，并会做 SHA-256 校验。请检查网络或代理后重试；已经下载并通过校验的官方安装包会复用。

**Q：卸载后 `mods` 里还有残留文件？**  
A：通常是文件被游戏或启动器占用。完全退出游戏和启动器后，点击刷新列表再操作；工具也会在提示框中列出残留文件。

**Q：ViceMenu.asi 和 Kerosene.asi 能一起装吗？**  
A：两者都是游戏内菜单插件，可能冲突。工具检测到 `Kerosene.asi` 时会提醒；只保留需要的那个即可。

**Q：一键卸载会不会删存档？**  
A：不会。工具会保留 `DATA` / `data`、`save` / `saves`、`savegame`、`profile`、`存档` 等目录，以及 `.sav` / `.save` / `.sg` / `.profile` 等存档文件；游戏本体也不会删除。

**Q：安装失败或取消后怎么办？**  
A：取消会立即中止下载并清理未完成的临时文件，但已经写入游戏目录的文件不会自动回滚。可以关闭游戏 / 启动器后重新点击安装；如果不需要了，可在「安装与卸载」里卸载对应项目。详细步骤可查看本机 `last-install.log`。

**Q：工具支持哪些启动器？**  
A：Windows 版会自动检测 VODKA、LARP、CNF-Larp、GIMZZY、VIctory、ReVIctory、Bogdy's VIctory、darner、Vesper、Kovak、MiniXS、VILauncher 等；Linux 版还会扫描 Steam `compatdata`、Lutris、Heroic、Bottles、`~/.wine` 等 Wine / Proton 前缀。不同版本的启动器目录结构可能不同，识别不到时可以手动指定 MOD 文件夹。

**Q：Linux 版为什么打开的是浏览器，不是桌面窗口？**  
A：Linux 版使用本地 Web UI：程序启动后只在 `127.0.0.1` 提供界面，并用一次性随机口令保护。用的时候保持终端窗口开启即可；关闭终端或按 `Ctrl+C` 就会退出工具。如果浏览器没有自动打开，复制终端里的完整网址手动打开，或使用 `-no-browser` 参数。

**Q：Linux 版提示权限不足或无法执行？**  
A：先执行 `chmod +x GTA6ModInstaller`。如果游戏目录或 Wine 前缀在需要更高权限的位置，请确认当前用户有读写权限后再操作。

## 卸载工具本身

- Windows：本工具是绿色单文件程序，直接删除 `GTA6ModInstaller.exe` 即可。
- Linux：删除 `GTA6ModInstaller` 可执行文件；工具配置、缓存、导入的 MOD 和日志位于 `$XDG_DATA_HOME/GTA6ModInstaller`（默认 `~/.local/share/GTA6ModInstaller`），确认不需要后可以一起删除。
- 删除工具不会自动卸载已经安装到游戏目录的前置或 MOD；如果需要清理，请先在工具里执行「卸载选中」或「一键卸载」。