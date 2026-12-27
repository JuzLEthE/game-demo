# 技术架构

版本: v0.1（草案骨架） | 维护: 制作人 bot | 更新: 2026-12-27

## 1. 引擎与平台

- 引擎: Godot 4.x stable（版本待安装后锁定并写在此处与 ADR）
- 语言: GDScript（默认；如需 C# 走 ADR）
- 渲染: 2D / Compatibility（待定）
- 目标平台: Windows 桌面单机；分辨率 1280×720 基准（待定）

## 2. 目录与文件所有权（同一时刻只有唯一写者）

| 路径 | 内容 | 唯一写者 |
|---|---|---|
| `docs/**` | 需求/设计/ADR/任务卡/CHANGELOG/CREDITS | 制作人 bot |
| `data/*.json` | 玩法数值与内容数据（数值唯一事实来源） | 对应任务 worker（单文件单写者） |
| `src/player/**` | 玩家场景与移动 | 对应任务 worker |
| `src/enemy/**` | 敌人场景、生成与追击 | 对应任务 worker |
| `src/combat/**` | 自动攻击、投射物、伤害 | 对应任务 worker |
| `src/progression/**` | 经验、升级选择 | 对应任务 worker |
| `src/ui/**` | HUD、结算界面 | 对应任务 worker |
| `src/autoload/**`、`project.godot`、`src/main/**` | 热文件：全局单例、输入映射、主场景 | 仅集成任务/制作人指定 |
| `tools/**` | 校验/自动化脚本 | 对应任务 worker |
| `assets/**` | 美术与音频（须登记 CREDITS.md） | 对应任务 worker |

## 3. 场景与节点约定

- 每个玩法对象一个独立 `.tscn`，脚本与场景同目录
- 场景间通过 signal 或事件总线通信，不跨场景 `get_node` 深路径
- 所有平衡数值来自 `data/*.json`（经 DataLoader）

## 4. 接口契约

（待玩法方向与架构 ADR 确定后填写，并行任务前必须先写死。）

## 5. 自动加载单例（Autoload）

| 名称 | 职责 | 允许谁改 |
|---|---|---|
| （待定） | | |

## 6. 验证命令

（Godot 安装并初始化项目后填写：无头冒烟、数据校验、测试、导出。）

## 7. 性能与质量目标

- 1080p 稳定 60 FPS；无 Godot 报错/警告；启动 < 5 秒
