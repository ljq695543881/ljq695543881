---
name: macos-codex-gui-model
description: 在 macOS 上诊断 Codex 桌面端无法使用指定模型的问题，在用户授权后用官方外部 CLI 和独立数据目录验证真实 GUI 调用，或制作可双击的启动器。适用于 2015 款 Intel Mac、Monterey、其他旧版 macOS 和 Apple Silicon 的兼容性排查。
---

# 在 macOS 的 Codex GUI 中验证指定模型

成功标准是用户从原 Codex GUI 发出新任务，进程证据表明 GUI 使用指定 CLI，且对应回合记录证明指定模型生成了回复。界面标签可滞后。CLI 单独可调用、模型出现在选择器、配置写了模型名，都不足以证明 GUI 调用成功。

遇到 Intel Mac 或 macOS Monterey 时，先读[已核验案例与官方兼容性记录](references/monterey-intel-case.md)。不要把当前 App 下载页当成历史版本索引，也不要从第三方镜像下载 App 或 CLI。

## 1. 只读检查

- 保留用户指定的模型标识。目标为“最新”时查当前官方文档、发行说明和账号条件。核对 `sw_vers`、`uname -m`、实际 App 位置、版本、Build、内置 CLI 和已经安装的独立 CLI。把 `command -v codex` 的结果与正在运行的 app-server 路径分开，检查是否只是 App 内置 CLI、npm shim 或符号链接。
- 先看目标机器能否正常使用官方受支持的 GUI。需要外部 CLI 时，核对官方发行包、架构、最低系统要求、签名和可用的发行校验值。用实际二进制验证 `--version` 和 `app-server --help`。Intel 与 Apple Silicon 重新选包，不能把上一台机器的版本或路径当成默认。只有得到安装授权才安装，保留同一官方包中的配套可执行文件。
- 针对目标 App Build 核对外部 CLI 选择逻辑及 Electron 数据目录。必要时只读定位 App bundle 代码中相关变量的实际使用位置。曾验证过 `CODEX_CLI_PATH` 和 `CODEX_ELECTRON_USER_DATA_PATH`，它们属于 Build 相关行为，不能只凭变量存在就推断生效。静态 app-server 协议核对只能作预判。
- 报告选用版本、目标模型、兼容性证据、未知项和回滚方式。只读请求到此结束。安装、关闭正在运行的 GUI、临时接入和发布启动器均按用户实际授权执行。

## 为什么替换后端可能成功

Codex 桌面 App 可视为 GUI 客户端，CLI 的 `app-server` 负责模型列表、会话、审批和流式事件等后端协议。旧 GUI 若仍能与新版 `app-server` 完成同一套协议握手，就可能在保留旧界面的同时，由新版 CLI 识别并调用新模型。该机制只能解释“为什么有可能成功”，不保证任意 App/CLI 组合兼容；必须逐机验证进程路径、协议交互和实际完成回合。

## 2. 隔离后启动

- 从新的私有目录开始，分别隔离 Codex 主目录、SQLite 状态和 Electron 数据。复用的目录只能来自这套独立配置。**不复制原认证、会话、SQLite 或完整 Electron 数据。** 复制来的 SQLite 可能保留原 `rollout_path` 的绝对路径，即使 `CODEX_HOME` 已指向别处，恢复旧任务仍可能向原会话追加记录。检查配置中的 `sqlite_home` 等路径覆盖。首次登录通过 GUI，由用户用自己的账号完成。
- 在启动前记录原配置、认证文件和关键会话的可比较状态，使用私下的只读校验，避免输出认证材料、完整进程环境、对话正文或原始日志。不要为了备份或回滚复制认证文件。保留原 App、内置 CLI、全局 PATH 和系统安全机制。
- 当前 App 若承载这次对话，先备好下一入口，交给用户用 `⌘Q` 退出。避免强杀、无限等待、全局 `launchctl setenv` 和可能反复重启的后台任务。不要删除原 IPC socket。仅在确认原 App 已退出后，用单进程环境变量启动实际 App 二进制。具体启动和双击入口参见 [macOS 启动参考](references/macos-launcher.md)。

## 3. 验证、失败分类和回滚

- 在用户同意后，让用户通过 GUI 新建本地任务、选定模型并发送一条无敏感信息的测试消息。通过进程父子关系和可执行文件映射确认外部 CLI，通过实际打开文件的路径确认独立状态目录。检查该新回合的模型、推理强度、回复及完成/用量信息。只提取相关字段，核查回退或模型重路由。若只看到请求模型而缺少完成证据，明确标注未验证。
- 聊天通过后，按范围用一次性文件测试 GUI 发起的读取与修改。报告基础交互、功能异常和回滚结果。若只做了签名、模拟启动或进程检查，分开标记，不能声称 GUI 端到端通过。
- 分别诊断：App 根本没进入测试启动、启动了内置 CLI、GUI 与外部 app-server 协议不通、服务器拒绝版本、账号/工作区无模型权限、会话被重路由、状态目录串用。证据不足时不猜。发现原状态被写入或发生功能异常，停止测试，退出测试实例并按用户意图正常打开原 App。核实内置 CLI 路径和原数据；若旧记录已被追加，保留现有内容并报告，不能自动用旧备份覆盖。

## 已验证过的一台机器

Intel Mac、Monterey 12.7.6、桌面 App 26.715.72359（Build 5718）和官方外部 CLI 0.167.0 的组合，曾在旧 GUI 完成 `gpt-6.1-sol` 回合，推理强度为 `high`。当时复制的 SQLite 引发原会话追加，因此后续方案采用全新目录。后来生成的独立启动器通过签名、模拟启动和已有进程检测，首次登录及双击后实际模型调用仍需按目标机器验证。此案例只记录当时结果；当前模型和账号可用性应通过官方模型页与 `model/list` 重新核实。

查证入口：[桌面 App](https://learn.chatgpt.com/docs/app)、[Monterey 兼容性 issue #37070](https://github.com/openai/codex/issues/37070)、[模型](https://learn.chatgpt.com/docs/models?surface=app)、[环境变量](https://learn.chatgpt.com/docs/config-file/environment-variables)、[App Server](https://learn.chatgpt.com/docs/app-server)、[发行说明](https://learn.chatgpt.com/docs/changelog)。
