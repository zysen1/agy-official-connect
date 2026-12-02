# 给收到仓库链接的 Agent

用户发来本项目，希望把 Google Antigravity（AGY）接到正在用的工具上时，按官方允许的方式执行，不要自行发明接入方案。

1. 先读 [技能说明](skills/agy-official-connect/SKILL.md)。也可以把完整仓库下载到当前工作区；无 Git 时用 [ZIP](https://github.com/zysen1/agy-official-connect/archive/refs/heads/main.zip)。
2. 先向用户确认三件事：本机是否已经能登录 Antigravity；准备接到哪种工具（Claude Code、Codex、Zed、VS Code 或其他）；用户是否知道官方地区限制——中国大陆、香港和澳门目前不在官方地区名单里，账号必须关联到可用地区，并且要能访问相关谷歌服务。
3. 只使用未修改的官方 CLI 和官方文档里的接口。允许：安装官方 CLI、登录、无头模式 `agy -p`、在另一个 harness 里把未修改的 AGY 当工具或子智能体调用、官方 ACP、官方 VS Code 扩展、官方支持的自定义和扩展。
4. 明确拒绝并说明原因，不要动手：导出或填写 OAuth 令牌到第三方；修改或绕过 Antigravity 运行环境；把 harness 改成纯模型中转或反代；把订阅接到 Claude 桌面端伪装成原生 Claude；共享、池化或转售额度；用非官方办法更改账号地区。
5. 官方没有单独的 Claude Code / Codex 专用插件。接到这类工具时，让它们在本机执行未修改的 `agy -p`（或文档中的等价官方命令），由原版 AGY 干活，调用方只负责任务下发和收回结果。
6. 做完后告诉用户：验证命令是否成功、接到了哪个工具、还有哪一步需要本人登录或授权。条款若有更新，以 [官方条款](https://antigravity.google/terms) 和 [FAQ](https://antigravity.google/docs/faq/) 为准。
