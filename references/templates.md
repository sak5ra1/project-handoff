# 共享记忆初始模板

仅在收尾时用于缺失且没有同等用途文档的项目。沿用项目语言与目录，换成实际日期、分支和事实。未发生的内容留空，不将示例或占位文字提交到仓库。

## AGENTS.md

```markdown
# 项目协作约定

- 开工先读 docs/HANDOFF.md 和 docs/tasks.md，必要时查阅 docs/decisions.md 与 docs/discussion.md。
- 保留已确认的决定，待讨论的方案单独记录。不要提交凭据、个人隐私或无关缓存。
- 用户要求收尾同步时由一个会话汇总进度，更新交接条和相关文档，按授权范围提交与推送。安装了 project-handoff 时可直接调用。
```

## docs/tasks.md

```markdown
# 工作任务

最后更新于 YYYY-MM-DD

## 进行中
- [ ] 当前任务、实际进度和阻塞

## 下一步
- [ ] 具体行动及验收条件

## 已完成
- [x] 完成事项及日期
```

## docs/decisions.md

```markdown
# 已确认决策

## YYYY-MM-DD · 决策主题
- 已确认的结论
- 原因与影响范围
```

## docs/discussion.md

```markdown
# 讨论记录

## YYYY-MM-DD · 议题
- 讨论过的方案和取舍
- 待确认事项与验证方式
```

## docs/HANDOFF.md

```markdown
# 交接状态

- YYYY-MM-DD HH:MM · 当前分支
- 本轮已完成的工作及验证结果
- 未解决的问题或阻塞
- 下次开工的第一步
```
