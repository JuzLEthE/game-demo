# 用 Orca 组「少而稳」的 bot 团队做 Godot 类幸存者单机游戏

> 目标：**bot 少一点、需求偏差少一点、主人（唯一老板）对话负担低**。  
> 适用环境：Windows + PowerShell 5.1、Orca 1.4.324、Godot 4.x（尚未安装）、当前只有一个 bot「ORCA帮助」和一个空文件夹工作区 `Home`。  
> 本文所有模板均可直接复制到仓库使用；命令示例以本机 Orca CLI 为准，若参数有变化，以 `orca <command> --help` 为准。

---

## 0. 结论摘要（TL;DR）

1. **默认只要 1 个常驻 bot**：一个「游戏制作人」bot，负责需求、文档、拆分、开 worker、集成、验收；实现/调研/评审全部用**按需临时 worker**。不默认设常驻策划 bot 或 QA bot。
2. **独立评审不是靠多开 bot，而是靠 fresh worker**：实现 worker 和评审 worker 必须是两个不同上下文；评审 worker 只读、不改代码、按任务卡逐条验收。
3. **单一事实来源是仓库文件**：`AGENTS.md` + `docs/GDD.md`（一页纸）+ `docs/glossary.md` + `data/*.json` + `docs/architecture.md` + `docs/decisions/` + `docs/tasks/`。数值只在 `data/*.json` 出现一次；聊天记录、上一个 agent 的转述都不算需求。
4. **先写验收标准，再写代码**：每个任务卡 ≤1 页，带可复现的验收标准（AC）和必须提交的证据；AC 变更必须升版本、记 CHANGELOG，不能为了迁就实现偷偷改。
5. **一周交付一个可玩垂直切片**：周一定范围、周二冻结 AC、周三/周四实现并合并出可玩闭环、周五独立评审 + 主人试玩拍板。每天结束主分支上都有一个可玩 build。
6. **当前起步动作**：新建 1 个专用 bot（不要复用「ORCA帮助」），新建并 `git init` 游戏仓库（当前 `Home` 是普通文件夹工作区，不是 Git 仓库，不能直接给并发 worker 开独立 worktree），Day 0 先装 Godot 并跑通无头冒烟。

推荐团队规模一句话：**1 个常驻 bot 足够；当项目进入长期迭代、或协调 bot 自己写又自己验导致验收不独立时，再加第 2 个常驻「QA/验收」bot。3 个常驻 bot 只适合多周以上项目。**

---

## 1. 团队规模与角色

### 1.1 三个候选方案对比

| 方案 | 常驻 bot | 临时 worker | 优点 | 风险 | 给主人的对话负担 | 适用阶段 |
|---|---|---|---|---|---|---|
| **A（推荐默认）** | 1 个：协调/制作人（兼策划、文档 owner） | 按需：实现、调研、独立评审、资产 | bot 最少、只有 1 个对话入口、文档只由 1 人维护、需求漂移路径最短、成本最低 | 制作人上下文会变长；制作人工作量大；若制作人自己实现又自己验收则不独立 | **最低**：只和制作人聊，决策走 Item `needs-you` | 第 1 周垂直切片、单人原型、预算/精力有限 |
| **B** | 3 个：协调 + 策划/设计 + QA/验收 | 实现 worker（可能还有调研 worker） | 职责分离最清楚；设计、QA 各自有连续性；主人可分别找设计和 QA | 3 个 bot 就有 3 条沟通链，文档容易多份口径；设计和 QA 易与实现脱节或空转；主人可能被多个 bot 同时问 | **最高**：要分辨该找谁、要协调 3 个 bot 的上下文 | 多周/多人团队、需求复杂、有明确发布流程 |
| **C** | 2 个：协调/制作人（兼策划） + 独立 QA/验收 | 按需：实现、调研、资产 | 保留独立验收门；制作人减负；只有 2 个对话对象 | 多一个常驻 bot 要维护；QA 在实现阶段可能闲置；要求 QA 只按文档验收、不从聊天猜需求 | **中低**：默认只找制作人；验收阶段可找 QA 或由 QA 在 Item 汇报 | 垂直切片跑通后、准备长期迭代/发布、主人不常试玩 |

**明确推荐：先选 A（1 个常驻制作人 bot + 按需 worker）。**

理由：

- 用户的核心约束是「bot 少一点、需求偏差少一点、主人对话负担低」。方案 A 只有 1 份 bot 记忆、1 份文档 owner、1 个主人对话入口，天然减少「A 听说的和 B 听说的不一样」。
- 多 agent 协作的典型失败来自上下文不共享、各 agent 各自做了隐含决定后难以合并。Cognition 的文章把「Share context」「Actions carry implicit decisions」列为核心原则，并指出紧密耦合的任务上多 agent 很脆弱（见文末来源）。类幸存者垂直切片里，角色、敌人、数值、UI 耦合很紧，默认多开常驻 bot 收益小于风险。
- 独立验收可以用**临时评审 worker** 实现：它没有参与实现、只读任务卡与文档、逐条跑 AC；不需要为此养一个常驻 bot。
- 如果制作人自己也在写代码，则要求实现由 worker 完成、制作人只做集成与验收组织；或者升级到 C。

**升级触发条件（满足任一即从 A 升到 C）：**

- 垂直切片已交付，项目要继续做多周/多关卡，单个制作人 bot 的上下文与记忆明显不够；
- 主人没有时间做最终试玩，需要独立的常驻 QA 角色持续跑验收；
- 制作人 bot 同时承担大量实现，导致「自己写自己验」；
- 需要连续的资产授权、性能、可玩性回归检查。

**不推荐默认选 B**：设计/策划职责完全可以由制作人通过 `docs/GDD.md` + `docs/design/` + 任务卡承担；单独开策划 bot 会增加一层「设计文档 → 转述给协调 → 转述给 worker」的失真链。QA 的职责在切片阶段由 fresh reviewer worker 承担即可。

### 1.2 常驻 bot 与临时 worker 各自做什么

| | 常驻 bot（制作人） | 临时 worker |
|---|---|---|
| 生命周期 | 长期，随项目存在，有自己的 Home Chat 和记忆 | 一次任务一个，任务结束即关闭 |
| 对主人 | **唯一默认入口**；汇总进展、提决策、交可玩 build | 不直接找主人（除非任务明确允许），问题先问协调者 |
| 需求与文档 | 唯一文档写者：GDD、术语表、架构、ADR、任务卡、CHANGELOG、CREDITS | **不修改需求文档**；只提交「文档变更建议」 |
| 计划 | 把里程碑拆成任务卡、建 Orca Items、排依赖、决定何时开 worker | 按任务卡执行，不自行扩大范围 |
| 实现 | 原则上不写大量代码；只做小修、合并、冲突处理 | 写代码/场景/数据/测试/资产，在独立 worktree 工作 |
| 验收 | 检查证据、组织独立评审、合并、在 Item 记录结论、请主人最终试玩 | 自测并提交证据；不能给自己的任务下最终验收结论 |
| 沟通 | 用 Orca Items 管理状态；用 handoff/question 与另一常驻 bot（若有）协作 | 用 `ask` 向协调者问阻塞；完成后 `worker_done` 报告 |

**反模式（明确禁止）：**

- 让 worker 直接改 `docs/GDD.md` 或任务卡范围；
- 让两个 worker 互相发消息「对齐需求」——需求只从文档对齐；
- 为了一个任务新建一个常驻 bot；
- 主人在多个 bot 的聊天里分别补充需求，且没有落进文档；
- worker 发现歧义时「猜一个做做看」。

### 1.3 主人（唯一老板）的对话负担设计

- **单一默认入口**：主人只和「制作人 bot」的 Home Chat 对话；如果以后有第 2 个常驻 QA bot，也约定由主人只在验收阶段找它，或所有结论由它写进 Item，默认不主动私聊主人。
- **决策走 Item `needs-you`**：每个需要主人的决定都带背景、问题、选项和推荐项；主人点一下选项即可。不在聊天里散落问题。
- **状态走 Item**：主人不需要读 bot 之间的聊天，打开 Item 就能看到进度、证据、卡点。
- **固定节奏**：每周最多 1 次最终验收会 + 周中 5 分钟试玩；平时不汇报过程，只在阻塞/需要拍板时唤醒主人。
- **主人只做三类事**：拍板（范围/玩法/授权/预算）、试玩、验收/拒绝。其余由 bot 执行。

### 1.4 当前环境实测与起步建议

本次实际检查结果：

- `orca --version` → `1.4.324`；
- `orca bot list` → 只有 `ORCA帮助`（pi），用途是「解决 orca 使用上的问题」；
- `orca repo list --json` → 只有 `Home`，`kind: "folder"`（普通文件夹工作区，不是 Git 仓库）；
- `orca agent installed --json` → 可用 agent：`pi`（默认）、`copilot`；
- 尚未安装 Godot（按任务环境说明）。

因此建议：

1. **不要复用「ORCA帮助」**做游戏制作人：它的定位是解答 Orca 用法，混入游戏项目会让记忆和职责串线。建议用 `orca bot create --offer` 新建 1 个「游戏制作人」bot，主人点确认卡后创建。
2. **把游戏做成独立 Git 仓库**（例如 `C:\Users\Juz\orca\projects\survivors`），初始提交文档骨架后再在 Orca 中作为 repo 使用。原因：只有 Git 仓库才能用 `--worktree new-child` 为并发 worker 开独立工作树；`Home` 这种 folder 工作区里 worker 只能共享 `current` 目录，多人同改会冲突。
3. **Day 0 先装 Godot 4.x stable** 并验证命令行/无头模式可启动，把实际路径和命令写进 `AGENTS.md`。
4. 这份调研报告可以留在 `Home/docs/research/` 作为参考资料；**游戏仓库里的 `docs/` 才是游戏需求的单一事实来源**。如果把游戏仓库就建在 `Home` 下，建议在 `docs/` 放 `.gdignore`，避免 Godot 导入文档目录。

---

## 2. 需求与文档结构（单一事实来源）

### 2.1 核心原则

1. **仓库即事实**：需求、规则、数值、架构、任务、验收标准都在 Git 仓库的文件里。聊天、bot 记忆、上一个 worker 的总结都不是需求来源。
2. **短文档优先**：`GDD.md` 控制在一页纸；`AGENTS.md` 不超过约 100 行；ADR 和任务卡各一页。上下文越长，模型对中间信息的利用越不稳定（见 Chroma「Context Rot」与「Lost in the Middle」），且上下文是有限预算（Anthropic 上下文工程）——短而高信号的文档本身就是在减少需求偏差。
3. **同一事实只写一处**：
   - 产品范围/体验目标 → `docs/GDD.md`；
   - 规则说明 → `docs/design/rules.md`；
   - 数值 → `data/*.json`（文档只引用字段/路径，不复述数字）；
   - 术语 → `docs/glossary.md`；
   - 技术结构与接口 → `docs/architecture.md`；
   - 重要决策及取舍 → `docs/decisions/NNN-*.md`；
   - 任务与验收 → `docs/tasks/T-NNN-*.md`；
   - 变更历史 → `docs/CHANGELOG.md`；
   - 资产来源与授权 → `docs/CREDITS.md`。
4. **先改文档再改代码**：任何需求变化先更新文档/任务卡并升版本，再实现。口头变更不算数。
5. **每个文件有元信息**：`版本 / 维护者 / 更新日期 / 状态` 放在文件顶部；修改必须升版本并记 CHANGELOG。

### 2.2 文件清单、维护者与拍板权限

| 文件/目录 | 写什么 | 维护者（唯一写者） | 谁可以提议修改 | 必须主人拍板？ |
|---|---|---|---|---|
| `AGENTS.md` | 项目导航、必读顺序、环境命令、铁律 | 制作人 bot | worker 通过报告建议 | 否 |
| `docs/GDD.md` | 一页纸产品设计：核心循环、操作、范围、不做项、成功标准 | 制作人 bot | 主人、worker 建议 | **是**（范围/玩法/体验目标/授权策略） |
| `docs/glossary.md` | 中英术语、代码 ID、UI 文案、禁用别称 | 制作人 bot | 所有 agent 建议 | 否（有争议时制作人定，重大改名走 CHG） |
| `docs/design/rules.md` | 系统规则：伤害、索敌、升级、生成、胜负条件（不含具体数值） | 制作人 bot | worker 建议 | 涉及玩法规则变更需主人批准 |
| `data/*.json` | 所有数值表：武器、敌人、波次、升级等 | 对应任务 worker（单文件单写者）；合并后归仓库 | 制作人/worker | 数值大改/影响体验目标时由主人确认 |
| `docs/architecture.md` | Godot 版本、目录、场景/节点约定、接口、文件所有权、验证命令 | 制作人 bot | worker 提议（写 ADR 草案） | 重大架构/引擎/平台决策建议主人确认 |
| `docs/decisions/NNN-*.md` | ADR：背景、决策、备选、后果、主人确认 | 制作人 bot | worker 可提交草案文本 | 标记「需要主人拍板」的 ADR 必须确认 |
| `docs/tasks/T-NNN-*.md` | 任务卡：目标、范围、明确不做、文件白/黑名单、AC、证据要求 | 制作人 bot | 主人、worker 提交建议 | **AC 与范围变更必须主人批准**（若涉及产品取舍） |
| `docs/templates/*` | task spec、DoD、变更请求等模板 | 制作人 bot | — | 否 |
| `docs/CHANGELOG.md` | 版本号、需求变更记录（CHG 编号） | 制作人 bot | 所有 agent 提供输入 | 否（记录主人的决定） |
| `docs/CREDITS.md` | 每个美术/音频/字体/代码资产的来源、作者、许可证、用途 | 制作人 bot（资产 worker 提供表） | 资产 worker | **是**（商用/授权红线） |
| `docs/evidence/T-NNN/` | 验收证据：日志、截图、测试输出 | 对应 worker 写入本任务目录 | — | 否 |

规则：**worker 一律不改 `docs/**`**。worker 在报告里写「文档变更建议」，由制作人统一落文档。这样文档只有一个写者，不会出现多个 worker 各自改一版需求。

### 2.3 推荐目录结构

```text
<game-repo>/
  AGENTS.md
  project.godot
  data/
    weapons.json
    enemies.json
    waves.json
    upgrades.json
  docs/
    .gdignore              # 让 Godot 忽略 docs 目录（可选）
    GDD.md
    glossary.md
    architecture.md
    design/
      rules.md
    decisions/
      000-template.md
      001-godot-version-and-data-driven.md
    tasks/
      T-000-env-smoke.md
      T-001-player-move.md
    templates/
      task-card.md
      worker-task-spec.md
      dod.md
      change-request.md
    evidence/
      T-000/
    CHANGELOG.md
    CREDITS.md
    research/
  src/
    main/                  # 主场景、游戏流程
    player/                # 场景与脚本就近放置
    enemy/
    combat/
    progression/
    ui/
  assets/
    sprites/
    audio/
  tools/                   # 数据校验、无头冒烟等命令行脚本
```

Godot 官方项目组织建议（见文末来源）包括：文件夹/文件名用 `snake_case`（C# 脚本除外）、节点名用 `PascalCase`、资产尽量靠近使用它们的场景放置、可用 `.gdignore` 让 Godot 忽略文档等目录。上面的结构遵循这些建议并加上所有权边界。

### 2.4 可直接复制的模板

#### 模板 A：`AGENTS.md`

```markdown
# AGENTS.md — 项目工作约定（所有 bot / worker 必读）

版本: v0.1 | 维护: 制作人 bot | 更新: 2026-XX-XX

## 0. 先读什么（不要凭记忆或聊天转述）
按顺序读：
1. docs/GDD.md（当前版本）
2. docs/glossary.md
3. docs/architecture.md（含目录所有权与接口）
4. docs/tasks/T-xxx-<slug>.md（本次任务卡）
5. 相关 data/*.json 与 docs/decisions/*.md

聊天记录、上一个 agent 的总结都不是需求来源。发现文档与任务卡冲突时，
立即停下并向协调者报告（引用文件、版本、冲突点），不要猜。

## 项目一句话
<一句话说明这是什么游戏、当前里程碑是什么>

## 环境与验证命令（Windows PowerShell 5.1）
- Godot 版本: 4.x stable
- Godot 可执行文件: C:\Tools\Godot\Godot_v4.x-stable_win64.exe
- 启动游戏: & 'C:\Tools\Godot\Godot_v4.x-stable_win64.exe' --path .
- 无头冒烟: & 'C:\Tools\Godot\Godot_v4.x-stable_win64.exe' --headless --path . --quit-after 60
- 数据校验: <实际命令，例如 & 'C:\Tools\Godot\...' --headless --path . --script res://tools/validate_data.gd>
（改动命令必须同步更新本文件）

## 铁律
- 只改任务卡「允许修改」的路径；禁止改 docs/**、他人任务文件、未授权文件。
- 不新增任务卡之外的玩法、数值、资产或重构；有歧义先问。
- 平衡数值只写在 data/*.json；代码不得硬编码数值。
- 术语以 docs/glossary.md 为准；新术语先改术语表。
- 不直接联系主人；产品决策由制作人通过 Orca Item needs-you 提交主人。
- 完成后提交任务卡要求的验收证据；不得自行宣布验收通过。
- 禁止 git stash / git push --force / 直接改共享分支；使用自己的 worktree 分支。
- 独立评审必须由未参与实现的另一个 agent 完成。
```

> 说明：AGENTS.md 是开放约定，多个编码 agent 会自动读取；它强调「离被编辑文件最近的 AGENTS.md 优先，用户明确指令优先」（见 agents.md）。因此这里只放短规则与入口，不复制需求正文。

#### 模板 B：`docs/GDD.md`（一页纸）

```markdown
# GDD（一页纸）— 《项目代号》

版本: v0.1 | 状态: 草案 / 已冻结 | 维护: 制作人 bot | 主人签字: 待签字 | 更新: 2026-XX-XX

## 1. 一句话
<例：在 5 分钟一局的单机竞技场里，玩家操控一名幸存者自动攻击成波敌人，靠升级构筑活到最后。>

## 2. 核心循环（≤30 秒一圈）
移动躲避 → 自动攻击击杀 → 拾取经验 → 升级三选一 → 变更强 → 面对下一波 → 存活胜利 / 死亡失败 → 重开

## 3. 操作与视角
- 输入: <WASD/方向键移动；自动索敌；Esc 暂停>
- 视角: <2D 俯视角，固定镜头>
- 单局时长: <3–5 分钟>

## 4. 本次垂直切片范围（In Scope，冻结）
- <1 名玩家角色；3 种敌人；2 种武器；6 个升级项（全部数据驱动）>
- <1 张竞技场；5 分钟计时；胜负结算与重开；基础 HUD>
- <占位美术 + 2 个音效；平台 Windows 单机；语言简体中文>

## 5. 明确不做（Out of Scope，本切片）
<联机、存档、多角色、剧情、商店、成就、手柄、移动端、多阶段 Boss、多语言……>

## 6. 体验目标与成功标准（主人可验收）
- <新玩家无需说明，30 秒内能移动、攻击并理解升级>
- <3 分钟内能感到变强；完整一局能胜利或失败并重开>
- <本机 1080p 稳定 60 FPS；无报错退出>

## 7. 主人已拍板事项
- [ ] GDD v0.1 方向与范围（日期：____）
- [ ] 资产授权策略：仅自制 / CC0 / 明确可商用（详见 docs/CREDITS.md）（日期：____）
```

#### 模板 C：`docs/glossary.md`

```markdown
# 术语表

版本: v0.1 | 维护: 制作人 bot | 更新: 2026-XX-XX

规则：一个概念只有一个中文名、一个英文名、一个代码/数据 ID、一个 UI 文案。
新增或改名必须先改本表，再同步 data/*.json 与代码。禁止同义词混用。

| 中文名 | 英文名 | 代码/数据 ID | UI 文案 | 定义（一句话） | 禁止叫法 |
|---|---|---|---|---|---|
| 幸存者 | Survivor | `player` | 玩家 | 玩家操控的角色 | 英雄、主角、角色 |
| 敌人 | Enemy | `enemy` | 敌人 | 会被击杀的敌对单位 | 怪物、怪、NPC |
| 武器 | Weapon | `weapon` | 武器 | 自动攻击的装备 | 技能、枪 |
| 升级 | Upgrade | `upgrade` | 升级 | 升级时三选一的强化项 | 天赋、道具 |
| 经验 | XP | `xp` | 经验 | 击杀后掉落、用于升级的资源 | 金币、经验值 |
| 波次 | Wave | `wave` | 波次 | 按时间刷出的一组敌人 | 关卡、回合 |
| 投射物 | Projectile | `projectile` | 弹幕 | 武器发出的飞行物 | 子弹、子弹头 |
```

#### 模板 D：数值表 `data/weapons.json` / `data/enemies.json`

```json
{
  "schema_version": 1,
  "items": [
    {
      "id": "weapon_basic_bolt",
      "display_name": "基础飞弹",
      "damage": 10,
      "cooldown_sec": 0.8,
      "range_px": 260,
      "projectile_speed_px_s": 420,
      "max_targets": 1
    }
  ]
}
```

```json
{
  "schema_version": 1,
  "items": [
    {
      "id": "enemy_crawler",
      "display_name": "爬行体",
      "hp": 20,
      "move_speed_px_s": 90,
      "contact_damage": 5,
      "xp_drop": 1,
      "radius_px": 12
    }
  ]
}
```

`data/*.json` 约定：

- 每个文件顶层有 `schema_version`，每条数据有唯一的 `snake_case` `id`；
- 带单位的字段后缀写清单位（`_sec` / `_px` / `_px_s`）；
- 代码只通过统一 `DataLoader` 读取，不允许在脚本里写死平衡数值；
- `tools/validate_data.gd` 校验：JSON 可解析、必填字段存在、`id` 唯一、数值为正、引用的 `upgrade_id` 等存在；
- `docs/GDD.md` 与 `docs/design/rules.md` 不复述具体数字，只写「数值以 `data/weapons.json` 为准」。

#### 模板 E：`docs/architecture.md`

```markdown
# 技术架构

版本: v0.1 | 维护: 制作人 bot | 更新: 2026-XX-XX

## 1. 引擎与平台
- 引擎: Godot 4.x stable，GDScript
- 渲染: 2D / Compatibility（按需调整并记 ADR）
- 目标平台: Windows 桌面单机；分辨率 1280×720 基准

## 2. 目录与文件所有权（同一时刻只有唯一写者）
| 路径 | 内容 | 唯一写者 |
|---|---|---|
| docs/** | 需求/设计/ADR/任务卡/CHANGELOG/CREDITS | 制作人 bot |
| data/weapons.json | 武器数值 | 对应任务 worker（单文件单写者） |
| data/enemies.json | 敌人数值 | 对应任务 worker（单文件单写者） |
| data/upgrades.json | 升级项数值 | 对应任务 worker（单文件单写者） |
| src/player/** | 玩家场景与移动 | T-001 worker |
| src/enemy/** | 敌人场景、生成与追击 | T-002 worker |
| src/combat/** | 自动攻击、投射物、伤害 | T-003 worker |
| src/progression/** | 经验、升级三选一 | T-004 worker |
| src/ui/** | HUD、结算界面 | T-005 worker |
| src/autoload/**、project.godot、src/main/** | 热文件：全局单例、输入映射、主场景 | 仅集成任务/制作人指定 |

## 3. 场景与节点约定
- 每个玩法对象一个独立 `.tscn`，脚本与场景同目录
- 场景间通过 signal 或事件总线通信，不跨场景 get_node 深路径
- 所有平衡数值来自 data/*.json（经 DataLoader）

## 4. 接口契约（并行任务前先写死，worker 不得自行改）
- 玩家节点加入组 `player`，暴露 `take_damage(amount: int)`、`global_position`
- 敌人节点加入组 `enemies`，暴露 `take_damage(amount: int)`、信号 `died(enemy)`
- 数据字段: 见 data/*.json 与 docs/design/rules.md

## 5. 自动加载单例（Autoload）
| 名称 | 职责 | 允许谁改 |
|---|---|---|
| DataLoader | 读取并校验 data/*.json | 集成任务 |
| GameState | 局内计时、经验、等级、胜负状态 | 集成任务 |
| Events | 全局信号（敌人死亡、升级、游戏结束） | 集成任务 |

## 6. 验证命令
- 无头冒烟: <命令>
- 数据校验: <命令>
- 玩法验收: 见对应任务卡手动步骤

## 7. 性能与质量目标
- 1080p 稳定 60 FPS；无 Godot 报错/警告；启动 < 5 秒
```

#### 模板 F：`docs/design/rules.md`

```markdown
# 规则设计

版本: v0.1 | 维护: 制作人 bot | 更新: 2026-XX-XX
说明：本文只写规则与公式，具体数值以 data/*.json 为准。

## 伤害与索敌
- 武器每隔 `cooldown_sec` 秒向 `range_px` 内最近的敌人发射投射物，造成 `damage` 伤害
- 敌人接触玩家造成 `contact_damage`；玩家生命与无敌帧规则：<写明>

## 经验与升级
- 敌人死亡掉落 `xp_drop` 点经验；经验达到阈值触发升级三选一
- 升级选项从 data/upgrades.json 读取，禁止出现已满级的选项

## 波次与胜负
- 按 data/waves.json 在指定时间刷出敌人
- 存活到计时结束 → 胜利；玩家生命归零 → 失败；均可重开
```

#### 模板 G：ADR `docs/decisions/000-template.md`

```markdown
# ADR-NNN: <决策标题>

- 状态: 提议 / 已接受 / 已废弃 / 被 ADR-NNN 取代
- 日期: 2026-XX-XX
- 记录者: 制作人 bot
- 需要主人拍板: 是 / 否
- 关联: docs/GDD.md vX.Y / docs/tasks/T-NNN

## 背景
<要解决什么问题？约束是什么？>

## 决策
我们决定：<一句话结论 + 关键细节>。

## 备选方案与不选原因
1. <方案 A>：不选，因为……
2. <方案 B>：不选，因为……

## 后果
- 正面：
- 代价/风险：
- 后续约束：

## 主人确认
- [ ] 已确认（日期：____，确认人：主人）
```

规则：ADR 接受后**不改正文**；要改变决定就写新 ADR 并在状态栏写「被 ADR-NNN 取代」。

#### 模板 H：任务卡 `docs/tasks/T-NNN-<slug>.md`

```markdown
# T-002 玩家自动攻击

- 版本: v1 | 状态: 待做 / 进行中 / 待评审 / 验收中 / 完成
- 负责人: 由制作人 bot 指派的实现 worker
- 关联 Orca Item: <n> | 依赖: T-001 | 必读: docs/GDD.md v1.0、glossary v1.0、
  architecture v1.0、data/weapons.json、docs/decisions/001-*.md
- 允许修改: src/combat/**、data/weapons.json、docs/evidence/T-002/**
- 禁止修改: docs/**（本卡由制作人改）、project.godot、src/autoload/**、
  src/player/**、其他任务相关文件

## 目标
玩家角色每隔 cooldown_sec 秒自动向范围内最近敌人发射投射物并造成伤害。

## 范围内
- 从 data/weapons.json 读取「基础飞弹」参数，不硬编码数值
- 索敌 range_px 内最近的敌人（按 glossary 用词），超出范围不攻击
- 投射物命中敌人调用 take_damage；敌人 hp 归零时触发死亡信号并移除

## 明确不做
- 不做升级系统、暴击、多武器切换、复杂特效、音效（另开任务）
- 不重构玩家移动与敌人追击代码

## 验收标准（逐条给证据）
- [ ] AC1 没有敌人时，玩家不发射投射物
- [ ] AC2 最近敌人在 range_px 内时，每 cooldown_sec 秒发射 1 发，伤害等于 data 中的 damage；
      把 data 中 damage 从 10 改为 20 后无需改代码即生效
- [ ] AC3 敌人 hp 降到 0 时从场景移除并发出 died 信号
- [ ] AC4 无 Godot 报错/警告；无头冒烟与数据校验通过

## 验收证据（必须提交）
- `git diff --stat` 与变更摘要
- 无头冒烟、数据校验、相关测试的命令与完整输出（存 docs/evidence/T-002/）
- 手动验证步骤（30 秒内如何看到效果）
- 可见变化附截图/录屏
- 文档变更建议（没有就写「无」）

## 交付方式
- 在独立 worktree 分支 `T-002-auto-attack` 工作，提交 commit 后报告
- 不自行合并 main、不自行宣布验收通过
```

#### 模板 I：`docs/CREDITS.md`

```markdown
# 资产来源与授权记录

版本: v0.1 | 维护: 制作人 bot | 更新: 2026-XX-XX

规则：只允许「自制」「CC0」「已购买/明确可商用且已记录授权」的资产。
没有登记来源与许可证的资产不得进入 main。AI 生成资产需注明工具与使用条款。

| 资产文件 | 用途 | 作者/来源 | 来源链接 | 许可证 | 可商用 | 署名要求 | 登记日期 |
|---|---|---|---|---|---|---|---|
| assets/sprites/player.svg | 玩家占位图 | 自制 | - | CC0 | 是 | 否 | 2026-XX-XX |
| assets/audio/hit.wav | 命中音效 | <作者> | <URL> | CC0 1.0 | 是 | 否 | 2026-XX-XX |

## 待确认/禁止使用
- <来源不明或授权不清的资产列在这里，禁止引用>
```

#### 模板 J：`docs/CHANGELOG.md`

```markdown
# CHANGELOG（需求与文档变更）

格式：`## [文档版本] - 日期 - CHG-NNN`
规则：任何范围、规则、AC、术语、数值的大改都必须记录；口头变更无效。

## [v0.2] - 2026-XX-XX - CHG-001
- 变更：<一句话>
- 影响文件：docs/GDD.md v0.1→v0.2、docs/tasks/T-002 v1→v2
- 影响任务/worker：<T-002 已通知/停止重派>
- 主人批准：<日期 / Item n>

## [v0.1] - 2026-XX-XX
- 初版：GDD、术语表、架构、首批任务卡
```

### 2.5 哪些必须主人拍板

**必须主人拍板（制作人用 Item `needs-you` 提问）：**

- GDD 的方向、核心循环、操作、单局时长、切片范围与明确不做项；
- 任何在实现开始后对验收标准/功能的增删改（范围蔓延或砍功能）；
- 美术风格、音频方向，以及任何资产的商用/授权策略、付费工具与预算；
- 引擎大版本、目标平台、是否联机/存档等重大架构与长期承诺；
- 最终垂直切片是否验收通过、是否发布/合并到发布分支；
- 风险接受：如「已知 bug 仍发布」「用占位资产交付」。

**制作人可自行决定（记录在文档/ADR/Item 评论即可）：**

- 文档措辞、任务拆分粒度、worker 数量与分工；
- 在已冻结架构内的实现细节（场景结构、函数命名、节点组织）；
- 具体数值的微调（不改变 GDD 体验目标时；大改仍需主人确认）；
- 代码评审意见的采纳、bug 修复排期（不影响范围时）；
- 合并顺序与冲突解决（按所有权规则）。

**拍板方式：** 主人在 Orca Item 的 `needs-you` 卡片上点选项或直接回复；制作人收到回答后**先写入文档并升版本**，再通知 worker，之后再执行。主人在聊天里说的需求也一样：先落文档，再开工。

---

## 3. 交接与验收协议

### 3.1 给 worker / bot 的任务说明（task spec）模板

每次 `worker-start --spec-file` 或给另一个 bot 发 handoff，都使用同一套契约。建议把模板放在 `docs/templates/worker-task-spec.md`，每个任务填好后存 `docs/tasks/specs/T-NNN.spec.md`，用 `--spec-file` 传入，避免 PowerShell 引号地狱。

```markdown
# Worker Task Spec — T-002 玩家自动攻击

你的任务 ID: T-002 | 任务卡: docs/tasks/T-002-auto-attack.md (v1)
Orca Item: <n> | 你是: 实现 worker（一次性、独立上下文）

## 1. 目标（一句话、可验证）
<玩家角色自动向范围内最近敌人发射投射物并造成伤害，数值来自 data/weapons.json。>

## 2. 先读这些文件（按序；只信文档，不信聊天转述）
1. docs/GDD.md（当前版本 v1.0）
2. docs/glossary.md（v1.0）
3. docs/architecture.md（v1.0，特别注意接口契约与文件所有权）
4. docs/tasks/T-002-auto-attack.md（v1）
5. data/weapons.json、docs/decisions/001-*.md
读完先确认：任务卡版本与当前文件一致；有冲突立即停下提问。

## 3. 范围内（必须做）
- <从 data 读取参数，不硬编码>
- <索敌、发射、伤害、死亡信号>
- <按 architecture.md 的接口契约实现，不改接口>

## 4. 明确不做（做了算越界）
- 不做升级、暴击、多武器、特效、音效
- 不重构玩家移动、敌人追击、autoload、project.godot
- 不更新 docs/**（发现文档问题只写建议）

## 5. 允许修改 / 禁止修改
- 允许修改: src/combat/**、data/weapons.json、docs/evidence/T-002/**
- 禁止修改: docs/**、project.godot、src/autoload/**、src/player/**、
  src/enemy/**、其他任务文件

## 6. 验收标准（逐条自测并给证据）
- AC1 无敌人时不发射投射物
- AC2 range_px 内最近敌人每 cooldown_sec 发射 1 发，伤害=damage；改 data 即生效
- AC3 敌人 hp 归零时移除并发出 died 信号
- AC4 无 Godot 报错/警告；无头冒烟与数据校验通过

## 7. 验收证据（完成时必须提交）
- 变更摘要 + `git diff --stat`
- 命令与完整输出：无头冒烟、数据校验、相关测试（存 docs/evidence/T-002/）
- 手动验证步骤（30 秒内如何复现）
- 截图/录屏（可见变化）
- 未解决风险 / 文档变更建议（没有写「无」）

## 8. 环境与命令（Windows PowerShell 5.1）
- 你的 worktree: <Orca 创建的路径/分支>
- 启动: & 'C:\Tools\Godot\Godot_v4.x-stable_win64.exe' --path .
- 无头冒烟: & 'C:\Tools\Godot\Godot_v4.x-stable_win64.exe' --headless --path . --quit-after 60
- 数据校验: <命令>
（若 Godot 路径不同，先看 AGENTS.md，不要自己改 AGENTS.md）

## 9. 工作规则
- 只在自己的 worktree 分支工作；不碰 main；禁止 git stash/force push
- 遇歧义、冲突、缺权限：用 orca orchestration ask 提问并说明文件+版本+冲突点，
  不要猜着做；提问后结束本轮等答复
- 不联系主人、不开子 worker、不自行改需求
- 完成后用 worker_done 三段式报告：做了什么 / 结果与证据 / 未完成或风险
  （证据文件路径、commit、已知问题；测试失败也如实报告）
```

**给另一个 bot 的 handoff 模板**（当以后有第 2 个常驻 bot，例如 QA）：

```markdown
# Handoff — <任务/阶段名>

- 发起: <制作人 bot> | 接手: <QA bot>
- 关联 Item: <n> | 关联任务卡/文档版本: docs/tasks/T-NNN v1、docs/GDD.md v1.0
- 目标（Done means）: <例：完成 T-002~T-005 的独立验收，在 Item n 给出逐条 AC 结论、缺陷清单与通过/不通过建议>
- 范围: <只读代码与文档、运行冒烟、按任务卡验收、手动试玩；不改实现代码与需求文档>
- 明确不做: <不修 bug（交回实现 worker）、不改 GDD/任务卡、不联系主人除非通过 Item needs-you>
- 必须检查的文件: docs/GDD.md、docs/glossary.md、docs/architecture.md、docs/tasks/*、data/*.json
- 交付证据: 逐条 AC 勾选表 + 命令输出 + 缺陷列表（严重级别/复现步骤）+ 结论
- 完成方式: 在 Item n 评论证据并回复结论；需要需求解释用 question 问制作人
```

### 3.2 DoD（Definition of Done）模板

```markdown
# DoD 检查表（worker 自检 + 评审员复核）

## A. 范围与变更控制
- [ ] 只修改任务卡「允许修改」的路径；`git diff --stat` 无越界文件
- [ ] 任务卡「明确不做」项确实未做
- [ ] 没有静默改需求/AC/数值（数值改动有任务卡依据）

## B. 功能与验收
- [ ] 任务卡每条 AC 都有可复现的验证方式和证据
- [ ] 游戏/场景能实际启动运行；无头冒烟通过
- [ ] 数据校验通过；如改了 data 文件，已校验全部引用
- [ ] 无新增 Godot 报错/警告

## C. 一致性与质量
- [ ] 术语与 docs/glossary.md 一致，没有同义词混用
- [ ] 平衡数值来自 data/*.json，代码中无硬编码
- [ ] 场景/脚本结构符合 docs/architecture.md 的所有权与接口
- [ ] 代码简洁，无无关重构、无调试残留

## D. 评审与集成
- [ ] 独立评审由未参与实现的另一个 agent 完成，结论记录在 Item 评论
- [ ] 制作人按依赖顺序合并，每次合并后重跑无头冒烟
- [ ] 若有决策/需求变更：ADR、CHANGELOG、任务卡版本、CREDITS 已更新
- [ ] Orca Item 的 done-means 已满足，证据已附在 Item 或 docs/evidence/

## 结论
- [ ] 通过，可合并 / [ ] 需修改（列出问题与负责 worker）
```

### 3.3 需求变更流程（谁改文档、怎么通知、版本号）

**原则：** 先文档后代码；文档只有一个写者（制作人 bot）；口头变更不生效；AC 不能在实现中静默降低。

**流程：**

1. **提出**：主人、worker 或制作人都可提出变更。主人直接在聊天或 Item 说；worker 只能在 `ask`/报告里写「文档变更建议」。制作人把它记成一条 CHG（模板见下）。
2. **影响分析**：制作人列出受影响的 GDD/规则/数值/架构/任务卡/已完成功能/在跑 worker/排期。
3. **拍板**：属于 2.5 的主人的事项 → 制作人写 Item `needs-you`（问题一行、选项、推荐项）等主人回答；纯实现细节 → 制作人决定并记 ADR/评论。
4. **落文档**：批准后，制作人**先**更新文档/数据/任务卡，写 `docs/CHANGELOG.md`，升版本号；需要架构决策则新增 ADR。
5. **通知**：
   - 在对应 Orca Item 评论中记录变更摘要、版本号、CHG 编号；
   - 若影响在跑 worker：`orca orchestration send --to dispatch:<id> --item <n> --subject '需求变更：T-002 v2' --body-file <文件>`，正文写「重新读任务卡 v2，确认能否继续；如与新范围冲突先停下」。只有必须立刻停手时才加 `--interrupt`；
   - 新开 worker 时直接用新版本任务卡与 spec；
   - **不要用 `--type status` 通知要对方行动的事**（status 不会唤醒对方）。
6. **重验收**：旧证据作废，按新任务卡重新验收；主人在 Item 收到更新后的结果。
7. **关闭 CHG**：在 CHANGELOG 与 Item 中标记完成。

**变更请求模板（`docs/templates/change-request.md`）：**

```markdown
# 变更请求 CHG-NNN

- 提出人: 主人 / 制作人 / worker（经制作人）
- 日期: 2026-XX-XX
- 类型: 范围 / 规则 / 数值 / 术语 / 架构 / 资产
- 影响文档: docs/GDD.md v0.1→v0.2 / data/weapons.json / T-002 v1→v2 / ADR-004

## 变更内容
<一句话 + 关键细节>

## 为什么要改
<试玩反馈 / 新证据 / 风险>

## 影响分析
- 对已完成功能:
- 对 AC / 测试:
- 对在跑 worker:
- 排期与风险:

## 主人决定
- [ ] 批准 / [ ] 拒绝 / [ ] 推迟（日期：____）

## 落地检查
- [ ] 文档已更新并升版本
- [ ] CHANGELOG 已记录
- [ ] 受影响任务卡已升版并写明原因
- [ ] 在跑 worker 已通知/停止/重派
- [ ] Item 评论已记录
```

**版本号规则：**

| 对象 | 规则 |
|---|---|
| 产品/设计文档 | `v0.x` 草案迭代（如 v0.1→v0.2）；`v1.0` = 垂直切片范围冻结。之后任何范围/规则变化 bump 次版本并写 CHANGELOG + CHG 编号 |
| 任务卡 | 从 `v1` 开始；改范围、AC、文件白/黑名单就升 `v2` 并在卡顶写原因与 CHG；不能改回旧版 |
| ADR | 只增不改；已接受的决策由新 ADR 标「取代 ADR-NNN」 |
| 数值表 | 顶层 `schema_version`；可感知的平衡改动记 CHANGELOG；破坏性字段变更升 `schema_version` |
| 证据 | 绑定任务卡版本；任务卡升版后旧证据作废，重新验收 |

### 3.4 避免同一文件多人冲突（worktree / 分支 / 文件所有权）

1. **游戏仓库必须是 Git 仓库**，且主分支（main）保持可玩。
2. **一 worker 一 worktree 一分支**：
   - 并发实现任务：`orca orchestration worker-start --worktree new-child --name T-002-auto-attack --repo id:<repoId> ...`，每个 worker 从 main 拉自己的分支/worktree；
   - 不要让并发 worker 共用 `current` 目录；
   - 任务合并完成后清理该任务 worktree（有未提交改动时不要强删，先让 worker 处理）。
3. **文件所有权矩阵**（写进 `docs/architecture.md`）：
   - `docs/**`：只有制作人 bot 能写；
   - `data/*.json`：单文件单写者，任务卡白名单指定；两个任务不能同时改同一 JSON；
   - 功能源码按目录归属（`src/player/**`、`src/enemy/**`…）；
   - **热文件**（`project.godot`、`src/autoload/**`、`src/main/**`、主场景 `.tscn`、共享 data）同一时刻只允许一个任务改；其他任务需要改热文件时，先由制作人改好或排串行依赖；
   - Godot `.tscn`/`.tres` 很容易产生文本合并冲突：每个任务只编辑自己拥有的场景；主场景只由集成任务/制作人改。
4. **任务卡白名单 + 独立评审 diff**：评审员第一件事就是看 `git diff --stat` 是否越界。
5. **合并顺序与冲突处理**：
   - 制作人按依赖顺序逐个合并/接受分支，每合并一个跑一次无头冒烟与数据校验；
   - 发生冲突时把分支退回给原任务 worker 解决（基于最新 main 重做），不找第三个 worker「盲解」；
   - 同一仓库所有 worktree 共享一个 `git stash`：**不要**使用裸 `git stash pop/drop/clear`，需要暂存用 WIP commit（这也是 Orca 的明确规则）。
6. **提交规范**：`feat(T-002): ...` / `fix(T-004): ...` / `docs(T-002): ...`，一个 commit 只做一件事，方便评审。
7. **合并后清理**：主分支必须可启动；不稳定中间态只存在于 worker 分支。

---

## 4. 用 Orca 的具体机制

### 4.1 bot / worker / Item / 消息的选用

| 场景 | 用什么 | 怎么做（Orca 命令要点） |
|---|---|---|
| 主人要推进游戏项目 | **和常驻制作人 bot 对话** | 只保留一个默认入口；产品决定让制作人落成 Item `needs-you` |
| 有一个边界清楚、可独立交付的任务 | **开 worker**，不是新 bot | `orca orchestration worker-start --environment local --agent pi --item <n> --worktree new-child --repo id:<repoId> --name T-002-auto-attack --spec-file <spec文件> --json`；`--agent pi` 是本机默认可用 agent（也可用 copilot） |
| 任务需要补充/返工 | 继续用同一 worker | `orca orchestration send --to dispatch:<id> --item <n> --subject '返工：T-002 评审意见' --body-file <文件>`；不要另起新 worker 重复劳动 |
| 需要并行做 2–3 个互不冲突的任务 | 同时开多个 worker | 在同一个 shell 命令里并行 start；只并行无共享热文件、无依赖的任务；最多约 3–4 个 |
| 需要问一个事实/澄清（工作仍归自己） | **question** | bot 间：`orca orchestration send --to bot:<name> --type question --item <n> --subject '...' --body-file <文件>`；收到后用 `orca orchestration reply --id <msg_id> --body-file <文件>` 回答 |
| 把一件事/阶段完全交给另一个常驻 bot | **handoff** | `orca orchestration send --to bot:<name> --type handoff --item <n> --subject '...' --body-file <文件>`；发送方停止，接收方成为 owner 并在该 Item 汇报 |
| 只是记录状态/进度，不需要对方立刻行动 | **status 写进 Item，不发唤醒邮件** | `orca bot item comment <n> --text '...'`；状态从不唤醒，对方读 Item 才能看到。需要对方行动就发 question/handoff |
| worker 遇阻塞/歧义 | worker `ask` 协调者 | worker 运行 `orca orchestration ask --from <worker会话> --question '...'` 后结束本轮；协调者答复后 worker 被唤醒继续。协调者若需主人决定，先 `needs-you` 问主人，再 `reply` 给 worker |
| 需要主人决策 | Item 设为 `needs-you` | `orca bot item set <n> --status needs-you --comment-file <说明> --ask '本切片是否接受占位美术？' --option '接受' --option '换素材再说' --recommended 1` |
| 等待外部/长任务 | `waiting` 只在有唤醒手段时用 | `orca bot item set <n> --status waiting --note '等 T-002 worker；已设超时提醒'`，并创建 reminder/wait 链接到 Item；只是等 worker 通常保持 `in-progress`（worker 属于你自己的工作） |
| 新建一个常驻 bot | 仅当满足长期角色条件 | `orca bot create --offer --name '游戏制作人' --purpose 'Godot 类幸存者单机游戏：需求、拆分、验收与进度' --worktree id:<repoId>`；主人在卡片上确认后才创建 |

**要不要新开 bot 的判断标准：**

- 新 bot = 长期身份 + 持续职责 + 自己与主人的对话/记忆/连接器/日程。
- worker = 一次性目标 + 独立上下文 + 按任务卡交付后释放。
- 结论：**任务永远开 worker；岗位（长期门禁/职责）才开 bot。** 一周垂直切片只需要 1 个岗位（制作人）。

**消息礼仪：**

- 只回答对方问的内容，不发「收到/谢谢」；用普通句子和正常空格。
- `status` 不能用来要求行动；要求行动用 `question`（我仍负责）或 `handoff`（交给你负责）。
- 回答等待中的 bot 用 `reply --id <消息ID>`；它可能先接受再在完成后回复结果。
- `--item <n>` 只在邮件确实关于接收方那个 Item 时使用；worker 启动时带 `--item <n>` 会自动把该 worker 关联到 Item（评审 worker 也带）。
- 引用文档路径与版本号，避免「按刚才说的做」。

### 4.2 Items 的结构建议（低负担、可追溯）

- **一个任务卡对应一个 Item**：标题用「T-002 玩家自动攻击」这类可读文字；`done-means` 写「任务卡 v1 的 AC 全部通过 + 独立评审通过 + 证据已附」。
- **一个里程碑 Item 给主人验收**：标题「第 1 周垂直切片验收」，`needs-you` 时附试玩步骤、已知问题、选项（接受 / 带问题接受 / 退回修改）。
- Item 评论记录：worker dispatch ID、文档/任务卡版本、提交哈希、评审结论、证据文件路径；长报告放 `docs/evidence/` 或 `docs/research/`，Item 里放链接。
- 制作人每次接受 worker 报告、每次评审通过、每次合并后，都在 Item 评论里留一行状态；主人只看 Item 就能知道进展。
- 只给主人的问题才用 `needs-you`；制作人自己能决定的写在评论里即可。

### 4.3 Worker 的 worktree / 分支策略

| 任务类型 | worktree 策略 |
|---|---|
| 实现类（改代码/场景/数据） | 必须独立 worktree：`--worktree new-child --repo id:<repoId> --name T-NNN-<slug>`（若仓库就是制作人 bot 的文件夹工作区，也可按 Orca 提示用 `new-top-level`）；分支名 `T-NNN-<slug>`，从 main 拉 |
| 独立评审类 | 独立 worktree（或只读检出），不与实现 worker 共用；不提交代码修改，只交报告/证据 |
| 纯调研/文档检索类 | 可复用制作人当前工作区（不改代码），或独立 worktree；产出放 `docs/research/` 且不进游戏需求链 |
| 资产类 | 独立 worktree，只改 `assets/**` 与对应证据；CREDITS 由制作人更新 |
| 热文件修改 | 不并发：由制作人安排单独任务或集成任务串行完成 |

**为什么当前要先建 Git 仓库：** 当前 `Home` 在 `orca repo list` 中是 `kind: folder`；Orca 文档明确 folder 工作区的 worker 只能留在 `current` 或已有工作区，`new-child`/`new-top-level` 只为 Git 仓库创建 worktree。所以要让「一 worker 一 worktree」真正隔离，先创建 Git 仓库并在 Orca 中作为项目打开/登记，再用 `orca repo list --json` 取到 repo id。

**起步命令示例（PowerShell 5.1，路径/名称按实际替换）：**

```powershell
# 1) 建游戏仓库骨架（示例路径）
New-Item -ItemType Directory -Force C:\Users\Juz\orca\projects\survivors | Out-Null
Set-Location C:\Users\Juz\orca\projects\survivors
git init
git add .
git commit -m "chore: init docs and task templates"

# 2) 查看 Orca 当前项目/工作区
orca repo list --json
orca worktree ps --json

# 3) 先在 Orca 中打开/登记该 Git 仓库，再用 orca worktree ps --json 确认它的工作区选择器
#    提议新建专用制作人 bot（主人在卡片上点 Create bot 后才创建）
#    注意：bot create 的 --worktree 用 id:<id> 或 name:<workspace name>（以 worktree ps 实际显示为准）
orca bot create --offer --name '游戏制作人' --purpose 'Godot 类幸存者单机游戏：需求文档、任务拆分、worker 调度与验收' --agent pi --worktree id:<repoId>

# 4) 创建第一个 Item（在制作人 bot 的聊天里执行）
orca bot item add --title 'T-000 工程骨架与 Godot 冒烟' --done-means 'Godot 无头冒烟退出码 0；数据校验通过；主场景可启动' --description '见 docs/tasks/T-000-env-smoke.md'

# 5) 启动实现 worker（在制作人 bot 的聊天里执行）
#    --repo 用实际 repo id；spec 写到文件避免引号问题
orca orchestration worker-start --environment local --agent pi --item 1 --worktree new-child --repo id:<repoId> --name T-000-env-smoke --spec-file C:\Users\Juz\orca\projects\survivors\docs\tasks\specs\T-000.spec.md --json

# 6) 查看 worker 状态（不要轮询；Orca 会在 worker_done 时唤醒协调者）
orca orchestration worker-list
orca orchestration worker-read --dispatch <dispatch_id>
```

> 注意：PowerShell 5.1 下多行正文/带引号内容一律用 `--body-file` / `--spec-file` / `--comment-file`；单行文本用单引号并双写撇号。不要用 heredoc。

### 4.4 Automations：用哪些等待/提醒

原则：**worker 完成会自动唤醒协调者，不需要轮询**；automation 只用于「需要时间触发/超时兜底/固定节奏」的事情。不要写轮询脚本，不要用 automation 自动改需求或自动合并。

建议默认只启用 2 类（最多加 1 个可选的日常摘要）：

1. **每周五验收准备提醒**（固定节奏，给主人一个明确的可玩包）：

```powershell
orca automations create --name '周五垂直切片验收准备' --bot '游戏制作人' --trigger weekly --day 5 --time 16:30 --prompt '按 docs/tasks 与本周 Item 汇总完成情况；运行无头冒烟与数据校验；若本周切片可玩，把「第 1 周垂直切片验收」Item 设为 needs-you，附试玩步骤、已知问题、选项（接受/带问题接受/退回修改）；否则列出未完成项与风险并说明是否需要主人决策。' --json
```

2. **长任务/等待超时兜底**（`--once --by`，创建时绑定 Item）：

```powershell
orca automations create --name 'T-002 超时检查' --bot '游戏制作人' --once --by '2026-XX-XXT18:00:00+08:00' --item 2 --prompt '检查 Item 2 关联 worker 是否已 worker_done：用 orca orchestration worker-list 与 worker-read 查看；若仍在正常运行且无阻塞，再设一个 1 小时后的 --once --by 提醒；若卡住/失败，在 Item 2 评论并向 worker 发指导或按 recovery 流程处理。' --json
```

3. **可选：工作日晨间计划摘要**（只在主人想要时开，避免消息过载）：

```powershell
orca automations create --name '工作日晨间计划' --bot '游戏制作人' --trigger weekdays --time 09:30 --prompt '读当前打开的 Item 与任务卡，输出今日计划：要完成哪张任务卡、是否有等待主人的 needs-you、是否有风险；不要重复已完成的汇报。' --json
```

4. **若用 GitHub 托管代码**：用 `orca automations watch-pr owner/repo#<n> --bot '游戏制作人' --prompt '...'` 盯 PR 的 CI/评审/冲突；这比手写事件规则简单。没有 GitHub 连接器时不要承诺 watch。
5. **`waiting` 的 Item 必须能唤醒**：设为 `waiting` 时用 `--note` 写明等什么、谁唤醒；把 reminder/wait 用 `--item <n>` 或 `orca bot item link <n> automation:<id>` 链接到 Item；否则 Orca 只在 3 天后回看。
6. **不要**：定时自动合并、定时自动改 GDD、每 10 分钟查 worker、让 automation 在主人没批准时开新 scope。

### 4.5 一周做一个可玩垂直切片的建议流程

**切片目标（示例，写入 GDD 第 4/6 节）：** 1 名玩家（WASD 移动）+ 自动攻击最近敌人 + 3 种敌人 + 经验掉落/升级三选一 + 5 分钟计时/胜负/重开 + 基础 HUD + 占位美术 + 2 个音效；Windows 单机可玩。

| 天 | 主人做什么 | 制作人 bot 做什么 | worker / 产出 | 当日门禁 |
|---|---|---|---|---|
| **Day 0（周一上午）** | 花 30–45 分钟确认 GDD 一页纸、切片范围、明确不做项、资产授权策略（Item `needs-you`） | 建 Git 仓库与文档骨架；写 `AGENTS.md`、GDD v0.1、glossary、architecture v0.1、ADR-001（Godot 版本 + 数据驱动）；建 Item；开 T-000 worker | T-000 实现 worker：装 Godot、`project.godot`、主场景、无头冒烟命令、数据校验脚本、占位图 | **G0：文档 v0.1 签字；无头冒烟通过；能启动一个空场景** |
| **Day 1（周二）** | 花 15 分钟确认 AC 与范围（只看「做什么/不做什么/怎么算过」，不抠实现） | 写规则 `docs/design/rules.md`、data 初始表；把切片拆成 T-001..T-005 任务卡（含 AC、白/黑名单、接口契约）；建 Items；制作 worker spec 文件；GDD 升 v1.0（范围冻结） | 设计/拆分由制作人完成；不并行写代码或只开 T-001 起步 | **G1：任务卡 AC 主人确认；版本冻结；接口契约写进 architecture.md** |
| **Day 2（周三）** | 晚上花 5 分钟试玩当前 build，只反馈「手感/可理解性」问题（写进聊天或 Item） | 并行开 2–3 个互不冲突的实现 worker（如 T-001 玩家移动、T-002 敌人刷新追击、T-003 自动攻击）；按依赖顺序合并到 main；每次合并跑冒烟；更新 Items | 产出可玩 build：能移动、敌人出现并追击、玩家自动攻击并击杀敌人 | **G2：晚上 main 上有一个可玩 build（能移动+射击+杀敌）** |
| **Day 3（周四）** | 花 5–10 分钟试玩；确认手感/数值问题是否要改（变更走 CHG） | 开 T-004（经验/升级三选一）与 T-005（计时/胜负/HUD/重开）worker（若文件不冲突可并行；主场景/热文件由集成任务串行处理）；开 T-006 资产清理；安排独立评审 worker 开始评审已完成任务 | 产出完整闭环 build：5 分钟一局，升级变强，胜负与重开可用 | **G3：main 上可玩闭环成立；独立评审员开始验收** |
| **Day 4（周五）** | 花 30–60 分钟试玩 build + 看验收证据，在 Item 上拍板：接受 / 带问题接受 / 退回并列出修改项 | 修 bug worker 处理评审/试玩问题；fresh reviewer worker 对全部任务卡逐条验收（AC + diff + 越界检查 + 数据校验）；制作人汇总证据、准备可玩包、在里程碑 Item `needs-you` 请主人验收 | 独立评审报告：逐条 AC 结论 + 缺陷清单 + 通过/不通过建议；验收证据归档 | **G4：主人签字验收；发布 v0.1.0 标签；未决修改进 CHANGELOG v0.2 待办** |
| **Day 5（周末/下周一）** | 只看一次复盘摘要，决定下一阶段是否加 QA bot / 优先做什么 | 清理已完成 worktree；总结：哪些 AC 返工、哪些变更产生、下一版范围建议；更新 CHANGELOG | 复盘记录 + 下一版 GDD 草案 | 下一迭代立项（可选升级为方案 C 两常驻 bot） |

**一周节奏的执行要点：**

- **每天结束主分支必须是可玩的**；不可玩的中间状态只留在 worker 分支。
- **周三/周四的 5 分钟试玩是防漂移的关键**：主人不必等周五才发现方向错了；只反馈体验，不在聊天里直接改需求，制作人把它转成 CHG/任务卡。
- **并行只在无依赖、无共享热文件时发生**：接口契约（组名、方法、信号、数据字段）必须在 Day 1 写进 `architecture.md`，worker 不能自行定义接口。
- **独立评审必须是没参与实现的 worker**：评审第一次检查任务卡版本 + 文档版本 + `git diff --stat`，再逐条跑 AC 与冒烟；实现者不能自己给自己通过。
- **主人总投入约 1.5–2 小时/周**，其余时间由 bot 与 worker 推进；平时没有过程消息，只有 Item 状态与必要的 `needs-you`。

**示例任务拆分（Day 1 产出，供复制调整）：**

| 任务卡 | 内容 | 依赖 | 允许修改（所有权） | 核心 AC 举例 |
|---|---|---|---|---|
| T-000 | 工程骨架、Godot 冒烟、数据校验 | 无 | `project.godot`、`src/main/**`、`tools/**`、占位资产 | 无头冒烟退出码 0；数据校验通过；main 场景启动 |
| T-001 | 玩家移动与受伤 | T-000 | `src/player/**`、`src/main/main.tscn`（仅集成时） | WASD 移动；边界限制；`take_damage` 生效 |
| T-002 | 敌人刷新与追击 | T-000 | `src/enemy/**`、`data/enemies.json`、`data/waves.json` | 按数据刷出；追击最近玩家；可被击杀并触发 `died` |
| T-003 | 自动攻击与伤害 | T-000 | `src/combat/**`、`data/weapons.json` | 自动索敌最近敌人；冷却与伤害读 data；改 data 即生效 |
| T-004 | 经验、升级三选一 | T-001/T-002/T-003 | `src/progression/**`、`data/upgrades.json`、升级 UI | 击杀掉落经验；升级暂停并给 3 个选项；选项来自 data |
| T-005 | 计时、胜负、重开、HUD | T-001~T-004 | `src/ui/**`、`src/main/game_flow.gd`（热文件串行） | 5 分钟胜利；血量 0 失败；可重开；HUD 数值正确 |
| T-006 | 占位美术/音效与授权清单 | 无（可与 T-001~T-005 并行） | `assets/**`、证据目录 | 所有资产有来源/许可证；制作人写入 CREDITS |
| T-007 | 独立验收 | T-000~T-006 | 只读（不改代码） | 逐条 AC 证据齐全；越界检查通过；缺陷清单完整 |

---

## 5. 防止需求偏差的清单（≤10 条）

1. **信息只从文档取，不从上一个 agent 转述**：任务卡必列必读文件与版本；聊天里的结论没进文档就不算数；worker 不读其他 agent 聊天。
2. **先写验收标准，再写代码**：每条 AC 可复现、可观测；实现中不能为了迁就代码静默降低 AC，改 AC 必须走 CHG 并升版本。
3. **小步垂直切片，每一步都尽量可玩**：每天结束时 main 上有可玩 build；不可玩中间态只留在 worker 分支。
4. **单一事实来源 + 统一术语**：一个概念只有一个中文名、英文名、代码 ID、UI 文案；新词先改 `docs/glossary.md`。
5. **数据驱动**：数值只存在于 `data/*.json`；代码、GDD、规则文档不复述数字；有数据校验命令。
6. **主人拍板事项显式化**：范围、玩法、验收、资产授权、预算只由主人通过 Item `needs-you` 决定；bot 不越权替主人改需求。
7. **ADR + CHANGELOG + 版本号**：重要决策记 ADR（含取舍与后果）；需求变更记 CHG/CHANGELOG 并升文档/任务卡版本；口头变更无效。
8. **review 必须是不同 agent**：实现 worker 与评审 worker 分开；评审员只读、先查版本与越界 diff，再逐条跑 AC；制作人合并后再冒烟。
9. **资产授权记录（CREDITS）**：只用自制/CC0/明确可商用资产；每个资产登记来源链接、作者、许可证、用途、日期；来源不明的资产禁止进入 main。
10. **文件所有权与隔离**：一 worker 一 worktree 一分支；一文件一写者；热文件串行；不并发改同一 `.tscn`/JSON/autoload；合并后重跑冒烟；禁止共用工作目录与裸 `git stash`。

---

## 6. 参考来源（均已实际访问验证）

**Orca 自带文档（本机 `orca skills get`）：**

- `orca skills get orchestration`（task spec、worker-start、worker_done、handoff、ask、placement、并行启动等）
- `orca skills get orca-cli`（worktree、automation、message、AGENTS 导航等）
- `orca skills get orca-cli --reference bots`（Index）
- `orca skills get orca-cli --reference items`（Items、needs-you、waiting、证据、关闭规则）
- `orca skills get orca-cli --reference takeover`（handoff/question、status 不唤醒、bot chats、跨 bot 协作）
- `orca skills get orca-cli --reference automations`（schedule、`--once --by` waits、watch-pr、事件）
- 本机命令 Help：`orca orchestration worker-start --help`、`orca orchestration send --help`、`orca bot item add --help`、`orca bot item set --help`、`orca automations create --help`

**外部资料（真实链接，未编造）：**

1. **GitHub Spec Kit** — 规格驱动开发（SDD）：constitution → specify → plan → tasks → implement，规格贯穿规划、实现与收敛。  
   https://github.com/github/spec-kit
2. **Kiro Specs（AWS）** — 每个 spec 由 `requirements.md`（用户故事与验收标准）、`design.md`（架构与设计）、`tasks.md`（可跟踪任务）组成。  
   https://kiro.dev/docs/specs/
3. **AGENTS.md** — 面向编码 agent 的开放 Markdown 约定；最靠近被编辑文件的 `AGENTS.md` 优先，用户明确的聊天指令优先，所谓 living documentation。  
   https://agents.md/
4. **Architectural Decision Records（ADR）** — 记录单个架构决策及其理由、取舍与后果，形成项目决策日志。  
   https://adr.github.io/
5. **Cognition — Don't Build Multi-Agents（Walden Yan, 2025）** — 上下文工程两原则：「Share context」「Actions carry implicit decisions」；指出把紧密耦合的任务拆给多个 agent 容易因上下文不共享与隐含决策而失败。  
   https://cognition.ai/blog/dont-build-multi-agents
6. **Anthropic — Building Effective Agents** — 建议先找最简单的方案，只在必要时增加复杂度；工作流适合定义明确的任务，可预测且一致。  
   https://www.anthropic.com/engineering/building-effective-agents
7. **Anthropic — How we built our multi-agent research system** — 多 agent 擅长「breadth-first」、多个独立方向同时探索；子 agent 以独立上下文窗口并行工作，但会增加 token 消耗和协调成本。  
   https://www.anthropic.com/engineering/multi-agent-research-system
8. **Anthropic — Effective context engineering for AI agents** — 上下文应被视为有限资源，存在注意力预算；目标是找到尽可能小的高信号 token 集合。  
   https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
9. **Chroma — Context Rot: How Increasing Input Tokens Impacts LLM Performance（2025）** — 评测 18 个模型发现：模型对上下文的使用并不均匀，输入越长性能越不稳定。  
   https://research.trychroma.com/context-rot
10. **Lost in the Middle: How Language Models Use Long Contexts（TACL）** — 相关信息位于长上下文开头/结尾时表现最好，位于中间时显著下降。  
    https://arxiv.org/abs/2307.03172
11. **Godot Engine Docs — Project organization** — 项目组织建议：文件夹/文件名 `snake_case`（C# 除外）、节点名 `PascalCase`、资产尽量靠近使用它们的场景、可用 `.gdignore` 让 Godot 忽略指定目录。  
    https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html

---

## 附：立即可执行的落地顺序（给主人和制作人 bot）

1. 主人确认本方案推荐：**方案 A，1 个常驻「游戏制作人」bot + 按需 worker**。
2. 在 Orca 中新建独立的游戏 Git 仓库，放入第 2.3 节目录与 2.4 节模板（GDD、glossary、architecture、ADR、任务卡、CHANGELOG、CREDITS）。
3. 创建专用制作人 bot（`orca bot create --offer`，主人确认）；不要复用「ORCA帮助」。
4. Day 0 先开一个 T-000 worker：安装 Godot、跑通无头冒烟与数据校验，把真实命令写进 `AGENTS.md`。
5. 本周按第 4.5 节流程执行：周一 GDD 拍板 → 周二 AC 冻结 → 周三/周四实现出可玩闭环 → 周五独立评审 + 主人试玩验收。
6. 周五验收结束后再决定是否升级到方案 C（增加 1 个常驻 QA/验收 bot）；不提前增加常驻 bot。
