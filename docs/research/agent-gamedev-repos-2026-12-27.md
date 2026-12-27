# Agent 游戏开发相关仓库清单（主人提供）

版本: v0.1 | 记录: 制作人 bot | 日期: 2026-12-27

> 来源：主人 2026-12-27 在 chat 里给的仓库清单。星标 / 许可证 / 最近 push 由制作人用 `gh api repos/<owner>/<repo>` 当日核验，之后会变化。
> 与 `docs/research/ai-game-dev-resources.md` 的关系：备注标「已有」的条目在主报告第 2、4 节有更详细评价；标「新增」的为主报告未收录，后续评估从这里起步。
> 以下评估/用法建议是制作人的笔记，不是主人拍板的选型。引入任何工具、插件或生成素材前，仍按流程走 ADR / `docs/CREDITS.md`。

## 1. Godot + MCP / Agent 技能

| 仓库 | 语言 | ★（2026-12-27） | 许可证 | 最近 push | 主报告 | 一句话与备注 |
|---|---|---:|---|---|---|---|
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Python | 8,577 | MIT | 2026-12-27 | 新增 | Agent 技能：把一句需求变成 2D 游戏素材（角色、动作、地图），乃至浏览器里可玩的游戏；与美术方向 Q14/Q15 直接相关，输出素材的授权口径需先定 |
| [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) | JS | 7,383 | MIT | 2026-04-16 | 已有 | 最通用的 Godot MCP：启动编辑器、运行项目、抓调试输出；星最高但约 8 个月无 push |
| [hi-godot/godot-ai](https://github.com/hi-godot/godot-ai) | GDScript | 4,384 | MIT | 2026-12-27 | 已有 | 生产级 MCP + AI 工具，一键安装；要求 Godot 4.7+，最活跃 |
| [yurineko73/Godot-MCP-Native](https://github.com/yurineko73/Godot-MCP-Native) | GDScript | 920 | MIT | 2026-12-22 | 已有 | 纯 Godot 原生实现的 MCP 插件，零外部依赖、开箱即用，中文 README |
| [youichi-uda/godot-mcp-pro](https://github.com/youichi-uda/godot-mcp-pro) | GDScript | 662 | NOASSERTION（免费版 + 付费完整版） | 2026-12-24 | 已有 | 在 Godot 4 编辑器内建场景、写脚本、跑测试；免费版 63 个工具，付费版一次性买断；用前确认许可证 |
| [jame581/GodotPrompter](https://github.com/jame581/GodotPrompter) | JS | 1,093 | MIT | 2026-12-26 | 新增 | 面向 Godot 4.x 的 Agent 技能框架，为 Claude Code / Copilot / Cursor 等提供领域技能 |
| [thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills) | GDScript | 1,109 | LGPL-3.0 | 2026-10-16 | 新增 | 多引擎游戏 AI 的长期记忆/技能库；Godot 4.7+ 部分含 99 个技能、27 个品类蓝图 |
| [GamePhanesStudio/GamePhanes](https://github.com/GamePhanesStudio/GamePhanes) | Python | 347 | MIT | 2026-09-12 | 新增 | 开源的 Godot 游戏编程 Agent 环境与基准测试 |
| [edbeeching/godot_rl_agents](https://github.com/edbeeching/godot_rl_agents) | Python | 1,662 | MIT | 2026-07-10 | 新增 | 面向 NPC 强化学习的 Godot 包，偏研究方向，与当前垂直切片无关 |

## 2. 素材 / 美术生成

| 仓库 | 语言 | ★（2026-12-27） | 许可证 | 最近 push | 主报告 | 一句话与备注 |
|---|---|---:|---|---|---|---|
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | Python | 7,790 | MIT | 2026-12-26 | 新增 | 把 Blender 工作流封装成 Agent 技能：建模、UV、PBR、烘焙、绑定、动画；2D 项目暂不紧迫 |
| [jaisurya-dev-art/rigby2d](https://github.com/jaisurya-dev-art/rigby2d) | JS | 771 | Apache-2.0 | 2026-12-24 | 新增 | 开源 2D 骨骼动画编辑器：自动绑定、IK、物理、口型同步；可承接 sprite 生成后的动画制作 |

## 3. 综合游戏开发 Agent 与技能合集

| 仓库 | 语言 | ★（2026-12-27） | 许可证 | 最近 push | 主报告 | 一句话与备注 |
|---|---|---:|---|---|---|---|
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | Python | 18,535 | Apache-2.0 | 2026-12-20 | 已有 | 82 个游戏开发 Agent 技能，覆盖 Godot / Unity / Unreal / Bevy 等；热度高但非 Godot 专用，采用前小范围试跑 |
| [genex-games/genex-desktop](https://github.com/genex-games/genex-desktop) | TypeScript | 1,010 | MIT | 2026-12-27 | 新增 | AI 原生游戏开发桌面应用，支持在 Godot、Unity、Unreal 等引擎中配合任意模型开发 |
| [KsanaDock/Microverse](https://github.com/KsanaDock/Microverse) | GDScript | 2,532 | MIT | 2026-04-10 | 新增 | 基于 Godot 4 的多 Agent 社交模拟沙盒，是「用 Godot 做的 AI 角色游戏」，不是开发工具 |

## 对当前项目的用法建议（制作人笔记）

- **最可能用到的 3 个入口**：`hi-godot/godot-ai`（最活跃）、`Godot-MCP-Native`（零依赖、中文）、`GodotPrompter`（技能框架）。但 Godot 还没装、版本未锁，建议等主人拍板方向、Godot 版本锁定后，再开一个调研/试装 worker 比较并写 ADR；切片前不引入额外依赖。
- **美术/音频相关**：`agent-sprite-forge`、`blender-skills`、`rigby2d` 值得在美术方向（需求讨论提纲 Q14/Q15）确定后再评估。生成素材同样要登记来源与授权（`docs/CREDITS.md`），不要把「AI 生成」默认当作可商用。
- **Microverse** 只是题材参考（用 Godot 做「AI 角色」游戏），不是工具链，当前不用。
- **awesome-gamedev-agent-skills / Game-Dev-Agentic-Skills**：技能库可挑着看工作流，但不要整包当项目规范；我们的 docs/ 才是唯一事实来源。
