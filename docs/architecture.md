# 技术架构

版本: v0.2（草案，随设计稿 V0.3 调整） | 维护: 制作人 bot | 更新: 2026-12-27
依据: `docs/GDD.md` v0.4（主人设计稿 V0.3 第 14 章「初步建议，尚未最终确定」）

> 技术方向本身仍待主人确认（见 `docs/decisions/ADR-002-tech-stack.md`）。Godot 尚未安装；具体接口契约待首个任务卡前写死。

## 1. 引擎与平台

- 引擎: Godot 4.x stable（版本待安装后锁定并写在此处与 ADR）
- 语言: GDScript（默认；如需 C# 走 ADR）
- 渲染: 2D / Compatibility（待定）
- 目标平台: Windows 桌面单机；分辨率基准 1280×720（待定）；界面语言简体中文
- 视角: 2D 斜俯视角（像素美术，见 GDD §1.3）

## 2. 架构原则（来自 GDD §14）

- 模块化、数据驱动：技能、装备、词缀、天赋、地图规则尽量独立配置（`data/*.json`）。
- 战斗逻辑、动画表现、UI 与存档分离。

## 3. 目录与文件所有权（同一时刻只有唯一写者）

| 路径 | 内容 | 唯一写者 |
|---|---|---|
| `docs/**` | 需求/设计/ADR/任务卡/CHANGELOG/CREDITS | 制作人 bot |
| `data/*.json` | 玩法数值与内容数据（数值唯一事实来源） | 对应任务 worker（单文件单写者） |
| `src/character/**` | 角色定义、属性、切换、升级 | 对应任务 worker |
| `src/combat/**` | 伤害/暴击/抗性计算、蓝量、闪避位移、投射物、命中判定 | 对应任务 worker |
| `src/skills/**` | 主动技能框架、技能 A/B、增强宝石与连接孔位 | 对应任务 worker |
| `src/talent/**` | 通用天赋与专精天赋 | 对应任务 worker |
| `src/equipment/**` | 装备、随机词缀、暗金效果 | 对应任务 worker |
| `src/dungeon/**` | 副本流程、波次、精英怪、Boss、怪物 AI、局内强化 | 对应任务 worker |
| `src/map_system/**` | 地图、地图等级/稀有度/词缀、掉落与合成 | 对应任务 worker |
| `src/town/**` | 主城分区域地图与各功能区域（篝火营地、装备工坊、技能商店、天赋区、共享仓库、商店、训练场、地图入口、公告板） | 对应任务 worker |
| `src/ui/**` | HUD、装备面板、天赋界面、掉落提示、菜单、结算 | 对应任务 worker |
| `src/save/**` | 存档（共享仓库、角色、地图、进度） | 对应任务 worker |
| `src/autoload/**`、`project.godot`、`src/main/**` | 热文件：全局单例、输入映射、主场景 | 仅集成任务/制作人指定 |
| `tools/**` | 校验/自动化脚本 | 对应任务 worker |
| `assets/**` | 美术与音频（须登记 CREDITS.md） | 对应任务 worker |
| `docs/evidence/T-NNN/**` | 任务验收证据 | 对应任务 worker |

## 4. 预期数据表（`data/`，方向确认后建表，文件名/字段以任务卡为准）

`characters.json`、`skills.json`、`support_gems.json`、`talents.json`、`affixes.json`、`equipment_bases.json`、`uniques.json`、`enemies.json`、`waves.json`、`bosses.json`、`maps.json`、`map_affixes.json`、`run_boons.json`、`loot_tables.json`、`formulas.json`（命名草案，待首个任务卡冻结）。

约定（见 `data/README.md`）：顶层 `schema_version`；`snake_case` 唯一 `id`；带单位字段后缀（`_sec` / `_px` / `_px_s`）；禁止代码硬编码数值。

## 5. 场景与节点约定

- 每个玩法对象一个独立 `.tscn`，脚本与场景同目录。
- 场景间通过 signal 或事件总线通信，不跨场景 `get_node` 深路径。
- 战斗逻辑不直接驱动动画节点：逻辑层发出事件 → 表现层播放。

## 6. 接口契约

（待首个垂直切片任务卡前写死；并行任务前必须先写死。）

## 7. 自动加载单例（Autoload）

| 名称 | 职责 | 允许谁改 |
|---|---|---|
| （待定：DataLoader、事件总线、存档、游戏状态） | | |

## 8. 协作分工（主人建议，GDD §14）

- Orca：AI Agent 交互与协作入口（制作人调度 worker、独立评审）。
- Codex：主要技术实现和代码审查。
- Antigravity：辅助视觉与界面探索。
- DeepSeek：辅助文档、数据和分析。

## 9. 验证命令

（Godot 安装并初始化项目后填写：无头冒烟、数据校验、测试、导出；改动命令必须同步更新 `AGENTS.md`。）

## 10. 性能与质量目标

- 1080p 稳定 60 FPS；无 Godot 报错/警告；启动 < 5 秒。
