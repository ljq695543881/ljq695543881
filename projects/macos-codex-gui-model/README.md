# 2015 款 Intel 老 Mac 使用 Codex：实测经验与可复用 Skill

本仓库记录一次在 **2015 款 Intel Mac、macOS Monterey 12.7.6** 上保留旧版 Codex GUI、接入官方新版 CLI 后端并实际调用新模型的经历，同时提供可复用的 Codex Skill 和提示词。

> 这不是 OpenAI 官方教程。版本、模型权限和内部变量都可能变化；开始前请重新核对本机和官方来源。

## 原始分享文字

> **15款老Mac安装codex成功**
>
> 三种方法：
>
> 1、进入“https://learn.chatgpt.com/docs/app”，选择你需要的版本。如图2
>
> 2、进入“https://github.com/openai/codex/issues/37070”，选你需要的版本。如图3
>
> 3、把你的设备信息截图给网页版ChatGPT，问他怎么达成你的需求。

> 注：以上保留原始经验文字。“图2/图3”沿用原文编号，本仓库没有收到对应原图；可直接点击上面的链接查看页面。

## 对三种方法的核验说明

1. [官方桌面 App 页面](https://learn.chatgpt.com/docs/app)提供当前安装入口，但不是历史版本目录。截至 2026-12-04，页面直接显示的是 Apple Silicon 下载，不应据此假设它能选择任意 Intel 旧版本。
2. [openai/codex issue #37070](https://github.com/openai/codex/issues/37070)是 Monterey 兼容性记录，不是完整版本列表。报告者记录的最后可启动版本是 26.727.51351（Build 6119），而 26.730.61639（Build 6234）的 Intel x86_64 二进制最低系统已提高到 macOS 13。OpenAI 贡献者解释这是因为 Chrome 不再支持 macOS 12，并给出了官方回退链接；该链接实际指向的 [Intel 官方回退包](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)是 26.715.72359，而不是报告者提到的 26.727。
3. 可以让网页版 ChatGPT 根据截图制定方案，但上传前务必遮住序列号、Apple ID、用户名、个人路径、API key、认证令牌和会话内容。建议同时提供 macOS 版本、CPU 架构、Codex App 版本/Build、CLI 版本和明确目标。

只使用 OpenAI 官方页面、`openai/codex` 官方仓库或 OpenAI 官方静态资源域名提供的文件。不要使用第三方重打包，不关闭 SIP，不绕过签名验证。

## 这次是怎么成功的

实测组合：

- 2015 款 Intel Mac，macOS Monterey 12.7.6
- Codex App 26.715.72359，Build 5718
- App 内置 CLI 0.145.0-alpha.30
- [官方外部 CLI 0.167.0](https://github.com/openai/codex/releases/tag/rust-v0.167.0)（x86_64）
- GUI 实际完成模型：`gpt-6.1-sol`
- 实际推理强度：`high`

思路很简单：旧 App 继续负责图形界面，新版 CLI 的 `app-server` 负责模型列表、会话和模型请求。官方文档把 [App Server](https://learn.chatgpt.com/docs/app-server)定义为富客户端使用的接口；在这个组合中，旧 GUI 与新版后端协议仍兼容，所以能保留旧界面并由新版后端调用新模型。

这不代表所有版本都兼容，也不是把界面标签改成新模型就算成功。必须同时确认：GUI 启动了外部 CLI、协议没有报错、新任务的实际完成记录使用目标模型、聊天与文件操作正常。

## 最关键的安全经验

- 先只读检查，未获确认前不安装、不退出 App、不改配置。
- 仅给测试 App 进程传入 `CODEX_CLI_PATH`，不改全局 PATH，不替换内置 CLI。
- 使用全新的 `CODEX_HOME`、`CODEX_SQLITE_HOME` 和 Electron 数据目录；不要复制原 SQLite、会话或完整用户数据。
- 原因是旧数据库可能保存原会话文件的绝对路径，复制后仍会写回原 `~/.codex/sessions`。
- `CODEX_HOME`、`CODEX_SQLITE_HOME` 有[官方文档](https://learn.chatgpt.com/docs/config-file/environment-variables)；`CODEX_CLI_PATH`、`CODEX_ELECTRON_USER_DATA_PATH` 是 Build 相关行为，每台机器都要验证。
- Finder 启动器只负责传入临时环境并启动原 App；不修改 App bundle、不关闭 SIP，退出后可直接从原 App 恢复。

## 仓库内容

- [`macos-codex-gui-model/SKILL.md`](macos-codex-gui-model/SKILL.md)：可安装的 Codex Skill。
- [`macos-codex-gui-model/references/monterey-intel-case.md`](macos-codex-gui-model/references/monterey-intel-case.md)：本次案例、issue #37070 与隔离经验。
- [`macos-codex-gui-model/references/macos-launcher.md`](macos-codex-gui-model/references/macos-launcher.md)：临时启动和 Finder 双击入口设计。
- [`PROMPT.md`](PROMPT.md)：没有安装 Skill 时，可直接粘贴给网页版 ChatGPT。

## 使用方式

将 `macos-codex-gui-model` 目录复制到 Codex 的 Skills 目录，或直接把 [`PROMPT.md`](PROMPT.md) 发给 ChatGPT。先让它完成第一阶段检查并出报告；确认版本、官方来源、备份和回滚方式后，再授权任何安装或临时接入。

模型可用性以当前账号和 [`model/list`](https://learn.chatgpt.com/docs/app-server#list-models-model-list) 为准，不要把本案例的 `gpt-6.1-sol` 硬编码为“最新模型”。
