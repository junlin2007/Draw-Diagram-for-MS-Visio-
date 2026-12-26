# 安装与启用（从零到全中文）

这份文档只讲**怎么装、怎么开、怎么还原**。原理、翻译表和踩坑记录见 [README.md](README.md)。

---

## 0. 一句话版

> 本机（这台 Windows 11 26H2）**已经装好**：双击桌面的 **`Draw Diagram 中文版`**（`Draw Diagram 中文版.lnk`）即可打开全中文界面（功能区 / 形状面板 / 属性面板 / 提示语都是中文）。
> 想自己从头装，按下面 1→6 走。

---

## 1. 前提

| 项目 | 说明 |
|---|---|
| 应用 | 已从 **Microsoft Store** 安装 **Draw Diagram for MS Visio**（包名 `54190photosapps10hotmail.DrawDiagram`，1.7.6.0 版），并至少启动过一次。没有就先装并运行一次再继续 |
| Python | 3.9+（`python --version`） |
| Python 依赖 | `pip install pywinauto pyautogui pyperclip pillow`（`build_patch.py` 驱动 UniTranslator 界面用） |
| UniTranslator v2.4.1 | 仅**重建汉化 `VsdxEditor.dll`** 时需要。下载 zip：<https://github.com/UlyssesWu/BAML-Translator/releases/download/v2.4.1/Ulysses-UniTranslator-v2.4.1.zip>，解压到 `tools\UniTranslator\`（即 `tools\UniTranslator\UniTranslator.exe` 存在） |
| .NET SDK 8 | 仅**构建 DevExpress 中文卫星**时需要。无需管理员，装到用户目录：<br>`iwr https://dot.net/v1/dotnet-install.ps1 -OutFile dotnet-install.ps1`<br>`powershell -ExecutionPolicy Bypass -File .\dotnet-install.ps1 -Channel 8.0 -InstallDir "$env:USERPROFILE\.dotnet"`<br>装完把 `%USERPROFILE%\.dotnet` 加进 PATH，或给脚本传 `--dotnet "%USERPROFILE%\.dotnet\dotnet.exe"` |

> 说明：步骤 2、3（汉化 DLL、卫星）如果直接从仓库 Release 拿到成品/或者你机器上已经构建过，可以跳过；`install.ps1` 找不到卫星会提示。

---

## 2. 找到已安装的 `VsdxEditor.dll`

```powershell
$app = Get-AppxPackage *DrawDiagram* | Select-Object -First 1
$dll = Join-Path $app.InstallLocation 'VsdxEditor.App\VsdxEditor.dll'
$dll
```

输出类似 `C:\Program Files\WindowsApps\54190photosapps10hotmail.DrawDiagram_1.7.6.0_x64__r5xbaw46pkkca\VsdxEditor.App\VsdxEditor.dll`。

---

## 3. 重建汉化 `VsdxEditor.dll`（应用自身 121 条文字）

在仓库根目录打开 PowerShell：

```powershell
python tools\build_patch.py build --dll "$dll" --out patch\VsdxEditor.dll
```

脚本会自动：开 UniTranslator → 勾 `HardCode Mode` → 打开 $dll → 载入 `translations\zh-CN.csv`（含 BAML + 硬编码共 463 条里的 121 条译文）→ Process → Save As 到 `patch\VsdxEditor.dll`，并校验中文标记「新建绘图。」。
需要人工干预时（弹窗没点、界面卡住）直接看终端输出，`--unitranslator` 可指定 UniTranslator 路径。想重新提取英文字符串用：

```powershell
python tools\build_patch.py extract --dll "$dll" --out translations\strings.en.csv
```

---

## 4. 构建 DevExpress 中文卫星（主界面 778 条文字）

主编辑器（功能区、形状面板、属性面板、提示语）是 DevExpress WPF Diagram Designer 控件画的，靠 `VsdxEditor.App\zh-Hans\` 下的**卫星资源程序集**汉化：

```powershell
python tools\build_dx_satellite.py
# dotnet 不在 PATH 时：
python tools\build_dx_satellite.py --dotnet "%USERPROFILE%\.dotnet\dotnet.exe"
```

成功输出：

```
[OK] DevExpress.Diagram.v25.1.Core  (714 strings) -> build\dxsat\DevExpress.Diagram.v25.1.Core\out\zh-Hans\DevExpress.Diagram.v25.1.Core.resources.dll
[OK] DevExpress.Xpf.PropertyGrid  (6 strings) -> ...
[OK] DevExpress.Xpf.Core  (58 strings) -> ...
```

产物在 `build\dxsat\<程序集名>\out\zh-Hans\*.resources.dll`。**第 5 步的安装脚本会自动把它们拷进应用的 `zh-Hans\` 目录**（只要 `build\dxsat` 里存在）。也可以单独部署：

```powershell
python tools\build_dx_satellite.py --deploy "%LOCALAPPDATA%\Packages\DrawDiagramZh\pkg\VsdxEditor.App"
```

> 卫星要求版本与主程序集一致（当前为 25.1.3.0，脚本已写好）。应用从 Store 更新后 DevExpress 版本若变化，要同步改 `tools\build_dx_satellite.py` 里的 `version`。

---

## 5. 安装（写入本机）

双击 **`tools\install-as-admin.cmd`** → UAC 弹窗点「是」。脚本会（日志在 `backup\install.log`）：

1. 找到已安装的 DrawDiagram 包并把原版 `VsdxEditor.dll` 备份到 `backup\VsdxEditor.dll.<版本>.orig`；
2. **先试原地替换**（老系统可行）；
3. 如果 Windows 拒绝写 `WindowsApps`（Win11 26H2 即使管理员 / SYSTEM 也写不进，实测），自动改走**散装包重新注册**：
   - 把整个包目录复制到 `%LOCALAPPDATA%\Packages\DrawDiagramZh\pkg`，放入汉化 `patch\VsdxEditor.dll`；
   - 删掉复制来的 `AppxSignature.p7x`、`AppxBlockMap.xml`、`AppxMetadata\`、`microsoft.system.package.metadata\`（散装包不能带失效签名）；
   - 打开开发者模式（`AllowDevelopmentWithoutDevLicense=1`），`Remove-AppxPackage` 移除旧注册（**WindowsApps 原文件不动**），`Add-AppxPackage -Register` 注册散装包；
4. 从 `build\dxsat\*\out\zh-Hans\` 把 3 个 `DevExpress.*.resources.dll` 拷到 `%LOCALAPPDATA%\Packages\DrawDiagramZh\pkg\VsdxEditor.App\zh-Hans\`；
5. 在桌面创建快捷方式 **`Draw Diagram 中文版.lnk`**（目标 `explorer.exe shell:AppsFolder\<包族名>!App`，图标取 exe）；
6. 把安装方式记到 `backup\install_state.txt`。

成功会看到绿色 **`[OK] Chinese patch installed (mode D) ...`**。

> 也可以从管理员 PowerShell 直接跑脚本：`powershell -ExecutionPolicy Bypass -File tools\install.ps1 -PatchedDll .\patch\VsdxEditor.dll`

---

## 6. 打开与验证

- 双击桌面 **`Draw Diagram 中文版`**，或开始菜单里的 **Draw Diagram**。
- 正常时：启动闪屏「专业图表工具 / 版本 1.7.6 / 正在初始化…」→ 主窗口标题「未命名 — Draw Diagram for MS Visio」，功能区「开始 / 插入 / 设计 / 视图」，左上「形状 / 搜索形状... / 快速形状 / 基本形状…」，形状「矩形 / 椭圆 / 三角形…」，右侧「属性」，左下「页面…新建绘图。」。
- **不要**去双击 `%LOCALAPPDATA%\Packages\DrawDiagramZh\pkg\VsdxEditor.App\VsdxEditor.exe`——脱离包身份启动会被应用拦截，弹「只能从 Microsoft Store 安装后运行」。就用快捷方式或开始菜单。

---

## 7. 还原（卸载补丁）

双击 **`tools\uninstall-as-admin.cmd`**（UAC 点是），`uninstall.ps1` 会：

- 检测到是散装包（mode D）：`Remove-AppxPackage` 移除散装注册，再用 `Add-AppxPackage -Register "<原 WindowsApps>\AppxManifest.xml" -DisableDevelopmentMode` 把 Store 原版注册恢复回去；
- 若之前走的是原地替换（mode C）：从 `backup\` 写回原版 DLL；
- 最后删除 `backup\install_state.txt`。

还原后想彻底清干净，可手动删 `%LOCALAPPDATA%\Packages\DrawDiagramZh\`（复制的散装包，几百 MB）和桌面快捷方式。还原失败时：打开 Microsoft Store → 库 → 重新安装 / 修复 Draw Diagram（原 `WindowsApps` 文件从未被改过，购买记录也在）。

---

## 8. 常见问题

| 现象 | 原因 / 处理 |
|---|---|
| 启动一直卡在闪屏「正在初始化…」 | BAML 译文破坏资源键。最典型是 `Export`（升级窗里的功能标题）若译成「导出」会让启动卡死；`translations\zh-CN.csv` 已把它留空。重新跑第 3 步构建，再重新安装。改翻译后务必实机启动验证 |
| 安装脚本报「对路径 …VsdxEditor.dll 的访问被拒绝」 | Win11 26H2 的 `WindowsApps` 文件连管理员/SYSTEM 都写不进（`takeown`/`icacls` 返回成功也不行）。这是预期，脚本会自动转散装包方案；不要停掉脚本。若你是手动操作，请改用 `install-as-admin.cmd` |
| `Add-AppxPackage -Register` 报 `0x80073CF9 … AppxBundleManifest.xml` | 旧 Store 注册是捆绑（bundle）形态，直接注册散装清单会被拒。脚本会先 `Remove-AppxPackage` 再注册；`Add-AppxPackage -Register "<WindowsApps 原清单>" -DisableDevelopmentMode` 则用于把官方注册装回去 |
| 提示「此副本不是从 Microsoft Store 安装…功能均已解锁」 | 散装包（开发者模式）启动时应用自己的提示，已汉化；功能正常 |
| 功能区 / 形状面板还是英文 | `zh-Hans` 里少了卫星：确认 `%LOCALAPPDATA%\Packages\DrawDiagramZh\pkg\VsdxEditor.App\zh-Hans\` 下有 `DevExpress.Diagram.v25.1.Core.resources.dll`、`DevExpress.Xpf.Core.resources.dll`、`DevExpress.Xpf.PropertyGrid.resources.dll`。缺就重跑第 4 步并 `--deploy` |
| 启动先弹「解锁高级功能」（现为中文） | 应用自身的试用次数用完后的升级提示窗；关掉后才能进主窗口。试用/设置数据在 `%LOCALAPPDATA%\Packages\54190photosapps10hotmail.DrawDiagram_r5xbaw46pkkca\`（`Settings`、`SystemAppData`），反复试装/调试会消耗次数；删掉该目录可回到首次启动状态（不影响购买记录）。调试时注意别反复重启把次数耗光 |
| 仍然残留的英文 | 品牌名；属性面板搜索框占位 `Search`、左下页码 `Page 0`（DevExpress 另几处未收录资源）；应用自身 4 条 emoji 升级标题与 `© 2026…` 版权行（UniTranslator 导出会把 emoji 变成 `?`，匹配不上原文） |
| Store 自动更新后变回英文/失效 | 版本目录变了，补丁随旧目录一起失效。重新执行第 2→5 步即可（先确认新版本的 DevExpress 仍是 25.1.3） |

---

## 9. 仓库文件一览

```
README.md                       原理、翻译覆盖、踩坑记录
INSTALL.md                      本文件：安装与启用步骤
LICENSE
translations/
  zh-CN.csv                     应用自身界面译文 121 条（Origin,Trans）
  strings.en.csv                从 VsdxEditor.dll 抽出的 463 条英文
  devexpress-diagram.zh-Hans.tsv         DevExpress Diagram Core 714 条
  devexpress-xpfcore-bars.zh-Hans.tsv    DevExpress Xpf.Core Bars 58 条
  devexpress-propertygrid.zh-Hans.tsv    DevExpress Xpf.PropertyGrid 6 条
tools/
  build_patch.py                重建汉化 VsdxEditor.dll（驱动 UniTranslator）
  build_dx_satellite.py         构建并部署 DevExpress zh-Hans 卫星（需 .NET SDK）
  install.ps1 / install-as-admin.cmd      安装（UAC 自提权）
  uninstall.ps1 / uninstall-as-admin.cmd  还原
docs/
  screenshot-main.png           全中文主界面实测截图
  screenshot-splash.png         启动闪屏截图
build/ backup/ patch/ _work/   本地产物与备份（.gitignore 已忽略，不入库）
```
