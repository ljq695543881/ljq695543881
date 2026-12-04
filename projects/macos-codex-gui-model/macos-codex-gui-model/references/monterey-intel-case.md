# Intel Mac 与 Monterey：已核验案例

## 先看官方兼容性记录

- [ChatGPT/Codex 桌面 App 官方页面](https://learn.chatgpt.com/docs/app)用于获取当前官方安装包，不是历史版本目录。页面内容会变化，下载前应重新核对架构和最低系统版本。
- [openai/codex issue #37070](https://github.com/openai/codex/issues/37070)记录了 Intel Mac、macOS Monterey 12.7.6 的兼容性断点：26.727.51351（Build 6119）仍可启动，26.730.61639（Build 6234）的 x86_64 可执行文件最低系统版本已变为 macOS 13。
- issue 中 OpenAI 贡献者说明，提高最低版本是因为 Chrome 不再支持 macOS 12，并提供了托管在 `persistent.oaistatic.com` 的官方回退包。Intel 链接指向 [26.715.72359 x64 包](https://persistent.oaistatic.com/codex-app-prod/ChatGPT-darwin-x64-26.715.72359.zip)。issue 是兼容性和回退记录，不是可任意挑选所有历史版本的下载页。

只使用 OpenAI 官方页面、官方 GitHub 仓库或 OpenAI 官方静态资源域名提供的文件。不要使用第三方重打包、关闭 SIP、绕过签名或修改 App bundle。

## 本次成功记录

- 机器：2015 款 Intel Mac，macOS Monterey 12.7.6。
- 原 App：26.715.72359，Build 5718；内置 CLI 为 0.145.0-alpha.30。
- 外部 CLI：[openai/codex 0.167.0 官方 Release](https://github.com/openai/codex/releases/tag/rust-v0.167.0)中的真实 x86_64 二进制。
- 接入方式：目标 Build 经本机检查会读取 `CODEX_CLI_PATH`；仅给单次 App 进程传入该变量，并同时使用新的 `CODEX_HOME`、`CODEX_SQLITE_HOME`、Electron 数据目录。
- 结果：旧版 App GUI 实际启动外部 CLI 的 `app-server`，新 GUI 任务完成了 `gpt-6.1-sol` 回合，推理强度为 `high`。

这只是 2026-11-10 左右该机器和账号的实测结果，不表示 0.167.0、`gpt-6.1-sol` 或这些内部变量长期有效。目标模型必须以当前官方模型页、账号权限和 `model/list` 返回为准。

## 为什么换后端能成功

官方 [Codex App Server 文档](https://learn.chatgpt.com/docs/app-server)说明，`app-server` 是富客户端使用的接口，涵盖认证、会话历史、审批和流式事件；其 `model/list` 返回值又取决于客户端和账号。这个案例中，旧 GUI 与新版 CLI 的协议碰巧仍兼容，因此 GUI 继续负责显示和交互，新版 CLI 的 `app-server` 负责识别并请求新模型。

这不是视觉上的“改模型名称”。界面可能仍显示旧标签，必须以外部 CLI 进程路径、版本和新回合的实际模型完成证据为准。

## 最重要的隔离经验

不要复制原来的 SQLite、会话或完整 Electron 数据到测试配置。复制后的数据库可能保留指向原 `~/.codex/sessions` 的绝对 `rollout_path`，导致测试任务继续写入原会话。应使用全新的独立目录，在 GUI 内重新登录并新建任务。

官方文档公开了 `CODEX_HOME` 和 `CODEX_SQLITE_HOME`。`CODEX_CLI_PATH` 与 `CODEX_ELECTRON_USER_DATA_PATH` 属于 Build 相关行为，必须在目标 App 上确认，不能当作稳定的公开接口。

## 分享设备截图时

可提供“关于本机”、Codex 的“关于”窗口、`sw_vers`、`uname -m` 和独立 CLI 版本。先遮住序列号、Apple ID、用户名、个人路径、认证令牌、API key、会话内容和其他隐私信息。
