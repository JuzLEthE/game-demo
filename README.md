# game-demo

《Fantasy Survivors》—— 2D 单机动作 RPG + 生存 Roguelite + 刷图 Build 构筑游戏（无普通攻击，主动技能 + 增强宝石 + 随机词缀装备 + 天赋，地图驱动分波次副本 + Boss），目标平台 Windows，引擎计划使用 Godot 4.x。

当前阶段：**设计稿已记录，待主人签字确认**（主人设计稿 V0.3 已入档为 `docs/GDD.md` v0.4；待拍板问题见 `docs/design/open-questions.md`）。

## 文档入口（所有 bot / worker 必读）

| 文件 | 内容 |
|---|---|
| `AGENTS.md` | 项目工作约定（先读什么、验证命令、铁律） |
| `docs/GDD.md` | 游戏设计文档 v0.4（主人设计稿 V0.3，待主人签字）；原稿存档 `docs/design/owner-gdd-v0.3-2026-12-27.md` |
| `docs/glossary.md` | 术语表（一个概念一个名字一个 ID） |
| `docs/architecture.md` | 技术架构与文件所有权（待定） |
| `docs/design/` | 规则与公式（数值以 `data/*.json` 为准）、主人原稿存档、待拍板问题清单 `open-questions.md` |
| `docs/decisions/` | ADR 决策记录 |
| `docs/tasks/` | 任务卡（含验收标准） |
| `docs/research/` | 前期调研报告（AI 游戏开发资源、bot 团队协作方案） |
| `docs/CHANGELOG.md` | 需求/文档变更记录 |
| `docs/CREDITS.md` | 资产来源与授权记录 |

## 目录结构

```text
game-demo/
  AGENTS.md
  docs/            # 需求、设计、流程文档（Godot 忽略本目录：docs/.gdignore）
  data/            # 数值与内容数据（数据驱动，单一事实来源）
  src/             # Godot 场景与脚本
  assets/          # 美术、音频等资产
  tools/           # 校验/自动化脚本
```

## 状态

- [ ] 主人签字确认 GDD v0.4 / ADR-001 / ADR-002
- [ ] 主人拍板首个可玩切片切法（OQ-02）及音频/资产授权（OQ-03/04）
- [ ] 安装 Godot 并锁定版本
- [ ] 首个垂直切片范围冻结
- [ ] 首个可玩 build
