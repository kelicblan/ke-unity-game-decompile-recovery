# ke-unity-game-decompile-recovery

Unity 游戏反编译与工程恢复全流程 Agent Skill（第 0～33 步标准管线）：将只剩构建产物的 Unity 游戏（自解压 `.exe`、安装目录、构建文件夹，Mono 脚本后端）恢复为**可在对应版本 Unity 编辑器中打开、运行、再构建的完整工程**，并支持按需推进运行期修复、WebGL 网页版交付与玩法数据提取。

---

## 核心能力

- **四阶段标准化管线（第 0～33 步）**：
  - **阶段一 · 恢复工程（0–8 步）**：格式与脚本后端识别（Mono / IL2CPP 判定）、RAR5 SFX 解包、`ilspycmd` 反编译 `Assembly-CSharp.dll`、AssetRipper headless 导出工程、同版本 Unity 编辑器安装与包依赖对齐（支持本地 `.tgz`）、Missing Script 自动重建（`TypeCache` + 字段集 Jaccard 相似度）、URP 2D 管线/本地化/TMP 字体着色器修复，以及四层递进验证。
  - **阶段二 · 运行期排障（9–22 步）**：搭建与交付工程隔离的编辑器内诊断通道（支持真实交互点击/悬停、GameView 抓图、探针转储），定位并修复摄像机误绑、URP 兼容渲染路径（RenderGraph 冲突）、横竖布局错乱、动态字体 Alpha8 图集损坏、场景卸载空引用等运行期问题。
  - **阶段三 · WebGL 网页版交付（23–32 步）**：分块断点续传下载并静默安装同版本 WebGL 模块、条件编译隔离 Steam 等桌面原生接口、浏览器端本地化异步预加载、Addressables 与 WASM 构建、Playwright 无头 Chromium 全链路实测截图验收与 ZIP 校验。
  - **阶段四 · 玩法数据提取（33 步）**：解析 Unity 资产 YAML 与 GUID 索引，关联本地化文本表导出角色、地图、成长、天赋等结构化数据报表。
- **严格工程纪律与验证体系**：
  - 证据三选一（日志 / 资产 YAML / 参考图）+ 改前备份 + 最小修改原则。
  - 诊断工具与交付工程物理分离，交付前清理并复编译。
  - 编译验证 → 冒烟测试 → 专项验证 → 实机视觉对照四层验收，如实记录边界与错误数。

---

## 目录结构

```text
ke-unity-game-decompile-recovery/
├── SKILL.md                              # Skill 主入口、核心原则、0–33 步总骨架与速查表
├── README.md                             # 项目说明文档
└── references/
    ├── phase1-recover.md                 # 阶段一详细手册：解包、反编译、导出、依赖对齐与工程修复（0–8 步）
    ├── phase2-runtime-repair.md          # 阶段二详细手册：诊断通道、运行期排障与回归验收（9–22 步）
    ├── phase3-webgl.md                   # 阶段三详细手册：WebGL 模块安装、适配、WASM 构建与 Chromium 验证（23–32 步）
    ├── phase4-gamedata.md                # 阶段四详细手册：YAML 解析、GUID 索引与玩法数据报表（33 步）
    └── pitfalls-evidence.md              # 工具清单、AssetRipper 五类固有缺陷目录、已知限制与证据规范
```

---

## 适用前提与常用工具链

- **适用前提**：目标 Unity 构建使用 **Mono** 脚本后端（含 `Managed/Assembly-CSharp.dll`）。若目标为 **IL2CPP** 构建，本流程不适用。
- **常用外部工具**：Bandizip（`bz.exe`）、`ilspycmd`（.NET 8）、AssetRipper（headless）、与原构建完全一致版本的 Unity 编辑器、Python 3 + Playwright（WebGL 实机验证与资产 YAML 解析）。

---

## 安装到开发工具

推荐先将仓库克隆或复制到共享技能目录 `~/.agents/skills/ke-unity-game-decompile-recovery`，再按需通过目录联接（Junction / Symlink）同步到各 AI 编码工具，保持单一事实来源。

### Windows（PowerShell 一键安装，同时支持 Antigravity / Codex / ZCode / MiniMax Code）

```powershell
# 1. 克隆到共享技能目录（Antigravity 默认可识别）
git clone https://github.com/kelicblan/ke-unity-game-decompile-recovery.git "$env:USERPROFILE\.agents\skills\ke-unity-game-decompile-recovery"

# 2. 为 Codex / ZCode / MiniMax Code 创建目录联接（Junction）
$src = "$env:USERPROFILE\.agents\skills\ke-unity-game-decompile-recovery"
foreach ($dir in @(
    "$env:USERPROFILE\.codex\skills",
    "$env:USERPROFILE\.zcode\skills",
    "$env:USERPROFILE\.minimax\skills"
)) {
    New-Item -ItemType Directory -Force -Path $dir | Out-Null
    New-Item -ItemType Junction -Path "$dir\ke-unity-game-decompile-recovery" -Target $src | Out-Null
}
```

### 项目级安装

将本仓库克隆或复制到目标项目的 `.agents/skills/ke-unity-game-decompile-recovery` 目录即可随项目共享。

---

## 使用方式

在支持 Agent Skills 的工具中直接描述你的目标，例如：

- “把这个 Unity 游戏 exe 拆包并反编译还原成可打开的 Unity 工程”
- “修复这个 AssetRipper 导出的报错 Unity 工程（Missing Script / 字体黑块 / 布局错乱）”
- “把恢复好的 Unity 工程适配并打包成 WebGL 网页版，用 Chromium 跑通验证”

Agent 将自动触发 `ke-unity-game-decompile-recovery`，按阶段读取对应 `references/` 手册并执行。

---

## 合规说明

本 Skill 仅供本地学习与技术研究使用（仅限自有或已合法购买的作品），请严格遵守相关软件许可协议与知识产权法律法规，切勿用于未经授权的分发或商业用途。
