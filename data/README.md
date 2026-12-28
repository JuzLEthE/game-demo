# data/ — 数据驱动的数值与内容

规则（见 docs/architecture.md 与 docs/research/bot-team-design.md）：

- 平衡数值只写在 `data/*.json`；代码不得硬编码数值。
- 每个文件顶层有 `schema_version`，每条数据有唯一 `snake_case` `id`。
- 带单位的字段后缀写清单位（`_sec` / `_px` / `_px_s`）。
- 代码只通过统一 DataLoader 读取；`tools/` 下提供数据校验脚本（Godot 安装后添加）。

当前为空：等待主人签字确认 `docs/GDD.md` v0.4 后由制作人建首批数值表
（草案命名见 `docs/architecture.md` §4：characters / skills / support_gems / talents / affixes / equipment_bases / uniques / enemies / waves / bosses / maps / map_affixes / run_boons / loot_tables / formulas）。
