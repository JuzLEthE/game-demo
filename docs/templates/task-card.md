# T-NNN <任务标题>

- 版本: v1 | 状态: 待做 / 进行中 / 待评审 / 验收中 / 完成
- 负责人: 由制作人 bot 指派的实现 worker
- 关联 Orca Item: <n> | 依赖: <T-NNN> | 必读: docs/GDD.md vX、glossary vX、architecture vX、相关 data/*.json
- 允许修改: <路径列表>
- 禁止修改: docs/**（本卡由制作人改）、project.godot、src/autoload/**、其他任务相关文件

## 目标
<一句话：完成后玩家/系统能做什么。>

## 范围内
- <要点>

## 明确不做
- <要点：防止范围膨胀>

## 验收标准（逐条给证据）
- [ ] AC1 <可复现、可判定>
- [ ] AC2 <可复现、可判定>

## 验收证据（必须提交）
- `git diff --stat` 与变更摘要
- 验证命令与完整输出（存 `docs/evidence/T-NNN/`）
- 手动验证步骤（30 秒内如何看到效果）
- 可见变化附截图/录屏
- 文档变更建议（没有就写「无」）

## 交付方式
- 在独立 worktree 分支 `T-NNN-<slug>` 工作，提交 commit 后报告
- 不自行合并 main、不自行宣布验收通过
