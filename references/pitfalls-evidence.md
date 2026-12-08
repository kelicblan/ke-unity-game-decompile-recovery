# 通用参考 · 缺陷目录、工具清单、证据规则与已知限制

## 一、AssetRipper 五类固有缺陷（阶段一所有修复的来源）

| # | 缺陷 | 表现 | 对应修复 |
|---|---|---|---|
| ① | 着色器导出为占位 DummyShader 文本 | 材质全失效、画面洋红块 | 6B：20 个材质重绑真实包着色器；6D：从 TMP Essential Resources 提取 14 shader + 4 cginc |
| ② | 剥离程序集的脚本引用输出为「类哈希 fileID + 失效 GUID」 | 满场景 Missing Script | 6A：手工映射 + TypeCache/Jaccard 智能匹配 |
| ③ | 改写某些资产的 meta GUID（实战 4 个 SharedTableData） | "could not be found: GUID:102eefa…" | 6C：采样 KeyId 归属唯一表法找回，同步 48 处引用 |
| ④ | [SerializeReference] 字段导出为空 | 运行时默认值丢失、空引用 | 6C：删空序列化行让 C# 默认值生效 |
| ⑤ | 个别组件字段类型误判 | 摄像机绑到 SO、布局组件换绑 | 6E / 14 / 17 / 20：截图对照 + 字段签名判定逐一修正 |

## 二、智能匹配器（Jaccard）的系统性误判——必读

- **机制**：TMP 文本组件与 Image 共享 Graphic 基类字段；Jaccard 字段集合比较时**字段集更小者胜出**，导致 **277 个 TextMeshProUGUI 被判成 Image**。
- **修复**：特征字段捷径——序列化字段中出现 `m_TextWrappingMode` / `m_enableKerning` / `m_ActiveFontFeatures` 即直接绑 TMP GUID（`f4688fdb…` 前缀，完整值查包 meta），再全部回绑。
- **教训**：字段签名匹配无法区分所有近似类型——阶段二的摄像机误绑（BlenderSettings vs Brain）、布局横竖误绑都是同一类后遗症。**任何自动匹配后必须抽查 + 实机视觉验证。**

## 三、统一工具清单

| 工具 / 库 | 版本（实战） | 用途 | 备注 / 坑 |
|---|---|---|---|
| Bandizip (bz.exe) | — | 解 RAR5 自解压 exe | `x -o:<目录> "<exe>"` |
| ilspycmd | 9.1.0.7988 | IL 程序集 → C# | 需 .NET 8；11.x 需 .NET 9+ 故降版 |
| AssetRipper | 2.0 | 构建资源 → Unity 工程 | headless HTTP API（--headless --port N） |
| Unity Editor | 6000.3.2f1 | 目标编辑器 + WebGL 构建 | **必须与原构建完全同版本**；自写 16 线程分块下载器 + 代理 / 镜像获取 |
| curl / gh-proxy | — | 大文件下载、GitHub 镜像 | github 直连被阻断时加 `gh-proxy.com` 前缀 |
| Python（stdlib） | 3.x | YAML 资产批量手术：GUID 对齐、文本烘焙、表格解析、场景结构转储、下载线程编排、哈希、ZIP、HTTP 静态服务器 | 正则解析 Unity 序列化格式；下载器最终 16 分片 / 4 并发 |
| PyYAML | — | 仅玩法数据分析阶段 | CSafeLoader + lru_cache + 体积过滤 |
| Python Playwright + Chromium | — | 本地浏览器集成验证 | 软件 WebGL（SwiftShader），页面 1280×800 |
| PowerShell / Win32 API | — | 激活编辑器窗口触发资源刷新（AppActivate / SetForegroundWindow）、进程管理 | **后台编辑器不自动刷新** |
| git bash / tar / cygpath | — | 解 unitypackage（tar.gz） | **路径必须 cygpath 转 POSIX，否则 tar 把 C: 当远程主机** |
| 第三方 DLL | 构建内原版 | DOTween、Newtonsoft.Json、Steamworks.NET、Fullscreen、IO.Hashing、Unsafe | 从构建 Plugins 直接恢复 + **meta GUID 对齐** |
| 窗口 / 计算机操作封装 | — | 列窗口、激活、发快捷键、尝试截图 | 桌面截图不可靠时改用 GameView RenderTexture 反射（见阶段二第 16 步） |

**自制编辑器脚本（交付物的一部分）**：
- `<项目名>Fixups.cs`——一键修复（FixAll：引用重建 / 管线 / 本地化 / 字体批量处理）；
- `LegionPlayEntry`——统一 Play 入口（playModeStartScene）；
- `LegionWebBuild`——Web 构建编排；
- 自动截图 / 转储诊断脚本（LegionAutoCapture、LegionRuntimeProbe）——**已移至 `Tools/Diagnostics/`，不随工程运行**。

## 四、大模型（你）参与与执行边界

**大模型做的事**：
- **结构判读**：识别 RAR SFX / Unity 版本 / Mono 后端；阅读 AssetRipper、Unity Localization、Addressables 的机制细节（TableReference 不解析 "GUID:" 前缀、Locale 靠标签发现等坑）。
- **方案设计**：Jaccard 字段签名匹配算法；「Key 归属唯一表」法找回被改写的 GUID；文本烘焙方案；下载器分片续传方案。
- **代码生成**：Python 修复脚本、C# 编辑器脚本（Fixups / 冒烟测试 / 验证 / 自动截图 / 诊断探针）、PowerShell 窗口控制、多线程下载器。
- **日志取证**：解析 Editor.log 时序，**区分新旧报错**（避免把已修复问题当现存问题）；从一条着色器报错定位到缺失的 cginc 文件。
- **视觉分析**：对用户提供的原版参考截图与工程实机截图做图像比对，发现布局错乱、洋红块、黑屏差异。
- **用户协作**：需要全局代理线路、恢复桌面等操作时明确请求用户执行。

**大模型不做的**：
- **不猜测无证据的「修复」**——每个修改都有日志 / YAML / 参考图三类证据之一支撑；改前先备份原文件。
- 不模拟 / 伪造 Unity 游戏逻辑与运行结果（点击调原 onClick，不伪造状态）。
- 不用图像生成模型画验收图；字形由 TMP/FontEngine 栅格化，WASM 由 Unity 生成。
- 不编造模型子版本、API 次数、token 账单或费用。

## 五、全部输出物清单（交付检查表）

| 路径 | 内容 |
|---|---|
| `UnityProject/ExportedProject/` | **可运行的完整 Unity 工程**（Assets + Packages + ProjectSettings） |
| `Assembly-CSharp/` 等 | 纯源码参考副本（含 csproj） |
| `UnityProject/packages/` | 本地 tgz 大包（实战 4 个） |
| `Builds/<游戏>-WebGL.zip` | 网页版 + start-web.bat |
| `Verification/` | 实机验证截图（MainMenu / Home / Battle / Defeat / TalentTooltip）+ 购买回归记录 + WebGL 测试结果 |
| `Tools/` | 诊断与分析脚本（已移出 Assets） |
| `BuildTools/OriginalStreamingAssets-aa` | 原 Windows Addressables 备份 |
| `UnityProject/AuxiliaryFiles/GameAssemblies/` | 原构建程序集备份 |
| 一键启动 .bat | 启动编辑器（含锁文件自愈） |
| 解包目录 | 解包出的完整原版游戏（**对照基准**，全部验证完成后才可删） |

## 六、已知限制（交付时如实告知）

1. 着色器为包内正版（非原工程定制版本）——如原作者改过 URP / TMP 着色器，视觉可能有细微差异。
2. DebugUI 等编辑器调试预制体为包标准版。
3. 反编译代码无注释，个别编译器生成结构与原始源码风格不同（语义等价）。
4. batchmode 无头测试中仅剩的「异常」可能是无头环境伪影（无鼠标设备导致 `Mouse.current` 为空、编辑器 Search 索引初始化），GUI 编辑器中不出现——先判环境再判缺陷。
5. Package Manager 中本地 tgz 包显示「签名无效」警告——官方包服务器不可达所致，**无害**；网络恢复后可改回 registry 版本消除。
6. WebGL 版画面可能带许可证水印（trial version）——如实描述，不推断许可证商业分类。
7. 游戏版权归原开发者（实战 Baffled Engineer）所有，工程仅供本地学习研究，**请勿再分发**。

## 七、最终证据表（写验收结论前必读）

| 检查 | 留存证据 | 能证明 / 不能证明 |
|---|---|---|
| 编辑器运行画面 | `Verification/MainMenu.png`、`Home.png`、`Battle.png`、`Defeat.png`、`TalentTooltip.png` | 证明这些画面实际渲染；**不意味着已测试全部地图组合** |
| 购买回归 | `Verification/PurchaseTest.txt`（passed=True upgrade=Damage cost=1 remaining=10） | 证明指定根天赋经原按钮事件成功购买且扣费；**不是 187 个节点的全覆盖测试** |
| 网页集成验证 | `Verification/WebGL/result.json`（pageErrors=[]、consoleErrors=[]、sessionFinished=true） | 证明该 Chromium 流程无采集到的 error / pageerror 并触发结算；**仍有 warning / log，不是全设备全关卡证明** |
| Unity 构建报告 | `Builds/WebGL/build-result.txt`（Succeeded + 2 errors） | BuildResult 是 Succeeded 但错误计数为 2；**概括为零错误时以实际文件为准** |
| 浏览器画面 | `Verification/WebGL/*.png` | 证明浏览器内加载、界面和战斗 / 结算呈现 |
| 交付与校验 | ZIP + `.sha256.txt` | ZIP 完整性与 SHA-256 可复核；**没有装进手机（APK 未成功导出）、没有公开部署网址** |

## 八、冲突修正规则（多阶段 / 多来源记录并存时）

当不同阶段的记录对同一事项说法冲突时，以**分阶段归属 + 实际留存文件**为准：

1. 后续修复和 WebGL 导出若由另一代理接手执行，不能全记在前一代理名下——按阶段归属。
2. 动态中文可见性最终靠 **Alpha8 图集重建**修复，**不是**靠文本烘焙替代全部本地化（烘焙只覆盖部分界面文本）。
3. 下载器最终形态是 **16 逻辑分片 / 最多 4 并发**，不是「16 线程全程成功」。
4. 玩法分析**用了 PyYAML**，不能写「全部 Python 只用标准库」。
5. Web 构建 **Succeeded 仍记录 2 条错误**，不能写「零构建错误」。
6. trial version 水印确实存在，但**不确定许可证的具体商业分类**，不推断。
7. **APK 未成功导出**——任何地方都不得写成 Android 交付成功。
8. 前一阶段原稿中的版本、包签名因果或「完全等价」表述，不因统一整理而被自动验证——以实际文件复核为准。
