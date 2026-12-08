# 模荐内容总控 Skill

这是「模荐内容总控」工作流的 skill 仓库，属于模荐科技内容团队的图文生产总控岗。

- **客群**：AI 创业者、OPC
- **当前层**：决策引擎（评测驱动选模型，效果不降再省钱）；未经负责人明确允许不换层
- **产出**：题卡（做 / 改 / 砍）、成稿审稿（放行 / 退回）、图文验收移交、当前层状态与缺口清单
- **不做**：不写整篇成稿、不润色、不替负责人改立场、不发布、不代发

## 仓库结构

```
.
├── README.md
├── SKILL.md                                   # skill 正文（便于浏览，与下面一份相同）
├── .cursor/
│   └── skills/
│       └── mojian-content-control/
│           └── SKILL.md                       # Cursor 识别的 skill 位置
├── reference/
│   └── SOP-MJ-CNT-001-图文生产作业指导书.md    # 完整 SOP（图文生产作业指导书 V1.1）
└── .gitignore
```

## 怎么用

1. 克隆本仓库，或把 `.cursor/skills/mojian-content-control/` 目录放进目标项目的 `.cursor/skills/` 下，Cursor 会按 skill 的 description 在做选题准入、成稿放行或图文验收时加载它。
2. 先读 [`.cursor/skills/mojian-content-control/SKILL.md`](.cursor/skills/mojian-content-control/SKILL.md)：定位、交什么 / 吃什么、选题准入、质量门 1（审稿）、质量门 2（图文验收）、协同、写手交稿包、红线、开工顺序。
3. 需要展开版（视觉规格、文风、异常处理、勾选清单等）时查 [`reference/SOP-MJ-CNT-001-图文生产作业指导书.md`](reference/SOP-MJ-CNT-001-图文生产作业指导书.md)。
4. 冲突时以负责人最新书面改定与已核实口径底稿为准。

## 站立暂停

未经负责人点名，不自行开工、不催更、不自建或恢复定时任务。
