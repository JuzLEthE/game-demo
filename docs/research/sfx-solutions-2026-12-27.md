# Godot 4 单机类幸存者音效（SFX + BGM）解决方案调研

> 调研日期：2026-12-27（UTC+8）｜调研 worker：sfx-research（Orca dispatch `ctx_3e94c8e8d30c`）｜所属仓库：`F:\workspace\game-demo`（由制作人整理入 `docs/research/`；详见 `docs/CHANGELOG.md` v0.3）
> 权威基线：`docs/GDD.md` v0.1（待主人拍板）、`docs/requirements-interview.md` Q16（音频风格待定）、`docs/CREDITS.md` v0.1、`docs/research/ai-game-dev-resources.md` 第 3 节。
> 本报告不替主人选择音频风格；只给选项、对比、风险与可执行管线。已读过旧调研第 3 节，本文补足：逐项核验许可证/价格、2026 年新模型、Godot 4.8 官方文档细节、数据驱动与首切片短名单。
> 标记约定：**已核验** = 2026-12-27 实际抓取到页面/API；**未核验** = 抓取失败或只有搜索摘要；星标、下载量、价格均为当日快照。不构成法律意见。

---

## 0. 结论速览

1. **首切片建议：自制芯片风 SFX + 1 首 CC0 循环 BGM（或先无 BGM）**。用 bfxr2 / rFXGen / jsfxr / gdfxr 做 10–14 个 WAV 短音效，零成本、可离线、许可证最干净；BGM 用 OpenGameArt/Freesound 的 CC0 循环或直接空着（Q16-A 明确允许「无音乐或 1 首循环」）。估算 0.5–1.5 人日。
2. **风格未定，所以把音频做成可替换数据**：事件名 → 文件池/音量/预算写在 `data/audio.json`（建议），代码只读数据；之后主人选 8-bit、写实或暗黑风，都只需换素材，不用改逻辑。
3. **AI 音效并非不可用，但要分清许可证**：ElevenLabs SFX v3 付费计划可商用（Starter $6/月含 Commercial License）；本地开放权重优先看 **MOSS-SoundEffect-v2.0（Apache-2.0，48 kHz，最长 30 秒，中英双语 prompt）** 与 **Stable Audio 3 Small SFX（社区许可，有商用注册/署名条件）**；AudioGen、AudioLDM2、TangoFlux 的权重为**非商用**，本项目不应使用。
4. **AI 音乐风险高于收益**：Suno 付费档有商用权但 US 诉讼未结、下载有月度配额；Udio 当前条款抓取显示 Output 仅限个人非商用；这些都不适合作为首切片依赖。本地音乐模型可关注 MIT 的 ACE-Step 1.5，但同样只建议实验、不做发行承诺。
5. **Godot 4.8 实现要点**：短音效用 WAV（导入时 Trim + Normalize + Mono，QOA 压缩），BGM 用 OGG Vorbis；`AudioStreamRandomizer` 管变体与音高/音量抖动，`max_polyphony` 防截断；Master/Music/SFX 三条总线，Master 末位放 `AudioEffectHardLimiter`；`--headless` 自带 Dummy 音频驱动，CI 只能验资源/映射/总线，听感必须人工试听。
6. **许可证台账是硬门禁**：每个音频文件都要在 `docs/CREDITS.md` 有一行；AI 素材额外保留计划/模型/参数/日期/条款快照/人工修改记录。

---

## 1. 音效（SFX）制作/生成方案

### 1.1 免费本地工具（已核验存在性、许可证与最近更新）

| 工具/仓库 | 适用场景 | 平台/离线 | 成本 | 许可证 | 维护快照（2026-12-27） | 上手与评价 |
|---|---|---|---|---|---|---|
| [bfxr2](https://github.com/increpare/bfxr2) / [bfxr.net](https://www.bfxr.net/) | 8-bit 射击、拾取、爆炸、升级；参数比 sfxr 多，可一键导出全部 WAV | 浏览器；源码可离线自托管（本次未实测自托管） | 免费 | MIT（已核验） | 391★，最近 push 2026-12-15 | 很低；**首切片主力推荐**，支持随机/生成/导出 |
| [jsfxr](https://sfxr.me/) / [chr15m/jsfxr](https://github.com/chr15m/jsfxr) | 经典 sfxr 音色；网页即用，可导出 WAV/JSON；也有 npm 库批量生成 | 浏览器；库/源码可离线（未实测） | 免费 | Unlicense（已核验） | 572★，push 2026-05-05；旧仓库 `grumdrig/jsfxr` 285★/2023-05-04 已少维护 | 很低；补 bfxr2 没有的经典音色；JS 库适合脚本批量生成 |
| [rFXGen](https://github.com/raysan5/rfxgen)（[v5.0](https://github.com/raysan5/rfxgen/releases/tag/5.0)，raylib 作者） | 便携单文件 Windows 工具；预设（Coin/Shoot/Explosion/PowerUp）；`.rfx` 参数文件；**命令行批量转 WAV** | Windows 独立程序，**完全离线**；Web 版在 itch（本次 403 未核验） | 免费 | Zlib（已核验） | 532★，push 2026-11-11；release 5.0（2025-11-13） | 低；**自动化/批量首选**，仓库内可保存 `.rfx` 参数复现 |
| ChipTone（SFB Games） | 短音效+短音乐片段，HTML5/可下载 Windows | 官方 [sfbgames.com/chiptone](https://sfbgames.com/chiptone/) 已迁移到 itch（itch 页本次 403）；旧页可开 | 免费 | 官方称「完全免费；用 ChipTone 生成的声音为 CC0」（已核验 SFB Games 官方站点文字） | itch 页 403，更新日期未核验 | 低；音色偏卡通/街机，适合非 8-bit 的轻快风 |
| [sfxr-qt](https://github.com/agateau/sfxr-qt) | 桌面离线 sfxr，参数调节与导出 | Windows/Linux/macOS 桌面；离线 | 免费 | MIT（已核验） | 98★，push 2024-06-23；release 1.5.1 | 低；备选，维护慢 |
| [gdfxr](https://github.com/timothyqiu/gdfxr)（[AssetLib 1249](https://godotengine.org/asset-library/asset/1249)） | Godot 编辑器内生成/调参；`.sfxr` 参数文件约 100 字节，可当 `AudioStream` 直接用 | Godot 4 插件（`godot-4` 分支）；离线 | 免费 | MIT（已核验） | 201★，push 2024-08-21；无 GitHub release，装 ZIP 即可 | 低；适合在 Godot 内边听边调，**不改运行时代码** |
| [godot-sfxr](https://github.com/tomeyro/godot-sfxr) | Godot 编辑器内 `SfxrStreamPlayer`/`SfxrAudioStream` 节点，内嵌生成 | Godot 4 分支存在；离线 | 免费 | MIT（已核验） | 208★，push 2023-09-18 | 低；比 gdfxr 旧，若用先锁 Godot 4.8 实测 |
| [Audacity](https://www.audacityteam.org/) | 剪辑、去首尾静音、归一化、淡入淡出、转 OGG、响度微调 | Windows 桌面；离线 | 免费 | GPL-3.0（部分文件 GPL-2.0-or-later；已核验 LICENSE） | 19,482★，push 2026-12-27；最新 4.0.2（2026-11-02） | 低；**必备后处理工具**，导出 OGG 用 |
| [LMMS](https://lmms.io/) | DAW：编曲、节奏、合成器、导出 BGM；内置 NES/SID/GameBoy 模拟 | Windows 桌面；离线 | 免费 | GPL-2.0（已核验） | 10,894★，push 2026-12-21；稳定下载 1.2.2，有 v1.3.0-alpha 标签 | 中；做 BGM/循环用，SFX 不需要 |

> 提醒：原版 `grimfang4/sfxr` 无 LICENSE、`increpare/bfxr` 原版无 LICENSE（已核验 API 返回空），只可参考算法，不要复制代码；新项目只用上表明确许可的工具。

### 1.2 AI 音效生成（价格、商用条款与风险）

| 方案 | 形态/部署 | 免费额度/价格（2026-12-27 快照） | 商用/版权要点（来源） | 评价与风险 |
|---|---|---|---|---|
| **ElevenLabs Sound Effects（SFX v3）** | 云端网页/API | Free $0：10k credits/月，SFX 200 credits/次生成或 40 credits/秒（手动时长）；**Free 仅个人用途**；Starter $6/月（首月 $1）起含 Commercial License；Creator $22/月；Pro $99/月。单条最长 30 秒（网页 pricing 文案） | 服务条款（Last Updated 2026-10-09）：Free User 仅非商用，Paid User 可商用；用户保留 Output 权利，平台获得改进服务的使用许可。网页称 SFX v3、免版税 | 上手最快、写实/拟音表现强；需订阅才有商用权；平台条款可能变；保留订阅凭证与 prompt |
| **MOSS-SoundEffect-v2.0**（OpenMOSS） | 本地 GPU 推理（Diffusers，1.3B DiT + Flow Matching） | 免费（开源）；需自备 CUDA 环境 | **Apache-2.0**（HF API/README 已核验）；输出可商用，但 AI 生成物可版权性因法域而异 | **2026 年最值得关注的开放音效模型**：30 秒、48 kHz、中英双语 prompt、非语音/环境/动物/动作；1.3B 参数量，显存/耗时未实测；适合中文描述与本地批量 |
| **Stable Audio 3 Small SFX**（Stability AI） | 本地/开放权重（HF gated） | 免费下载权重；需同意社区许可 | `stable-audio-community` 许可：研究/非商用免费；**年收入 < 100 万美元可商用，但商用须向 Stability 注册**，分发模型/衍生物须附 attribution Notice；超过门槛需企业许可；Stability ToS（Effective 2025-07-31）将 Output 权利转让给用户 | 728 likes / 68,491 downloads，lastModified 2026-10-06（HF API）；质量与可控性官方主推，但许可比 Apache-2.0 复杂，必须留注册/署名记录 |
| Stable Audio App（云端网页） | 云端 | 注册送 50 credits（KB 官方）；Creator $12/月 660 credits、Pro $30/月 1,800、Studio $90/月 6,000、Max $199/月 14,000；月度 credits 不结转 | 订阅与商用范围按 Stability 条款；免费额度是否可商用**未核验**（官方页为 JS，KB 未写明） | 做音乐/音效都可；切片不必用；若用先查当期订阅许可页 |
| Stable Audio Open 1.0 / open-small | 旧版开放权重（HF gated） | 免费 | 同 `stable-audio-community` 许可；1.0 最后修改 2025-06-19，已由 Stable Audio 3 接替 | 仍有参考价值，但新项目优先看 Stable Audio 3 |
| AudioGen（`facebookresearch/audiocraft`） | 本地 PyTorch | 免费 | 仓库代码 MIT，但**模型权重 CC-BY-NC 4.0**（README 已核验） | **非商用**；商用项目排除 |
| AudioLDM 2（`haoheliu/AudioLDM2`） | 本地 PyTorch | 免费 | 仓库 LICENSE 为 **CC-BY-NC-SA 4.0**（已核验原始 license 文件） | **非商用**；2024-09 后不活跃；排除 |
| TangoFlux（`declare-lab/TangoFlux`） | 本地 PyTorch / ComfyUI | 免费 | README 明确：**仅非商业、研究/学术用途**，受 Stability AI Community License 与 WavCaps 学术限制（已核验） | 速度快的学术模型，商用排除 |

**选型结论**：首切片不需要 AI 音效。若主人想要非芯片、写实/氛围音色，先试 **ElevenLabs 付费档（$6/月门槛最低）** 或本地 **MOSS-SoundEffect-v2.0（Apache-2.0，需 GPU）**；如果团队没有 GPU，ElevenLabs 是最省事的付费方案；如果坚持本地且预算为零，MOSS 的许可证最干净。

---

## 2. 音乐（BGM）与素材库方案

### 2.1 CC0 / 可商用素材库

| 来源 | 链接 | 许可证要点 | 署名/注册 | 质量与适用风格 | 本次核验 |
|---|---|---|---|---|---|
| **Kenney Audio** | [kenney.nl/assets/category:Audio](https://kenney.nl/assets/category:Audio) | 各音频包页面均标 **CC0**（已抽验 Interface Sounds 100、Sci-fi Sounds 70、RPG Audio 50、Digital Audio 60、Music Jingles 85） | 无需署名；直接下载 | 干净、复古街机/UI/科幻/打击/短 jingle；**Music Jingles 不是长循环 BGM** | 已核验（5 个资产页） |
| **OpenGameArt** | [opengameart.org](https://opengameart.org/)；[FAQ](https://opengameart.org/content/faq) | 逐素材标注：CC0、CC-BY 3.0/4.0、CC-BY-SA、OGA-BY、GPL 2/3；FAQ 明确允许商用但要遵守许可；建议链回来源 | 逐条看；CC-BY 需署名（FAQ 给了 `[asset] by [author] licensed [license]: [url]` 模板） | 复古/芯片音乐资源多；CC0 例子：`5 Chiptunes Action`（SubspaceAudio）、`Battle Theme A`（cynicmusic）、`Free Music Pack`（tricksntraps）、`Loading Screen Loop`（Brandon Morris） | 已核验（FAQ + 4 个 CC0 条目） |
| **Freesound** | [freesound.org](https://freesound.org/) | 逐条 Creative Commons：CC0、CC-BY、CC-BY-NC，历史遗留 Sampling+；**下载前必须注册并登录**；有署名清单（attribution list）；API v2 可用（需 token） | 注册必填；CC-BY 必须署名；CC0/CC-BY-NC 按各条；站点 2026 年 FAQ 增加了 GenAI 训练偏好条目 | 首页显示 747,499 条；环境/拟音/素材丰富、质量参差；适合找写实/氛围/特殊音效，也能筛 CC0 循环 | 已核验（首页、FAQ、API 文档） |
| **Sonniss GameAudioGDC** | [sonniss.com/gameaudiogdc](https://sonniss.com/gameaudiogdc) | 页面声明：全部 royalty free、可商用、**无需署名**、不限项目、终身；**仅限媒体制作（游戏/影视/TV/互动），禁止 AI/ML 训练**；有单独 LICENSE 链接 | 无需署名；建议保存下载页与许可链接 | 高保真拟音/环境/电影感素材；体量大：GDC 2024 9 部分 23.5 GB、GDC 2021–23 14 部分 38.7 GB、GDC 2020 14 部分 48.2 GB；GDC 2026 有独立页 | 已核验主页与声明；2026 页 403 |
| **Incompetech（Kevin MacLeod）** | [incompetech.com](https://incompetech.com/music/royalty-free/music.html) | **CC-BY 4.0**（免费需署名）；或购买 Standard License（可不署名）；FAQ 已核验链接到 CC BY 4.0 | CC-BY 必须按要求署名；不署名需付费 | 曲库大、风格全（史诗、悬疑、电子、幽默等），适合快速找 BGM | 已核验（license/FAQ 页） |
| **Free Music Archive** | [freemusicarchive.org](https://freemusicarchive.org/) | 大部分曲目为逐条 CC 许可；平台不拥有版权、不能替你改许可；另由 Tribe of Noise PRO 提供付费「royalty-free/all rights included」 | 逐条看 CC 条件；CC-BY 署名 | 独立音乐多、风格广；但免费/商业筛选要逐条核对 | 已核验（License Guide 页） |
| **itch.io 音效包** | [itch.io/game-assets/free/tag-sound-effects](https://itch.io/game-assets/free/tag-sound-effects) | 逐包许可证（CC0、CC-BY、自定义商用许可、付费包都有）；不是统一素材库 | 看每个包 README/License；保留购买/下载凭据 | 现代、独立风格包多，质量上限高 | **未核验**（站点 403/Cloudflare，本次无法抓取页面） |
| **Pixabay** | [pixabay.com](https://pixabay.com/) | 本次许可页 403；公开索引称其 Content License 允许商用、通常无需署名，但禁止把素材本身作为独立内容再分发；以官网原文为准 | 未核验 | 曲库/音效广、方便 | **未核验**（403） |
| FreePD | freepd.com | **站点已关闭**（页面标题 `FreePD.com - Site Closed`，2008–2025） | — | 不再可用，不要写入管线 | 已核验关闭页 |

### 2.2 AI 音乐工具：截至 2026-12 的条款与版权现状

| 服务 | 价格/额度（2026-12-27 抓取） | 条款/商用关键点 | 版权/法律现状（来源与日期） |
|---|---|---|---|
| **Suno** | Free：50 credits/天，**无商用权**；Pro $10/月（年付 $8/月）：2,500 credits、20 次下载/月、含商用权；Premier $30/月（年付 $24）；Platinum $120/月（年付 $100） | 条款 Effective 2026-09-03：付费档可商用，但**只限在配额内通过批准渠道下载的 Output**（下载额度用完/条款变更后不得再商用未下载内容）；Free/Basic 仅个人非商用；Remix 无论档位均不可商用；不对版权归属作保证；不得去除水印/指纹 | Wikipedia（2026-12-27 抓取）：2026-09 v6 与 WMG/BMG/Believe 合作并和解/签授权；**UMG 与 Sony 仍是原告**，2026-09 二次诉讼把 v6 纳入；2026 年数据泄露揭示其抓取多个平台音频/歌词训练 |
| **Udio** | 价格页为 JS 动态；本次抓取 /pricing 页面未取到可用价格（未核验） | 服务条款（Last Revised 2025-11-12）第 6.1 条：Services 与 Output 归公司/许可方所有；第 6.3 条：**Output 仅限个人、非商业用途**，且不得从 App 下载任何副本；第 6.4 条：公开使用需注明由 Udio 生成（付费订阅者可豁免该注明）——**未看到通用商用授权** | Wikipedia：2025-10 UMG 诉讼和解后转为仅用授权音乐的新平台；2026 年仍有版权诉讼与授权重组新闻（本次未逐篇核验新闻原文；以上条款以官网 HTML 快照为准） |
| **Stable Audio** | App（官方 KB）：注册送 50 credits；Creator $12/月 660；Pro $30/月 1,800；Studio $90/月 6,000；Max $199/月 14,000；月度 credits 不结转，可买不过期加油包 | Stability ToS（Effective 2025-07-31）：在合规前提下将 Output 权利转让给用户；平台可能用 Input/Output 改进模型（可 opt-out）；官网称模型用「fully licensed data」训练、企业版提供法律赔偿（indemnification）；App 免费档商用范围未核验 | 开放权重见 1.2 节；AI 生成物可版权性仍需自行评估；企业发行前建议走法务/许可复核 |
| **ACE-Step 1.5**（本地开源） | 免费；仓库 16,763★，push 2026-12-14 | MIT；README 称可在消费级硬件本地生成（<4GB VRAM 的说法出自 README），并提醒用户核实原创性、披露 AI 参与 | 2026 年仍活跃；许可证宽松，但训练数据与输出相似性风险由使用者承担；适合实验/原型 BGM，不建议未经审查直接作商业发行卖点 |

> 结论：AI 音乐 2026 年仍处于「能用但权属/诉讼不稳」阶段；对首切片，**不建议把 BGM 建立在 Suno/Udio 上**；Stable Audio 相对稳妥但需付费/许可记录；本地 ACE-Step 可作技术探索。

### 2.3 「先不做 BGM / 只做 1 首循环」的可行性

- **可行且推荐**：首切片是 3 分钟一局（Q8 推荐 3 分钟），无 BGM 不会阻碍核心循环验证；Q16-A 已把「无音乐或 1 首循环」列为可选。
- 若做，**只做 1 首 30–90 秒无缝循环**（立体声 OGG，约 128 kb/s），用独立 `Music` 总线，默认音量低于 SFX；不要做自适应/交互音乐、不要多首切换。
- 循环素材优先级：① OpenGameArt CC0（如 `5 Chiptunes Action`、`Battle Theme A`）或 Freesound CC0 循环；② 自己用 LMMS 编 8–16 小节循环（额外学习成本，估 2–4 小时）；③ 找不到合适就空着，把 `data/audio.json` 的 `bgm_main` 留空/禁用即可。
- 循环检查清单：接缝无爆音/静音间隙、首尾采样不突变、导入设置 `Loop` 开启、OGG `Loop Offset=0`；注意 Godot 对循环音频不会发 `finished` 信号。

---

## 3. Godot 4 音频实现要点（对照官方文档核验）

> 核验来源：`docs.godotengine.org/en/stable`（页面标题为 **Godot Docs – 4.8 branch**；`godotengine/godot` 最新 release `4.8-stable`，2026-12-10）。以下 API 名称/行为均来自 4.8 文档；价格/项目版本未定不影响这些 API。

### 3.1 导入格式与导入选项

| 用途 | 推荐格式 | 官方要点（[Importing audio samples](https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/importing_audio_samples.html)） | 本项目建议 |
|---|---|---|---|
| 短音效（<1–2 秒，重复播放） | **WAV**（`AudioStreamWAV`） | 解码 CPU 轻，可同时播放数百个；占磁盘。支持 PCM / IMA ADPCM / **Quite OK Audio（默认压缩）**。导入选项：Force Mono、Max Rate、Trim、Normalize、Loop Mode（Detect/Disabled/Forward/Ping-Pong/Backward，可设 Loop Begin/End 采样点）、Compress Mode | SFX 用 WAV 16-bit 44.1 kHz 单声道；导入开 **Trim**（去首尾 < -50 dB 静音，带 500-sample 淡入淡出防爆音）与 **Normalize**（峰值到 0 dB），按需 Force Mono；保留 `.wav.import` 进 Git |
| 音乐 / 长环境 | **OGG Vorbis**（`AudioStreamOggVorbis`） | 压缩率高、解码比 WAV 耗 CPU；导入选项：Loop、Loop Offset（秒）、BPM/Beat Count/Bar Beats（供交互音乐用）；OGG/MP3 只支持向前循环、只有 loop begin 无 loop end | BGM 用立体声 OGG（约 96–128 kb/s）；`loop=true`、`loop_offset=0`；避免用 MP3 做循环（同质量体积更大，除非目标平台 CPU 极紧） |
| 移动/Web 备选 | MP3（`AudioStreamMP3`） | 体积大于 OGG、解码 CPU 低于 OGG；本项目目标 Windows 单机，不优先 | 不用于首切片 |

- **注意**：WAV 的 Normalize 是峰值归一化到 0 dB，不等于 LUFS 响度匹配；不要把全部音效无脑拉满再叠加，否则 Master 容易削波。建议在 `data/audio.json` 里给每个事件单独 `volume_db` 留出余量。
- 资源变更后先跑 `godot --headless --path . --import`；`.godot/` 是缓存、加入 `.gitignore`；`*.import` 的导入设置（Trim/Normalize/Loop）要入库，否则别人的导入结果可能不同。

### 3.2 播放节点、池化与随机化

| 节点/资源 | 关键属性/行为（[AudioStreamPlayer](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer.html)、[AudioStreamPlayer2D](https://docs.godotengine.org/en/stable/classes/class_audiostreamplayer2d.html)、[AudioStreamRandomizer](https://docs.godotengine.org/en/stable/classes/class_audiostreamrandomizer.html)） | 用法建议 |
|---|---|---|
| `AudioStreamPlayer` | `bus`（默认 `Master`，找不到会回退 Master）、`volume_db`、`pitch_scale`（音高与速度倍率）、`max_polyphony`（默认 **1**；超出时 `play()` 会截断最旧的声音）、`stream`（**设置它会停止该节点当前所有播放**）、`finished` 信号 | 非定位 SFX 与 BGM 用；高频事件设 `max_polyphony > 1` 或做事件级 player 池；不要在播放中频繁替换 `stream` |
| `AudioStreamPlayer2D` | `bus`、`max_polyphony`、`pitch_scale`、`max_distance`（默认 2000）、`panning_strength`、`area_mask`（按 Area2D 路由总线） | 首切片可不做定位音效；后续要做「左侧敌人开火」时再用，仍需走 SFX 总线 |
| `AudioStreamRandomizer`（`AudioStream` 资源） | 从流池按权重/模式选流（`PLAYBACK_RANDOM_NO_REPEATS` 默认、`PLAYBACK_RANDOM`、`PLAYBACK_SEQUENTIAL`）；`random_pitch`（倍率范围 1/x..x，如 2.0 = 半速到双倍）、`random_pitch_semitones`、`random_volume_offset_db`；支持多流 + 权重 | **每个事件配一个 Randomizer**：放 2–3 个变体，设 1–2 半音的 pitch jitter、1–2 dB 音量抖动；比运行时代码随机更省事，也避免改 `stream` 停播 |
| 代码随机 `pitch_scale` | `AudioStreamPlayer.pitch_scale` 直接改播放速度/音高 | 不想建 Randomizer 时每次播放前设 `pitch_scale = randf_range(0.96, 1.04)`（示例值，最终写进数据）；测试中注入固定种子保证可复现 |
| `finished` 信号 | 官方警告：**循环音频（BGM）不会在结尾发 finished**，会一直播放 | 不要把 BGM 结束当事件；重开/暂停用 `stop()`/`stream_paused` 或场景树暂停 |

### 3.3 音频总线、混音与防爆音

- **总线布局**（[Audio buses](https://docs.godotengine.org/en/stable/tutorials/audio/audio_buses.html)）：`Master` ← `Music`、`SFX`（可选再加 `UI` 挂在 `SFX` 下或单独）。布局保存为 `res://default_bus_layout.tres`；用 `AudioServer.get_bus_index("Music")` + `AudioServer.set_bus_volume_db(idx, linear_to_db(0..1))` 做音量设置；0 时 `set_bus_mute` 或 -80 dB。
- **Master 安全阀**（[Audio effects](https://docs.godotengine.org/en/stable/tutorials/audio/audio_effects.html)）：Master 末位放 **`AudioEffectHardLimiter`**（新硬限幅器）；官方明确 `AudioEffectLimiter` 是旧版、建议改用 HardLimiter。需要更压缩的音量可先放 `AudioEffectCompressor` 再进 HardLimiter；不要用 `Amplify` 硬拉高造成数字削波。`Compressor` 支持用另一条总线做 sidechain（例如对话/提示音压低音乐）。
- **避免爆音/叠加**：0 dB 是数字满刻度，Master 峰值不得超过 0 dB；高频事件（经验拾取、命中、开火）限制并发与触发频率（`cooldown_ms` + `max_simultaneous`），把音量压低而不是靠 Master 硬削；不要几十个敌人各自建一个无上限 player。Godot 会自动禁用静音几秒的总线（含其效果器），无需手动关。
- **2D 定位（可选）**：当前切片固定镜头、敌人来自各方向，先全部非定位播放；若加入 2D 节点，记得 `bus="SFX"` 且只对少量关键声音开启，避免高频子弹声在空间上叠成噪音。

### 3.4 数据驱动：`data/audio.json` 建议（需制作人批准后新增）

现有 `data/README.md` 约定：顶层 `schema_version`、每条唯一 `snake_case` `id`、带单位后缀（`_sec`/`_db`/`_ms`）。建议音频也用同一规则，由统一 `DataLoader` 读取，代码不硬编码音效路径：

```json
{
  "schema_version": 1,
  "events": [
    {
      "id": "weapon_fire",
      "bus": "SFX",
      "streams": [
        "res://assets/audio/sfx/weapon_fire_01.wav",
        "res://assets/audio/sfx/weapon_fire_02.wav"
      ],
      "volume_db": -6.0,
      "pitch_jitter_semitones": 1.5,
      "random_volume_offset_db": 1.5,
      "cooldown_ms": 60,
      "max_simultaneous": 4
    }
  ]
}
```

- 加载期：`SfxManager`（Autoload，建议名）读取 `data/audio.json`，为每个事件创建 `AudioStreamRandomizer`（填入 streams 权重/抖动）和对应 `AudioStreamPlayer`（`bus`、`max_polyphony`、`volume_db` 初始化后不再改 `stream`）；提供 `play_event(event_id)` 与 `play_bgm(stream)`；找不到事件/文件/总线时 `push_error` 并 fail fast。
- 事件与玩法解耦：`src/combat`、`src/progression` 只调用事件名（如 `weapon_fire`、`enemy_die`、`level_up`），不直接引用 WAV；`data/audio.json` 是唯一映射表，符合 `docs/architecture.md` 的数据驱动约定。
- 可选：`ui_click` 走 `UI` 总线；`bgm_main` 单独配置 `loop=true` 与 `-12 dB` 之类基础音量（具体数值由主人在音频风格拍板后调）。

### 3.5 无头/CI 注意事项

- `godot --headless` 等价于 `--display-driver headless --audio-driver Dummy`（[Command line tutorial](https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html) 已核验）：**CI 无声卡，不能验证实际听感/音量**；只做资源加载、事件映射覆盖、总线存在性、循环标志、文件哈希/台账检查。
- 测试建议（headless 脚本）：① `data/audio.json` 可解析且字段齐全；② 每个 `streams` 路径存在且能 `load()` 成 `AudioStream`；③ 每个事件 `bus` 在 `default_bus_layout.tres` 中存在；④ 代码里用到的所有 `play_event` 事件名都在 json 中（反向也检查未引用/缺文件）；⑤ 每个音频文件在 `docs/CREDITS.md` 有记录；⑥ 固定随机种子下 `AudioStreamRandomizer` 配置可序列化/复现（不测真实发声）。
- 新音频文件加入后：先 `godot --headless --path . --import`，再跑 headless 测试；`--import` 需生成/更新资产导入缓存与 `.import` 文件；导出前同样先 import。最终「音量是否合适、打击感是否爽」由人工试听验收，不由 CI 判定。

---

## 4. 授权与登记

### 4.1 许可证速查

| 类型 | 可商用 | 署名/条件 | 对本项目的风险与做法 |
|---|---|---|---|
| **CC0 / Public Domain** | 是 | 无强制署名（仍建议记录来源） | 最低风险；Kenney、OGA/Freesound 的 CC0 条目、自制工具产出首选；保留来源页快照 |
| **CC-BY 4.0（含 OGA-BY）** | 是 | 必须署名作者、许可名称/链接、是否修改；不得暗示作者背书 | 可用但必须写入 `docs/CREDITS.md` 与游戏内 Credits；Sonniss/Incompetech 的 CC-BY 曲目注意生成署名文本 |
| **CC-BY-SA** | 是 | 署名 + **改编作品同许可** | 游戏音频混入后可能要求整个作品/衍生音频 CC-BY-SA；闭源商业项目**避免** |
| **CC-BY-NC / Sampling+** | 否（商业用途禁止） | 署名且不可商用 | 不可用于商业发布的游戏；Freesound 下载时逐条看，旧 Sampling+ 不选 |
| **GPL/LGPL 素材** | 视情况 | 传染性/源码义务解释复杂 | 游戏素材尽量不用 GPL 许可的音频；工具（Audacity/LMMS）只用于制作、不把工具代码打进游戏，不影响音频输出授权 |
| **专有/付费包（Sonniss、itch 付费包等）** | 按各自 EULA | 通常是免版税、可商用、无需署名、禁止再分发/转售/AI 训练；保留订单与许可页 | Sonniss 明确仅媒体制作用途、禁止 AI 训练；付费包保存发票与许可文本；不要二次分发原始文件 |
| **AI 生成（ElevenLabs / Stable Audio / Suno 等）** | 看计划与条款 | 付费档/注册/署名/下载配额/用途限制各不同；平台不保证版权可登记 | 只选明确允许商用的方案；记录平台/模型/计划/prompt/seed/日期/输出 hash/条款快照；人工试听后再入库；不要把 AI 输出当作「无版权风险」 |

### 4.2 `docs/CREDITS.md` 记录方式与 AI 凭证

现有 `docs/CREDITS.md`（制作人维护）列：资产文件、用途、作者/来源、来源链接、许可证、可商用、署名要求、登记日期。**建议制作人扩充两列/附件**：`生成/制作方式`（如 `jsfxr 参数`、`Audacity 4.0.2 剪辑`、`ElevenLabs SFX v3`）与 `证据/参数路径`（仓库内 `tools/sfx/params/*.json`、`manifest.json` 或 hash）。示例行：

| 资产文件 | 用途 | 作者/来源 | 来源链接 | 许可证 | 可商用 | 署名要求 | 登记日期 |
|---|---|---|---|---|---|---|---|
| `assets/audio/sfx/weapon_fire_01.wav` | 武器开火 | 内部自制（rFXGen 5.0 / bfxr2 参数文件） | 本仓库 `tools/sfx/params/weapon_fire.rfx` | CC0-1.0（自制声明） | 是 | 无 | 2026-12-27 |
| `assets/audio/bgm/main_loop.ogg` | 首切片 BGM | 作者名（如 SubspaceAudio） | `https://opengameart.org/content/5-chiptunes-action` | CC0 | 是 | 无（仍记录来源） | 2026-12-27 |
| `assets/audio/sfx/xp_pickup_01.wav` | 拾取经验 | ElevenLabs SFX v3（付费 Starter） | `https://elevenlabs.io/sound-effects` | 平台输出（合同授权，非 SPDX） | 是（订阅有效期内生成并下载） | 按 2026-10-09 条款无强制署名；保留凭证 | 2026-12-27 |

**AI 素材凭证清单（建议存 `tools/audio/manifest.json` 或每事件 json）**：平台/服务 + 模型版本（如 SFX v3 / MOSS-SoundEffect-v2.0 commit hash）+ 订阅计划/发票编号 + 生成日期时间 + 完整 prompt / negative prompt / 时长/步数/CFG/seed（有则记）+ 原始输出文件名与 SHA-256 + 人工后处理记录（Audacity 操作/脚本）+ 条款 URL 及抓取日期/截图。本地开源模型另存 LICENSE 原文副本。**不要依赖 AI 生成物自动获得版权**；避免在 prompt 中提著名艺术家/游戏/角色名；上架 Steam/itch 前核对平台 AI 披露规则（本次未逐条核验）。

---

## 5. 三个可落地管线选项

| 方案 | 工具/安装 | 步骤清单 | 预计工时（估算） | 许可证风险 | 首切片适合度 | 推荐指数 |
|---|---|---|---|---|---|---|
| **A. 纯自制程序合成**（推荐作为首切片默认） | bfxr2（网页）/ rFXGen（便携 EXE）/ jsfxr（可选）/ gdfxr（可选 Godot 插件）/ Audacity（后处理） | ① 按事件表定 10–14 个音效目标（时长/情绪/优先级）；② 用 rFXGen/bfxr2 生成并保存参数（`.rfx`/`.json` 或截图记录）；③ 每个导出 WAV，Audacity 批量 Trim/单声道/峰值整理，文件名按 `assets/audio/sfx/<event>_01.wav`；④ 建 `Master/Music/SFX` 总线 + HardLimiter；⑤ 写 `data/audio.json` + 播放管理器；⑥ 导入设置与试听；⑦ 登记 CREDITS | **0.5–1.5 人日**（估算：熟练后每个音效 5–15 分钟，映射/总线/测试 2–4 小时） | **最低**（自制声明；不依赖第三方素材） | ★★★★★（成本/风险/可控性最佳；前提是主人接受芯片/合成听感，Q16 待定） | ★★★★★ |
| **B. CC0 素材包拼装** | Kenney 音频包、OpenGameArt CC0、Freesound（注册）、Audacity；可不用任何付费 | ① 按短名单在 Kenney/OpenGameArt/Freesound 筛选 CC0（必要时 CC-BY 并署名）；② 逐条记录作者/URL/许可证/下载日期到 CREDITS；③ Audacity 截短、统一单声道/采样率、响度平衡；④ 同 A 的总线/数据映射/测试；⑤ 试听统一风格，必要时换音色 | **1–2 人日**（估算：筛选与统一风格最耗时） | 低（若严格只用 CC0；混入 CC-BY 需署名；不要混 CC-BY-NC/SA） | ★★★★☆（听感更「真实/成品」，但风格统一耗时；适合主人选非 8-bit 方向） | ★★★★☆ |
| **C. AI 辅助 + 人工整理** | ElevenLabs 付费档（$6/月起）或本地 MOSS-SoundEffect-v2.0（需 GPU/Python）或 Stable Audio 3 Small SFX（需同意社区许可并注册商用）；Audacity；可选 Godot | ① 按事件表写 prompt（物理动作/材质/空间/时长，不写 IP）；② 每事件生成 3–5 个候选，选出 1–2 个；③ 人工试听、Audacity 裁切/去静音/降噪/归一化；④ 记录模型/计划/prompt/seed/日期/条款快照与 hash 到 manifest 和 CREDITS；⑤ 同 A 接入；⑥ 若用本地模型，固定模型 commit、保存 LICENSE 副本 | **1–2 人日 + 订阅 $6–22**（估算：prompt 迭代与挑样最耗时；本地 GPU 推理时间未实测） | 中：服务条款会变、AI 输出可版权性不确定、需付费档商用权；MOSS Apache-2.0 最低，Stable Audio 需注册/署名 | ★★★☆☆（音色独特/写实上限高；但首切片不必冒条款与版权风险） | ★★★☆☆（可选增强，不建议作为切片阻塞项） |

**推荐组合**：首切片走 **A（自制 SFX）+ B 中 CC0 的 1 首 BGM（或不做 BGM）**；如果主人拍板「不要芯片风/要写实」，把 A 换成 **B（CC0 拼装）**，AI 仅在预算/时间允许时作为 C 增强。

---

## 6. 首个垂直切片的音频短名单

> 对齐 GDD v0.1 与 Q16-A/切片范围（1 角色、3 敌人、2 武器、8 升级项、3 分钟一局、无 Boss/无多角色）。以下为建议事件，最终命名与优先级由制作人确认；数量约 **10–14 个 WAV + 可选 1 个 OGG**。

| 事件 id（建议） | 触发时机 | 变体/文件 | 优先级 | 推荐产出方式 | 备注 |
|---|---|---|---:|---|---|---|
| `weapon_fire` | 自动武器开火（2 种武器可各 1 套或同套变体） | 2–3（或每武器 2） | P0 | bfxr2/rFXGen 自制 | 自动攻击频率高：短促、音量低、`cooldown_ms` 节流 |
| `hit_enemy` | 投射物命中敌人 | 1–2 | P0 | 自制 | 与伤害数字/受击帧同步；高频节流 |
| `enemy_die` | 敌人死亡 | 2–3 | P0 | 自制 | 可让 3 种敌人共用变体或各 1 个 |
| `player_hurt` | 幸存者受伤 | 1 | P0 | 自制 | 明显高于杂兵音，但避免刺耳 |
| `xp_pickup` | 拾取经验 | 1–2 | P0 | 自制 | 极高频，必须限制并发/间隔+轻微音高抖动 |
| `level_up` | 升级三选一弹出 | 1 | P0 | 自制（短上扬音） | 与普通拾取明显区分 |
| `upgrade_select` | 选择升级项确认 | 1 | P0 | 自制或 UI 音 | 短促确认音；可与 `ui_click` 共用 |
| `ui_click` | 菜单/按钮点击 | 1 | P1 | 自制或 Kenney Interface Sounds（CC0） | 走 UI 总线（若设） |
| `victory` | 生存到倒计时结束 | 1 | P0 | 自制短和弦/上升音 | 可复用 BGM 调性；无需长曲 |
| `defeat` | 血量归零失败 | 1 | P0 | 自制下行音 | 短、不盖结算 UI |
| `pause`（可选） | 暂停/恢复 | 1 | P2 | 自制 | 可复用 UI 音 |
| `bgm_main` | 局内循环（可选） | 1 个 OGG（30–90 秒循环） | P1（可空） | OpenGameArt CC0 循环（如 `5 Chiptunes Action` / `Battle Theme A`）或 LMMS 自制 | 不做自适应；无合适素材则先无 BGM；循环接缝人工试听 |

**工作量估算（估算，不是承诺）**：A 方案 ≈ 0.5–1.5 人日完成全部 P0/P1 音效 + 接入；若加 1 首 CC0 BGM，素材筛选/循环测试 +0.5–1 小时；总线/数据映射/headless 校验 +2–4 小时；CREDITS 登记 +0.5 小时。**总预算约 1–2 人日**，可在 Godot 安装锁定后随首切片一起落地。B 方案约 1–2 人日（筛选与统一风格占大头）。

---

## 7. 未核验项与风险清单

- **itch.io、Pixabay、ChipTone 的 itch 页面、Sonniss GDC 2026 页**：本次 curl 均被 Cloudflare 403 拦截，未能直接核验页面；ChipTone 的「免费、产出 CC0」来自 SFB Games 官方 `sfbgames.com` 页面（已核验），itch 页状态未核验；Pixabay 许可要点来自公开索引而非官网原文，使用前请在浏览器核对。
- **Stable Audio App 免费 credits 是否可商用**、**App 订阅的详细商用授权**：官方 KB 只核验了价格/credits，未逐条核验免费档商业条款；商用前读订阅条款或向 Stability 确认。
- **ElevenLabs 各计划下 SFX 的具体点数消耗细节**：官方 pricing FAQ 已核验「SFX 200 credits/generation 或 40 credits/sec（手动时长）」，但表格中计划列对应关系因页面动态渲染可能存在误差；以付款页显示为准。
- **本地模型硬件需求/推理耗时**：MOSS-SoundEffect-v2.0 1.3B、Stable Audio 3 Small SFX 的显存/耗时本次未安装实测；需在有 GPU 的机器做一次 spike。
- **法律与新闻**：Suno/Udio 的诉讼进展摘要来自 Wikipedia（2026-12-27 抓取）及公开搜索索引，未逐篇打开法院/新闻原文；不构成法律意见。AI 生成物的版权归属因法域而异。
- **AI 音乐/音效条款时效性**：价格与条款随时变动，本文所有价格为 2026-12-27 快照；使用前重新保存购页/条款截图。

---

## 8. 主要核验来源与复现提示

- **Godot 官方文档（4.8 branch，2026-12-27 抓取）**：`tutorials/assets_pipeline/importing_audio_samples.html`、`tutorials/audio/audio_buses.html`、`tutorials/audio/audio_effects.html`、`tutorials/editor/command_line_tutorial.html`、`classes/class_audiostreamplayer.html`、`class_audiostreamplayer2d.html`、`class_audiostreamrandomizer.html`、`class_audiostreamoggvorbis.html`、`class_audiostreammp3.html`、`class_audiostreamwav.html`、`class_audioeffecthardlimiter.html`、`class_audioeffectcompressor.html`、`class_audioserver.html`。
- **GitHub API（`gh api repos/<owner>/<repo>`，2026-12-27）**：`increpare/bfxr2`、`chr15m/jsfxr`、`raysan5/rfxgen`（release 5.0）、`timothyqiu/gdfxr`、`tomeyro/godot-sfxr`、`agateau/sfxr-qt`、`audacity/audacity`（4.0.2）、`LMMS/lmms`、`facebookresearch/audiocraft`、`haoheliu/AudioLDM2`、`declare-lab/TangoFlux`、`ACE-Music/ACE-Step-1.5`、`OpenMOSS/MOSS-TTS`；HF API：`OpenMOSS-Team/MOSS-SoundEffect-v2.0`、`stabilityai/stable-audio-3-small-sfx`、`stable-audio-3-small-music`、`stable-audio-3-medium`、`stable-audio-open-1.0`、`stable-audio-open-small`。
- **价格/条款页面（2026-12-27 抓取）**：`elevenlabs.io/pricing`、`elevenlabs.io/terms-of-use`（Last Updated 2026-10-09）、`elevenlabs.io/sound-effects`；`suno.com/pricing`、`suno.com/terms`（Effective 2026-09-03）；`udio.com/terms-of-service`（Last Revised 2025-11-12）；`stability.ai/stable-audio`、`stability.ai/terms-of-use`（Effective 2025-07-31）、`stability.ai/community-license-agreement`、`kb.stability.ai/.../stable-audio-subscription-plans-and-credit-system`；Wikipedia API：`Suno_AI`、`Udio`。
- **素材站**：`kenney.nl/assets/{interface-sounds,sci-fi-sounds,rpg-audio,digital-audio,music-jingles}`（CC0）；`opengameart.org/content/faq` 与 `/content/5-chiptunes-action`、`/battle-theme-a`、`/free-music-pack`、`/loading-screen-loop`；`freesound.org` 首页/FAQ/API 文档（747,499 条，登录下载）；`incompetech.com/music/royalty-free/{licenses/,faq.html}`（CC-BY 4.0）；`sonniss.com/gameaudiogdc`（royalty-free 声明与禁止 AI 训练）；`freemusicarchive.org/License_Guide`；`freepd.com`（已关闭）；itch.io/Pixabay 403 未核验。
- **本报告是调研建议，不构成实现**：未安装软件、未下载素材、未改代码；建议的 `data/audio.json` 与 `CREDITS` 扩展需主人确认音频方向后由制作人建任务卡、worker 实施。

*报告结束。所有链接、许可证、价格与星标均为 2026-12-27 调研快照。*
