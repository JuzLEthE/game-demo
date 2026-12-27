# AI + Orca Bot 团队开发 Godot 类幸存者单机游戏：资料与开源资源调研

> 调研日期：2026-12-27（UTC+8）  
> 环境：Windows / PowerShell 5.1 / `gh` 2.108.0；当前 Godot 稳定版为 **4.8-stable**（2026-12-10 发布）。  
> 数据口径：GitHub 星标（star）与最近 push 时间来自当日 `gh api repos/<owner>/<repo>` 快照，之后会变化；Godot 版本以仓库 `project.godot` 的 `config/features` 实测为准（能读取到文件时）；官方文档取自 `docs.godotengine.org/en/stable`。  
> 标记约定：**已核验** = 本次实际抓取到页面或 API 返回；**未验证** = 抓取失败，或只有搜索索引 / 新闻标题，未打开原文核实。不要编造链接、星标或版本号，本文没有这样做的条目；不确定处均已标注。

---

## 0. 结论速览

1. **Godot 版本**：Godot **4.8-stable**（2026-12-10）是当前稳定版，4.7.2-stable（2026-08-18）是上一个稳定维护版本。生态里的类幸存者模板大多还停在 4.0–4.7；**新项目建议锁定精确版本**（4.8-stable 或保守选 4.7.2），并注意 gdUnit4 稳定版 v6.2.3 的支持表尚未列出 4.8-stable。
2. **参考实现格局**：Godot 4 类幸存者模板整体“星标不高、体量偏小”。星标最高的是 C# 的 `DarkRewar/SurvivorsStarterKit`（114★，MIT，Godot 4.6）；GDScript 里最完整的是 `Mocas-12/no-survivor-game`（37★，MIT，Godot 4.7，带 3 幕内容、632 条断言和中文 README）。**真正对“AI bot 协作”最有参考价值的反而是几个 0★ 项目**（hordecaller-public、skytek workbooks、ai-survivors-starter-kit、nightfall），它们把测试、数据驱动、资产来源、`AGENTS.md` 做成了工程范式。
3. **AI 美术**：ComfyUI 是当前最活跃的节点式本地生成后端（153,318★，GPL-3.0）；A1111 星标更高（165,534★）但最后 push 停在 2026-03-02。像素风可用 SDXL 的 `pixel-art-xl` LoRA（2023 年模型）+ Aseprite/LibreSprite 后处理；Aseprite 已出现 MCP 化工具（`aseprite-mcp`、`aseprite-ai-artist`），但扩散模型直接出动画帧仍不可靠。
4. **AI 音频**：短音效优先用 **jsfxr / bfxr2 / Godot 的 gdfxr、godot-sfxr 插件 + Freesound/OpenGameArt**，免费且许可证清晰；AI 音乐三家用前务必查条款：Suno 已与 WMG、BMG、Believe 合作推 v6，但 UMG/Sony 诉讼未了；Udio 2026 年仍在版权诉讼期；Stable Audio 持续更新且有开放权重 `stable-audio-open-1.0` / `open-small`（需同意社区许可，非 OSI 开源）。
5. **Godot MCP/AI 编码**：生态极热但同质化严重，仓库描述里的工具数从 63 到 170 不等，**工具数量和 star 不等于质量**。活跃度与验证闭环更好的有 `hi-godot/godot-ai`（4,381★，v4.6.6，2026-12-26）、`yurineko73/Godot-MCP-Native`（920★）、`tugcantopaloglu/godot-mcp`（572★）、`youichi-uda/godot-mcp-pro`（662★，免费版+付费完整版），以及专门做“可验证 playtest”的 `satelliteoflove/godot-mcp`、`Aureliolo/gdharness`。`Coding-Solo/godot-mcp`（7,378★）星最高但最后 push 为 2026-04-16；`minosvasilias/godot-copilot` 和 `FlamxGames/godot-ai-assistant-hub` 已过时/作者声明不维护。
6. **对 bot 团队最大的杠杆**：数据驱动内容（`.tres`）+ headless 自动化测试 + 确定性随机种子 + 自动驾驶平衡报告 + `AGENTS.md`/`CLAUDE.md` 项目约定 + `LICENSES.md`/`CREDITS.md` 来源台账 + CI 导出与性能门禁。已有项目（hordecaller、ai-survivors-starter-kit、nightfall、skytek workbooks）把这些直接做成了可抄的样板。

---

## 1. 类幸存者玩法拆解与开源参考

### 1.1 核心循环

英文类型名：**Vampire Survivors-like / Survivors-like / horde survival / bullet heaven / reverse bullet hell**。Wikipedia “Vampire Survivors–like” 词条的定义（已核验）：

> 玩家角色自动攻击，玩家只负责走位，在连续波次的敌人中生存；通常每次升级获得攻击与被动能力的三选一，每局按 roguelike 方式推进。

一个可落地的循环拆解：

- **单局循环（30 秒–30 分钟）**：移动走位/聚怪 → 自动攻击 → 击杀掉落 XP/金币 → 升级 → 从 3–4 个升级中选 1（武器/被动/属性）→ 应对随时间升级的敌人波次 → 精英/Boss → 死亡或通关 → 结算金币/解锁/成就。
- **局外循环（meta）**：金币购买永久强化、解锁角色/武器/关卡/难度、成就与图鉴、挑战模式。Vampire Survivors 的 Steam 官方说明与 The Conversation 的拆解都强调：单局拿金币、局外变强、失败也有收获。
- **核心体验支柱**：
  1. **低操作门槛**：只需方向键/摇杆，攻击自动；玩家注意力放在“走位、聚怪、选 build”上。
  2. **滚雪球与心流**：The Conversation（2023-04-14，Peter Howell）指出游戏用“玩家能轻松压制敌人的阶段”与“更大敌群带来的紧张阶段”交替，让玩家多数时间处在技能与挑战平衡的心流状态。
  3. **近失效应**：未到 30 分钟（原文视为一局“成功”线）的失败会让人觉得“差一点”，推动再来一局；多层奖励（金币、成就、解锁）让每局都不白打。
  4. **构筑抉择**：武器 + 被动 + 进化的组合；升级抽卡要能改变 build 方向，而不只是 +10% 数值。
  5. **屏幕可读性**：类幸存者后期弹幕/敌人/伤害数字会糊成一片；Wikipedia 词条“Reception”提到 Rock Paper Shotgun 批评多数模仿者没能像原作那样把玩家从视觉噪音中区分出来。

**两个主要分支，MVP 选一个做深：**

| 分支 | 代表 | 单局结构 | 核心差异 |
|---|---|---|---|
| VS-like（时间生存） | Vampire Survivors | 约 30 分钟一局，时间驱动波次，XP 升级 + 宝箱进化 | 强调走位聚怪与“雪球” |
| 波次 + 商店（Brotato-like） | Brotato、`notAnKy/riftbound-survivors` | 短波次（如 20 波），波间商店购买/合并武器，再进下一波 | 强调局内经济与商店决策 |

> 参考：`notAnKy/riftbound-survivors` 的 README 明确写“一局 20 波，每波限时战斗，波间开商店；材料既是商店货币也是 XP；两把同阶武器可合并升阶”。适合不想做 30 分钟长局的团队。

### 1.2 数值与难度曲线（可落地的起点框架）

以下公式是**设计建议/通用框架**，不是从某个商业游戏解包出的“标准答案”；请用自动化模拟 + 试玩校准。

**1）玩家输出与生存**

- 武器 DPS ≈ `base_damage × (1 + damage_bonus) × attacks_per_sec × projectile_count × (1 + crit_chance × (crit_mult - 1))`
- 有效生命 EHP ≈ `HP / (1 - min(0.8, armor / 100))`（护甲用递减公式，避免 100% 减伤）
- 追踪三类指标：清杂 TTK（建议前期 0.2–0.8 秒、后期 1–3 秒）、被击中致死次数（前期 10–15 次、后期 4–8 次）、同屏敌人数上限（性能预算决定）。

**2）升级曲线**

- `xp_to_next(L) = base × growth^(L-1)`，起点可试 `base = 5~10`、`growth = 1.15~1.25`。
- 校准目标：**前 15–25 秒内出现第一次升级**；前 5 分钟每 15–30 秒一次升级；之后放缓到 30–60 秒。第一次升级太慢会流失玩家，太快会让三选一变成“无感点击”。
- 每次升级的强度增幅建议控制在 10%–25% 量级，靠武器进化/元素反应/协同词条提供乘法爆发。

**3）敌人成长与波次预算**

- 线性 + 二次混合：`enemy_hp(t) = HP0 × (1 + a·t + b·t²)`，`t` 为分钟；前 5 分钟以 `a` 为主，后期再抬 `b`，避免开局就变肉。
- 同屏压力用“威胁预算”而不是单独调数值：`threat_budget(t) = base + k·t`，每个敌人类型有 cost（血厚/远程/自爆 cost 高），生成器按 budget 出怪；精英每 45–120 秒一次，Boss 可放在 5/10/15/20 分钟或 2 分钟循环（如 Summer Engine 模板是每 2 分钟一个可缩放 Boss）。
- 玩家成长速率应**略快于**敌人 HP 增长，让中段出现“割草快感”，再用精英/Boss/远程怪打破舒适区。The Conversation 所说的“主宰期—紧张期交替”就是这个节奏。
- **上限保护**：限制同屏敌人/弹幕/伤害数字数量；后期用合并（相同敌人/伤害数字）、对象池、MultiMesh、SoA+空间哈希（hordecaller 用 4096 槽位 SoA + 48px 空间哈希 + MultiMesh，性能门禁为 2000 敌人、300 帧、8.0ms/帧 CPU 预算）。

**4）难度与平衡流程**

- 所有数值放 `.tres` 或 CSV 资源，代码只读数值；让 bot 改内容而不是改逻辑（hordecaller 有 173 个 `.tres` 定义：68 卡、36 晋升、25 敌人、19 小兵、9 角色、6 局外升级、5 关卡、5 波次表）。
- 固定随机种子 + 无头模拟：`youichi-uda/ai-survivors-starter-kit` 的 `tools/balance_report.gd` 会让自动驾驶跑完整 5 分钟，每 30 秒打印等级、击杀、敌人数量；`Mocas-12/no-survivor-game` 用 8 个计数套件跑 632 条断言。
- 每次改动后比较：平均存活时间、每分钟击杀、升级次数、各武器选取率/胜率、Boss 到达率、崩溃/超时次数。
- 难度选项：用“敌人 HP/伤害倍率、敌人速度、金币产出倍率、精英频率”做 1–5 档，不要只改 HP。

**5）体量参考（避免一上来做太大）**

| 项目 | 体量证据（均已核验 README/代码） |
|---|---|
| `DarkRewar/SurvivorsStarterKit` | 4 个技能、5 种敌人（含 Boss）、基础升级 + 最小 UI，已足够跑通循环 |
| `notAnKy/riftbound-survivors` | 20 波、11 武器（5 类 4 阶）、25 道具、6 幸存者、9 敌人 + 2 Boss、6 难度 |
| `Mocas-12/no-survivor-game` | 3 幕、6 主武器、54 模块卡、3 起始机体、6 元素 10 种组合反应 |
| `euuuuuuan/hordecaller-public` | 9 英雄、5 关卡、25 敌人、19 小兵、68 卡、36 晋升、173 个 `.tres` 定义 |
| `skytek-dotcom/godot-4-survivors-like-workbooks` | 11 章从空项目做到玩家/追击敌人/自动武器/生命/XP/升级/数据驱动升级/波次 Boss/手感打磨/存档/双语/导出 |

**建议 MVP 范围**：1 张地图、1–2 个角色、4 把武器 + 4 个被动 + 2 个进化、5 种普通敌人 + 1 精英 + 1 Boss、15 分钟或 20 波一局、8–12 张升级卡、1 种局外货币。先把“移动—自动攻击—掉落—升级—死亡结算”跑出 60 秒可玩切片，再扩内容。

### 1.3 内容结构

| 模块 | 数据化建议 | 设计注意 |
|---|---|---|
| 武器 | `WeaponData` Resource：伤害、冷却、弹道、穿透、范围、目标数、击退、进化目标 | 武器要有清晰“手感身份”；进化条件要可读（满级武器 + 指定被动等） |
| 被动/属性 | 伤害、攻速、冷却缩减、投射物数量、移速、最大生命、护甲、拾取范围、暴击、幸运 | 小心乘算爆炸；给每类加成设软/硬上限 |
| 升级抽卡 | 升级池权重表 + 稀有度 + 重随/跳过次数 | 至少 3 选 1；池子要被“已持有/已满级/前置条件”过滤；ban/pick 逻辑放数据层 |
| 敌人 | 普通/快速/坦克/远程/自爆/精英/Boss；HP、速度、伤害、掉落、cost、行为脚本 | 远程与自爆需要单独预警/弹道可读性；Boss 有阶段变化 |
| 波次/生成 | `WaveTable` 或时间曲线：生成间隔、批量、敌人组合、精英时间、Boss 时间 | 让生成器按“威胁预算”而不是按固定个数；给玩家留出拾取和喘息窗口 |
| 地图/场景 | 2D 俯视角；可选 1 张固定 + 1 张程序生成 | 边界、障碍、可破坏物、拾取物；如果做 9 张图，优先复用规则而不是手做关卡 |
| 局外成长 | 金币、永久属性、角色/武器/关卡解锁、成就、图鉴、难度档 | 给免费重置/退款（VS 允许 free refund power-ups）；避免早期 meta 数值碾压导致单局无挑战 |
| 音频/视觉反馈 | 命中闪白、击退、伤害数字、粒子、屏幕震动、音效、BGM | 爽感靠 juice，但必须有“伤害数字数量上限/特效质量档”防止后期卡顿和糊屏 |

### 1.4 公开设计拆解文章 / 视频

| 资料 | 来源 / 作者 | 日期 | 核心内容 | 本次核验 |
|---|---|---|---|---|
| [Vampire Survivors–like — Wikipedia](https://en.wikipedia.org/wiki/Vampire_Survivors%E2%80%93like) | Wikipedia | 持续更新 | 类型定义、Magic Survival→VS 源流、Brotato/HoloCure/20 Minutes Till Dawn 等；2026-05 Valve 把 Steam 类型标签命名为 Bullet Heaven；Rock Paper Shotgun 对模仿者可读性的批评 | 已核验（2026-12-27 抓取） |
| [Vampire Survivors — Wikipedia](https://en.wikipedia.org/wiki/Vampire_Survivors) | Wikipedia | 持续更新 | 2021-12 抢先体验、2022-10 正式发行、Bafta 最佳游戏、各平台与 DLC 历程 | 已核验 |
| [Vampire Survivors: how developers used gambling psychology to create a Bafta-winning game](https://theconversation.com/vampire-survivors-how-developers-used-gambling-psychology-to-create-a-bafta-winning-game-203613) | Peter Howell（University of Portsmouth）/ The Conversation | 2023-04-14 | 赌博心理学视角：近失效应、可变奖励、多层奖励、能力/自主/心流；30 分钟成功线；2023 年时 49 个角色；免费重置升级；可选广告 | 已核验（正文抓取） |
| [Vampire Survivors Developer on Its Design & Sudden Success](https://80.lv/articles/vampire-survivors-developer-on-its-design-sudden-success/) | Gloria Levine / 80.lv | 2023-07-21 | 介绍 Noclip 纪录片：Luca Galante 谈设计、内容、DLC、暴红；团队后来刻意“降级”美术以复刻初版观感 | 已核验（正文抓取） |
| [The Making of Vampire Survivors — Documentary](https://www.youtube.com/watch?v=XQVdR8mJrds) | Noclip（YouTube） | 2023-07-17（索引日期，未核验） | 创作者纪录片，第一手开发故事 | 标题已用 YouTube oEmbed 核验 |
| [Vampire Survivors–a cheap, minimalistic indie game–is my game of the year](https://arstechnica.com/gaming/2022/10/vampire-survivors-a-cheap-minimalistic-indie-game-is-my-game-of-the-year/) | Ars Technica | 2022-10-20 | 极简操作 + 低成本为何能成为年度游戏级体验（评论/体验向） | 已核验（标题/HTTP） |
| [Design space and Vampire Survivors](https://www.youtube.com/watch?v=I4kXiXEuEmA) | Alex Pine（YouTube） | 索引显示 2023-02-25（未核验） | 把 VS 放进设计空间里分析（视频论文） | 标题已用 oEmbed 核验 |
| [Designing Vampire Survivors: An Investigative Review](https://www.youtube.com/watch?v=zzGRMFuXcYU) | Pixel Soup - The Indie Game Detective（YouTube） | 未核验 | 调查式设计评论 | 标题已用 oEmbed 核验 |
| [Studying the Success of Vampire Survivors — Dissecting Design](https://www.youtube.com/watch?v=pXBkJN_5PGM) | Game Wisdom（YouTube） | 索引显示 2022-03-08（未核验） | 成功要素与设计拆解 | 标题已用 oEmbed 核验 |
| [How to Make a Game Like Vampire Survivors (With AI)](https://www.summerengine.com/blog/make-a-game-like-vampire-survivors) | Summer Engine 官方博客（商业产品，注意立场） | 未核验 | 五系统拆解：自动武器、波次生成、XP 与升级、升级抽卡、武器进化；主张从模板开始用 AI 改 | 已核验（页面抓取）；属营销内容，观点仅作参考 |
| [Vampire Survivors Steam 页面](https://store.steampowered.com/app/1794680/Vampire_Survivors/) | poncle / Steam | 正式发行 2022-10-20 | 官方玩法描述、新手提示（先拿 2–3 把攻击武器但优先升满一把；PowerUps 可免费退款多试流派） | 已核验（Steam API） |
| [Brotato — Wikipedia](https://en.wikipedia.org/wiki/Brotato) | Wikipedia | 持续更新 | 波次式变体；2022 抢先体验、2023 正式发行；2025 年销量破 1000 万 | 已核验（摘要） |
| [Why 1M People Are Playing Brotato](https://www.theatlantic.com/ideas/archive/2023/03/brotato-video-game-potato-vampire-survivors/673405/) | The Atlantic | 2023-03-16（HN 记录） | 分析 Brotato 的易上手与波次节奏 | **未验证**（本次抓取失败：连接中止/HTTP 403，仅 HN 索引） |
| [The Fast Life and Fiery Death of Vampire Survivors Games](https://bottomfeeder.substack.com/p/the-fast-life-and-fiery-death-of) | Bottom Feeder（Substack） | 2023-08-09（HN 记录） | 类幸存者大量涌现与快速淘汰的生态观察 | **未验证**（TLS 连接失败，仅 HN 索引） |
| [Your First 2D GAME From Zero in Godot 4 **Vampire Survivor Style**](https://www.gdquest.com/library/first_2d_game_godot4_vampire_survivor/) / [YouTube](https://www.youtube.com/watch?v=GwCiGixlqiU) | GDQuest | 未核验 | 免费 Godot 4 类幸存者入门教程（Gatreh 等仓库即基于此扩展） | 页面与视频标题已核验 |
| [Create a Complete 2D Survivors Style Game in Godot 4](https://www.udemy.com/course/create-a-complete-2d-arena-survival-roguelike-game-in-godot-4/) | Firebelley Games / Udemy | 未核验 | 付费课程；migalvalm、ukagaka、sh-cho、NachoKai 等仓库均为课程代码/复现 | 链接已核验（HTTP 200 与课程标题）；价格/内容未核验 |

**拆解要点总结（跨资料）**：

- **操作极简 + 决策密集**：移动一个维度，升级一个维度；让“走位聚怪”与“升级选卡”成为两类决策。
- **节奏波浪**：舒适割草 → 压力上升 → 宝箱/升级/进化爆发 → 新压力；VS 用 30 分钟一局承载这个节奏。
- **奖励分层**：局内（金币、XP、宝箱）→ 局外（PowerUps、角色/武器、成就）→ 社交/挑战（难度、排行榜、DLC），让失败也有价值。
- **可读性与爽感平衡**：伤害数字、粒子、屏幕震动提升爽感，但要给上限、降透明度或质量档，否则后期看不见玩家。

### 1.5 GitHub 上 Godot 4 类幸存者参考实现（按 star 排序 Top 9）

搜索关键词：`godot survivor`、`vampire survivors godot`、`horde survival godot`、`bullet heaven godot`、`roguelite godot`、`survivors-like godot`、`godot mcp` 等；按 star 排序后筛掉非 Godot 4 或非类幸存者项目。  
**口径说明**：`antwxne/CAU_Napoleon_Game`（25★）的 `Game/project.godot` 为 `config_version=4`（Godot 3）、无 LICENSE，不计入 Godot 4 名单；非 Godot 项目（Unity/raylib 等）另列。**没有 LICENSE 的仓库默认保留所有权利，只能读代码学习，不能直接复制进项目。**

| # | 仓库 | Star | 实测 Godot 版本 | 最近 push | 许可证 | 能借鉴什么 / 评价 |
|---|---|---|---:|---|---|---|---|
| 1 | [DarkRewar/SurvivorsStarterKit](https://github.com/DarkRewar/SurvivorsStarterKit) | 114 | 4.6（C#） | 2026-04-27 | MIT（`LICENCE.md`） | 星标最高的 Godot 4 类幸存者 starter kit。含玩家移动/属性/技能、敌人与 Boss 生成/属性、成长曲线、玩家/敌人升级、最小 UI；4 个玩家技能 + 5 种敌人。**注意用 Godot 4.6 .NET/C# 版打开，README 提醒首次导入可能崩一次、重启即可**；纯 GDScript 团队需移植。 |
| 2 | [Mocas-12/no-survivor-game](https://github.com/Mocas-12/no-survivor-game) | 37 | 4.7 | 2026-11-09 | MIT | 完成度与文档最好的 GDScript 参考之一：三幕科幻割草、6 主武器、54 模块卡、3 起始机体、6 元素 10 种反应、分支进化、Boss 多阶段；有中文 README、`docs/FULL-COMBAT-REDESIGN.md`、浏览器导出；自动化 8 个套件 632 条断言。适合学习“内容量 + 文档 + 验证 + 发布纪律”。 |
| 3 | [migalvalm/vampire-survivors-clone](https://github.com/migalvalm/vampire-survivors-clone) | 28 | 4.0 | 2023-04-18 | MIT | Firebelley Udemy 课程完整跟练代码（`config/name` 为 `2DSurvivorsCourse`），无 README，2023 年后未更新。结构经典（scenes/scripts/resources/shaders），适合快速读基础实现；注意 Godot 4.0 API 与现代 4.8 的差异。 |
| 4 | [ukagaka/vampire-survivors-test](https://github.com/ukagaka/vampire-survivors-test) | 24 | 4.2 | 2024-04-03 | 无 LICENSE | 同一 Udemy 课程代码，含 `addons`、`export_presets.cfg`，结构比第 3 名多一层插件；无许可证，**只能学习不能复用**；适合看 4.2 工程布局。 |
| 5 | [coderKillo/FactorySurvivorsGame](https://github.com/coderKillo/FactorySurvivorsGame) | 11 | 4.2 | 2025-06-04 | MIT | 幸存者 + 塔防 + Factorio 元素（Melt Them All）；有 `ATTRIBUTION.md`、`release_notes.md`、Shader/VFX/自动加载拆分。适合看“混合玩法 + 署名/发布记录”的工程组织，以及系统分层（Entities/Systems/Autoload/GUI/Shader）。 |
| 6 | [sh-cho/godot-survivor-tutorial](https://github.com/sh-cho/godot-survivor-tutorial) | 10 | 4.2 | 2024-07-17 | 无 LICENSE | 基于 Firebelley 课程的极简教程工程，带 GitHub Pages 在线试玩（`sh-cho.github.io/godot-survivor-tutorial/`）；无许可证，仅适合当最小学习样例。 |
| 7 | [NachoKai/arena-survivors](https://github.com/NachoKai/arena-survivors) | 10 | 4.4 | 2026-03-08 | 无 LICENSE | Firebelley 课程 + 个人扩展，545 个文件，工程较完整；但无 LICENSE、无 README，复用前需联系作者；可作为 4.4 项目结构与内容量参考。 |
| 8 | [Gatreh/vampire-survivors-clone](https://github.com/Gatreh/vampire-survivors-clone) | 9 | 4.2 | 2024-08-26 | 无 LICENSE | 在 GDQuest 教程基础上重构扩展（weapons/enemies/items/effects/levels），README 说明目标是“做成完整游戏的可扩展结构”。适合看 GDQuest 之后的第二层扩展怎么拆；无许可证。 |
| 9 | [Valks-Games/AvoidTheEnemies](https://github.com/Valks-Games/AvoidTheEnemies) | 6 | 4.1（C#） | 2026-02-16 | MIT | 学习型项目（对标 VS + Halls of Torment），已有 XP 条、卡牌 UI、敌人互推、随时间增强难度、升级暂停；但**仓库已 archived**（README 说与 CSharpGodotTools/Template 不同步），路线图中的卡牌效果/掉落吸附等未完成。可看 C# 版实现思路，不要当完整模板。 |

> 说明：按 star 严格排序并核实 Godot 4 版本后，共找到 **9 个**符合条件且 ≥6★ 的仓库（已剔除 Godot 3 的 `antwxne/CAU_Napoleon_Game`）。10★ 之后几乎都是 <5★ 的学习仓库（如 `Marcin-Lach/javsc` 5★、`murparreira/vampire-survivors-clone-godot-4` 4★、`zhtsu/DemoSurvivors` 4★，未逐一实测版本）；再往下就是下面的低星高价值清单。


#### 低星但高参考价值（0★–2★，更贴近 2026 年的 AI + bot 工程实践）

| 仓库 | Star | 实测版本 | 最近 push | 许可证 | 为什么值得看 |
|---|---:|---|---|---|---|
| [notAnKy/riftbound-survivors](https://github.com/notAnKy/riftbound-survivors) | 2 | 4.7 | 2026-09-10 | GPL-3.0 | Brotato-like：20 波 + 波间商店、11 武器 5 类 4 阶、25 道具、6 幸存者、9 敌人 + 2 Boss、6 危险等级；有 `ARCHITECTURE.md`、`tests`、导出配置；**所有 sprite 由仓库内脚本生成**。GPL-3.0 有强 copyleft，闭源商业项目不要直接搬代码。 |
| [euuuuuuan/hordecaller-public](https://github.com/euuuuuuan/hordecaller-public) | 0 | 4.7 | 2026-07-30 | Apache-2.0（代码）；美术/音频以 `CREDITS.md` 分层为准 | **本次调研最推荐的工程/协作范式**：145 个 GUT 测试（29 个脚本）、headless 性能门禁（2000 敌人/300 帧/8.0ms 预算）、4096 槽 SoA + 空间哈希 + MultiMesh、173 个 `.tres` 内容定义、`tools/spritegen` 生成 69 张 sprite sheet、`tools/soundgen/gen.py` 生成全部 8 个音频、`CREDITS.md` 区分代码/媒体授权。README 还写明“未列入 CREDITS 的媒体不等于可自由使用”。 |
| [skytek-dotcom/godot-4-survivors-like-workbooks](https://github.com/skytek-dotcom/godot-4-survivors-like-workbooks) | 0 | 4.7.2（测试版本） | 2026-11-04 | MIT（代码）+ CC0-1.0（美术/音频） | 两本 Workbooks 共 11 章（0–10）的完成版工程：从空项目到玩家/追击敌人/自动武器/生命/XP/升级/数据驱动升级/波次 Boss/手感/压力测试/菜单/存档/双语/触屏/导出；每章带 `--headless --script res://tests/check_chNN.gd` 检查脚本；`make_art.py`/`make_sfx.py` 可重建资产；README 明说“在 AI 写作/编码工具协助下完成，全部在 4.7.2 跑过”。 |
| [youichi-uda/ai-survivors-starter-kit](https://github.com/youichi-uda/ai-survivors-starter-kit) | 0 | 4.6（4.6.2 上测试） | 2026-12-10 | MIT | 专为 AI 助手扩展设计的 starter：`AGENTS.md`/`CLAUDE.md` 项目地图与验证步骤、`NEXT_PROMPTS.md` 15 条可执行需求、13 条 headless 测试（数据检查 + 固定种子真实流程）、`tools/balance_report.gd` 自动跑 5 分钟出等级/击杀/敌人数、内容全为 `.tres`、无任何图片/音频文件（图形由代码绘制）；可选配合 Godot MCP Pro（付费工具单独购买）。 |
| [nykadamec/nightfall](https://github.com/nykadamec/nightfall) | 0 | 4.8（README 固定 4.8-beta3） | 2026-11-18 | MIT（代码）+ CC0-1.0（美术，README 声明；GitHub 识别为 NOASSERTION） | 等距 2D 哥特幸存者 + 模块化模板：程序生成等距墓地、`PoolManager` 预热对象池、`.tres` 数据驱动（WeaponData/EnemyData/WaveTable/PassiveData）、三卡升级（含重随/跳过）、`ConfigFile` 持久化、31 个 headless CI 测试套件、`AGENTS.md`、`docs/`；适合直接研究“模板 + 测试 + bot 文档”。 |
| [SummerEngine/template-2d-vampire-survivor-roguelike](https://github.com/SummerEngine/template-2d-vampire-survivor-roguelike) | 0 | 4.6 | 2026-11-09 | MIT | 面向 Summer Engine（商业 AI 游戏平台）的类幸存者模板：4 种自动武器（追踪导弹、弹墙、环绕锯片、连锁闪电）、三选一 11 种可叠加升级、3 种敌人、每 2 分钟一个可缩放 Boss、双角色、触屏摇杆；武器为 `WeaponDef` 资源；可读 `art-bible` 与模板结构，但运行需要 Summer Engine（非纯原版 Godot 工作流，谨慎评估）。 |

#### 跨引擎/非 Godot 开源参考（玩法与性能思路）

| 仓库 | Star | 最近 push | 许可证 | 用途 |
|---|---:|---|---|---|
| [matthiasbroske/VampireSurvivorsClone](https://github.com/matthiasbroske/VampireSurvivorsClone) | 288 | 2024-04-29 | MIT | Unity C# 从零实现的 VS 类移动端游戏；可对拍照搬系统设计，不能直接搬代码到 Godot |
| [bones-ai/c-blob-survival](https://github.com/bones-ai/c-blob-survival) | 187 | 2026-10-22 | MIT | C + raylib 的极简高密度割草；适合研究“几千敌人”时哪些逻辑该下沉到数据/数组 |
| [ptidejteam/ecs-survivors](https://github.com/ptidejteam/ecs-survivors) | 71 | 2026-02-04 | GPL-3.0 | Flecs ECS + raylib 的类幸存者，配套博客系列；适合学习 ECS 组织方式（非 Godot） |
| [Mnilax/poketide](https://github.com/Mnilax/poketide) | 144 | 2026-12-20 | NOASSERTION | 浏览器原生 JS 的 open-source auto-battler（1000+ 生物、30 分钟 run、可 fork）；适合看内容规模与“可 fork 模板”设计；许可证需自查 |
| [LandChaunax/mass-vamp-like](https://github.com/LandChaunax/mass-vamp-like) | 10 | 2026-08-10 | 无 LICENSE | 用 Mass 框架实现成千上万敌人的指南/示例（C++）；架构思路可借鉴，无许可证不能复用代码 |

### 1.6 Awesome Godot 与教程生态

- **[Calinou/awesome-godot](https://github.com/Calinou/awesome-godot)**：11,154★，CC-BY-4.0，最近 push 2026-11-09，是 Godot 社区最权威的精选列表（插件、项目、模板、教程、编辑器支持等）。**本次对 README 做了关键词检索（roguelike/survivor/bullet heaven/arena/horde/twin-stick）：没有找到正宗的“类幸存者”条目**；roguelike 相关仅出现 `DungeonTemplateLibrary-Godot`（地下城生成）等零散项目。结论：类幸存者参考实现不能只靠 Awesome Godot，需要用 GitHub 关键词和 topic 直接搜。
- **可用的 GitHub 搜索入口**（本次验证有效的关键词）：`godot survivor`、`godot survivors`、`survivors-like godot`、`godot vampire`、`godot horde`、`bullet heaven godot`、`godot bullet heaven`；topics：`topic:godot topic:survivors-like`、`topic:godot topic:bullet-heaven`（这两个 topic 下项目较少但更精准）、`topic:godot topic:roguelike`（偏传统回合制 roguelike，注意区分）。
- **GDQuest 入门教程**：<https://www.gdquest.com/library/first_2d_game_godot4_vampire_survivor/>，视频 <https://www.youtube.com/watch?v=GwCiGixlqiU>（标题已核验：`Your First 2D GAME From Zero in Godot 4 **Vampire Survivor Style**`，GDQuest）。`Gatreh/vampire-survivors-clone` 是在此教程上继续重构扩展的实例。
- **Firebelley Udemy 课程**：<https://www.udemy.com/course/create-a-complete-2d-arena-survival-roguelike-game-in-godot-4/>（HTTP 200，课程标题 `Create a Complete 2D Survivors Style Game in Godot 4`；价格/内容未核验）。`migalvalm`、`ukagaka`、`sh-cho`、`NachoKai`、`DevJac` 等仓库都是该课程代码/复现，说明它是英语社区 Godot 类幸存者的主要教学来源之一。

---

## 2. AI 生成游戏美术

### 2.1 工具链与工作流

**开源核心栈（生成 / 训练 / 像素编辑 / 导入）：**

| 环节 | 工具 | 说明 |
|---|---|---|
| 生成后端 / 工作流 | ComfyUI（节点图 + API）、AUTOMATIC1111 WebUI（传统 SD WebUI）、InvokeAI；模型：SD 1.5 / SDXL / FLUX.1 / FLUX.2 | ComfyUI 可保存工作流 JSON 并复现；A1111 插件生态大但更新放缓；Flux 官方仓库提供 FLUX.1/FLUX.2 推理参考，**模型权重另有许可证**，商用前看模型页 |
| 像素风 LoRA | Hugging Face `nerijs/pixel-art-xl`（SDXL，2023） | 674 likes / 44,942 downloads，许可证 `creativeml-openrail-m`；模型卡明确建议：**输出缩小 8 倍（Nearest Neighbors）得到像素感**，并使用固定 VAE 避免伪影。2023 年的 SDXL LoRA，对新模型/新风格不一定够用 |
| 训练自己的风格 LoRA | `ostris/ai-toolkit`、`bmaltais/kohya_ss`、`kohya-ss/sd-scripts` | 用 20–100 张统一风格/透明背景/固定像素网格的图训练小 LoRA，保证角色/UI 风格一致 |
| 像素画编辑 | **Aseprite**（付费，源码可用）、**LibreSprite**（GPL-2.0 免费分支）、**Piskel**（Apache-2.0 网页）、**Pixelorama**（MIT，Godot/GDScript 开发） | Aseprite 有 Lua 脚本/CLI，适合批量导出/切帧；LibreSprite 免费且兼容 `.aseprite`；Piskel 零安装；Pixelorama 开源可脚本化 |
| AI ↔ 像素编辑器 | `aseprite-mcp`（MCP）、`aseprite-ai-artist`（MCP + skills） | 让编码 agent 直接操作已打开的 Aseprite：画、看结果、做动画、导出；也可让 bot 写脚本批量导出 |
| Godot 导入 | `godot-aseprite-wizard`、`godot-4-importality` | 把 `.aseprite`/`.pxo`/精灵表导入为 `SpriteFrames`、`AnimatedSprite2D`、`AnimationPlayer`，避免手切帧 |

**推荐工作流（偏 2D 像素/小团队 + bot）：**

1. **统一美术圣经（art bible）**：先定画布尺寸（如 16×16/32×32/64×64）、角色高度、描边、色板（例如 16–33 色封闭调色板）、光照方向、UI 字体；写进 `docs/art-bible.md`，生成和人工都按它验收。
2. **概念/单体素材生成**：用 ComfyUI + SDXL（+ `pixel-art-xl`）或 FLUX.2，固定 seed 批量出 4–8 个变体；保存 prompt、negative prompt、seed、模型/ LoRA 版本、工作流 JSON 到 `tools/gen/` 或 `assets_src/`。**不要让模型直接产出整张多帧 sprite sheet 当作最终资产**（帧间一致性、透明边缘、像素网格都容易崩）。
3. **像素化后处理**：最近邻缩小 8×（pixel-art-xl 模型卡做法）→ 限制色板 → 清理半透明/杂边 → 对齐像素网格 → 在 Aseprite/LibreSprite 里重画轮廓、修手、补阴影。工具：Aseprite 的 palette/indexed 模式、LibreSprite、Pixelorama。
4. **动画与导出**：在 Aseprite 做 4–8 帧的待机/行走/攻击/受击/死亡，导出 sprite sheet 或 `.aseprite`；Godot 用 `godot-aseprite-wizard` 或 `godot-4-importality` 导入。也可以让 `aseprite-ai-artist` 一类的 MCP 在 agent 循环里“画 → 截图看 → 再改”。
5. **验收与记录**：每个资产在 `LICENSES.md`/`CREDITS.md` 记录来源、许可证、生成工具/模型/seed/prompt、后处理脚本、最终文件 hash。未经人工确认的 AI 中间图放 `_wip/`，不要进入导出包。

**风险提示：**

- **模型/权重许可证**不是同一件事：ComfyUI/A1111 是代码许可证（GPL/AGPL），SDXL 权重、Flux 权重、LoRA 各有自己的许可（如 `creativeml-openrail-m` 有使用限制）；发布前逐个核对。
- **版权与可版权性**：AI 生成图像在不同法域的可版权性不同；不要生成明显模仿在世艺术家或现有 IP（宝可梦、吸血鬼幸存者角色等）的素材；商业发行前做一次 IP 审查。
- **平台规则**：Steam/itch 等对 AI 生成内容可能有披露/审核要求（本次未核验具体条款），上架前查最新政策并保留生成证据。
- **一致性**：扩散模型不擅长透明背景、固定像素网格、多帧一致和 UI 九宫格；后期人工/Aseprite 修正是必要成本，不要按“一键生成整套游戏美术”排期。

### 2.2 免费/低风险资产来源与许可证

| 来源 | 链接 | 许可证 | 能用来干什么 / 注意 |
|---|---|---|---|
| **Kenney.nl** | <https://kenney.nl/assets> | **CC0 1.0**（已核验资产页，如 Roguelike/RPG pack 标明 CC0 License，1,700 assets 16×16） | 2D/3D/UI/音效/字体等海量素材，免署名可商用；适合原型占位和最终小游戏美术；仍建议在 `CREDITS.md` 记录来源 |
| **OpenGameArt.org** | <https://opengameart.org/> | **逐素材标注**：CC0、CC-BY 3.0/4.0、CC-BY-SA、GPL、OGA-BY 等（已核验 FAQ 片段） | 老牌免费素材站；每个素材的许可证不同，必须逐条看；OGA FAQ 建议 credit 格式：`[asset] by [author] licensed [license(s)]: [url]` |
| **itch.io Asset Packs** | <https://itch.io/> | **逐包许可证**（常见 CC0、CC-BY、自定义商用许可，也有付费包） | 独立开发者活跃的市场，风格现代、像素包多；itch.io 不是统一许可库，下载前读每个 pack 的 License/README；保留购买凭据或免费下载页面快照。注：itch.io 首页/Chiptone 页面本次直接抓取均返回 403（风控），**未直接核验页面内容**，站点与页面链接来自公开资料 |
| **Aseprite / LibreSprite / Piskel / Pixelorama 自带模板/示例** | 对应 GitHub 仓库 | 各自软件许可证（见上表） | 只作 UI/工具学习，不要误把示例美术当 CC0 商用 |
| **Freesound / OpenGameArt 音频区** | 见第 3 节 | CC0 / CC-BY / CC-BY-NC 等 | 音效/音乐素材；CC-BY 必须署名，CC-BY-NC 不可商用 |

> 许可证选择建议：代码用 MIT/Apache-2.0（注意 GPL 传染性）；素材首选 CC0，其次 CC-BY（署名）；**避免 CC-BY-NC、CC-BY-SA 与闭源商业游戏混用**，除非你愿意遵守其条款。所有许可证全文放 `licenses/` 目录并在 `LICENSES.md` 中引用。

### 2.3 GitHub 上「AI 生成 2D / 像素美术 / 游戏资产」代表仓库

| 仓库 | Star | 最近 push | 许可证 | 一句话用途 / 评价 |
|---|---:|---|---|---|
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)（原 `comfyanonymous/ComfyUI`） | 153,318 | 2026-12-27 | GPL-3.0 | 节点式扩散模型工作流/API/后端，可把“生成—去背—缩放—批量导出”做成可复现工作流；当前最活跃的本地生成基础设施（另有 `Comfy-Org/ComfyUI-Manager` 17,193★ 管插件）。 |
| [AUTOMATIC1111/stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | 165,534 | 2026-03-02 | AGPL-3.0 | 最经典的 Stable Diffusion WebUI，教程/插件生态最大；但约 9 个月无 push，新项目更建议 ComfyUI 或评估维护中的分支。 |
| [black-forest-labs/flux2](https://github.com/black-forest-labs/flux2)（FLUX.1 见 [flux](https://github.com/black-forest-labs/flux)） | 2,955（flux 26,113） | 2026-03-12（flux 2025-07-31） | Apache-2.0（代码） | FLUX.2 / FLUX.1 官方推理代码，用于高质量文生图/图像编辑；模型权重许可见各自 Hugging Face 页面，不等于 Apache-2.0。 |
| [ostris/ai-toolkit](https://github.com/ostris/ai-toolkit) | 12,994 | 2026-12-26 | MIT | 当前活跃的扩散模型 LoRA/微调训练工具，适合用自家像素素材训练统一风格的像素 LoRA（同类的 `kohya_ss` 12,700★、`sd-scripts` 7,316★ 也活跃）。 |
| [with-pebbly/aseprite-ai-artist](https://github.com/with-pebbly/aseprite-ai-artist) | 925 | 2026-12-13 | MIT | 给编码 agent 用的 MCP server + skills：在已打开的 Aseprite 里画像素画、观察结果、做动画并导出；比“生成一堆图再人工挑”更贴近 agent 闭环。 |
| [diivi/aseprite-mcp](https://github.com/diivi/aseprite-mcp) | 1,291 | 2026-12-21 | MIT | Aseprite API 的 MCP server，可用自然语言/代码批量编辑 sprite、图层、帧；适合让 bot 自动做切帧/调色板/导出。 |
| [KaliYuga-ai/Pixel-Art-Diffusion](https://github.com/KaliYuga-ai/Pixel-Art-Diffusion) | 384 | 2023-04-11 | 无 LICENSE | 早期像素画扩散模型研究（Jupyter）；2023 年后不活跃、无明确许可证，**只适合阅读论文/思路，不建议商用复用**。 |
| [comfyanonymous/ComfyUI-Manager] → 实际仓库 [Comfy-Org/ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager) | 17,193 | 2026-12-27 | GPL-3.0 | ComfyUI 插件管理器，安装/升级自定义节点；团队协作时用它固定节点版本清单。 |

**模型/权重资源（非 GitHub，但更直接相关）：**

| 资源 | 指标（2026-12-27） | 许可证 | 说明 |
|---|---|---|---|
| [nerijs/pixel-art-xl](https://huggingface.co/nerijs/pixel-art-xl) | 674 likes / 44,942 downloads；最后修改 2023-11-09 | `creativeml-openrail-m` | SDXL 像素风 LoRA，instance prompt 为 `pixel art`；模型卡建议缩小 8 倍最近邻、固定 VAE；适合 SDXL 工作流，Flux 不适用 |
| [stabilityai/stable-audio-open-1.0](https://huggingface.co/stabilityai/stable-audio-open-1.0) | 2,262 likes / 20,964 downloads；最后修改 2025-06-19 | `stable-audio-community`（gated，需登录同意） | 开放权重文生音频模型，可本地生成环境音/短音乐；商用条款看 `LICENSE.md` |
| [stabilityai/stable-audio-open-small](https://huggingface.co/stabilityai/stable-audio-open-small) | 437 likes / 22,209 downloads；最后修改 2026-11-05 | `stability-ai-community`（gated） | 更小的开放权重音频模型，2026 年仍更新；适合本地实验 |

**像素编辑软件仓库（基础工具）：**

| 工具 | Star | 最近 push | 许可证 | 评价 |
|---|---:|---|---|---|
| [aseprite/aseprite](https://github.com/aseprite/aseprite) | 41,839 | 2026-12-23 | 专有/源码可见（EULA；非 OSI 开源） | 像素画+动画行业标准，Lua 脚本/CLI 强；收费（Steam/itch 购买），免费试用版不能保存；源码可见可自编译 |
| [LibreSprite/LibreSprite](https://github.com/LibreSprite/LibreSprite) | 9,113 | 2026-12-25 | GPL-2.0 | Aseprite 最后 GPLv2 提交的免费分支，兼容 Aseprite 工作流，预算为零时首选 |
| [piskelapp/piskel](https://github.com/piskelapp/piskel) | 13,114 | 2026-12-22 | Apache-2.0 | 网页版像素/精灵动画工具，零安装、适合快速改图/教学 |
| [Orama-Interactive/Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | 11,599 | 2026-12-26 | MIT | 用 Godot/GDScript 写的开源像素画工具，支持 Windows/Web；可脚本化，与 Godot 项目同源 |
| [viniciusgerevini/godot-aseprite-wizard](https://github.com/viniciusgerevini/godot-aseprite-wizard) | 1,418 | 2026-11-11 | MIT | Godot 编辑器插件：导入 Aseprite 动画到 AnimationPlayer/AnimatedSprite/SpriteFrames |
| [nklbdev/godot-4-importality](https://github.com/nklbdev/godot-4-importality) | 554 | 2026-03-21 | MIT | 通用光栅图形/动画导入插件，支持 Aseprite 等格式 |

---

## 3. AI 生成音效与音乐

### 3.1 免费/离线音效工具与仓库

| 工具/仓库 | Star | 最近 push | 许可证 | 能用来干什么 / 评价 |
|---|---:|---|---|---|
| [jsfxr](https://github.com/grumdrig/jsfxr) / 在线 [sfxr.me](https://sfxr.me/) | 285 | 2023-05-04 | Unlicense | 经典 sfxr 的 HTML5/JS 移植，在线即用，可导出 WAV，适合跳跃/射击/拾取/爆炸等 8-bit 短音效；代码可嵌入 web 工具或批量生成；在线页已核验（标题 `jsfxr - 8 bit sound maker and online sfx generator`）。 |
| [bfxr2](https://github.com/increpare/bfxr2) / 在线 [bfxr.net](https://www.bfxr.net/) | 391 | 2026-12-15 | MIT | bfxr 的 JavaScript 重写版，在线 bfxr.net 已核验可开；生成参数比 jsfxr 多，适合批量试听挑音色；活跃维护。 |
| [bfxr（原版）](https://github.com/increpare/bfxr) | 1,038 | 2025-04-17 | 无 LICENSE | Flash/AIR 时代经典；仓库是 ActionScript，已不是推荐使用方式，新项目用 bfxr2 代替。 |
| [sfxr（DrPetter C++ 原版）](https://github.com/grimfang4/sfxr) | 319 | 2022-02-25 | 无 LICENSE | sfxr 的 C++ 源码（原始算法参考）；许可不明，只读算法思路，不直接搬代码。 |
| [sfxr-qt](https://github.com/agateau/sfxr-qt) | 98 | 2024-06-23 | MIT | Qt 桌面移植，离线批量生成；适合 Windows 本地工具。 |
| [godot-sfxr](https://github.com/tomeyro/godot-sfxr) | 208 | 2023-09-18 | MIT | Godot 编辑器插件，添加 `SfxrStreamPlayer` 节点，在编辑器里直接生成/播放 sfxr 音效。 |
| [gdfxr](https://github.com/timothyqiu/gdfxr) | 201 | 2024-08-21 | MIT | Godot 的 sfxr 编辑器插件，可在编辑器内调参数并保存音效；更新比 godot-sfxr 晚，推荐先试。 |
| **ChipTone**（SFB Games） | — | — | 免费网页工具 | 知名的网页版游戏音效/短音乐生成器；页面 <https://sfbgames.itch.io/chiptone> 本次抓取被 Cloudflare 403，**链接未验证**，请自行搜索确认。 |
| [Freesound](https://freesound.org/) | — | — | 逐条 CC（CC0 / CC-BY / CC-BY-NC 等） | 协作式 CC 音频库，Wikipedia 称 2026-08 已有 70 万+ 音效/采样，提供 REST API；逐条看许可证，CC-BY 需署名，CC-BY-NC 不可商用；FAQ 中已有 GenAI 训练偏好相关条目（使用前也遵守上传者偏好）。 |
| [OpenGameArt](https://opengameart.org/) | — | — | CC0 / CC-BY / CC-BY-SA / GPL 等 | 音乐与音效都有，逐条核验；配合 OGA FAQ 的署名格式。 |

**Godot 内生成/管理建议**：`gdfxr`/`godot-sfxr` 直接生成的参数可保存为 `.tres` 资源；批量生成可写 GDScript/Python 调用 sfxr 算法，把参数 JSON 一并入库，方便重生成和审计。音效统一做响度归一、切掉首尾静音、限制同时播放数（用到再播，不要 100 个敌人同时播同一 AudioStreamPlayer）。

### 3.2 AI 音乐 / 音效工具公开现状（截至 2026-12-27）

> 以下为技术与公开信息整理，**不构成法律意见**；AI 音乐服务的商用授权、地区可用性和订阅条款变化很快，使用前务必读官网最新 ToS 并保存截图/版本记录。

| 服务 | 当前可访问性 | 公开现状（来源与核验程度） | 对独立游戏团队的意义 |
|---|---|---|---|
| **Suno**（<https://suno.com/>） | 官网 HTTP 200（标题 `Suno \| AI Music Generator`） | Wikipedia 摘要（已核验）：2026-09 推出 v6 模型家族，称与 Warner Music Group、BMG、Believe 等行业伙伴合作开发；截至 2026-09 已与 WMG、BMG 和解并签授权，UMG 和 Sony 仍是原告，并于 2026-09 提起第二次诉讼把 v6 纳入；2026 年发生的数据泄露显示其抓取了多个音频/歌词/播客来源作训练数据。Google News RSS 另有 2026-09-09 Reuters 标题“Suno releases new AI music models in partnership with Warner Music, BMG”、2026-12-12 MusicTech 等行业报道（标题已见，未逐篇核验）。 | 能用、但版权背景仍在重构；如果项目需要干净的商业发行链，**优先使用明确授权的素材/委托作曲，或仔细确认当前订阅计划允许的商用范围与输出归属**，不要把“AI 生成”当作无版权风险的保证。 |
| **Udio**（<https://www.udio.com/>） | 官网 HTTP 200（标题 `Udio \| AI Music Generator - Official Website`） | Wikipedia 摘要：2024-04-10 公测，创始团队来自 Google DeepMind，曾获 a16z 等投资；2025–2026 版权诉讼与授权重组并行。Google News RSS 2026 标题：2026-12-21 “Udio and Sony Seek More Time for AI Music Data in Copyright Lawsuit”、2026-12-07 独立音乐人起诉 Udio、2026-08-20 “Udio and GRAI License Swath of Patents from UMG-Backed Music IP Holdings”（仅标题，未逐篇核验）。 | 2026 年仍处于较高法律不确定性；不建议把核心 BGM 建立在 Udio 输出的独占性假设上。 |
| **Stable Audio**（<https://stableaudio.com/>） | 官网 HTTP 200（页面为 JS 应用，正文未提取到） | Stability AI 持续更新：Google News RSS 显示 2026-11-04 官方发布“Stable Audio: November 2026 Release Notes”、2026-12-16 “Introducing Signature Models”、2026-10-07 官方问答提到“Stable Audio 3.0 self-host/fine-tune”（均只有标题与来源，未逐篇打开）。开放权重：`stabilityai/stable-audio-open-1.0`（gated，`stable-audio-community`，2,262 likes）和 `stable-audio-open-small`（gated，`stability-ai-community`，2026-11-05 更新，437 likes）已在 Hugging Face API 核验。 | 有本地/开源权重选项，适合生成环境音乐/音效纹理并自行筛选；但开放权重是**社区许可证**（非 Apache/MIT），商用/再分发前逐条读 LICENSE，可能还有收入门槛/署名要求。 |

**更稳妥的音频路线**：短音效用 `jsfxr`/`bfxr2`/`gdfxr` 生成 + Freesound/OpenGameArt CC0 素材 + 手工调整；BGM 用 CC0/CC-BY 素材或委托作曲；AI 音乐作为“找灵感/做临时占位”的辅助，人声歌曲与高辨识旋律放 demo 里也要保留授权记录。

### 3.3 Godot 音频导入格式注意（官方文档已核验）

来源：<https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_audio_samples.html>（2026-12-27 抓取）。

- Godot 当前官方文档列出 **3 种音频导入格式：WAV、Ogg Vorbis、MP3**（未列出 FLAC/Opus 为可选导入）。
- 选择建议（文档原文）：
  - **WAV**：适合短、重复性高的音效；解码 CPU 轻，可同时播放数百个；占磁盘空间。可选 raw 或轻压缩 **IMA ADPCM / Quite OK Audio（QOA）**。
  - **Ogg Vorbis**：适合音乐、语音、长音效；压缩率更高，但解码更耗 CPU。
  - **MP3**：移动端/网页且 CPU 紧张时有用（多个压缩长音效同时播放）；同质量下文件比 Ogg 大，但解码 CPU 比 Ogg 低。
- 文档中的体积参考：WAV 16-bit 44kHz 单声道约 **88 KB/秒**；WAV IMA ADPCM 约 **22 KB/秒**；WAV QOA 约 **17 KB/秒**；Ogg Vorbis 96 kb/s 立体声约 **12 KB/秒**，128 kb/s 约 **16 KB/秒**；MP3 192 kb/s 立体声约 **24 KB/秒**。
- WAV 导入设置：`Force Mono`（立体声降单声道，体积约减半）、`Max Rate`、`Trim`（去掉首尾静音，避免播放延迟）、`Normalize`（峰值归一到 0 dB）、`Loop Mode`（`Detect from WAV` / `Disabled` / `Forward` / `Ping-Pong` / `Backward`）和循环采样点 `Loop Begin/End`；Ogg/MP3 也有对应导入选项。
- 实操注意：
  - 音效先 `Trim` 去头尾静音再 `Normalize`，否则 50–100ms 的静音会直接吃掉游戏手感。
  - 2D 定位音效通常保持单声道；BGM 用立体声 Ogg Vorbis；
  - WAV 可在导出时再压缩，源文件保留无损；BGM 不要用超长 WAV 占满仓库/包体；
  - 首次导入或资源变更后在项目目录跑 `godot --headless --path . --import`，再运行测试/导出；
  - 用命名规范（`sfx_`/`bgm_`）和 `AudioStreamPlayer` 池化/总线控制音量，避免运行时频繁 `load()`。

---

## 4. Godot + AI 工具链

### 4.1 Godot 4 当前稳定版本现状

2026-12-27 通过 GitHub Releases API 与官网下载页核验：

| 项目 | 值 |
|---|---|
| 当前稳定版 | **4.8-stable**，发布于 **2026-12-10**（下载页显示 `Godot Engine 4.8 x86_64 · 10 December 2026`，另有 .NET/C# 版同日期） |
| 上一稳定维护版 | **4.7.2-stable**（2026-08-18）；4.7.1（2026-07-14）、4.7（2026-06-18） |
| 其他主版本维护 | 4.6.3（2026-05-20）、4.5.2（2026-03-19）；3.6.3（2026-08-22，Godot 3 遗留线） |
| 官方仓库 | [godotengine/godot](https://github.com/godotengine/godot)：122,952★，MIT，最近 push 2026-12-22，28,145 forks |
| 官方下载（Windows） | <https://godotengine.org/download/windows/>（已核验） |
| 4.8 发布说明 | <https://godotengine.org/releases/4.8/>（已核验，标题 `Godot 4.8 – Putting all the pieces together`） |
| 稳定文档 | <https://docs.godotengine.org/en/stable/>（本次引用的音频/导出/CLI/版本控制页面均取自 stable） |

**版本选择建议：**

- 新项目用 4.8-stable 可以拿到最新修复与平台支持，但**部分插件尚未在 4.8 stable 上声明兼容**（如 gdUnit4 的 README 兼容表：v6.2.x 最高列到 4.7.1；master/v7.0.0 列出 4.7、4.7.1、4.8.dev7）。若测试基础设施很重要，**保守 pin 4.7.2-stable**，或给 4.8 的测试工具做一次兼容性验证后再升级。
- 无论选哪个版本：在 `README.md`/`VERSION.txt`/CI 里写死版本与 .NET 与否（GDScript 用标准版，C# 用 .NET 版）；不要用“最新版”这个模糊说法。
- `project.godot` 的 `config/features` 记录项目版本（本次实测样本：4.0、4.1、4.2、4.4、4.6、4.7、4.8）；从旧模板升级时先备份再改，4.0/4.1 项目大概率需要手工迁移 API。

### 4.2 GDScript AI 编码辅助 / Godot MCP 项目

搜索关键词：`godot mcp`、`godot mcp server`、`godot ai`、`godot ai assistant`、`gdscript ai`、`gdscript copilot`、`godot copilot`。以下为 2026-12-27 星标快照与真实能力摘要（来自 README/API，未逐个安装实测；**“成熟”基于活跃度与文档判断，不代表我跑过每个工具**）。

| 项目 | Star | 最近 push | 语言 / 许可证 | 最新 release | 能做什么 | 成熟度 / 评价 |
|---|---:|---|---|---|---|---|
| [Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp) | 7,378 | 2026-04-16 | JS/TS，MIT | 无 GitHub Release | 启动编辑器、运行项目、抓取调试输出、场景/节点/脚本基础操作；`npx @coding-solo/godot-mcp`，文档覆盖 Claude Code/Cline 等 | **星最高但活跃度中等**（约 8 个月无 push、76 open issues、无 release）；适合“启动/运行/读错误”的轻量用法，不是功能最全；Godot 4.4+ 的 UID 管理等有覆盖 |
| [hi-godot/godot-ai](https://github.com/hi-godot/godot-ai) | 4,381 | 2026-12-26 | GDScript + Python(uv)，MIT | v4.6.6（2026-12-26） | 连接 Claude Code/Codex/Cursor 等 MCP 客户端到运行中的 Godot 编辑器；建场景、改脚本、连信号、跑测试；要求 Godot **4.7+**；通过 Godot Asset Store 安装插件 | **最活跃、最像产品化的免费方案之一**；2026-04 才创建、8 个多月 4,381★，版本节奏快；重度使用需 `uv`；官方 demo `cyberpunk-hud-demo` 用它构建 |
| [yurineko73/Godot-MCP-Native](https://github.com/yurineko73/Godot-MCP-Native) | 920 | 2026-12-22 | GDScript，MIT | v1.0.9（2026-12-19） | 纯 Godot 原生 HTTP 实现的 MCP 插件，无需 Node.js；README 称 158 工具（节点/脚本/场景/编辑器/调试/项目），另带 `gdmcp` CLI 让 agent 渐进发现工具；支持 Claude 等 | **值得优先评估**：零外部依赖、工具面广、中文 README；插件内原生实现可能对 Godot 版本敏感，需锁定版本测试 |
| [youichi-uda/godot-mcp-pro](https://github.com/youichi-uda/godot-mcp-pro) | 662 | 2026-12-24 | GDScript，NOASSERTION（免费版 + 付费完整版） | v1.30.2（2026-12-24） | 免费版 63 工具：场景/节点/脚本/项目设置/运行游戏/模拟输入/截图/读错误/修错/瓦片地图/UI 布局/材质/碰撞/动画；Windows 包内置 Node，`setup.cmd` 一键配置；有 checkpoints/History 可撤销工具改动；完整版付费 $15 一次买断，增加 bug replay、测试、项目分析 | **Windows 团队最省事**：安装器、doctor、undo 做得完整；注意只有免费版开源、完整版收费；许可证非标准 SPDX（用前确认） |
| [tugcantopaloglu/godot-mcp](https://github.com/tugcantopaloglu/godot-mcp) | 572 | 2026-12-11 | TS，MIT | v3.5.0（2026-12-11） | 基于 Coding-Solo 扩展：README 称 170 工具，覆盖 2D/3D、UI、音频、动画树、运行时代码、场景/信号/物理、GDScript LSP（定义/引用/hover/outline/rename）、`.NET` 构建、批处理场景操作、Movie Maker 录帧、GitHub Actions 导出（含 Android）；测试 Godot 4.7 | **功能覆盖最全的一档**；版本迭代快；因是 fork 需关注与上游差异；适合愿意用 TS/Node 的团队 |
| [fennaraOfficial/fennara-godot-ai](https://github.com/fennaraOfficial/fennara-godot-ai) | 332 | 2026-12-26 | Rust，MIT | — | MCP（Codex/Claude/Cursor/Gemini 等）+ 可选编辑器内聊天 dock；检查场景/脚本、截图、读运行时错误、在编辑器中验证改动；README 称有工作室使用 | 活跃、多语言文档；偏聊天/场景检查，工具面不如上面几家广；Rust 安装需看发布包 |
| [HaD0Yun/Doyunha-Gopeak](https://github.com/HaD0Yun/Doyunha-Gopeak) | 279 | 2026-11-13 | TS，MIT | v2.4.1（2026-11-13） | README 称 95+ 工具：场景管理、GDScript LSP、DAP 调试器、截图、输入注入、ClassDB 内省、CC0 资源库；`npx gopeak` | 功能均衡、有调试器与输入注入；活跃度略降（11 月后无 push），使用前确认 4.8 兼容 |
| [satelliteoflove/godot-mcp](https://github.com/satelliteoflove/godot-mcp) | 205 | 2026-12-27 | GDScript，MIT | v4.4.0（2026-12-27） | 给 agent“眼睛和手”：冻结游戏时钟、按精确时间片步进、按条件步进、注入真实输入、读取运行时实体状态 JSON（不靠截图 token）、场景设置执行 GDScript、截图；可验证“改完是否真的生效” | **最贴合 bot 自验证闭环**：确定性 playtest、状态 digest/输入/条件步进是亮点；相较综合型 MCP 工具数少，但验证能力强 |
| [Aureliolo/gdharness](https://github.com/Aureliolo/gdharness) | 121 | 2026-12-27 | TS，MIT | — | 让 Claude Code/Codex/Cursor 玩/测/调 Godot 4 游戏：按按钮文字点击、按键、截图/短片、设断点单步、读变量、带文件行号回溯错误、多引擎跑 gdUnit4 套件、无窗口启动检查、导出可玩版本 | 2026-09 新建但非常活跃（121★，4 个 Godot addon）；直接对接 gdUnit4，很适合 CI/验证型 agent；文档有与其它 MCP 的对比（厂商自述，注意立场） |
| [ee0pdt/Godot-MCP](https://github.com/ee0pdt/Godot-MCP) | 623 | 2025-03-19 | GDScript，MIT | — | 场景/节点/脚本/项目设置读写，双向通信 | **过时**：约 21 个月无 push；不建议新项目依赖（除非只用它简单改场景） |
| [FlamxGames/godot-ai-assistant-hub](https://github.com/FlamxGames/godot-ai-assistant-hub) | 325 | 2026-11-28 | GDScript，MIT | 2.1.0 | 在 Godot 内嵌 AI 助手读写代码、编辑场景、支持小模型 | README 明确写 **“currently unmaintained”**（作者无时间维护）；有 2026-11 push 但不要选它做长期基础 |
| [minosvasilias/godot-copilot](https://github.com/minosvasilias/godot-copilot) | 291 | 2024-04-17 | GDScript，MIT | — | 编辑器内调用 OpenAI 生成代码补全（快捷键触发） | **玩具/历史项目**：README 仍用已过时的 `text-davinci-003` 等旧模型与 OpenAI API；2 年多无更新，不要用于新项目 |

**其他值得注意的：**

- [IvanMurzak/Godot-MCP](https://github.com/IvanMurzak/Godot-MCP)（469★，C#，Apache-2.0，2026-12-27 活跃）——偏 C#/Godot .NET 工作流，带云端连接 `ai-game.dev`；C# 团队可评估。
- [tomyud1/godot-mcp](https://github.com/tomyud1/godot-mcp)（463★，GDScript，MIT，2026-10-17）、[DaxianLee/godot-mcp](https://github.com/DaxianLee/godot-mcp)（571★，GDScript，NOASSERTION，2026-12-16）、[NPGameDev/godot-mcp-toolkit](https://github.com/NPGameDev/godot-mcp-toolkit)（182★，2026-11-22）等同类项目还有不少，功能重叠度高，按需对比即可。
- 还有面向 agent 的游戏开发技能/工作流仓库：[gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)（18,495★，Apache-2.0，2026-12-20；82 个覆盖 Godot/Unity 等的 agent skills，声称带 Game Loop）和 [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)（44,659★，MIT，2026-11-09；49 agents/75 skills 的“工作室”编排）。两者热度极高但**不是 Godot 专用**、内容生成速度快，采用前应先小范围试跑并检查质量，不要直接当项目架构。

**成熟度判断（综合结论）：**

1. **可优先评估（活跃 + 有实际可验证能力）**：`hi-godot/godot-ai`、`yurineko73/Godot-MCP-Native`、`tugcantopaloglu/godot-mcp`、`youichi-uda/godot-mcp-pro`（Windows 友好，注意付费版）、`satelliteoflove/godot-mcp`（playtest/可观测性）、`Aureliolo/gdharness`（测试/调试/导出）。  
2. **星高但别迷信**：`Coding-Solo/godot-mcp` 7,378★ 但最后 push 2026-04、无 release、基础工具集；适合“轻量启动/跑项目/抓输出”，不适合作为完整 agent 验证闭环。  
3. **已不推荐**：`minosvasilias/godot-copilot`（旧 OpenAI 模型/两年无更新）、`FlamxGames/godot-ai-assistant-hub`（作者声明不维护）、`ee0pdt/Godot-MCP`（21 个月无 push）。  
4. **选型检查清单**：是否能读取运行时报错与堆栈？是否能模拟输入/截图/推进时间？是否有撤销/checkpoint？是否支持你的 Godot 版本（4.8）和 GDScript/C#？是否有明确 LICENSE、最近 3 个月有 commit、issue 有人回复？MCP 会读写项目并执行代码，务必在独立 worktree/受控权限下运行并审 diff。

### 4.3 测试与代码质量：gdUnit4、GUT、gdtoolkit

| 工具 | Star | 最近 push / 最新版本 | 许可证 | 能力与评价 |
|---|---:|---|---|---|
| [godot-gdunit-labs/gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) | 1,359 | push 2026-12-20；最新 release **v6.2.3**（2026-11-01） | MIT | Godot 4 嵌入式单元测试框架，支持 GDScript 与 C#；TDD、断言、mock、场景测试、编辑器内测试检查器；官方提供命令行与 CI 用法。**兼容性注意**：README 兼容表 v6.2.x 列到 Godot 4.7.1；master/v7.0.0 列出 4.7、4.7.1、4.8.dev7 —— 用 4.8-stable 前请先验证，或项目 pin 4.7.2。 |
| [godot-gdunit-labs/gdUnit4Net](https://github.com/godot-gdunit-labs/gdUnit4Net) | 201 | 2026-12-27 活跃 | MIT | gdUnit4 的官方 C# 实现，带 VS/Rider test adapter、参数化测试；C# 团队用。 |
| [godot-gdunit-labs/gdUnit4-action](https://github.com/godot-gdunit-labs/gdUnit4-action) | 65 | 2026-12-21 活跃 | MIT | 官方 GitHub Action，下载/配置 Godot + gdUnit4 并跑测试、输出报告；v1.4.0 起 `headless: true` 可用无显示环境；本次核验其用法示例。 |
| [godot-gdunit-labs/gdUnit4-coverage](https://github.com/godot-gdunit-labs/gdUnit4-coverage) | 6 | 2026-12-15 | — | gdUnit4 的 GDScript 行/函数/分支覆盖率插件；小项目可选。 |
| [bitwes/Gut](https://github.com/bitwes/Gut) | 2,826 | push 2026-08-18；最新 release v9.6.1（2026-07-09），release 列表有 v9.7.1（2026-07-10） | GitHub API 未识别到许可证（仓库 LICENSE 需自行核对） | 老牌 Godot 单元测试框架（GUT = Godot Unit Test）；9.x 对应 Godot 4.x，9.7.x 面向 4.7；`hordecaller-public` 用 145 个 GUT 用例。若团队已用 GUT 可继续；新项目若走 4.8 需核对兼容与许可证。 |
| [Scony/godot-gdscript-toolkit](https://github.com/Scony/godot-gdscript-toolkit) | 1,651 | push 2026-12-13；最新 release **4.8.0**（2026-12-13） | MIT | `gdlint` 静态检查 + `gdformat` 格式化 + `gdparse`/`gdradon`（复杂度）；纯 Python，不依赖 Godot 运行，适合 CI 对 bot 生成的脚本做门禁。安装 `pipx install "gdtoolkit==4.*"`；`gdlint source/`、`gdformat --check source/`（README 已验证）；**gdformat 可能导致数据丢失，务必在干净 git 工作区运行**。 |

**gdUnit4 headless 命令（官方 CI FAQ 已核验）**：

```text
# 单元测试（无显示环境，含场景/输入模拟）
godot --headless --path . -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -c -a res://test/unit

# 需要渲染的 e2e 测试单独放目录，在带显示环境（或 xvfb）下跑
xvfb-run --auto-servernum godot --rendering-driver opengl3 --path . -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -c -a res://test/e2e
```

参考：<https://godot-gdunit-labs.github.io/gdUnit4/latest/advanced_testing/cmd/>（HTTP 200 已核验）。

**XML/自定义 headless 脚本**（项目自带的简单测试也常见，如 `skytek`、`ai-survivors-starter-kit`、`nightfall`）：

```text
godot --headless --path . --script res://tests/run_tests.gd
godot --headless --path . --script res://tests/check_ch06.gd
```

---

## 5. 面向“单机 Windows 游戏 + AI bot 协作”的实操建议

### 5.1 版本控制与工作区

- **把仓库保持为纯文本为主**：`.gd`、`.tscn`、`.tres`、`project.godot`、`export_presets.cfg`、`.json`/`.csv` 数据表进 Git；`.godot/` 是导入缓存，**加入 `.gitignore`**（Godot 官方版本控制文档明确建议忽略 `.godot/`）；`build/`、`export/`、`.exe`/`.pck` 产物不入库。
- **可提交 vs 不可提交**（Godot 官方导出文档）：`export_presets.cfg` 可以安全提交；`export_credentials.cfg` 包含签名等敏感凭据，**不要提交**（放 `.gitignore`/CI secrets）。
- **二进制资产**：小图/小音频直接进 Git；大量 PNG/PSD/音频可考虑 **Git LFS**（官方文档提到 Git LFS；启用必须在首次提交前配好）。`.aseprite` 源文件建议入库（或 LFS），导出 PNG/图集也入库，便于 diff/重导入。
- **多 bot / 多 worktree**：每个 bot 用独立分支或 Orca worktree，一个任务一个分支；**不要依赖共享 `git stash` 暂存**（Orca 的多个 worktree 共享同一 stash 栈，容易误丢/误用），WIP 用 `git commit` 或独立分支保存。每个新 worktree 首次运行 `godot --headless --path . --import` 生成自己的 `.godot/` 缓存（缓存不跨目录共享）。
- **大文本场景的冲突**：`.tscn` 是文本但 diff 噪音大，两个 bot 同时改同一场景容易冲突；按场景/资源所有权分工，或者让一个 agent 负责生成 `.tscn`、其他 agent 只改 `.gd`/`.tres`；提交前 `gdformat` 统一 `.gd` 风格。把美术/动画/数值拆成独立资源文件。
- **小步提交信息**：`feat(weapons): add orbiting blade evolution`、`test(spawn): cover wave budget cap`；每个 commit 可独立跑测试；大改动配 `docs/decisions/NNN-*.md`（ADR）。

### 5.2 资产许可证与 AI 来源记录（LICENSES.md / CREDITS.md）

建议在仓库根目录建立 `LICENSES.md`（或 `CREDITS.md` + `LICENSES.md`），**代码、美术、音频、字体、插件、AI 生成资产分开记录**：

```markdown
# LICENSES / CREDITS

## 代码与插件
| 组件 | 版本 | 来源 | 许可证 | 备注 |
|---|---|---|---|---|
| Godot Engine | 4.7.2-stable | https://godotengine.org | MIT | 引擎 |
| gdUnit4 | v6.2.3 | https://github.com/godot-gdunit-labs/gdUnit4 | MIT | 测试 |
| godot-aseprite-wizard | ... | ... | MIT | 导入插件 |

## 美术 / 音频 / 字体
| 资产路径 | 作者/来源 | 许可证 (SPDX) | 获取/生成方式 | 工具/模型/版本 | prompt / seed / 参数 / 脚本 | 日期 | 修改记录 |
|---|---|---|---|---|---|---|---|
| assets/sprites/hero.png | 内部 | CC0-1.0 | AI 生成 + Aseprite 重绘 | ComfyUI 0.x + SDXL + pixel-art-xl | seed=..., prompt=..., 缩放脚本 tools/pixelize.py | 2026-12-27 | 重绘轮廓/描边 |
| assets/sfx/shoot.wav | 内部 | CC0-1.0 | jsfxr 生成 | jsfxr (commit) | 参数 JSON: tools/sfx/shoot.json | 2026-12-27 | 归一化 |
| assets/audio/bgm_theme.ogg | 作者名（如 Freesound URL） | CC-BY-4.0 | 下载 | — | 署名：... | 2026-12-27 | 剪辑 |
```

- **每个资产一行，不留空白**；许可证用 SPDX 标识（`MIT`、`CC0-1.0`、`CC-BY-4.0`、`CC-BY-NC-4.0`、`CC-BY-SA-4.0`、`GPL-3.0-only` 等），并把许可证全文/链接放 `licenses/` 或表格 URL。
- **代码和资产分开授权**：可参考 `hordecaller-public`（Apache-2.0 只覆盖代码，媒体按 `CREDITS.md` 分层）、`skytek workbooks`（`LICENSE` 代码 MIT + `LICENSE-ART.md` CC0）、`nightfall`（代码 MIT + 美术 CC0）。
- **AI 生成记录要可复现**：保存 ComfyUI 工作流 JSON、prompt/negative prompt、模型/LoRA 精确文件名与 hash、seed、步数/CFG/采样器、后处理脚本；音频记录生成器版本/参数。建议把生成脚本进 `tools/`，输出放独立目录并附 `manifest.json`（文件名 + 参数 + hash），`hordecaller` 的 `assets/sprites/manifest.json` + `tools/spritegen` 是很好的样板。
- **不要默认 AI 输出无版权风险**：AI 生成物的可版权性、模型权重许可、服务 ToS（Suno/Udio/Stable Audio 等）都可能影响商业发行；上架前做一次人工审查，CC-BY 记得署名，CC-BY-NC/SA 别混进闭源商业包，GPL 代码/素材不要污染闭源部分（除非整个项目采用兼容许可）。
- **审计钩子**：CI 或 pre-commit 里检查每个 `assets/` 新文件是否在 `LICENSES.md` 有记录；导出前检查 `licenses/` 是否存在；禁止把 `_wip/`、未标注来源素材打进 release。

### 5.3 Godot headless 导出与 CI

**官方文档核验**（<https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html>、<https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html>）：

- 命令行导出使用 `--export-release <preset> <path>` / `--export-debug <preset> <path>`；必须先有导出预设（`export_presets.cfg`）并安装好对应版本的 **export templates**；示例预设名 `"Windows Desktop"`。
- `--headless` 等价于 `--display-driver headless --audio-driver Dummy`；可配合 `--path <dir>` 指定项目目录。
- `--import` 会启动编辑器、导入所有资源后退出；资源导入/首次拉取后先跑一次。

**最小可用的 Windows 单机导出流水线**：

```powershell
# 1) 首次或资源变更后导入（每个新 worktree 都要跑）
godot --headless --path . --import

# 2) 运行无头测试（gdUnit4 或项目自带脚本）
godot --headless --path . -s -d --remote-debug tcp://127.0.0.1:0 res://addons/gdUnit4/bin/GdUnitCmdTool.gd -c -a res://test/unit
godot --headless --path . --script res://tests/run_tests.gd

# 3) 导出 Windows release（确保 build 目录存在、预设名为 "Windows Desktop"）
godot --headless --path . --export-release "Windows Desktop" build/AI-Survivors.exe
```

- 导出前**用脚本检查输出文件**：`build/*.exe`、`*.pck` 存在且大小合理；用 `Get-FileHash`/`sha256sum` 记录哈希；检查没有把 `.godot/`、开发资源或 `export_credentials.cfg` 打包进去。
- 模板版本必须与 Godot 版本匹配（4.8 项目用 4.8 的 export templates；4.7.2 项目用 4.7.2 的模板）。CI 中下载模板时务必校验官方 SHA512 或使用可信缓存（例如 `tugcantopaloglu/godot-mcp` 的 CI 工作流会校验 SHA512；可参考其 README 的 `manage_ci_pipeline` 描述）。
- **现成 CI 工具**：
  - [godot-gdunit-labs/gdUnit4-action](https://github.com/godot-gdunit-labs/gdUnit4-action)（65★，MIT，活跃）：官方测试 Action，适合 `push`/`pull_request` 跑 gdUnit4。
  - [firebelley/godot-export](https://github.com/firebelley/godot-export)（655★，MIT，最后 push 2026-05-28）：自动导出 Godot 游戏，适合 release workflow。
  - [abarichello/godot-ci](https://github.com/abarichello/godot-ci)（1,173★，MIT，2026-12-13 活跃）：Docker 镜像与 GitLab/GitHub Actions 模板，可部署 Pages/itch.io；Linux runner 也能导出 Windows 版（需模板）。
- 对 Windows 单机游戏，最省心是 **GitHub Actions `windows-latest`**：安装固定版本 Godot + 导出模板，跑测试/导出并把 `.exe`/`.pck` 作为 artifact 上传；Linux runner + godot-ci 可作备选。注意 CI 环境的 `.godot/`、`%APPDATA%` 路径与本地不同，不要写死路径。

### 5.4 gdUnit4 自动化测试与 bot 完成标准（DoD）

**测试分层建议：**

1. **纯逻辑单元测试（最快，headless）**：武器 DPS/冷却/多重射击、XP 曲线、升级池权重与过滤、波次预算、伤害/护甲公式、存档读写、进化条件。用 gdUnit4（或项目已有的 GUT）参数化测试；随机逻辑注入 seed。
2. **场景/集成测试（headless，可跑场景树）**：生成 1 波敌人→击杀→掉 XP→升级→选卡→属性变化；Boss 出现；暂停/恢复；重开清场。gdUnit4 场景测试支持输入模拟（官方 FAQ 指出多数可在 headless 跑，渲染相关单独放 e2e）。
3. **确定性平衡模拟（headless，无渲染）**：固定 seed 跑 N 局（或 5–30 分钟模拟），输出胜率、平均等级、每武器选取率、每分钟击杀、Boss 到达时间、GC/帧耗时；`ai-survivors-starter-kit` 的 `balance_report.gd` 可直接参考。
4. **性能门禁（headless benchmark）**：例如 hordecaller 的 2000 敌人/300 帧/8.0ms 预算；至少测“后期 1000 敌人 + 弹幕”的脚本耗时与内存，防止合并前性能回退。
5. **e2e/视觉/手感（需要显示或录屏）**：截图对比、关键 UI 流程点击、录屏抽帧；作为人工验收辅助，不要让 bot 只凭日志判断“手感好”。

**每个 bot 交付前必须通过的定义（DoD，可直接放 AGENTS.md）：**

- [ ] 在独立分支/worktree 完成，`git diff` 只包含本任务相关文件，无未跟踪临时文件；
- [ ] `gdlint` 通过、`gdformat --check` 通过（或说明豁免）；
- [ ] `godot --headless --path . --import` 无错误；
- [ ] gdUnit4/项目测试全部通过，附上实际命令与退出码/摘要；
- [ ] 新增/修改内容有数据文件测试（`.tres`/JSON 可加载、字段完整）；
- [ ] 无头 smoke（启动主场景若干帧不报错）和 Windows 导出成功（至少 release 前必须）；
- [ ] 修改了素材/依赖/字体/插件时同步更新 `LICENSES.md`/`CREDITS.md`；
- [ ] UI/玩法改动附截图或运行时状态证据；数值改动附平衡报告差值；
- [ ] 回报给 coordinator 的内容包含：改动摘要、测试命令与结果、遗留风险、需要人工确认的点。

**gdUnit4 与 Godot 4.8 的实操建议**：先花 30–60 分钟做兼容性 spike（用 4.8-stable 建空项目 + 安装 gdUnit4 v6.2.3，跑 `GdUnitCmdTool.gd`）；若失败再用 gdUnit4 master/v7.0.0（README 列 4.8.dev7，不保证 stable）；如果不想冒风险，项目一开始就 pin **Godot 4.7.2-stable + gdUnit4 v6.2.3**，等 gdUnit4 正式声明 4.8 后再升级。GUT 项目同理核对 4.8 兼容与 LICENSE。

### 5.5 Orca bot 团队协作分工建议

- **Coordinator（主 agent）**：维护 `AGENTS.md`/`docs/plan.md`/`docs/decisions/`、拆任务、定义验收命令、合并前审 diff 并跑测试；不要让两个 bot 同时改同一 `.tscn`/同一资源。
- **Worker 角色拆分建议**：  
  - gameplay worker（核心循环/武器/升级/数值）  
  - content worker（`.tres` 数据、波次表、敌人配置）  
  - art/audio worker（ComfyUI/LoRA/Aseprite/LibreSprite/jsfxr 生成 + `LICENSES.md` 更新）  
  - test/CI worker（gdUnit4、平衡模拟、headless 导出、artifact）  
  - review worker（读 diff、查许可证、跑 DoD 清单）
- **交接协议**：每个任务写清“允许改的路径 + 禁止改的路径 + 验收命令 + 预期输出”；bot 完成时回报证据（命令、日志、截图、哈希），coordinator 审核后再合并。不要把“我改好了”当作完成。
- **MCP 使用纪律**：只在干净 worktree/项目副本上给 MCP 读写权限；同一项目同一时间只让一个 agent 操作 Godot 编辑器 MCP；headless 测试和导出尽量不依赖编辑器插件；审 MCP 版本固定到 commit/tag；不要把 API key/Token 写进仓库或 `export_presets.cfg`。
- **人类保留最终决定权**：核心手感（打击感、屏幕可读性、音乐情绪、难度挫败感）需要人类试玩；bot 擅长测试、数据填充、重构、文档、批量生成与回归检查，不擅长替人判断“好不好玩”。

---

## 附录：数据口径与复现命令

- GitHub 数据（星标、最近 push、许可、release）来自 `gh api repos/<owner>/<repo>`、`gh api repos/<owner>/<repo>/releases`、`gh api repos/godotengine/godot/releases?per_page=15` 等；搜索来自 `gh search repos "<关键词>" --limit 20 --sort stars --json fullName,stargazersCount,pushedAt,description,language`。PowerShell 5.1 下不便于把带引号的 jq 表达式传给 `gh`，本次统一用 `ConvertFrom-Json` 解析。
- Godot 官方页面：文档 `docs.godotengine.org/en/stable/...`（`importing_audio_samples`、`exporting_projects`、`command_line_tutorial`、`version_control_systems`）；下载页 `godotengine.org/download/windows/`；4.8 发布说明 `godotengine.org/releases/4.8/`；均实际 HTTP 200。
- 网页核验：The Conversation、80.lv、Ars Technica、Summer Engine、GDQuest、Steam API、Wikipedia API、Hugging Face API、Freesound/OpenGameArt/Kenney 首页、YouTube oEmbed（标题核验）。
- **未验证项**：ChipTone itch 页面与 itch.io 首页（本次 curl 返回 403，未直接抓取内容）；The Atlantic Brotato 文章与 Bottom Feeder Substack（本次网络连接失败，仅 HN Algolia 索引，链接本身来自 HN 记录）；YouTube 视频日期（仅标题 oEmbed 核验，日期来自搜索索引/80.lv）；Suno/Udio/Stable Audio 的新闻细节（仅 Wikipedia 摘要 + Google News RSS 标题，未逐篇打开原文）；`SummerEngine` 模板的 Summer Engine 运行流程；`gdlint/gdformat` 在 Godot 4.8 新语法上的实际表现（未安装运行）。
- 临时中间文件均只写在系统临时目录并在完成后删除，工作区只新增本报告文件。

---

## 推荐 Top 10 资源

| # | 资源 | 类别 | 推荐理由 |
|---:|---|---|---|
| 1 | [Godot 4.8-stable 发布说明](https://godotengine.org/releases/4.8/) / [Windows 下载](https://godotengine.org/download/windows/) / [稳定文档](https://docs.godotengine.org/en/stable/) | 引擎 & 文档 | 一切开发、headless 测试、导出命令的权威依据；当前 Windows 版 4.8 x86_64 与 .NET 版同日发布（2026-12-10）；先锁定版本再选插件。 |
| 2 | [DarkRewar/SurvivorsStarterKit](https://github.com/DarkRewar/SurvivorsStarterKit) | Godot 4 参考实现 | 114★、MIT、Godot 4.6 C#；星标最高的 Godot 4 类幸存者 starter，玩家属性/技能、敌人/Boss、成长曲线、升级、UI 全有；C# 团队可直接改。 |
| 3 | [Mocas-12/no-survivor-game](https://github.com/Mocas-12/no-survivor-game) | Godot 4 参考实现 | 37★、MIT、Godot 4.7 GDScript；完整三幕内容 + 6 主武器 + 54 模块卡 + 632 条自动化断言 + 中文文档 + 浏览器导出，GDScript 团队的最佳全流程样本。 |
| 4 | [euuuuuuan/hordecaller-public](https://github.com/euuuuuuan/hordecaller-public) | 工程/协作范式 | 0★ 但 Apache-2.0；145 个 GUT 测试、2000 敌人性能门禁、4096 槽 SoA、173 个 `.tres`、全资产仓库内生成 + `CREDITS.md` 分层授权——AI bot 团队最值得读的“工程与资产治理”样板。 |
| 5 | [youichi-uda/ai-survivors-starter-kit](https://github.com/youichi-uda/ai-survivors-starter-kit) | Bot-ready 模板 | 0★、MIT、Godot 4.6；为 AI 助手写的 starter：`AGENTS.md`/`CLAUDE.md`/`NEXT_PROMPTS.md`、13 条 headless 测试、自动驾驶平衡报告、纯代码占位美术；直接示范“bot 怎么在这个仓库里干活”。 |
| 6 | [skytek-dotcom/godot-4-survivors-like-workbooks](https://github.com/skytek-dotcom/godot-4-survivors-like-workbooks) | 教程工程 | 0★、MIT 代码 + CC0 美术；11 章完成版项目 + 每章 headless 检查脚本 + `make_art.py`/`make_sfx.py` 可重建资产；从空项目到导出全链路，适合当教学/脚手架。 |
| 7 | [hi-godot/godot-ai](https://github.com/hi-godot/godot-ai) | AI/MCP 工具链 | 4,381★、MIT、v4.6.6（2026-12-26）；最活跃的 Godot MCP 插件之一（Godot 4.7+），让 Claude Code/Codex/Cursor 建场景、改脚本、连信号、跑测试；免费开源。 |
| 8 | [godot-gdunit-labs/gdUnit4](https://github.com/godot-gdunit-labs/gdUnit4) | 测试 | 1,359★、MIT、v6.2.3；GDScript/C# 单元测试 + 场景测试 + 官方 CLI/Action，bot 提交门禁的核心；注意与 Godot 4.8 的兼容性需先验证。 |
| 9 | [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI)（配合 [pixel-art-xl](https://huggingface.co/nerijs/pixel-art-xl)） | AI 美术 | 153,318★、GPL-3.0、每日活跃；节点工作流可复现、可 API 批量化；SDXL + `pixel-art-xl` 是现成的像素风起点，最终资产用 Aseprite/LibreSprite 收尾。 |
| 10 | [Freesound](https://freesound.org/)（配合 [bfxr2](https://www.bfxr.net/) / [jsfxr](https://sfxr.me/)） | 音效/音乐素材 | 70 万+ CC 音频 + REST API，适合找环境音/特殊音效；8-bit 短音效交给 bfxr2/jsfxr 或 Godot 的 gdfxr 插件，许可证逐条可查、无需碰 AI 音乐版权风险。 |

**候补/专项推荐**：`Scony/godot-gdscript-toolkit`（gdlint/gdformat，CI 必备）、`with-pebbly/aseprite-ai-artist`（agent 在 Aseprite 里画像素画）、`diivi/aseprite-mcp`、`nerijs/pixel-art-xl`（若主项未含）、`stabilityai/stable-audio-open-small`（本地音频实验，注意社区许可）、`gdUnit4-action`、`firebelley/godot-export`、`abarichello/godot-ci`、`Calinou/awesome-godot`（Godot 总索引）。

---

## 对开发流程的 3-5 条落地建议

1. **先锁版本与工具链，再开第一个 worktree。**  
   在 `README.md`/`VERSION.txt`/CI 里写死 Godot 版本（建议先在 **Godot 4.7.2-stable + gdUnit4 v6.2.3** 或经验证的 **4.8-stable + gdUnit4 兼容方案** 二选一）、GDScript/C# 形态、gdtoolkit 版本、MCP 插件版本与 commit；每个新 worktree 首次运行 `godot --headless --path . --import`。版本不一致是 bot 协作中最常见的“在我这能跑”来源；把版本检查写进 CI 和 `AGENTS.md`，升级引擎作为独立 PR 处理并跑全量测试/导出。

2. **把“内容”变成数据，把“正确”变成 headless 可执行测试。**  
   武器/敌人/波次/升级全部用 `.tres` 或 JSON/CSV 定义（参考 hordecaller 的 173 个 `.tres`、riftbound 的 Weapon/Item 数据、ai-survivors-starter-kit 的数据驱动）；为数值与流程写 gdUnit4 测试 + 固定 seed 自动模拟 + `tools/balance_report.gd` 式平衡报告 + 性能门禁（如同屏 1000–2000 敌人的脚本耗时）。bot 的每次提交必须附“实际运行的命令 + 输出摘要”，并由 CI 重跑；不要让 bot 只靠阅读代码判断正确。`gdlint`/`gdformat --check` 作为提交前最低门禁。

3. **从第一天建立 `LICENSES.md` / `CREDITS.md`，把 AI 生成也当作有来源的资产。**  
   每个素材记录来源 URL/作者、SPDX 许可证、获取/生成方式、工具/模型/版本、prompt/seed/参数/脚本、日期与修改记录；代码和美术/音频许可证分开写（参考 hordecaller、skytek、nightfall 的分层做法）；生成脚本和工作流文件进 `tools/`，输出附 manifest/hash。优先使用 CC0（Kenney、自制）和 MIT/Apache 代码；避免 CC-BY-NC/SA、许可不明的像素扩散项目（如无 LICENSE 的 Pixel-Art-Diffusion）；AI 音乐（Suno/Udio/Stable Audio）使用前读最新条款并保存版本记录，商业发行做一次人工 IP/许可审查。

4. **AI 美术/音频用“生成 + 人工收尾 + 可复现工作流”，不要期待一键出整套成品。**  
   美术：ComfyUI + SDXL/`pixel-art-xl`（或 FLUX.2）批量出单体概念/道具，最近邻缩小、限色板，再在 Aseprite/LibreSprite 里重绘轮廓与做 4–8 帧动画，最后用 `godot-aseprite-wizard`/`godot-4-importality` 导入；先定 `docs/art-bible.md`（尺寸、色板、描边、光照）。音频：短音效走 `gdfxr`/`jsfxr`/`bfxr2`，环境音/音乐走 Freesound/OpenGameArt CC0/CC-BY 或明确授权素材；Godot 里短音效用 WAV、音乐用 Ogg Vorbis，导入时 Trim/Normalize/设循环点，BGM 与音效总线分开。AI 生成只作为素材流水线的一环，必须保留人工验收与许可证记录。

5. **用 CI + “bot 完成定义（DoD）”闭环，人类只保留手感与创意决策。**  
   在 GitHub Actions（Windows runner 直接跑 Godot 4.7.2/4.8 + 导出模板，或 godot-ci/godot-export）里串行执行：`gdlint`/`gdformat --check` → `--import` → gdUnit4 测试 → 性能/平衡模拟 → headless 导出 Windows `.exe`/`.pck` → 上传 artifact 与哈希。每个 bot 的 DoD 包含：只改相关文件、测试命令与结果、`LICENSES.md` 更新、UI 截图或运行时状态证据、遗留风险；Coordinator 审核 diff 和证据后才合并。人类负责每轮里程碑的试玩（打击感、可读性、难度挫败感、音乐氛围），把可客观验证的部分全部交给自动化。

---

*报告结束。所有 star/版本/日期均为 2026-12-27 调研快照；再次核验时请以 GitHub API 与 Godot 官网最新结果为准。*
