# 动画生成与制作 4 阶段进化路径

> 定位：作为 `tomyiyi/opencreator-workflow-studio`（私人总控大脑）的迭代路线图，串联后库 `tomyiyi/visual-reference-library`（94 套风格 + 264 个动效/运镜原子）与本机执行 Skills。

## 阶段 1：单场景动效与口播包装（立即可用）
- **目标**：15–30 秒单屏科普 / 金句 / 中医知识卡片动画。
- **调用链**：`visual-library-router` 抽风格（如 `S24 中医本草·宣纸手帐`、`S22 蜂群编排·暖金`） → `hyperframes-core` + `hyperframes-animation` 出片。
- **核心原子**：`001 弹性入场`、`002 交错动画`、`004 线条描绘`、`005 遮罩显现`、`010 过冲回弹`。

## 阶段 2：多镜头「剪辑语言」短片（1 周内跑通）
- **目标**：60–90 秒有节奏起伏的多镜头科普短片。
- **调用链**：`L01~L66`（Lemo 骨架）+ 48 个运镜/转场原子（如 `027 推镜头`）+ `swarm_choreographer.py` 多轨编排。

## 阶段 3：迈向「连续剧情动画片」（进阶方向）
- **目标**：角色一致性 + 分镜连贯 + 音画同步的完整动画短片。
- **调用链**：
  1. **角色锁定**：`azhen-blue-mg-video` IP 三视图思路固定主角形象（对应库内 `S25 剧情动画·三视图分镜`）。
  2. **分镜合成**：`HyperFrames`（GSAP / Lottie / Three.js）或 `Remotion` 控死时间线与运镜，叠加 `Tencent/pag`（`S23`）轻量特效。
  3. **成片输出**：`video-voiceover` + `video-assemble` / `jianying-svip-director` 铺旁白、压原声、烧录字幕。

## 阶段 4：自我进化闭环
- 每次跑通新动画，将分镜模板、配色 Token、运镜组合抽成新卡片（`S26+`）写回 `visual-reference-library/data.js` 并 `git push`；
- 踩坑与实战复盘沉淀入 `tom-brain-2026`。
