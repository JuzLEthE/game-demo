# game-demo

类幸存者（Survivors-like）单机游戏，目标平台 Windows，引擎计划使用 Godot 4.x。

当前阶段：**需求探索 / 项目准备**（游戏玩法、美术、音效方向尚未确定，等待主人给出想法与拍板）。

## 文档入口（所有 bot / worker 必读）

| 文件 | 内容 |
|---|---|
| `AGENTS.md` | 项目工作约定（先读什么、验证命令、铁律） |
| `docs/GDD.md` | 游戏设计一页纸（当前为草案骨架，待主人填写/确认） |
| `docs/glossary.md` | 术语表（一个概念一个名字一个 ID） |
| `docs/architecture.md` | 技术架构与文件所有权（待定） |
| `docs/design/` | 规则与公式（数值以 `data/*.json` 为准） |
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

- [ ] 主人确定游戏方向（GDD v0.1）
- [ ] 安装 Godot 并锁定版本
- [ ] 首个垂直切片范围冻结
- [ ] 首个可玩 build
