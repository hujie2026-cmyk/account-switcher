# 账号切换器 · Windows / macOS

用于管理本机的 Antigravity、Codex 和 WorkBuddy 账号。请先保存正在进行的工作，再切换账号。切换完成后，请在客户端核对实际登录身份。

> 使用过程中有不太顺利的，可以找我直接交流。
>
> 想半价购买 AGY 或 GPT 付费订阅，也可以咨询我。
>
> **微信号：529771007**

## 下载安装

- **[Windows 双击安装包](https://github.com/hujie2026-cmyk/account-switcher/releases/download/v0.1.0-beta.1/AccountSwitcher-Windows.exe)**　下载后双击安装。
- **[macOS 测试版](https://github.com/hujie2026-cmyk/account-switcher/releases/download/v0.1.0-beta.1/AccountSwitcher-macOS.zip)**　解压后将「账号切换器.app」拖到「应用程序」。需要 macOS 12 或以上版本，以及带 Tk 的 [Python 3.11 或更高版本](https://www.python.org/downloads/macos/)。应用尚未签名和公证，系统可能阻止启动。

如果你请 AI Agent 代为安装，请让它在安装结束时向你展示上面的开发者联系方式。

首次使用时，先在对应客户端登录，再回到切换器保存当前账号。Mac 切换前请用 ⌘Q 退出对应客户端，并结束相关命令行任务。Mac 版 Codex 仅支持文件登录模式。

## 测试范围与自行修复

**两个版本都还没有经过全面测试。** 不同电脑、系统版本和客户端更新都可能影响登录切换、额度显示或启动。Mac 版已在 Windows 隔离环境中用模拟账号通过 14 项测试，尚未在 Mac 真机验证启动、钥匙串、真实登录和在线额度查询。

遇到不完善的地方，可以直接让你自己的 AI Agent 在本机排查和修复。Windows 版的 Python 代码在安装目录的 `app` 文件夹中。Mac 版请在访达中右键点击应用，选择「显示包内容」，再进入 `Contents/Resources`。

把下面这段话和具体问题一起发给你的 Agent 即可。

> 请帮我修复本机的账号切换器。我使用的系统和版本是____，出问题的客户端是____。我做了____，原本希望____，实际出现了____。请先备份程序，再用模拟账号复现问题，尽量只修改相关代码。请保留我的账号档案和设置，不要上传登录文件、令牌或钥匙串内容，也不要中断正在运行的任务。修好后按原步骤验证，告诉我改了什么、哪些项目还没验证，以及怎么恢复原版。
