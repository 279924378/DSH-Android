# 安全与风险声明

本文件面向用户：它说明这个 App 会以什么权限操作你的手机、哪些边界是硬性的、哪些不是。安装前请读完。

维护者的技术描述见 [架构文档](docs/ARCHITECTURE.md)；社区 PR 的审查与署名规则见 [CONTRIBUTORS](docs/CONTRIBUTORS.md)。

## 一、这个 App 会做什么

DSH-Android 让模型在你的手机上执行动作：读写文件、操作 App 界面、修改系统设置、读取通知/通讯录/短信/日历、执行 shell 命令、按规则自动运行任务。能做什么取决于你授予的系统权限；一旦开启，模型可以在你不知情的具体时刻调用它们。

## 二、两条高权限通道

### 2.1 Shizuku / 自连 ADB = uid 2000，等同 `adb shell`

`adb_shell` 以 Android 的 **shell 用户（uid 2000）** 执行命令，**权限等同在电脑上执行 `adb shell`**（[ARCHITECTURE.md](docs/ARCHITECTURE.md) 对 `adb_shell`、自连 ADB 与 Shizuku 三处落点的描述一致）。它可以：

- 读写共享存储（`/sdcard`），包括 `Android/data`、`Android/obb`；
- 执行 `pm` / `am` / `cmd` / `dumpsys` / `settings` 等系统命令；
- 在多数设备上修改系统设置。

它**不是 root**：不能越权到其他 App 的私有数据，不能刷写分区，不能绕过 SELinux。

**风险**：开启这条通道，等于把上述能力交给 App 内的模型。若模型被提示注入（网页内容、其他 App 的界面文本、插件、技能文档里嵌入的指令），它可能借这条通道做出你没有预期的动作。

### 2.2 无障碍服务

读屏、点按、滑动、文字输入依赖无障碍服务。开启后模型可读取当前屏幕上的文本，并可模拟点击与输入。

**风险**：屏幕内容会进入模型上下文。密码框（`isPassword`）与 `FLAG_SECURE` 页面有排除，但第三方 App 内显示的照片、验证码、聊天内容等没有通用识别能力。

## 三、权限模式

| 模式 | 行为 |
|---|---|
| 仅可查看（`read-only`） | 拒绝一切需要审批的动作，包含敏感数据读取 |
| 操作需确认（`workspace-write`） | 读取类直接执行，其余弹审批卡片 |
| 完全访问（`danger-full-access`，**默认**） | 除给别人发消息外全部自动允许 |

**默认档是完全访问，且没有生物识别确认。** 首次安装后不主动切换权限档，模型的大部分动作不会弹卡。

## 四、自动化（无人值守）

规则触发的 `auto_*` 会话没有人在场：只有规则白名单内的工具能执行，需要审批的一律拒绝，需要解锁的工具会等待。这类运行不会询问你。

## 五、数据流向

- 你的输入、屏幕内容、截图会发送给**你自己配置的模型服务商**（DeepSeek 或第三方 OpenAI 兼容接口）。本项目没有自有服务器。
- API key 存在 Android Keystore 加密的 `noBackupFilesDir`，`allowBackup=false`。
- 远程模式（SSH 驱动电脑上的 dsh）下，会话数据在那台电脑上，不在手机上。

## 六、明确的边界（不会做的事）

- **不做 root**：不请求、不使用 root 权限。
- **不做内核级隔离**：没有 seccomp / LSM / uid 降权。安全上限就是执行时的 uid。
- **不宣称文件访问硬隔离**：App 声明了「所有文件访问」，AI 发起的文件读写可触及共享存储上的任意路径（除 App 内维护的拒绝清单）。
- **不保证拦住恶意操作**：见下节。

### 关于命令禁止清单（hardline）

命令会经过 `plugin-guard` 的禁止清单检查：删除受保护目录、刷分区、重启、恢复出厂、卸载系统包、`curl|sh` 等。该检查的实现自述为：

> The checker parses shell text approximately … and **errs on the side of blocking for the listed categories only**.（[hardline.js](js/packages/plugin-guard/hardline.js)）

即：它是**词法匹配**，只覆盖已列举的形态，**不能阻止等价变形**。它降低误操作，**不是对抗恶意提示注入的硬边界**。

## 七、报告安全问题

请**不要**在公开 Issue 中贴漏洞细节、密钥、真实用户数据或完整诊断包。

1. 打开本仓库的 [Security Advisories](security/advisories) 页面；
2. 若存在 **Report a vulnerability** 入口，用它私下提交；
3. 若没有该入口，先开一个只问「如何私下联系维护者」的 Issue，等待回复，**不要在公开 Issue 里描述细节**。

`SECURITY.md` 本身不会启用 GitHub 的私密漏洞报告功能；报告前请确认进入的是私密报告表单。

报告中请包含：App 版本与构建号、Android 版本与 ABI、问题影响与最小复现步骤、脱敏日志。**不需要**提供真实 API key、SSH 私钥或登录令牌。

## 八、免责

本项目是社区项目，按「原样」提供，不做任何担保。以自动化方式操作第三方 App 与网站可能违反其用户协议，存在功能受限或封号风险，请自行判断并承担。你授权的动作（以及完全访问 / 自动化模式下替你执行的动作）由你负责。

许可证见 [LICENSE](LICENSE)。
