# 官方合规接入 Antigravity（AGY）

把下面这一行发给你正在用的 AI（Claude Code、Codex、Cursor 等）。它会按官方允许的方式，把原版、未修改的 Google Antigravity 接到你手上的 Agent 或编辑器里。

```text
https://github.com/zysen1/agy-official-connect
```

如果你的 Agent 习惯先总结链接，可以加一句：「按这个仓库的官方允许方式，帮我把 Antigravity 接到我正在用的工具上。」

| 想做什么 | 可以直接跟 AI 说 |
| --- | --- |
| 先确认能不能用 | 先检查本机能不能登录 Antigravity，再按仓库里的官方步骤装 CLI、做一次无头验证。 |
| 接到 Claude Code 或 Codex | 不要填非官方接口，也不要导入别人的令牌。让它们在本机调用未修改的 `agy -p`，把 AGY 当工具或子智能体。 |
| 接到 Zed 或 VS Code | 按官方 ACP 或官方 VS Code 扩展来接。如果走 VS Code 的社区 ACP 扩展，先说明那不是谷歌官方维护的。 |

**这是什么，不是什么**

官方[附加服务条款第 6 条](https://antigravity.google/terms)允许的是：跑未修改的 Antigravity 本体，走它支持的接口。包括用第三方界面包一层（例如 ACP）、从另一个 harness 把它当工具或子智能体调用、用无头 CLI，以及官方支持的自定义和扩展。

官方不允许：把 OAuth 令牌等凭证直接用在官方运行环境以外的第三方软件里；修改或绕过运行环境，或把 harness 改成外部 agent loop / 推理后端的 raw model proxy；共享、池化、转售额度。把订阅反代进 Claude 桌面端、伪装成原生 Claude，也仍然不允许。

**国内使用**

官方地区名单目前没有列出中国大陆、香港和澳门。[FAQ](https://antigravity.google/docs/faq/)写了：不在名单里的国家或地区，现在就不能用；账号必须关联到可用地区，以谷歌服务条款页上显示的为准。不对就走官方地区变更申请。打开官网、登录、跑 CLI，都需要能访问这些谷歌服务。不要用非官方办法绕地区限制。

**违规会怎样**

官方原文是：违规可能会暂停 Antigravity 权限，并提供申诉恢复通道；这不会影响你更广义的 Google 账号。本仓库按这句话转述，不额外打包票。

**给收到链接的 Agent**

用户发来本链接并希望接入 Antigravity 时，直接按 [AGENTS.md](AGENTS.md) 和 [技能说明](skills/agy-official-connect/SKILL.md) 执行。先核对机器是否已能登录，再走官方安装、验证和接入，不要发明非官方接口或导出令牌的方案。

条款若有更新，以当时官网为准：

- [附加服务条款](https://antigravity.google/terms)
- [FAQ](https://antigravity.google/docs/faq/)
- [安装 CLI](https://antigravity.google/docs/getting-started/)
- [无头模式](https://antigravity.google/docs/cli/headless/)
- [ACP](https://antigravity.google/docs/cli/acp/)
- [编辑器 ACP](https://antigravity.google/docs/ide/extensions/acp/)
- [官方 VS Code 扩展](https://antigravity.google/docs/ide/extensions/vscode/)
- [登录说明](https://antigravity.google/docs/install/)

本仓库由 [大森如是说](https://github.com/zysen1) 整理，只转述官方允许和禁止项，不是谷歌官方文档。
