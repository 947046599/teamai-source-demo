# TeamAI 来源订阅示例

这个仓库公开一个测试技能 `source-sync-check`，可用来验证 `teamai source` 订阅和技能更新。

在已经初始化 TeamAI 的工作区运行：

```powershell
teamai source add https://github.com/947046599/teamai-source-demo.git --name source-demo
teamai source browse source-demo
teamai pull
```

`browse` 应列出 `source-sync-check`。同步后，在新的 AI 会话中输入「运行 source-sync-check」，预期看到 `TEAMAI-SOURCE-DEMO-V1`。

要测试更新，把 `skills/source-sync-check/SKILL.md` 中的标记改成 `TEAMAI-SOURCE-DEMO-V2` 并推送到默认分支。然后在订阅的工作区运行 `teamai pull --force`，开启新会话再运行一次该技能。
