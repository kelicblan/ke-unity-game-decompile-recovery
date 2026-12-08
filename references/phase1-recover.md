# 阶段一 · 恢复工程（第 0～8 步）完整手册

输入：只有构建产物（实战为一个 `Legion Breaker.exe`，RAR5 自解压包）。产出：一套**在对应版本 Unity 中可打开、可运行、可再构建**的完整工程。整个过程没有原工程任何源文件，全部信息从 exe 内部恢复。

实战成果基线（用于判断工作量与完整性）：15 场景（入口 ProgramBootstrap）、207 个游戏 C# 脚本（ILSpy 反编译）、762 个 ScriptableObject 数据资产、158 个预制体、266 贴图 + 49 音频、45 个 Unity 包依赖（4 个本地 tgz）、1800+ 处自动修复的脚本引用、101 条烘焙进场景的中文文本。

游戏信息识别基线（实战）：开发者 Baffled Engineer；Unity 6000.3.2f1 **Mono 后端 + URP 2D 渲染**；主要依赖 2D Animation/IK、Addressables、Localization、Input System、Cinemachine 3、DOTween、Timeline、Splines、Steamworks.NET。

---

## 第 0 步 · 识别与边界：搞清楚 exe 里有什么

**目的**：先判定输入的真实格式，再决定工具链；不做无边界扫描，后续每一步都只处理与「让游戏跑起来」直接相关的文件。

**做法**：
1. 读文件头，确认不是原生程序，而是 **RAR5 自解压壳（SFX）**——内部是完整 Unity 构建产物。（若目标是原生 exe / IL2CPP 构建，本流程不适用，如实告知用户另行评估。）
2. 解出后的目录结构（`<游戏>_Data`、`UnityPlayer.dll`、`Mono` 等）确认：Unity **Mono 后端、IL2CPP 未启用**——意味着 **C# 程序集完整保留，可反编译回接近原样的源码**。
3. 从 `globalgamemanagers` / 程序集版本推断 Unity 版本（实战 **6000.3.2f1**），**后续所有包版本以它为基准对齐**。

**大模型参与**：结构判读与版本推断（文件头 bin 观察 + 判读）。

**输出**：工具链决策（Bandizip + ILSpy + AssetRipper）与版本基准。

## 第 1 步 · 解包：把 exe 还原成完整游戏目录

**命令**：

```
"C:/Program Files/Bandizip/bz.exe" x -o:C:/LegionBreaker_extracted "Legion Breaker.exe"
```

解出完整可玩版（含 `UnityPlayer.dll`、`<游戏>_Data` 全部资源、StreamingAssets 的 Addressables 内容 `catalog.bin` 等）。

**关键**：这个目录同时充当后续修复的**对照基准**——原版实际行为、资源编址方式都从这里取证。保留它，全部修复验证完成后才可删。

**输出**：`<解压目录>/<游戏>/`（完整游戏构建）。

## 第 2 步 · ILSpy：把 DLL 反编译成 C# 源码

**工具选择**：`ilspycmd 9.1.0.7988`——要求 **.NET 8** 运行时；最新 11.x 需要 .NET 9+，装不上时**特意降到 9.1**（这是人工版本决策，不是随便挑的）。

**做法**：反编译两个程序集，生成独立源码参考副本（含 .csproj）：
- `Assembly-CSharp.dll`——游戏主体（实战 207 个 .cs）
- `Assembly-CSharp-firstpass.dll`——插件域

**命令**：

```
ilspycmd -p -o <输出目录> --nested-directories Assembly-CSharp.dll
```

**源码的两处用途**：① 直接作为工程脚本编回游戏；② **修复阶段的事实依据**——所有「这个组件原来是哪个脚本」的判断，最终都靠反编译出的**字段签名**来裁决。

**固有差异（预先告知用户，不要当成缺陷反复追）**：反编译代码无注释、有编译器生成的构造（如 `switch→if` 还原）与原作者风格不同，但**语义等价、可直接编译**。

**输出**：`Assembly-CSharp/`、`Assembly-CSharp-firstpass/` 源码目录；后续注入工程的 `Assets/Scripts/`。

## 第 3 步 · AssetRipper：导出完整 Unity 工程

**目的**：从构建资源里恢复场景、预制体、贴图、音频、ScriptableObject、ProjectSettings——即「工程骨架」。

**做法**：
1. 使用 **AssetRipper 2.0** 的 headless Web GUI 模式：`AssetRipper.GUI.Free.exe --headless --port N`，通过 HTTP API 驱动：
   - POST `/LoadFolder` 加载构建目录
   - POST `/Export/UnityProject` 导出
2. 导出模式选 **`UnityProject`**（另一种 `ScriptContent` 只导脚本不导资源结构，不符合本流程目标）。

**输出**：`UnityProject/ExportedProject/`——含 Assets（实战 15 场景、762 个 .asset、158 个 prefab、266 贴图、49 音频、本地化表）、Packages、ProjectSettings。

**AssetRipper 固有缺陷目录（后面所有修复的来源，导出后立即对照预期）**：
1. 着色器导出为占位 **DummyShader** 文本；
2. 对剥离程序集的脚本引用输出为 **「类哈希 fileID + 失效 GUID」**；
3. 会改写某些资产的 **meta GUID**（实战：4 个 SharedTableData）；
4. **[SerializeReference] 字段导出为空**，导致运行时默认值丢失；
5. 个别组件**字段类型误判**（摄像机绑到 SO、布局组件换绑）。

**大模型参与**：检索 / 阅读 AssetRipper 的 API 用法。

## 第 4 步 · 安装与原构建完全同版本的 Unity 编辑器

**原则**：装一个与原构建**完全同版本**的编辑器（实战 6000.3.2f1）——**版本不对会直接拒绝打开工程**。

**网络受阻应对（实战路径）**：
1. 官方下载器被网络阻断：github 直连不可用 → 改走 `gh-proxy.com` 前缀镜像；
2. `download.unity3d.com` 302 跳转到 unitychina.cn 且缺国际版构建；
3. 最终方案：**自写 16 线程分块下载器（curl 断点续传）**拉取安装包，装到独立目录（实战 `C:\Users\kelicb\UnityEditors\6000.3.2f1`），并通过许可证激活（Personal）；
4. **补装 WebGL Build Support 模块**（后续网页导出用；按实际交付目标决定装哪些平台模块）；
5. 需要用户开启全局代理配合时，明确告知并由用户操作。

**输出**：可用编辑器 + 桌面快捷方式与启动批处理（实战 `打开LegionBreaker工程.bat`，含**僵尸进程 / 锁文件自愈逻辑**）。

## 第 5 步 · 依赖包解析：45 个包的版本对齐

**目的**：编写 `Packages/manifest.json`，让 Unity Package Manager 解析出与原构建一致的依赖。

**版本锁定规则**：
- URP 17.0.3、ugui 2.0.0 等**取自编辑器自带 2D 模板的版本**；
- 其余按**构建内程序集版本锁定**：InputSystem 1.17.0、Cinemachine 3.1.7、Localization 1.5.13、VisualScripting 1.9.13 等，共 **45 个依赖**。

**官方包服务器断流的应对**（实战实测 60 秒仅下载 0.6MB）：4 个大包（**burst 1.8.31 / addressables 4.1.2 / timeline 1.8.13 / 2d.animation 13.0.6**）改为**下载 tgz 后本地引用**：

```json
"com.unity.burst": "file:../../packages/xxx.tgz"
```

**踩坑**：`file:` 相对 **Packages 目录**，曾误写成 `file:../`。

**代价与认知**：Package Manager 里这 4 个包及其依赖链显示 **"invalid signature"（签名无效）红色警告**——本地 tgz 没有 Unity 官方签名，属**无害提示，不影响编译运行**；网络恢复后可改回 registry 版本消除。

**Plugins 处理**：保留 6 个第三方 DLL——DOTween、Newtonsoft.Json、Rowlan.Fullscreen、Steamworks.NET（+ x86_64 原生库）、System.IO.Hashing、Unsafe；**DOTween 的 meta GUID 手工对齐原构建**（否则运行时查找失效）。

**输出**：可成功解析的 manifest.json + 本地 tgz 缓存 + Packages 目录，工程首次能被编辑器打开。

## 第 6 步 · 工程修复（核心阶段，工作量最大）

**总策略**：把「能打开但一片红」的工程修到「能玩」。分五条线并行推进，全部通过编辑器脚本 `Assets/Editor/<项目名>Fixups.cs` 一键执行（实战入口 `LegionBreakerFixups.FixAll`），配合大量 Python / 正则做资产 YAML 批量手术。

### 6A · 脚本引用重建（1800+ 处）

**问题**：场景 / 预制体里的组件用 `m_Script {fileID, guid}` 引用脚本。AssetRipper 导出时，游戏脚本（当时不在工程里的剥离程序集）的引用全部失效——表现为满场景 "Missing Script"。

**三步法**：
1. **手工映射**：对 AssetRipper 输出的 `(类哈希 fileID, 失效 guid) → 新 .cs meta guid` 关系，先为 **8 类高频组件**手工建映射表修复。
2. **智能匹配器（自动）**：写 C# 编辑器脚本，用 **TypeCache 索引**全部 MonoScript 及其序列化字段名，对每个失效引用计算**字段集合的 Jaccard 相似度**，**≥ 0.5 即自动重绑**——实战自动修复 1800+ 处。
3. **纠错（必须做，智能匹配器有系统性误判）**：TMP 文本组件与 Image 共享 Graphic 基类字段，**Jaccard 把 277 个 TextMeshProUGUI 判成了 Image**（字段集更小者胜出）。修复：给 TMP 加**特征字段捷径**——序列化字段里出现 `m_TextWrappingMode` / `m_enableKerning` / `m_ActiveFontFeatures` 即直接绑 TMP GUID（`f4688fdb…`，完整值查包 meta），再把 277 个全部回绑。

**大模型参与**：设计匹配算法 / 发现误判规律。

### 6B · 渲染管线链（URP 2D）

1. **管线资产挂载**：AssetRipper 导出的 `UniversalRP.asset` 脚本引用失效 → 修补为 URP 17.0.3 正确 GUID，并赋给 Graphics / Quality 设置。
2. **Renderer2D 资产**：`m_PostProcessData` 指向失效对象 → 重指到包内资产；debugShaders 两项同样修补。报错 "Missing shader. PostProcessing…" 消除。
3. **Dummy 材质重绑**：20 个材质从占位 DummyShader 重绑到真实 URP 包着色器（0 失败），删除占位着色器。
4. **RenderGraph 兼容**：原工程关闭 RenderGraph，但导出后的设置启用了新渲染路径，导致后处理越界、画面异常 → **恢复 URP Compatibility Mode**，实际场景渲染恢复正常。

**大模型参与**：依据 URP 资产 YAML 结构定位字段。

### 6C · 本地化系统与锁定单一语言

**恢复本地化运行（三处连环修复）**：
1. **Localization Settings**：[SerializeReference] 字段被导出为空 → 运行时 LocaleDetector / LocalisedTextBox 空引用。**删掉空序列化字段行，让 C# 默认值生效**。
2. **Addressables**：工程缺 Addressables 设置 → 新建默认设置，并**强制 Play 模式数据构建器为 BuildScriptFastMode（Use Asset Database）**（否则报 "RuntimeData is null" 超时）。Locale 靠 Addressables 的 `Locale` 标签发现，**表地址规则为 `<表名>_<locale>`**。
3. **SharedTableData GUID**：AssetRipper 改写了 4 个 SharedTableData 的 meta GUID，场景引用报 "could not be found: GUID:102eefa…"。用**「采样 KeyId 归属唯一表」法**逐一比对（4/4 命中），恢复原 GUID 并同步 **48 处引用**。

**锁定单一语言（实战应用户要求只保留简体中文）**：
1. 从所有非目标 Locale 资产上**摘掉 `Locale` 标签**（Addressables 不再发现它们）；
2. 项目默认 Locale 设为目标语言。
3. 编辑器验证：目标表 UI 词条成功加载（实战 zh-Hans 表 107 条，如「尚未解锁」）。

**更彻底的一步（应用户「参数直接换成文本」要求，可选）**：解析目标语言表（实战 4 张 zh-Hans 表：UI 107 / Maps 12 / Stats 81 / Upgrades 283 条），把 **101 条中文文本直接烘焙进场景里对应 TMP 组件的 `m_text`**，并**删掉 101 个 LocalisedTextBox / LocalizedStringReplacer 运行时组件**——主菜单等界面的文字从此完全不依赖本地化系统。注意：这一步只烘焙了主界面等部分文本，**运行时其余本地化仍走 Localization 系统**（阶段二第 18 步修的才是全部动态中文可见性）。

**工具**：Python 解析 .asset 表格；自动 GUID 恢复 / 烘焙脚本。

**大模型参与**：逆向 Unity Localization 内部机制（AddressHelper、**TableReference 不解析 "GUID:" 前缀**等坑）。

### 6D · 文字渲染与字体

1. **症状（文字黑块 / 不可见）**：6A 修完 TMP 误绑后文字组件正确，但随后发现 **19 个字体材质引用的 TMP 着色器 GUID 在工程中不存在**（原工程内嵌的 TMP 着色器没被导出）。
2. **恢复 TMP 着色器**：ugui 2.0 包里 TMP 着色器不落盘，藏在 `Package Resources/TMP Essential Resources.unitypackage`（tar.gz）内。解包提取 **14 个 .shader**（**保留原 GUID** 放入 `Assets/TextMesh Pro/Resources/Shaders/`），并把 19 个字体材质的着色器引用**按名字角色改绑**（SDF → `68e6db2e…`，Sprite → `cf81c85f…`，完整值查包 meta）。战斗场景「洋红色块」（错误着色器）随之消失。
3. **补齐 include 文件（必踩坑）**：着色器仍报 `Couldn't open include file 'TMPro_Properties.cginc'`——**首次提取只拷了 .shader，漏了头文件** → 再次解包补齐 **4 个 .cginc**（TMPro_Properties / TMPro / TMPro_Mobile / TMPro_Surface），编辑器重编译后着色器错误清零。
4. **动态字体图集**：导出成普通 PNG 后，运行时新增中文字符写入失败导致**新中文字不可见** → 把字体图集重建为**字体资产内可写的 Alpha8 格式**，保留原字体参数（图集尺寸 / 间距 / 填充规则）。

**工具坑**：tar 解 unitypackage 在 Windows 下**需 cygpath 转 POSIX 路径，否则 tar 把 `C:` 当远程主机**。

**大模型参与**：从 Editor.log 着色器报错定位根因。

### 6E · 场景级误绑修复（智能匹配器的后遗症 + 导出缺陷）

**方法**：实机截图对照原版参考图逐一排查（**人工输入：用户提供原版正确界面截图作为基准**）。

实战修出的最后一批问题（每类都是「视觉比对 + 场景 YAML 溯源」定位）：
1. **主菜单按钮排版错乱**：主菜单 Buttons 容器被误绑为 `HorizontalLayoutGroup`（原版为纵向排列 5 个按钮）→ 改回 `VerticalLayoutGroup`，中央纵向菜单恢复。
2. **天赋提示溢出**：UpgradeNode 中 5 个天赋提示文本组同样误绑为横向布局 → 恢复纵向，说明文字和费用不再溢出。
3. **战斗黑屏**：Session、FinalBattle 两个场景的主摄像机组件被误绑到 ScriptableObject `CinemachineBlenderSettings` → 恢复为字段对应的 `CinemachineBrain`，战斗画面正常渲染。
4. **退出场景小异常**：`SelectOnEnable.OnDisable` 在场景卸载时空引用 → 增加 EventSystem 生命周期检查。

## 第 7 步 · 验证与回归（四层，层层递进）

| 层级 | 方法 | 覆盖 |
|---|---|---|
| 编译验证 | batchmode `-executeMethod LegionBreakerFixups.FixAll`，无编译错误退出 | 207 个脚本可编译、无 Missing Script |
| 冒烟测试 | `PlaySmokeTest`：batchmode 从 ProgramBootstrap 进 Play 跑 **30 秒**统计报错数（用 **SessionState + [InitializeOnLoadMethod]** 让看门狗在域重载后存活） | 启动链路 ProgramBootstrap→SplashScreen→MainMenu→GameBootstrap→Home→Session |
| 专项验证 | `VerifyLocalization`：用 **new Guid 构造 TableReference 同步等待取表**，断言拿到真实中文 | 本地化链路 4 张表全部可加载 |
| 实机视觉验证 | 自动截图 + 图像比对：编辑器脚本自动进 Play、**每 2 秒**截 Game 视图、导出全部 UI 元素的材质 / 着色器 / 精灵状态清单 + 人工对照原版参考截图 | 主菜单 / 天赋 / 战斗 / 结算与原版一致 |

**最终验证结果**（截图存于 `Verification/`）：✔ 主菜单（星空噪点 + 水墨标题 + 纵向按钮）✔ 中文天赋树与悬停提示 ✔ 战斗弹道与敌人 ✔ 失败结算 ✔ 再战 / 返回天赋 ✔ 购买回归（扣费正确，测试后恢复存档）。

**大模型参与**：截图视觉分析（调用视觉能力比对）、**Editor.log 时序取证——区分新旧报错**（避免把已修复问题当现存问题）。

## 第 8 步 · 工程交接与验收边界

**交接物**：`UnityProject/ExportedProject` 工程、`LegionBreakerFixups.cs`、已有自动诊断脚本和 README。

**最重要的边界声明**：**交接时不能把「能编译、能进入 Play」当成「游戏已正常可玩」**。用户反馈主界面仍不能正常运行时（实战即如此），后续应从第 9 步继续排障（摄像机误绑、渲染路径、布局、字体、编辑器运行状态等），**而不是重新解包或再次反编译 DLL**。

**输出**：前阶段恢复工程及交接基线；后续逐步列明处理目的、工具、模型参与、修改内容、输出和验证证据。
