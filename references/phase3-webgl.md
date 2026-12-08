# 阶段三 · 平台尝试与 WebGL 构建交付（第 23～32 步）完整手册

覆盖：APK 未交付边界的如实记录 → 下载与安装 WebGL 模块 → 平台适配 → 资源与 WASM 构建 → 真实 Chromium 验证 → ZIP 与哈希交付。

---

## 第 23 步 · Android/APK 尝试：未交付（如实记录）

- **目的**：响应用户临时提出的 APK 打包需求，并明确失败边界。
- **工具**：PowerShell、Unity Hub headless 尝试、Unity 官方发布接口、curl。
- **做法**：发现当前编辑器（实战 6000.3.2f1）**只装了 Windows 模块**；另一套 Unity 2022 的 Android 模块**不能直接复用**。尝试 Hub CLI 和官方 Android 模块 URL，但未安装成功：**下载被转到返回 404 的国内镜像**。此后用户转而要求 WebGL。
- **红线**：**没有生成、签名或在手机安装 APK；后续不能把 WebGL 成功写成 Android 也成功。**
- **输出**：`BuildTools/unity-release.json` 保存官方发布元数据；**无成功 APK 输出**。

## 第 24 步 · 查明 WebGL 下载重定向与代理规则

- **目的**：补装匹配版本的浏览器构建工具链，而不是换引擎或伪造网页。
- **工具**：Unity 官方 release API、curl HEAD/GET、网络只读检查、现有代理、官方 Unity Discussions 检索。
- **做法**：官方版本（实战 6000.3.2f1，**revision a9779f353c9b**）。WebGL 模块 URL **起初 302 到 unitychina 镜像并 404**。检查既有代理：旧系统代理端口不可用，运行中的 HTTP 代理端口为 7888；**走该端口仍被重定向**。先请用户换线路，仍失败后**明确请用户切到全局海外线路**，用户回复已全局后，服务器才返回 200 和可下载内容。**代理模式 / 线路由用户切换；没有擅自关闭证书校验或改系统安全设置。**
- **输出**：`BuildTools/unity-release.json`、`webgl-module.json`、`range.headers`、`range.test`——可用官方安装包地址和 Range 支持证据。

## 第 25 步 · 实现可恢复的大文件下载并校验

- **目的**：在慢速、连接重置情况下拿到完整官方安装包。
- **工具**：curl、Python 标准库 concurrent.futures / subprocess / pathlib / hashlib。
- **做法**：先单连接下载，随后测试 `bytes=0-1023` 得 **206 Partial Content** 确认 Range 支持。**第一次 16 并发分段在连接重置后失败；保留已有分片，重写为 16 个逻辑分片、最多 4 个并发**，按已收字节继续请求 Range，将 transfer 临时数据追加回分片。全部拼接后**核对官方 MD5**，再用 **`Get-AuthenticodeSignature`** 检查 Unity Technologies SF 签名有效。**不是「16 线程一直成功下载」——如实写最终形态 16 分片 / 4 并发。**
- **输出**：`BuildTools/download_webgl.py`、`webgl.part00～15`、`UnityWebGLSupport.exe`。实战安装包 **952,140,784 字节，MD5 `7688a8ee093ff67280a26175e6cbc7b2`**。**官方 JSON 的 downloadSize 数字与最终 HTTP Content-Length 有小差异，以真实响应长度和 MD5 校验为准。**

## 第 26 步 · 安装 WebGL 模块并重启识别

- **目的**：让同一 Unity 编辑器拥有 Emscripten / WebAssembly 构建能力。
- **工具**：官方 UnityWebGLSupport.exe、PowerShell Start-Process、UnityEditor.OpenProject。
- **做法**：执行安装器 **`/S /D=<编辑器目录>`**（实战 `C:\Users\kelicb\UnityEditors\6000.3.2f1`），隐藏安装窗口，**轮询真实安装进程**（不猜进度）。模块输出到 `Editor/Data/PlaybackEngines/WebGLSupport`。**安装期间编辑器已开始识别 / 切平台，但第一次资源构建报「当前配置无法构建」；安装结束后通过编辑器重开项目，重新识别完整工具链。Temp 内构建请求在重启后不保证存在，因此重新创建请求，而不是误判已在构建。**
- **输出**：编辑器安装目录新增 WebGLSupport / UnityEditor.WebGL.Extensions.dll、BuildTools、Bee 等组件；项目平台切为 Web。

## 第 27 步 · 为 WebGL 隔离 Steam 原生接口

- **目的**：避免浏览器执行 Windows Steam DLL 调用。
- **工具**：C# 条件编译 `UNITY_WEBGL`、Steamworks.NET 现有接口。
- **做法**：**SteamManager 在 WebGL 下编译成 Initialized=false 的轻量组件，桌面代码留在 `#else`**。SteamWrapper 的 Steamworks using 和原生成就 / 重置 / Overlay 调用在 WebGL 下排除；**Awake 将 SteamEnabled=false**，直接请求 Overlay URL 时改用 **`Application.OpenURL`**。**没有下载另一套 Steam 插件，也没有删掉桌面平台的 Steam 逻辑。**
- **输出**：修改 `Assets/Scripts/Assembly-CSharp/SteamManager.cs`、`SteamWrapper.cs`；Windows 仍保留原分支，Web 不调用 Steam 原生库。

## 第 28 步 · 为浏览器添加本地化异步预加载

- **目的**：避免网页主线程同步等待尚未下载的文字表。
- **工具**：Unity Coroutine、LocalizationSettings、Addressables、包内 API 源码。
- **做法**：SceneMethods.Load 的 WebGL 分支改为协程：**等待 `LocalizationSettings.InitializationOperation`，再 `PreloadTables`（实战预加载 UI、Numbers、Stats、Maps、Upgrades 五张表），保留 Delay 后 `LoadSceneAsync`**。桌面分支保持原流程。**这是 Web 平台资源时序处理；并非把全部中文文本烘焙进场景，也没有逐个删除所有 GetLocalizedString 调用。**
- **输出**：修改 `Assets/Scripts/Assembly-CSharp/SceneMethods.cs`；后续网页主菜单、天赋和说明中文可见（`Verification/WebGL/Home.png`、`Tooltip.png`）。

## 第 29 步 · 创建 Web 构建入口并重建资源包

- **目的**：确保导出的不是带 Windows 旧资源的空壳网页。
- **工具**：UnityEditor BuildPipeline、Addressables BuildPlayerContent、UGUI / TMP / URP 现有包。
- **做法**：新增 LegionWebBuild 菜单与请求文件监听：**停 Play → 切 WebGL → 编译稳定后构建**。**禁用 WebGL gzip/br 压缩**（减少静态托管响应头配置）、**启用 runInBackground**。将原 `Assets/StreamingAssets/aa` **移到 `BuildTools/OriginalStreamingAssets-aa` 备份**；**为有内容的资源组补 ContentUpdateGroupSchema、BundledAssetGroupSchema，设本地 BuildPath / LoadPath，选择 Packed Mode 构建器（实战索引 2），先构建本地化资源，再 BuildPlayer**。
- **大模型边界**：编写构建编排；**AssetBundle、C++、WASM 和 loader 由 Unity 自己生成**。
- **输出**：`Assets/Editor/LegionWebBuild.cs`；更新 AddressableAssetsData 的设置、组及 schemas；`BuildTools/OriginalStreamingAssets-aa`；`Builds/WebGL` 的新 StreamingAssets。

## 第 30 步 · 处理构建脚本失败并完成 WASM 构建

- **目的**：区分脚本配置失败、模块未完全识别和真正的编译耗时。
- **工具**：Editor.log、C# LINQ ToArray、Unity BuildReport、Bee / IL2CPP / clang / wasm-opt。
- **做法**：
  1. 第一次配置资源组时出现 **`Collection was modified`**：AddSchema / 资产刷新会修改被遍历集合 → **改为 `Where(...).ToArray()` 快照遍历**。
  2. 其后资源构建出现 **`Unable to build with the current configuration`** → **完整重启编辑器后重试**。
  3. 构建期间**查看 clang / wasm-opt 等真实进程，不因日志暂时不增长就重启任务**。
  4. 最终生成 `.data`、`.framework.js`、`.loader.js`、`.wasm` 和 `index.html`。
- **红线**：`Builds/WebGL/build-result.txt` 记录 **Succeeded，同时 totalErrors=2**（实战为两条 TMP Surface 着色器缺失 TMPro_Properties.cginc 的构建错误记录；实际 UI 与浏览器流程可运行，**但不能将该 BuildReport 写成「零构建错误」**）。
- **大模型边界**：按每次错误栈修正编排并监控构建状态；**没有手工编写 WASM 来替代游戏**。

## 第 31 步 · 用真实 Chromium 做网页端集成验证

- **目的**：确认导出文件不仅存在，而且能加载并进入实际游戏流程。
- **工具**：Python `http.server`；Python Playwright + Chromium 无头浏览器；浏览器 WebGL / SwiftShader（软件渲染）；截图与 console / pageerror 监听。
- **做法**：本机 `127.0.0.1:8765` 启动静态服务器。先用 test_webgl.py 交互检查，再用 test_webgl_final.py **固定时序**：等待 loader 消失 → 主菜单截图 → 点击开始新游戏 → Home 截图 → 悬停天赋 → Tooltip 截图 → 进入战斗并点击施法 → Battle 截图 → 等待结算 → Defeat 截图。**测试流量只到本机，不是自动发布到公网。**
- **大模型边界**：编写测试、查看真实浏览器截图并解释结果；**没有给浏览器内注入虚构的成功状态**。
- **输出**：`Tools/test_webgl.py`、`test_webgl_final.py`；`Verification/WebGL/*.png`、`console.json`、`console-final.json`、`result.json`。最终结果 **`pageErrors=[]`、`consoleErrors=[]`、`sessionFinished=true`**。日志仍可能有重复 Locale、缺失 Behaviour、声音未加载等 warning / log——**「无运行错误」仅指该测试采集的 error / pageerror，不代表全日志零警告，也不证明所有设备、全部关卡均测试过**。

## 第 32 步 · 整理启动说明、ZIP 与校验

- **目的**：交付可由静态服务器部署的完整目录。
- **工具**：Python pathlib / zipfile / hashlib；导出 HTML 小范围修改。
- **做法**：index.html 的 **createUnityInstance 配置加入 `autoSyncPersistentDataPath=true`**；写 `start-web.bat` 与 README.txt，说明**需 HTTP 服务、.wasm MIME 类型和保留目录结构**。ZIP 按完整 WebGL 目录打包，**`ZipFile.testzip` 检查归档**，核对 index.html 与 .wasm 存在，**计算 SHA-256**。本地服务地址只是当时预览，**不是永久公网网址**。
- **输出（实战值）**：`Builds/Legion-Breaker-WebGL.zip`：**54,802,178 字节（约 52.26 MiB）；SHA-256 `f72470a9ef8d76d01fc66842b4486aaf66e0e0331892d39041b20ff1334ec958`**。**保留许可证实际生成的 trial version 水印；未证明该许可证的具体商业分类，不应进一步推断其类型。**
- **红线**：没有使用云托管 / 发布插件或另一个前端框架重写游戏。
