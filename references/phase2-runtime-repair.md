# 阶段二 · 运行修复（第 9～22 步）完整手册

**接手前提**：阶段一（解包、程序集反编译、Unity 资源导出、编辑器与依赖安装、大批脚本和着色器引用恢复）已完成。本阶段**不重新反编译 DLL、不整体重写游戏**；主要工作是修复反编译 / 导出工程中的错误类型引用、生命周期、渲染路径、布局、动态字体和平台资源时序。

**为什么这些问题会接连出现**：反编译得到 C# 只是恢复方法逻辑；Unity 还需要正确的组件类型、序列化 GUID、资源格式、渲染配置和运行时初始化顺序。自动字段匹配可以修复大量缺失脚本，但相似字段不足以保证类型语义正确；「组件能挂上、脚本能编译」仍可能出现摄像机误绑、横竖布局颠倒、动态图集不可写等问题。因此本阶段反复执行的是 **「日志取证 → 最小修改 → 真实运行 / 截图 → 检查原交互」**，不是不断重复解包。

**验收声明边界**：「最终可运行」只指下面实际检查过的编辑器与浏览器流程；不等于证明所有关卡、所有天赋、所有设备均无缺陷。

**记录规则**：每步记录目的、工具、实际处理、大模型参与、输出和可查文件。Temp 目录和当前 Editor.log 可能被 Unity 清理 / 轮换，不能当作永久归档；稳定证据复制到 `Verification/`。

---

## 第 9 步 · 接手与证据基线

- **目的**：确认「能编译」「进入 Play」「游戏真正可玩」是三个不同验收层级。
- **工具**：PowerShell、rg、Unity Editor.log、README、`ProjectSettings/EditorBuildSettings.asset`；用户提供的正常界面参考截图（实战六张）。
- **做法 / 为什么**：检查运行中的 Unity 进程、入口场景、构建场景清单、已有修复脚本和日志。读到历史报错（如 SelectOnEnable 空引用、LocalizationSettings 未激活）时，**未直接把所有历史报错判作当前黑屏原因**。发现前版 README 的成功依据主要是短时间播放冒烟测试。
- **大模型边界**：阅读源码、日志及参考截图，决定下一条取证动作；不重新调用 AssetRipper / ILSpy，不再反编译 DLL。
- **输出**：调查证据与排障方向（无新游戏素材）。原工程的 Assets、Packages、ProjectSettings 是继续修复的输入。
- **可查产物**：README.md、EditorBuildSettings.asset。

## 第 10 步 · 建立编辑器内诊断通道

- **目的**：在窗口最小化、桌面捕获超时的情况下，仍能读取真实运行状态。
- **工具**：UnityEditor C# API；已有 LegionAutoCapture.cs；新写 LegionRuntimeProbe.cs；PowerShell 文件命令。
- **做法**：先沿用已有自动转储 / 截图脚本，后编写 **[InitializeOnLoad] 诊断入口**，在 `EditorApplication.update` 中读取 `Temp/LB_Command.txt`。支持命令：**start、stop、resume、probe、click、hover、capture、repairfonts、testpurchase**。转储内容：活动场景、isPlaying、isPaused、Time.time、timeScale、CanvasGroup.alpha、按钮标签、TimerEvents 目标、TMP 字符 / 字体 / 材质 / 图集。**click 调用原 Button.onClick；hover 调用原 PointerEvents.Enter——并非伪造游戏结果。**
- **大模型边界**：生成并迭代诊断 C#，工具执行代码；大模型不负责模拟 Unity 的游戏逻辑。
- **输出**：临时输出 `Temp/LB_Probe.txt`、`LB_Render.png`、`LB_Battle_*.png`、`LB_PurchaseTest.txt` 等。诊断源码最终移到 `Tools/Diagnostics`，避免正常游戏被自动点击、截图、停播。
- **可查产物**：`Tools/Diagnostics/LegionAutoCapture.cs`、`Tools/Diagnostics/LegionRuntimeProbe.cs`。

## 第 11 步 · 修复诊断工具自身的文件竞争

- **目的**：避免排障脚本制造新错误并触发编辑器暂停。
- **工具**：PowerShell 原子式文件发布、C# IOException 处理、Unity 日志。
- **做法**：直接 Set-Content 写命令文件时，编辑器同时读取出现 **Sharing violation**。改成**先写 `LB_Command.next`，再 Move-Item 替换 `LB_Command.txt`**；读取端捕获 IOException，下轮更新重试。此错误属于临时诊断工具，不属于原游戏机制。
- **大模型边界**：从错误栈定位竞争窗口，修改诊断通道。
- **输出**：修订后的 LegionRuntimeProbe.cs；命令读写不再因短暂占用持续报错。

## 第 12 步 · 区分暂停、热重载与真正的加载故障

- **目的**：解释为什么「场景已加载」但画面或流程不继续。
- **工具**：Unity 状态转储、Editor.log、完整 stop → 入口场景 → Play 重启。
- **做法**：曾观察到 Home 的加载遮罩 alpha=1，后发现**编辑器 isPaused=True、游戏时间固定在 51.89 秒**。恢复暂停、诊断时设置 runInBackground，并从入口重新启动；完整启动后 MainMenu 遮罩 alpha=0、Buttons alpha=1。**播放期间重新编译还会丢失静态管理器状态**，导致 Stat.Set、LocalizationSettings 等额外异常，所以后续关键验证尽量在编译完成后完整重启进行。**不能把第一次 alpha=1 单独认定为「淡出脚本坏了」。**
- **大模型边界**：对照时间、暂停标志与事件链解释现象，避免无证据地删除加载遮罩。
- **输出**：运行状态证据；没有把「强行隐藏遮罩」写成正式修复，也没有把每条历史异常都独立判定为根因。

## 第 13 步 · 修复 EventSystem 生命周期空引用

- **目的**：消除切换场景时 SelectOnEnable.OnDisable 的异常。
- **工具**：C# 源码编辑、Unity 播放回归。
- **做法**：日志定位到 `SelectOnEnable.OnDisable` 调用 `EventSystem.current.SetSelectedGameObject`。**场景卸载顺序可能先销毁 EventSystem**；在 OnEnable 和 OnDisable 中**先检查 `EventSystem.current` 是否为 null**，再设置选中对象。
- **大模型边界**：分析对象生命周期并生成小范围补丁。
- **输出**：修改 `Assets/Scripts/Assembly-CSharp/SelectOnEnable.cs`；重新进入、离开场景不再在该处访问已销毁的 EventSystem。

## 第 14 步 · 修正两处 Cinemachine 主摄像机误绑

- **目的**：解决进入战斗时报错暂停、遮罩无法继续淡出的问题。
- **工具**：rg、PowerShell 文本补丁、Unity 场景 YAML、已安装 Cinemachine 包的 .cs.meta。
- **做法**：Session 进入时日志明确提示：**CinemachineBlenderSettings 不继承 MonoBehaviour，却挂在 Main Camera 上**。检查组件字段 **ShowDebugText、ChannelMask、DefaultBlend** 等，确认这些是 **CinemachineBrain** 的字段。Session.unity 与 FinalBattle.unity 的组件脚本 GUID 从 **`36baaa8bdcb9d8b49b9199833965d2c3` 改为 `72ece51f2901e7445ab60da3685d6b5f`**。`Main Camera Custom Blends.asset` 本来就应是 BlenderSettings，**未连同它一起替换**。字段签名匹配无法区分所有近似类型——这是前期自动恢复留下的语义误绑。
- **大模型边界**：根据错误栈、字段和包内元数据进行类型判定；不是让模型重新生成摄像机资源。
- **输出**：修改两个 .unity 文件；原副本移至 `Temp/Session.unity.before-camera-fix`、`Temp/FinalBattle.unity.before-camera-fix`。修复后实际进入战斗并到达结算（`Verification/Defeat.png`）。

## 第 15 步 · 恢复 URP 兼容渲染路径

- **目的**：修复真实渲染中的 RenderGraph 后处理越界。
- **工具**：Editor.log、URP 全局设置 YAML、Unity 渲染与截图。
- **做法**：**状态正常并不等于画面正常**。渲染日志出现 DynamicArray / RenderGraphResourceRegistry / RenderUberPost 的 IndexOutOfRangeException。原资产旧字段 `m_EnableRenderGraph=0`，但新设置 `m_EnableRenderCompatibilityMode=0`，**实际启用了新 RenderGraph**。将后者改为 **1**，恢复原工程对应的兼容渲染路径。**未编辑 Unity 包源码、未通过关闭所有效果来掩盖问题。**
- **大模型边界**：追踪渲染栈、比较新旧配置字段并修改设置。
- **输出**：修改 `Assets/MonoBehaviour/UniversalRenderPipelineGlobalSettings.asset`；备份 `Temp/URPGlobal.before-render-fix`；随后获取到正常主菜单、森林与结算渲染（`Verification/Battle.png`）。

## 第 16 步 · 让真实画面可落盘检查

- **目的**：解决窗口截图失败、ScreenCapture 在编辑器更新时机下没有产物的问题。
- **工具**：窗口激活 / 快捷键 / 桌面截图（失败路径：minimized、FrameArrived timeout、GetCursorPos 拒绝访问）、UnityEditor.GameView 反射、RenderTexture、`Texture2D.ReadPixels`、视觉读图。
- **做法**：桌面不可操作时请用户恢复桌面。最终在 Unity 内**逐层查找 GameView 的私有 RenderTexture 字段**，ReadPixels 后保存 PNG。**读取 GPU 纹理得到的图上下颠倒，诊断代码翻转像素行后才用于比对**——这只是抓图方向修正，不是游戏画面倒置。
- **大模型边界**：用视觉能力检查工具返回的真实 PNG；**没有调用图像生成模型画游戏截图、没有补画缺失画面**。
- **输出**：`Temp/LB_Render.png` 等实际渲染 PNG；确认了按钮溢出和动态中文缺字等**仅靠日志看不出的缺陷**。稳定结果复制到 `Verification/`。
- **可查产物**：`Verification/MainMenu.png`。

## 第 17 步 · 修复主菜单纵向布局

- **目的**：恢复参考图中中央竖排按钮，避免按钮横排到屏幕外。
- **工具**：GameView PNG、Unity 场景 YAML、UGUI 包脚本 meta。
- **做法**：实际截图显示主菜单按钮横向排列。MainMenu.unity 中 Buttons 对象的布局组件（fileID 656）误指向 HorizontalLayoutGroup（GUID `30649d3a9faa99c48a7b1166b86bf2a0`）。**仅将该组件改为 VerticalLayoutGroup 的 GUID `59f8146938fff824cb5fd77236b75775`；没有把整个项目的横向布局全局替换。**
- **大模型边界**：对照参考图和运行图定位布局语义错误，生成 YAML 修改。
- **输出**：修改 `Assets/Scenes/MainMenu.unity`；`Verification/MainMenu.png` 验证五项菜单在中央纵向显示。

## 第 18 步 · 重建动态字体的 Alpha8 图集

- **目的**：修复「文本内容正确、部分中文却不可见」。
- **工具**：TMP_TextInfo 字符级转储、Python 资产核对、TextMesh Pro API、Unity AssetDatabase。
- **做法**：先核对字体主材质和图集引用，**没有发现那一层的简单 GUID 不一致**。字符级诊断显示缺失字符 **isVisible=True，但来自动态字体**（静态字体里的字正常）。导出动态图集被当成普通 PNG 纹理使用，**无法按原动态 Alpha8 图集正常更新**。repairfonts 命令：**遍历非 Static 的 TMP_FontAsset，按原 atlasWidth/atlasHeight 创建 `Texture2D(..., TextureFormat.Alpha8, false)`，`AddObjectToAsset` 嵌入字体资产，更新 `atlasTextures` 与 `material.mainTexture`，再 `ClearFontAssetData`、`SetDirty`、`SaveAssets`**。**不是把中文文本烘焙成固定图片，也没有替换成任意系统字体**（字形由原字体和 TMP/FontEngine 栅格化）。
- **大模型边界**：对字符、材质与纹理格式做关联判断，生成编辑器修复代码。
- **输出**：**8 个动态字体资产**包含 Runtime Atlas 子资产：Body CK Dynamic、Body Korean Dynamic、Body Smooth、Fusion Pixel Body Dynamic、Fusion Pixel Header Dynamic、Header CK Dynamic、Header Korean Dynamic、Header Smooth；对应材质主纹理引用同步更新。`Verification/Home.png` 显示中文恢复。
- **可查产物**：`Tools/Diagnostics/LegionRuntimeProbe.cs`、`Assets/MonoBehaviour/Fusion Pixel Header Dynamic.asset`、`Verification/Home.png`。

## 第 19 步 · 验证购买逻辑并恢复测试状态

- **目的**：检查按钮不仅能显示，还能正确解锁天赋、扣费。
- **工具**：编辑器内 C# 回归探针、Button.onClick、StatManager、UpgradeManager、PlayerPrefs。
- **做法**：testpurchase **备份 CurrentStats 字典、已购天赋列表以及相关 PlayerPrefs 值**；为根天赋临时提供费用 + 10 金币，**调用原 `PurchaseButton_Affordable.onClick`**，断言天赋已拥有且剩余金币为 10；**finally 恢复快照和相关存档字段**。实战测试对象为 Damage（奥术之力 I），费用 1。**这是一次有针对性的购买回归，并不等于逐条测试了全部 187 个节点。**
- **大模型边界**：编写回归探针、读取断言结果；**没有通过永久修改金币伪造通关**。
- **输出**：`Verification/PurchaseTest.txt`：`passed=True upgrade=Damage cost=1 remaining=10`。

## 第 20 步 · 修复天赋提示预制体的五处布局

- **目的**：让名称、说明、数值和费用全部留在提示面板内。
- **工具**：PointerEvents 悬停事件、实际截图、UpgradeNode.prefab、UGUI 类型 GUID。
- **做法**：单独触发悬停后发现说明文字横向跑出面板。UpgradeNode.prefab 的**五个**提示文本布局组同样误绑 HorizontalLayoutGroup，将这五处改为 VerticalLayoutGroup。**此前静态检查器误把数量写成四处，检查失败后根据文件实数改为五处——这属于验证脚本断言修正，不是另一个游戏缺陷。**
- **大模型边界**：视觉核验与预制体定位，修改布局引用并复查。
- **输出**：修改 `Assets/GameObject/UpgradeNode.prefab`；原件备份 `Temp/UpgradeNode.before-layout-fix`；`Verification/TalentTooltip.png` 证明内容在面板内纵向排列。

## 第 21 步 · 固定入口并跑通编辑器流程

- **目的**：避免从子场景直接 Play 时缺失全局管理器；验证真实战斗和往返。
- **工具**：UnityEditor.SceneManagement、正常 Play 操作、运行日志、GameView 图片。
- **做法**：新增 LegionPlayEntry：编辑器加载后把 **`EditorSceneManager.playModeStartScene` 设为 ProgramBootstrap**。通过**原按钮流程**验证主菜单 → 新游戏 / 继续 → Home → Session → 失败结算 → 再战 / 返回 Home；记录遮罩 alpha=0、非暂停状态、返回后 timeScale=1。截图确认森林、法师、骷髅、蓝色弹道、生命值和倒计时。
- **大模型边界**：生成入口脚本并检查状态与图像；**没有为此重写游戏玩法**。
- **输出**：`Assets/Editor/LegionPlayEntry.cs`；`Verification/MainMenu.png`、`Home.png`、`Battle.png`、`Defeat.png`、`TalentTooltip.png` 与 `FinalChecks.json`。

## 第 22 步 · 清理临时自动化并复编译

- **目的**：让交付工程不再被排障工具自动点击、停播或截图。
- **工具**：PowerShell Move-Item、Unity 脚本编译、最终静态核验。
- **做法**：将 LegionAutoCapture.cs、LegionRuntimeProbe.cs 及 meta **移出 Assets 至 `Tools/Diagnostics`**（保留源代码供追溯）。清理后重新编译，再通过正常 Play 进入 MainMenu。FinalChecks.json 核对：**摄像机 GUID、五处提示布局、URP 兼容开关、诊断移出、入口存在、产物存在**——它是补充检查，**不取代前述实际运行**。
- **大模型边界**：决定清理范围并检查编译 / 启动结果。
- **输出**：干净的正常运行目录；保留 `Assets/Editor/LegionPlayEntry.cs` 与修复脚本，诊断源码和图片仍可审阅。
