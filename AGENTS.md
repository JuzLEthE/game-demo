# AGENTS.md — 项目工作约定（所有 bot / worker 必读）

版本: v0.2 | 维护: 制作人 bot | 更新: 2026-12-27

## 0. 先读什么（不要凭记忆或聊天转述）

按顺序读：
1. `docs/GDD.md`（当前版本）
2. `docs/glossary.md`
3. `docs/architecture.md`（含目录所有权与接口）
4. `docs/tasks/T-xxx-<slug>.md`（本次任务卡）
5. 相关 `data/*.json` 与 `docs/decisions/*.md`

聊天记录、上一个 agent 的总结都不是需求来源。发现文档与任务卡冲突时，
立即停下并向协调者（制作人 bot）报告（引用文件、版本、冲突点），不要猜。
文档里标「待定（主人拍板）」的事项不要自行决定。

## 项目一句话

《Fantasy Survivors》—— 2D 单机动作 RPG + 生存 Roguelite + 刷图 Build 构筑游戏，Windows 平台，引擎 Godot 4.x（待锁定版本）；
当前处于**设计记录已入档、待主人签字确认**阶段（见 `docs/GDD.md` v0.4、`docs/design/open-questions.md`），确认前不得开工实现。

## 环境与验证命令

- 开发机: Windows（DESKTOP-NIF0562），命令用 Git Bash（`D:\Git\bin\bash.exe`）
- Git: `D:\Git\cmd\git.exe`（2.56+）；GitHub CLI: `gh`（已登录 JuzLEthE）
- Godot: **待安装并锁定版本**（装好后在此写明可执行文件路径与版本）
- 启动游戏 / 无头冒烟 / 数据校验: 待 Godot 装好与项目初始化后补充实际命令
  （改动命令必须同步更新本文件）

## 铁律

- 只改任务卡「允许修改」的路径；禁止改 `docs/**`（docs 由制作人维护）、他人任务文件、未授权文件。
- 不新增任务卡之外的玩法、数值、资产或重构；有歧义先问。
- 平衡数值只写在 `data/*.json`；代码不得硬编码数值。
- 术语以 `docs/glossary.md` 为准；新术语先改术语表。
- 不直接找主人；产品决策由制作人通过 Orca Item 的 `needs-you` 提交主人拍板。
- 完成后提交任务卡要求的验收证据；不得自行宣布验收通过。
- 禁止 `git stash` / `git push --force` / 直接改 `main`；在自己的 worktree 分支工作，由制作人合并。
- 独立评审必须由未参与实现的另一个 agent（fresh worker）完成。
- 素材/依赖/字体/插件变更必须同步更新 `docs/CREDITS.md`；来源与许可证不明的资产不得提交。
