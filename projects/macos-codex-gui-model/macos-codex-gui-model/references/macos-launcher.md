# macOS 上的临时启动和双击入口

仅在目标 Build 的变量解析和用户授权已经确认后采用。若该 Build 忽略变量或无法验证隔离，停止并报告。

## 单次验证

先获取真实 App 可执行路径和外部 CLI 二进制路径。为本次方案准备新建的、非符号链接的私有目录 `profile_root`，与原 App 和原 Codex 数据目录无重叠；复用时确认其来源。由用户完全退出原 App 后，下面这段可作为启动模板，三个变量须事先设置为本机已核实的绝对路径。

```sh
(
  set -eu
  : "${app_executable:?set app_executable}"
  : "${external_cli:?set external_cli}"
  : "${profile_root:?set profile_root}"
  umask 077
  /bin/mkdir -p "$profile_root/codex-home" "$profile_root/app-data"
  /usr/bin/env \
    CODEX_CLI_PATH="$external_cli" \
    CODEX_HOME="$profile_root/codex-home" \
    CODEX_SQLITE_HOME="$profile_root/codex-home" \
    CODEX_ELECTRON_USER_DATA_PATH="$profile_root/app-data" \
    "$app_executable" "--user-data-dir=$profile_root/app-data"
)
```

`CODEX_HOME`、`CODEX_SQLITE_HOME` 属于公开配置。另两个变量需要目标 Build 的本机证据。`--user-data-dir` 也要实测，有的 Build 会从主进程代码覆盖它。只有在**全新隔离的 `CODEX_HOME`** 内，才可按用户授权新建或修改它自己的 `config.toml`，写入 `model = "<目标模型 ID>"` 作为默认值；绝不能修改原来的 `~/.codex/config.toml`。临时命令运行期间保持终端打开。也可以先准备双击入口，再由用户用它完成首次验证。

## 发布独立的 Finder 启动器

- 用 macOS 自带的 AppleScript 应用（`osacompile`）或 Automator 制作新的 `.app`。从原 App 和已签名的外部 CLI 启动，传递上面的进程环境；保持原 App bundle 原样。使用可双击的明确命名，并在用户授权后将新入口放入其「应用程序」。可拖到 Dock。
- 启动前核对二进制仍存在、独立目录可用、没有原 App 正在运行。用 `ps -axww -o command=` 和经本机验证的可执行路径识别进程。曾在 Monterey 上遇到 `pgrep` 漏报；校验检测分支时要对照实际运行的进程。若已有原实例，弹窗提醒按 `⌘Q` 后重试，避免 LaunchServices 将启动请求交给已有实例。
- 无终端启动可用 `nohup /usr/bin/env …` 调用实际二进制，把标准输入重定向至 `/dev/null`，将输出写入独立目录内权限受限的启动日志并在后台运行。启动器短暂检查是否立即退出并提示日志位置。不要用一个 Finder 替身或直接 `open -a` 来假定环境变量一定传入。
- 在新的暂存路径编译启动器并验证签名。签名失败时先区分沙箱问题和宿主真实签名问题，按权限在宿主侧只读复核。发布前用测试进程验证传入环境、独立模型默认值和退出保护。发布后，从实际入口双击，依据主流程验证真实 GUI 调用。回到原环境只需退出测试实例，再从原 App 条目正常打开。
