# 大脑总控 ↔ 弹药库 ↔ 本地资产 ↔ 手脚 Skills 映射表

> 私人大脑仓：`tomyiyi/opencreator-workflow-studio`
> 公开弹药库：`https://tomyiyi.github.io/visual-reference-library/`（共 108 条目）

## 1. 四层对应关系
1. **大脑（总控路线）**：`opencreator-workflow-studio`（剪辑路线 vs 动画片路线 + `ANIMATION_EVOLUTION_PATH.md`）
2. **弹药库（在线参考）**：`visual-reference-library/data.js`
   - 原生风格（`S01`–`S25`，含 `S22 蜂群编排`、`S23 腾讯PAG`、`S24 中医本草`、`S25 剧情动画三视图`）
   - `Lemo 66套`（`L01`–`L66`）+ `MG 15套`（`M01`–`M04`）
   - `开源动画库`（`A01`–`A08`：GSAP、Lottie、Remotion、Three.js、Anime.js、Manim、Theatre.js、Rive）
   - `开源素材资产`（`C01`–`C06`：Kenney、Open Peeps、Humaaans、unDraw、CozyClay、Noto 动态表情）
3. **本地真实资产（免重画直接复用）**：
   - `OpenCreator/assets/open-assets/CozyClay/` — 3D 角色与场景摆拍预演台
   - `OpenCreator/assets/open-assets/lucide-props/icons/` — 2,151 个 SVG 道具图标
   - `OpenCreator/projects/anime-pipeline/assets_registry.json` — 固定角色/场景注册表
   - `OpenCreator/vendor/lemo-opuscar/styles/` — 66 套可渲染动画工程
4. **手脚（执行 Skills & CLI）**：
   - `visual-library-router` + `query_lib.py`
   - `run_anime_pipeline.py`（80% `image_motion` + 20% `video_api` 分流）
   - `hyperframes-core` / `hyperframes-animation` / `jianying-svip-director` / `opencreator-multi-platform-publish`
