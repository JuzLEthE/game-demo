# Worker 任务规格模板（制作人 → Orca worker 的 --spec）

```
任务：<一句话目标>（对应任务卡 docs/tasks/T-NNN-<slug>.md，先读该卡与 docs/GDD.md、glossary、architecture）

仓库/分支：在 Orca 为 game-demo 开的 worktree 分支 T-NNN-<slug> 工作，不要动 main。

允许修改：<路径列表>
禁止修改：docs/**（需求文档由制作人维护）、project.godot、src/autoload/**、其他任务文件

做什么：
- <要点>

明确不做：
- <要点>

验收标准（逐条给证据）：
- [ ] AC1 ...
- [ ] AC2 ...

完成定义（DoD）：
- [ ] 只改允许路径，git diff 干净无临时文件
- [ ] 验证命令全部通过，附实际命令与输出摘要（存 docs/evidence/T-NNN/）
- [ ] 未新增未记录许可证的资产（如有资产改动同步 docs/CREDITS.md 建议）
- [ ] 回报：改动摘要、验证命令与结果、遗留风险、需要制作人确认的点

完成后用 worker_done 报告；不自行合并、不自行宣布验收通过。
```
