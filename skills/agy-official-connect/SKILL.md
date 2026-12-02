---
name: agy-official-connect
description: 用户要把 Google Antigravity（AGY）按官方允许的方式接到 Claude Code、Codex、Zed、VS Code 或其他 Agent 时使用。只走未修改的官方 CLI 和支持的接口，拒绝反代、导出令牌、修改运行环境和共享额度。
---

# 按官方允许的方式接入 Antigravity

先看用户已经有什么。本机已经能登录 Antigravity，就从检查 CLI 和做一次无头验证开始；还没装或还没登录，就按官方文档安装和登录。用户已经指定要接到 Claude Code、Codex、Zed 或 VS Code 时，直接沿用，不重复询问。

本技能只覆盖官方允许的路径。条款若有更新，以 [附加服务条款](https://antigravity.google/terms) 和 [FAQ](https://antigravity.google/docs/faq/) 为准，不要凭记忆或第三方截图改写允许范围。

## 先说清边界

允许：跑未修改的 Antigravity 本体，走它支持的接口。包括用第三方界面包一层（例如官方说的 Agent Client Protocol / ACP）、从另一个 harness 把它当工具或子智能体调用、用无头 CLI，以及官方支持的自定义和扩展（自定义 Agent、MCP、Skill、规则、钩子、插件等）。

禁止，遇到这些请求要拒绝并说明原因，改走上面的允许项：

- 把 Antigravity 给的登录凭证（例如 OAuth 令牌）直接塞进官方运行环境以外的第三方软件里用
- 修改或绕过官方运行环境，或把 harness 改造成给外部 Agent 循环或推理后端用的纯模型中转
- 把个人额度拿去共享、池化或转售
- 把 Gemini 或 AGY 的订阅反代进 Claude 桌面端，伪装成原生 Claude
- 用非官方办法更改账号地区

官方原文对违规的表述是：可能会暂停 Antigravity 权限，并提供申诉恢复通道；这不会影响更广义的 Google 账号。向用户转述时不要再加「绝对」「一定没事」或「第一次都能过」。

## 国内和地区

官方地区名单目前没有列出中国大陆、香港和澳门。FAQ 写了：不在名单里的国家或地区，现在就不能用；账号必须关联到可用地区，以谷歌服务条款页上显示的为准。不对就走官方地区变更申请。打开官网、登录、跑 CLI，都需要能访问这些谷歌服务。不要提供非官方绕过方案。

如果当前环境访问不了官方安装地址或登录页，停在这一步，告诉用户缺的是网络或地区关联，而不是继续用第三方镜像、反代或改区教程。

## 安装官方 CLI 并登录

先检查 `agy --version`。已经能运行，就不必重装。还没有 CLI 时，只用官方安装方式：

- macOS / Linux：`curl -fsSL https://antigravity.google/cli/install.sh | bash`
- Windows：`irm https://antigravity.google/cli/install.ps1 | iex`

安装说明见 [Getting Started](https://antigravity.google/docs/getting-started/) 和 [Install](https://antigravity.google/docs/install/)。安装后运行 `agy --version`，再运行 `agy`，按提示用 Google 账号登录。官方写了，同一台电脑上，桌面版、CLI 和编辑器扩展可以共用这份登录。登录过程中的账号、令牌和验证码不要写入仓库、截图或对话记录。

## 无头模式最小验证

登录成功后，先在终端跑官网示例，等到它答完并退出：

```bash
agy -p "In one sentence, what is a git rebase?"
```

这就是官方说的无头模式，文档在 [Headless](https://antigravity.google/docs/cli/headless/)。验证失败时，先排查登录、网络和地区，不要改用非官方接口重试。

## 接到 Claude Code 或 Codex

官方没有单独的 Claude Code / Codex 专用插件。不要去填非官方 API 地址，也不要导入别人的令牌。

让 Claude Code 或 Codex 在本机执行官方命令，例如：

```bash
agy -p "请检查当前方案里最值得改的三处，先给修改清单"
```

这就是官方说的：把未修改的 AGY 当作工具或子智能体来调用。活还是原版 Antigravity 在干，Claude Code 或 Codex 只负责下任务、收回结果。用户的任务内容可以换成他正在做的事情，但调用方式必须仍是本机官方命令。

如果当前 Agent 就是 Claude Code 或 Codex，验证通过后可以直接这样调用一次，把真实返回结果给用户看。

## 接到 Zed 或 VS Code

想在编辑器里直接对话时，用官方的 ACP。先确认 `agy acp --help` 能用，需要的话再执行 `agy acp --login`。文档：[CLI ACP](https://antigravity.google/docs/cli/acp/)、[编辑器 ACP](https://antigravity.google/docs/ide/extensions/acp/)。

在 Zed 里打开设置文件，加上官方这份配置：

```json
{
  "agent_servers": {
    "Antigravity": {
      "type": "custom",
      "command": "agy",
      "args": ["acp"]
    }
  }
}
```

然后在 Agent 面板里点加号，选 External Agents 下面的 Antigravity。改配置前先看用户现有设置，只追加缺失项，不要覆盖其他配置。

VS Code 优先走官方扩展：在扩展市场搜索 Google Antigravity，按 [官方 VS Code 扩展说明](https://antigravity.google/docs/ide/extensions/vscode/) 安装后，点图标登录。另一条路是 ACP：官方写了，VS Code 本身不原生支持 ACP，需要先装社区的 ACP Client 扩展，再在 `settings.json` 里加上 `agy acp`。社区扩展不是谷歌官方维护的，执行前要明确告诉用户。

## 完成后怎么交代

用几句实话告诉用户：CLI 是否已安装并登录、无头验证是否通过、已经接到了哪个工具、还剩哪一步需要他本人在登录页或编辑器里确认。不要声称「完全合规」或保证主账号不受任何影响；按官方原文转述即可。
