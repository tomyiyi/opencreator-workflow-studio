# OpenCreator 跨 Agent 统一工作环境启动卡（反重力 / 豆包 / WorkBuddy / Claude Code 通用）

> **用途**：任何 AI 客户端（即使未安装 Antigravity 专属插件/Skill）只要先读本文件，即可 100% 复用同一套 M5 本地工具链、同一份 3TB/M5 权威口径与全部剪辑/动画工作流。

---

## 1. 统一运行环境（避免 Python 版本与沙盒 HOME 漂移）

- **剪映 SVIP 引擎专用 Python**：`HOME=/Users/tom PYTHONPATH=/Users/tom/Desktop/workspace/OpenCreator/scripts /Users/tom/jianying-auto/venv/bin/python`
- **通用 CLI 快捷前缀**：
  ```bash
  JY="HOME=/Users/tom PYTHONPATH=/Users/tom/Desktop/workspace/OpenCreator/scripts /Users/tom/jianying-auto/venv/bin/python -m jianying_svip.cli"
  ```
- **权威指标唯一真相源**：优先读 3TB `/Volumes/100.124.49.41/02-知识库/剪辑学习/06-大脑/contracts/metrics.json`；3TB 断开时 `jianying_svip/metrics.py` 自动回退 M5 本地只读快照 `metrics_snapshot.json`。
  - 制作端响度目标：**`-13 ± 1 LUFS`**（硬门禁 `[-15.0, -10.0]`），真峰值 `<= -1.0 dBTP`，LRA `5–8 LU`；
  - 竖屏底部安全区：**`>= 565px`**（1080×1920）；单行字幕 **`<= 14` 字**；小红书 **`9:16` 正片 + `3:4` 封面**。

---

## 2. 工作流 1：剪辑与剪映 11.9.7 SVIP 成片（直接调用 CLI）

- **总控说明书（Skill）**：`/Users/tom/Desktop/workspace/.agents/skills/jianying-svip-director/SKILL.md`
- **常用零依赖 `--json` 命令**：
  - 查资产（5,298 SVIP + 32 族免费商用字体）：`$JY stats` / `$JY search --query "电影" --category filter`
  - 建草稿（从 `cut_sheet.json`，支持 `sfx` 轨 + 帧对齐 + 互斥锁）：`$JY build-cut-sheet --cut-sheet <path> --name <草稿名>`
  - 7/7 门禁校验（含本地 `capcut-cli v0.32.0`）：`$JY verify --draft <草稿名>`
  - 导演打分（口径三件套纯硬切）：`$JY score --draft <草稿名> --genre brand_editorial`
  - 导出成片客观体检（响度/黑帧/全边黑条/硬切）：`$JY audit-video --video <成片.mp4>`
- **回归测试（10 项含 6 项负对照）**：
  `HOME=/Users/tom /Users/tom/jianying-auto/venv/bin/python /Users/tom/Desktop/workspace/OpenCreator/scripts/jianying_svip/test_jianying_svip.py`

---

## 3. 工作流 2：动画 / MG / 爆款拆片生成（全部在 M5 本地）

- **前置总拆片器（`rea-video`，逐镜判定实拍/AI/代码渲染 + 人声配乐剥离）**：
  - CLI：`/Users/tom/.local/bin/rea-video decompose <视频>` / `rea-video stems <视频>`
  - Skill 说明：`/Users/tom/Desktop/workspace/tools/rea-video/skills/rea-video/SKILL.md`
  - 桥接转分镜：`/Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/rea2shots.py`
- **代码动画测量与风格包蒸馏（`Moodreel`，先测量再绘制 + 帧级复刻对比）**：
  - CLI：`cd /Users/tom/Desktop/workspace/tools/moodreel && uv run moodreel intake/measure/export/compare/diff`
  - Skill 说明：`/Users/tom/Desktop/workspace/tools/moodreel/skills/moodreel/SKILL.md`
- **主力动画渲染引擎（`HyperFrames v0.9.104` + 合规门禁 + 视觉参考库直连）**：
  - 统一架构总文档：`/Users/tom/Desktop/workspace/OpenCreator/docs/ARCHITECTURE_UNIFIED.md`
  - 渲染前门禁 + 动画转剪映桥接：`/Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/animation_gate.py`
  - 切点密度与节奏硬门禁：`/Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/cuts_pacing_auditor.py`
  - 主引擎（10 种母题 + 真实 CC0 SFX + `--style <ID>` 直连参考库）：`/Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/hf_engine.py`
  - 2D 骨骼 IK + Rhubarb v1.14 口型动画片引擎（`E-ANI`）：`/Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/anime_engine.py`
  - 上游视觉参考库 CLI（导出 OpenCreator v2 JSON）：`python3 /Users/tom/Desktop/workspace/visual-reference-library/query_lib.py --opencreator-json <ID>`
  - 回归测试：`HOME=/Users/tom /Users/tom/jianying-auto/venv/bin/python /Users/tom/Desktop/workspace/OpenCreator/scripts/pipeline/engines/test_animation_engines.py`

---

## 4. 可视化全景看板与知识库路径（M5 本地优先 + 3TB 同步备份）

- **可视化双工作流全景看板**：`/Users/tom/Desktop/workspace/OpenCreator/docs/opencreator-dual-workflow-studio.html`
- **M5 本地知识库（离线可读）**：`/Users/tom/Desktop/tom-brain-2026/08-内容创作库/短视频与剪映工程蒸馏/`
- **3TB 同步备份库**：`/Volumes/100.124.49.41/02-知识库/tom-brain-2026/08-内容创作库/短视频与剪映工程蒸馏/`


---

## 5. 跨 Agent 通用工程行为铁律（反重力 / 豆包 / WorkBuddy / Claude Code 共同遵守）

1. **深度信息对齐**：
   - **认知四象限分析**：精准识别「共同已知」「我知你未知」「我未知你已知」「共同未知」。
   - **最小化沟通代价**：信息充足时直接执行；非关键信息缺失时明确合理假设后先做探索版，避免无止境循环提问；仅在缺失信息会显著改变结果时提出最多 3 个关键问题。
   - **边界识别**：清晰界定交付标准、背景约束及现实物理限制。
2. **严谨逻辑推演**：
   - **第一性原理**：从底层物理规律或逻辑原点出发拆解并重构问题，不用工具名或相似案例替代对当前对象的事实核验。
   - **对抗式审查**：主动做红蓝对抗压力测试，专门查漏洞、假闭环与口径冲突。
   - **多源验证**：通过交叉索引和第三方数据源确保结论与数据唯一准确，不采信孤证。
3. **物理执行与验证**：
   - **代码级验证**：拒绝口头复述与“应该可以”，必须通过下载、编译、实跑测试（含必败负对照）及真实门禁输出证实。
   - **实验设计**：针对「共同未知」设计单一变量最小实验（MVP），明确成功/失败信号与待回收数据。
4. **知识工程管理**：
   - **知识结构化**：按「去重 → 拆零件 → 实跑 → 同步」沉淀为可复用架构、方法卡或脚本。
   - **持久化沉淀**：写入 M5 本地知识库（`/Users/tom/Desktop/tom-brain-2026/`）并同步备份至 3TB，确保任意客户端会话无缝继承。
