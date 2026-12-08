---
name: ke-unity-game-decompile-recovery
description: 把只剩构建产物的 Unity 游戏（自解压 exe、安装目录、构建文件夹）反编译恢复成可打开、可运行、可再构建的完整 Unity 工程，并按需继续运行期修复与 WebGL 网页版交付。覆盖：解包 RAR5 SFX、ILSpy 把 Assembly-CSharp.dll 反编译成 C#、AssetRipper 导出工程、安装同版本 Unity 编辑器、45 个包依赖对齐、Missing Script 引用重建（TypeCache + Jaccard）、URP 渲染管线 / 本地化 / TMP 字体 / 布局修复、四层验证、编辑器内诊断通道、WebGL 模块下载安装、WASM 构建与真实 Chromium 验证。Use whenever the user wants to 反编译 / 逆向 / 解包 / 还原 / 恢复 a Unity game or build back to source code or an editable project, fix a decompiled / AssetRipper-exported Unity project, or build a WebGL version of a recovered game — 即使用户只说「拆包」「还原工程」「拿到游戏源码」「游戏 exe 变源码」。
---

# Unity 游戏反编译恢复源码全流程（第 0～33 步标准管线）

**用途**：把一个只剩构建产物的 Unity 游戏（如单个自解压 exe / 安装目录）恢复成**在对应版本 Unity 中可打开、可运行、可再构建**的完整工程，并按需继续运行期修复、WebGL 网页版交付、玩法数据提取。全程无任何原始源文件，所有信息从构建产物内部恢复。

**实战出处**：Legion Breaker（死灵防线）全流程验证——输入 1 个 RAR5 自解压 exe，恢复出 Unity 6000.3.2f1 完整工程（15 场景、207 个游戏 C# 脚本、762 个 ScriptableObject、158 个预制体、266 贴图 + 49 音频、45 个包依赖含 4 个本地 tgz、1800+ 处脚本引用自动修复、101 条中文烘焙进场景）+ 可浏览 WebGL 版。本 skill 中所有具体数字、GUID、命令、版本号均来自该实战，作为标准参考值；套用到新目标时按实际替换路径、版本、语言。

## 核心原则（贯穿全程，违反任何一条都会翻车）

1. **先识别再动手，禁止无边界扫描**：第 0 步必须先判定输入的真实格式与 Unity 版本 / 脚本后端；后续每一步只处理与「让游戏跑起来」直接相关的文件。
2. **解包出的原版目录是对照基准**：原版实际行为、资源编址方式（Addressables catalog.bin 等）、界面参考截图都从这里 / 用户处取证；修复判断不了时回到基准，而不是猜。
3. **证据三选一 + 最小修改 + 改前备份**：每个修改都要有「日志 / 资产 YAML / 参考图」三类证据之一支撑；改前把原件备份（如 `Temp/xxx.before-fix`）；不做全局替换——只改出错的那一个组件（例如只把主菜单那一个布局组件换成纵向，不全局替换 Horizontal→Vertical）。
4. **修复循环 = 日志取证 → 最小修改 → 真实运行/截图 → 检查原交互**。原因：反编译得到的 C# 只恢复方法逻辑；Unity 还需要正确的组件类型、序列化 GUID、资源格式、渲染配置和运行时初始化顺序。「组件能挂上、脚本能编译」仍会出现摄像机误绑、横竖布局颠倒、动态图集不可写。运行期问题绝不用重新解包、重新反编译来回应。
5. **验收分级，不许夸大**：「能编译」「能进 Play」「游戏真正可玩」是三个不同验收层级。失败如实记录（APK 未交付就是未交付，不能因 WebGL 成功写成 Android 也成功）；构建报告 Succeeded 但 errors=2 就写 2 条错误；「无运行错误」仅指测试实际采集到的 error/pageerror，不代表全关卡、全设备、全天赋。
6. **确定性产物由真实程序产生**：Unity 负责编译与导出，TMP/FontEngine 生成字体图集，curl 下载，Python 算哈希与打 ZIP，Playwright 驱动浏览器。大模型（你）负责读证据、设计方案、写代码、视觉比对截图；不用图像生成模型补画验收图；不编造模型版本、API 次数、token 账单；不伪造游戏内结果（点击要调原 `Button.onClick`，悬停要调原 `PointerEvents.Enter`）。
7. **诊断工具与交付工程分离**：一切自动点击 / 截图 / 停播的诊断脚本放在 Assets 之外（`Tools/Diagnostics/`），交付前移出并复编译，保证交付工程不被排障工具自动操作。
8. **合规边界**：仅供本地学习研究（自有或已购作品），尊重版权（实战案版权归 Baffled Engineer，工程不再分发）。

## 阶段总览与执行规则

| 阶段 | 步骤 | 干什么 | 详细手册（执行前必读） |
|---|---|---|---|
| 一 · 恢复工程 | 0–8 | 识别、解包、反编译 C#、导出工程、装编辑器、依赖对齐、引用与资源修复、四层验证、交接 | references/phase1-recover.md |
| 二 · 运行修复 | 9–22 | 证据基线、编辑器内诊断通道、生命周期 / 摄像机 / 渲染 / 布局 / 字体修复、购买回归、清理复编译 | references/phase2-runtime-repair.md |
| 三 · 平台与 WebGL 交付 | 23–32 | APK 边界记录、WebGL 模块下载安装、平台适配、WASM 构建、Chromium 验证、ZIP 校验 | references/phase3-webgl.md |
| 四 · 玩法数据 | 33 | 资产 YAML 解析、GUID 索引、数据报表（独立于运行修复） | references/phase4-gamedata.md |
| 通用参考 | — | 工具清单、AssetRipper 五类缺陷目录、已知限制、证据规则与冲突修正 | references/pitfalls-evidence.md |

执行规则：

- **进入某阶段前，先完整读该阶段的 references 文件**，按其中步骤与命令执行；本文件只是骨架与导航，细节（确切命令、GUID、阈值、坑）在 references 里。
- 阶段二只在阶段一完成后游戏仍不能正常玩时进行；阶段三只在用户要求平台目标（WebGL / APK）时进行；阶段四只在用户要求玩法数据时进行。**阶段二起绝不重新解包、绝不重新反编译 DLL。**
- 每完成一步，记录六项：目的、工具、做了什么 / 为什么、大模型参与边界、结果 / 输出、可查文件——这是交接与验收的依据。
- 写任何验收结论前，读 references/pitfalls-evidence.md 的「最终证据表」与「冲突修正」。

## 阶段一 · 恢复工程（第 0–8 步）骨架

- **第 0 步 · 识别与边界**：读文件头判定真实格式（实战为 RAR5 自解压壳 SFX，内部是完整 Unity 构建，不是原生程序）；解包目录结构（`<游戏>_Data`、`UnityPlayer.dll`、`Mono`）判定脚本后端——**Mono = C# 程序集完整保留、可反编译回接近原样的源码（本流程适用）；IL2CPP 未启用是前提，若目标是 IL2CPP 则本流程不适用，需如实告知用户另行评估**。从 `globalgamemanagers` / 程序集版本推断 Unity 版本（实战 6000.3.2f1），此后所有包版本以它为基准对齐。输出：工具链决策（Bandizip + ILSpy + AssetRipper）与版本基准。
- **第 1 步 · 解包**：`"C:/Program Files/Bandizip/bz.exe" x -o:<解压目录> "<游戏>.exe"`。解出完整可玩版（UnityPlayer.dll、`<游戏>_Data` 全部资源、StreamingAssets 的 Addressables 内容 catalog.bin 等）。**这个目录同时充当后续修复的对照基准**。
- **第 2 步 · ILSpy 反编译 C#**：安装 `ilspycmd 9.1.0.7988`（要求 .NET 8 运行时；最新 11.x 需要 .NET 9+，装不上就特意降到 9.1）。`ilspycmd -p -o <输出目录> --nested-directories Assembly-CSharp.dll`，反编译两个程序集：`Assembly-CSharp.dll`（游戏主体，实战 207 个 .cs）与 `Assembly-CSharp-firstpass.dll`（插件域），生成独立源码参考副本（含 .csproj）。源码两用：① 直接编回工程；② **修复阶段的事实依据**——所有「这个组件原来是哪个脚本」的判断，最终靠反编译出的字段签名裁决。注意：反编译代码无注释、有编译器生成构造（如 switch→if 还原），但语义等价、可直接编译。
- **第 3 步 · AssetRipper 导出工程**：AssetRipper 2.0 headless Web GUI：`AssetRipper.GUI.Free.exe --headless --port N`，HTTP API 驱动（POST `/LoadFolder` 加载构建目录 → POST `/Export/UnityProject` 导出）。导出模式选 `UnityProject`（另一种 `ScriptContent` 只导脚本不导资源结构，不要用）。产出 `UnityProject/ExportedProject/`（Assets + Packages + ProjectSettings）。导出后立即对照 **AssetRipper 五类固有缺陷清单**（见 pitfalls-evidence.md）：① 着色器导出为占位 DummyShader；② 剥离程序集的脚本引用输出为「类哈希 fileID + 失效 GUID」；③ 改写某些资产的 meta GUID（实战：4 个 SharedTableData）；④ [SerializeReference] 字段导出为空、运行时默认值丢失；⑤ 个别组件字段类型误判（摄像机绑到 SO、布局组件换绑）。**后面所有修复都源于这五类。**
- **第 4 步 · 安装完全同版本编辑器**：版本不对会直接拒绝打开工程。网络受阻应对（实战）：github 直连不可用 → 改走 `gh-proxy.com` 前缀镜像；`download.unity3d.com` 302 跳 unitychina.cn 且缺国际版构建 → 自写 16 线程分块下载器（curl 断点续传）拉安装包，装到独立目录，通过许可证激活（Personal）。按交付目标补装平台模块（WebGL Build Support）。输出：可用编辑器 + 桌面快捷方式与启动批处理（含僵尸进程 / 锁文件自愈逻辑）。
- **第 5 步 · 依赖包解析**：手写 `Packages/manifest.json` 让 Package Manager 解析出与原构建一致的依赖。URP、ugui 取编辑器自带 2D 模板的版本（实战 URP 17.0.3 / ugui 2.0.0），其余按构建内程序集版本锁定（InputSystem 1.17.0、Cinemachine 3.1.7、Localization 1.5.13、VisualScripting 1.9.13 等，共 45 个）。官方包服务器断流（实测 60 秒仅 0.6MB）时，大包（burst 1.8.31 / addressables 4.1.2 / timeline 1.8.13 / 2d.animation 13.0.6）下载 tgz 本地引用：`"com.unity.burst": "file:../../packages/xxx.tgz"`——**file: 相对 Packages 目录（曾踩坑写成 `file:../`）**。这 4 个包及其依赖链在 Package Manager 显示 "invalid signature" 红色警告——本地 tgz 没有 Unity 官方签名，属无害提示，不影响编译运行。Plugins 第三方 DLL 直接从构建恢复（DOTween、Newtonsoft.Json、Rowlan.Fullscreen、Steamworks.NET + x86_64 原生库、System.IO.Hashing、Unsafe），meta GUID 手工对齐原构建。
- **第 6 步 · 工程修复（工作量最大的核心阶段）**：把「能打开但一片红」修到「能玩」。五条线并行，全部通过编辑器脚本 `Assets/Editor/<项目名>Fixups.cs` 一键执行（`FixAll`），配合大量 Python / 正则做资产 YAML 批量手术。
  - **6A 脚本引用重建（1800+ 处）**：场景 / 预制体组件用 `m_Script {fileID, guid}` 引用脚本，游戏脚本（剥离程序集）引用全部失效 → 满场景 Missing Script。三步走：① 手工映射表修 8 类高频组件（`(类哈希 fileID, 失效 guid) → 新 .cs meta guid`）；② 智能匹配器——TypeCache 索引全部 MonoScript 及序列化字段名，对每个失效引用计算字段集合的 **Jaccard 相似度，≥ 0.5 自动重绑**（实战自动修 1800+ 处）；③ 纠错——TMP 文本组件与 Image 共享 Graphic 基类字段，Jaccard 把 277 个 TextMeshProUGUI 误判成 Image（字段集更小者胜出）；修法：给 TMP 加特征字段捷径（`m_TextWrappingMode` / `m_enableKerning` / `m_ActiveFontFeatures` → 直接绑 TMP GUID `f4688fdb…`），277 个全部回绑。
  - **6B 渲染管线链（URP 2D）**：管线资产（UniversalRP.asset）脚本引用失效 → 修补为正确版本 GUID 并赋给 Graphics / Quality 设置；Renderer2D 资产的 `m_PostProcessData` 与 debugShaders 两项重指包内资产（消除 "Missing shader. PostProcessing…"）；20 个材质从占位 DummyShader 重绑真实 URP 包着色器（0 失败）并删占位；**恢复 URP Compatibility Mode**——原工程关闭 RenderGraph，但导出后设置启用了新渲染路径，导致后处理越界、画面异常。
  - **6C 本地化系统**：三处连环修复——① Localization Settings 的 [SerializeReference] 字段被导出为空 → 运行时空引用，删掉空序列化字段行让 C# 默认值生效；② 工程缺 Addressables 设置 → 新建默认设置，并强制 Play 模式数据构建器为 **BuildScriptFastMode（Use Asset Database）**，否则报 "RuntimeData is null" 超时；Locale 靠 Addressables 的 `Locale` 标签发现，表地址规则 `<表名>_<locale>`；③ AssetRipper 改写了 4 个 SharedTableData 的 meta GUID → 用「采样 KeyId 归属唯一表」法逐一比对（4/4 命中），恢复原 GUID 并同步 48 处引用。锁单语言（应用户要求）：从所有非目标 Locale 资产摘掉 `Locale` 标签 + 项目默认 Locale 设目标语言。可选「参数直接换成文本」（应用户要求）：解析目标语言表（实战 4 张 zh-Hans 表：UI 107 / Maps 12 / Stats 81 / Upgrades 283 条），把 101 条中文直接烘焙进场景 TMP 组件的 `m_text`，删掉 101 个 LocalisedTextBox / LocalizedStringReplacer 运行时组件——界面文字从此不依赖本地化系统。
  - **6D 文字渲染与字体**：文字黑块 / 不可见 → 19 个字体材质引用的 TMP 着色器 GUID 在工程中不存在（原内嵌着色器没被导出）。TMP 着色器藏在 ugui 包的 `Package Resources/TMP Essential Resources.unitypackage`（tar.gz）内——解包提取 **14 个 .shader**（保留原 GUID 放入 `Assets/TextMesh Pro/Resources/Shaders/`），19 个字体材质按名字角色改绑（SDF → `68e6db2e…`，Sprite → `cf81c85f…`）；**首次只拷 .shader 漏了头文件**，仍报 `Couldn't open include file 'TMPro_Properties.cginc'` → 再补齐 **4 个 .cginc**（TMPro_Properties / TMPro / TMPro_Mobile / TMPro_Surface）后着色器错误清零。Windows 下 tar 解 unitypackage **必须 cygpath 转 POSIX 路径，否则 tar 把 C: 当远程主机**。动态字体图集导出成普通 PNG → 运行时新增中文字符写入失败、新字不可见 → 重建为**字体资产内可写的 Alpha8 格式**图集，保留原字体参数（图集尺寸 / 间距 / 填充规则）。
  - **6E 场景级误绑修复**：实机截图对照原版参考图逐一排查（用户提供原版正确界面截图作基准）：主菜单按钮容器误绑 HorizontalLayoutGroup → 改回 VerticalLayoutGroup；天赋提示文本组同样横向误绑 → 恢复纵向；战斗黑屏——两个场景主摄像机组件被误绑到 ScriptableObject CinemachineBlenderSettings → 恢复 CinemachineBrain；场景卸载时 `SelectOnEnable.OnDisable` 空引用 → 增加 EventSystem 生命周期检查。
- **第 7 步 · 四层验证**（见下方「验证体系」，四层层层递进，全部通过才算阶段一完成）。
- **第 8 步 · 交接边界**：输出工程 + Fixups 脚本 + 已有自动诊断脚本 + README。**明确：「能编译、能进入 Play」≠「游戏已正常可玩」**；用户反馈主界面仍异常时，从第 9 步继续排障，而不是重新解包或再次反编译 DLL。后续各步列明处理目的、工具、模型参与、修改内容、输出和验证证据。

## 阶段二 · 运行修复（第 9–22 步）骨架

- **9 证据基线**：确认「能编译」「进入 Play」「真正可玩」三个验收层级；检查运行中的 Unity 进程、入口场景、EditorBuildSettings 构建清单、已有修复脚本与日志；历史报错 ≠ 当前黑屏根因，不直接把历史异常判作现存问题。
- **10 建立编辑器内诊断通道**：`[InitializeOnLoad]` 入口 + `EditorApplication.update` 轮询命令文件（`Temp/LB_Command.txt`）；支持 start / stop / resume / probe / click / hover / capture / repairfonts / testpurchase 等命令；转储活动场景、isPlaying、isPaused、Time.time、timeScale、CanvasGroup.alpha、按钮标签、TimerEvents 目标、TMP 字符 / 字体 / 材质 / 图集。**click 调原 Button.onClick、hover 调原 PointerEvents.Enter，不伪造游戏结果。**输出到 Temp（临时目录，重启不保证保留）。
- **11 修诊断工具自身的文件竞争**：直接 Set-Content 写命令文件 → 编辑器同时读取出现 Sharing violation；改为先写 `LB_Command.next` 再 `Move-Item` 原子替换，读取端捕获 IOException 下轮重试。
- **12 区分暂停、热重载与真正的加载故障**：看到加载遮罩 alpha=1 先查编辑器 `isPaused`（实战游戏时间冻结在 51.89s）、timeScale、域重载丢静态管理器状态（播放期间重新编译导致 Stat.Set、LocalizationSettings 额外异常）；关键验证必须在编译完成后完整重启（stop → 入口场景 → Play）进行；不能凭第一次 alpha=1 就认定「淡出脚本坏了」。
- **13 EventSystem 生命周期空引用**：`SelectOnEnable.OnDisable` 调 `EventSystem.current.SetSelectedGameObject` 前先判 `EventSystem.current == null`（OnEnable / OnDisable 都加）——场景卸载顺序可能先销毁 EventSystem。
- **14 摄像机误绑修正**：报错「X 不继承 MonoBehaviour 却挂在 Main Camera」→ 按组件字段签名（ShowDebugText / ChannelMask / DefaultBlend）判定真实类型为 CinemachineBrain，把场景 YAML 的 m_Script GUID 从 `36baaa8bdcb9d8b49b9199833965d2c3` 改为 `72ece51f2901e7445ab60da3685d6b5f`（实战改 Session + FinalBattle 两个 .unity）；`Main Camera Custom Blends.asset` 本来就应是 BlenderSettings，不随同替换。
- **15 恢复 URP 兼容渲染路径**：渲染日志出现 RenderGraphResourceRegistry / RenderUberPost 的 IndexOutOfRangeException——旧资产字段 `m_EnableRenderGraph=0`，但新全局设置 `m_EnableRenderCompatibilityMode=0` 实际启用了新 RenderGraph → 把后者改为 1。不编辑包源码、不关闭所有效果来掩盖。
- **16 让真实画面可落盘检查**：桌面窗口截图不可靠（最小化 / FrameArrived 超时 / GetCursorPos 拒绝访问）→ 在 Unity 内反射逐层找 GameView 的私有 RenderTexture 字段 → `Texture2D.ReadPixels` 存 PNG；**GPU 纹理读回上下颠倒，翻转像素行后再用于比对**（只是抓图方向修正，不是游戏画面倒置）。
- **17 主菜单纵向布局**：实际截图显示按钮横排溢出 → 只把 MainMenu.unity 中 Buttons 对象那个布局组件（fileID 656）的 GUID 从 HorizontalLayoutGroup `30649d3a9faa99c48a7b1166b86bf2a0` 改为 VerticalLayoutGroup `59f8146938fff824cb5fd77236b75775`，**不全局替换**。
- **18 重建动态字体的 Alpha8 图集**：字符级诊断（TMP_TextInfo）显示缺失字符 isVisible=True 但来自动态字体（静态字体正常）→ 导出的动态图集被当成普通 PNG 纹理，无法按动态 Alpha8 图集更新。repairfonts：遍历非 Static 的 TMP_FontAsset，按原 atlasWidth/atlasHeight 创建 `Texture2D(..., TextureFormat.Alpha8, false)`，`AddObjectToAsset` 嵌入字体资产，更新 `atlasTextures` 与 `material.mainTexture`，再 `ClearFontAssetData` → `SetDirty` → `SaveAssets`。**不把中文烘焙成固定图片、不换成任意系统字体**（字形由原字体和 TMP/FontEngine 栅格化）。实战修复 8 个动态字体。
- **19 购买回归验证**：testpurchase 先备份 CurrentStats 字典、已购天赋列表、相关 PlayerPrefs → 为根天赋临时提供费用 + 10 金币 → 调原 `PurchaseButton_Affordable.onClick` → 断言天赋已拥有且剩余金币正确 → finally 恢复快照与存档。**不通过永久修改金币伪造通关**；一次针对性回归 ≠ 全部节点覆盖。
- **20 天赋提示预制体布局**：悬停触发发现说明文字横向溢出 → UpgradeNode.prefab 内五个提示文本布局组误绑 HorizontalLayoutGroup → 全部改 VerticalLayoutGroup（静态检查器先误报 4 处，按文件实数改断言为 5 处——验证脚本断言也要按实况修正）。
- **21 固定入口并跑通编辑器流程**：新增 LegionPlayEntry，编辑器加载后把 `EditorSceneManager.playModeStartScene` 设为入口场景（ProgramBootstrap），避免从子场景 Play 缺全局管理器；按原按钮流程全链路回归（主菜单 → 新游戏 / 继续 → Home → Session → 失败结算 → 再战 / 返回），记录遮罩 alpha=0、非暂停、返回后 timeScale=1。
- **22 清理临时自动化并复编译**：把 LegionAutoCapture.cs、LegionRuntimeProbe.cs 及 meta 移出 Assets 至 `Tools/Diagnostics/`（保留源码供追溯），交付工程不再自动点击 / 截图 / 停播；清理后复编译、正常 Play 验证；FinalChecks.json 静态核对（摄像机 GUID、五处提示布局、URP 兼容开关、诊断已移出、入口存在、产物存在）——它是补充检查，不取代实际运行。

## 阶段三 · 平台与 WebGL 交付（第 23–32 步）骨架

- **23 Android/APK 尝试：如实记录未交付**：编辑器只装了 Windows 模块、其他版本编辑器的 Android 模块不能复用、官方模块 URL 被重定向到返回 404 的国内镜像 → 没有 APK 产出。**不得因 WebGL 成功写成 Android 也成功。**
- **24 查明下载重定向与代理规则**：官方 release API 查版本与 revision（实战 6000.3.2f1 / a9779f353c9b）；WebGL 模块 URL 302 到 unitychina 镜像并 404 → 探测本机可用 HTTP 代理端口；仍被重定向 → **请用户切换到全局海外线路（代理由用户切，不擅自关闭证书校验或改系统安全设置）**，之后服务器才返回 200。
- **25 可恢复的大文件下载并校验**：先测 `bytes=0-1023` 得 206 Partial Content 确认 Range 支持；实战首次 16 并发分段被连接重置打失败 → 保留已有分片重写为 **16 个逻辑分片、最多 4 个并发**，按已收字节续传 Range；拼接后核对官方 MD5，再用 `Get-AuthenticodeSignature` 验厂签有效。官方 JSON 的 downloadSize 与实际 Content-Length 有小差异时，**以真实响应长度 + MD5 校验为准**。
- **26 安装 WebGL 模块并重启识别**：官方安装器 `/S /D=<编辑器目录>` 静默安装（轮询真实安装进程，不猜）；模块输出到 `Editor/Data/PlaybackEngines/WebGLSupport`；安装期间首次资源构建会报「当前配置无法构建」→ **装完重开工程重新识别工具链**；Temp 内构建请求重启后不保证存在，重建请求而不是误判「已在构建」。
- **27 为 WebGL 隔离 Steam 原生接口**：`#if UNITY_WEBGL` 条件编译——SteamManager 在 WebGL 下编译成 Initialized=false 的轻量组件（桌面代码留在 `#else`）；SteamWrapper 的 Steamworks using 与原生成就 / 重置 / Overlay 调用在 WebGL 下排除；Awake 置 SteamEnabled=false，Overlay URL 改 `Application.OpenURL`。**不下载另一套 Steam 插件、不删桌面平台逻辑。**
- **28 为浏览器添加本地化异步预加载**：加载场景方法的 WebGL 分支改协程：等 `LocalizationSettings.InitializationOperation` → `PreloadTables(全部表)` → 保留 Delay 后 `LoadSceneAsync`；桌面分支保持原流程。**不是把全部文本烘焙进场景、也不是删光 GetLocalizedString 调用。**
- **29 创建 Web 构建入口并重建资源包**：新增 LegionWebBuild 菜单与请求文件监听：停 Play → 切 WebGL → 编译稳定后构建。禁用 WebGL gzip/br 压缩（减少静态托管响应头配置）、启用 runInBackground；原 `Assets/StreamingAssets/aa` 移到 BuildTools 备份；为有内容的资源组补 ContentUpdateGroupSchema + BundledAssetGroupSchema、设本地 BuildPath/LoadPath、选 Packed Mode 构建器；**先构建本地化资源，再 BuildPlayer**。AssetBundle / C++ / WASM / loader 由 Unity 自己生成。
- **30 处理构建脚本失败并完成 WASM 构建**：`Collection was modified`（AddSchema / 资产刷新会修改被遍历集合）→ 遍历前 `Where(...).ToArray()` 快照；`Unable to build with the current configuration` → 完整重启编辑器后重试；构建期间盯 clang / wasm-opt 等真实进程，**不因日志暂时不增长就重启任务**；build-result 如实记录（实战 `Succeeded` 且 totalErrors=2，对应两条 TMP Surface 着色器缺 cginc 的构建错误——能运行但不能写成零错误）。
- **31 用真实 Chromium 做网页端集成验证**：本机 `http.server`（127.0.0.1）+ Python Playwright 无头 Chromium（软件 WebGL/SwiftShader，实战页面 1280×800）；固定时序：等 loader 消失 → 主菜单截图 → 点开始新游戏 → Home 截图 → 悬停天赋 → Tooltip 截图 → 进战斗点施法 → Battle 截图 → 等结算 → Defeat 截图，全程监听 console/pageerror。结论只写实际采集结果（pageErrors=[]、consoleErrors=[]、sessionFinished=true）；日志仍可能有重复 Locale、缺失 Behaviour、声音未加载等 warning——「无运行错误」仅指采集到的 error/pageerror，不外推全设备全关卡。
- **32 整理启动说明、ZIP 与校验**：index.html 的 createUnityInstance 配置加 `autoSyncPersistentDataPath=true`；写 `start-web.bat` 与 README（需 HTTP 服务、.wasm MIME 类型、保留目录结构）；ZIP 按完整 WebGL 目录打包，`ZipFile.testzip` 检查归档、核对 index.html 与 .wasm 存在、计算 SHA-256。本地服务地址只是预览，不是永久公网网址；水印 / 许可证类型如实描述、不过度推断。

## 阶段四 · 玩法数据提取（第 33 步）

解析 Unity YAML 前先剥离 Unity 特殊 tag；建立 meta GUID→资产映射；关联中文 Shared Data / StringTable；为避免字体等大资产和重复解析拖慢——加体积过滤、lru_cache、改用 CSafeLoader；修正控制台 UTF-8 编码。统计输出角色 / 地图 / 成长 / 天赋等查阅数据（实战：12 张地图、15 个场景、187 条天赋 = 175 付费 + 12 剧情奖励）。**与运行修复分开交付；数据来自资产解析，不是编造**；此处用了第三方 PyYAML 就如实写。

## 验证体系（四层，层层递进——阶段一末必须全过，后续每轮修复复跑）

| 层级 | 方法 | 覆盖 |
|---|---|---|
| 编译验证 | batchmode `-executeMethod <Fixups>.FixAll`，无编译错误退出 | 全部脚本可编译、无 Missing Script |
| 冒烟测试 | `PlaySmokeTest`：batchmode 从入口场景进 Play 跑 30 秒统计报错数（用 SessionState + [InitializeOnLoadMethod] 让看门狗在域重载后存活） | 启动链路全场景串联（实战 ProgramBootstrap→SplashScreen→MainMenu→GameBootstrap→Home→Session） |
| 专项验证 | `VerifyLocalization`：用 new Guid 构造 TableReference 同步等待取表，断言拿到真实目标语言文本 | 关键子系统（本地化链路 4 张表全部可加载） |
| 实机视觉验证 | 编辑器脚本自动进 Play、每 2 秒截 Game 视图、导出全部 UI 元素的材质 / 着色器 / 精灵状态清单 + 人工对照原版参考截图 | 主菜单 / 核心玩法 / 结算与原版一致 |

最终实机核对项（实战）：✔ 主菜单（背景 + 标题 + 纵向按钮）✔ 天赋树与悬停提示 ✔ 战斗弹道与敌人 ✔ 失败结算 ✔ 再战 / 返回 ✔ 购买回归（扣费正确，测试后恢复存档）。

## 通用速查

**关键 GUID（Unity 包级资源，同版本包内跨工程通用；使用前以包内 .cs.meta / .shader.meta 实际值为准）**：

| 对象 | GUID |
|---|---|
| TextMeshProUGUI 脚本 | `f4688fdb…`（实战记录为前缀，完整值查 ugui 包 meta） |
| CinemachineBrain | `72ece51f2901e7445ab60da3685d6b5f` |
| CinemachineBlenderSettings（误绑来源） | `36baaa8bdcb9d8b49b9199833965d2c3` |
| VerticalLayoutGroup | `59f8146938fff824cb5fd77236b75775` |
| HorizontalLayoutGroup | `30649d3a9faa99c48a7b1166b86bf2a0` |
| TMP SDF 着色器 | `68e6db2e…`（前缀，完整值查 TMP Essential Resources） |
| TMP Sprite 着色器 | `cf81c85f…`（前缀，同上） |

**关键命令**：

```bash
"C:/Program Files/Bandizip/bz.exe" x -o:<解压目录> "<游戏>.exe"     # 解 RAR5 自解压 exe
ilspycmd -p -o <输出目录> --nested-directories Assembly-CSharp.dll  # DLL → C# 工程
AssetRipper.GUI.Free.exe --headless --port <N>                       # headless HTTP API（POST /LoadFolder、/Export/UnityProject）
Unity.exe -batchmode -project <工程> -executeMethod <Fixups>.FixAll  # 无头一键修复 + 编译验证
curl -r 0-1023 <URL>                                                 # Range 支持探测（期望 206）
<UnityWebGLSupport.exe> /S /D=<编辑器目录>                            # 静默安装平台模块
```

**关键阈值 / 规则**：Jaccard ≥ 0.5 自动重绑；冒烟测试 30 秒；自动截图间隔 2 秒；下载 16 逻辑分片 / 最多 4 并发；Addressables Play 模式必须 FastMode（否则 RuntimeData null 超时）；表地址规则 `<表名>_<locale>`；tar 解 unitypackage 先 cygpath 转 POSIX 路径；后台编辑器不自动刷新资源——用 AppActivate / SetForegroundWindow 激活窗口触发刷新。
