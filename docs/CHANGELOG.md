# CHANGELOG（需求与文档变更）

格式：`## [文档版本] - 日期 - CHG-NNN`
规则：任何范围、规则、AC、术语、数值的大改都必须记录；口头变更无效。

## [v0.5] - 2026-12-28 - CHG-002（存档：主人与 ChatGPT 的设计讨论记录）
- 新增 `docs/design/owner-chatgpt-discussion-2026-12-28.md`：主人与 ChatGPT 的 10 轮讨论记录（分享链接存档，标题「游戏设计规划」），即设计稿 V0.1 → V0.3 的形成过程；界面组件转写为纯文本、配图作 `[配图: ...]` 占位，文字未改写
- 仅作追溯存档，不改变任何已确认需求；对话中的建议（套餐分工、美术工具、开发路线等）不视为需求

## [v0.4] - 2026-12-27 - CHG-001（方向确认稿：主人设计稿 V0.3 入档）
- 新增 `docs/design/owner-gdd-v0.3-2026-12-27.md`：《Fantasy Survivors 游戏核心设计文档 V0.3》主人原稿逐字存档
- `docs/GDD.md` 升级 v0.4：全面改写为设计稿 V0.3 内容（动作 RPG + 生存 Roguelite + 刷图 Build；取消自动普攻与局内临时技能/装备；新增角色/主动技能/增强宝石/天赋/随机词缀装备/暗金/地图词缀/波次+精英怪+Boss/局内强化/地图合成/主城九大区域/三类资源/美术资产/第一版 12 项目标）
- `docs/glossary.md` 升级 v0.2：按新方向重建术语表（角色、主动技能、蓝量、增强宝石、连接孔位、天赋、词缀、暗金装备、地图、副本、波次、精英怪、Boss、主城、共享仓库、训练场、局内强化等）；「敌人」统一为「怪物」；闪避（位移 dodge）与闪避（防御属性 evasion）暂作区分待主人确认
- `docs/design/rules.md` 升级 v0.2：按新方向重建规则骨架，未定规则标「待主人拍板」
- `docs/architecture.md` 升级 v0.2：目录所有权按新模块（character/combat/skills/talent/equipment/dungeon/map_system/town/ui/save）调整，附预期数据表命名草案
- 新增 `docs/design/open-questions.md` v0.1：待主人拍板问题清单（OQ-01~05 影响拆任务 + 原稿第 15 章开放问题 + 制作人补充 5 题）
- 新增 `docs/decisions/ADR-001-game-direction-fantasy-survivors.md`（方向切换，待主人确认）与 `ADR-002-tech-stack.md`（技术栈与架构原则，待主人确认）
- `docs/requirements-interview.md` 标注已过期（被设计稿 V0.3 取代，仅存档）；`AGENTS.md`、`README.md`、`data/README.md` 同步新项目定位
- 待办：主人签字确认 GDD v0.4 / ADR-001 / ADR-002；拍板 OQ-02 首个可玩切片切法、OQ-03 音频方向、OQ-04 资产授权；安装并锁定 Godot；拆第一个垂直切片任务卡

## [v0.3] - 2026-12-27
- 新增 `docs/research/sfx-solutions-2026-12-27.md`（音效 SFX + BGM 解决方案调研，含工具/素材/AI/授权对比、Godot 4 实现要点、首切片短名单与 3 个管线选项），供主人讨论游戏构想与音频方向时参考
- 待办：主人回答 `docs/requirements-interview.md` 提纲 → 更新 `docs/GDD.md` v0.2 并请主人签字；安装并锁定 Godot；拆第一个垂直切片任务卡

## [v0.2] - 2026-12-27
- 新增 `docs/requirements-interview.md`（需求讨论提纲 v0.1，19 题，8 个分块）：供主人勾选 / 短答，答案用于填写 GDD v0.2
- 待办：主人回答提纲 → 更新 `docs/GDD.md` v0.2 并请主人签字；安装并锁定 Godot；拆第一个垂直切片任务卡

## [v0.1] - 2026-12-27
- 初版：项目脚手架（README、AGENTS.md、GDD 骨架、术语表草案、架构骨架、ADR/任务卡/DoD/变更单模板、CREDITS、调研报告副本）
- 待办：主人确定游戏方向后填写 GDD v0.2 并冻结首个垂直切片
