# TZ Desktop 1.0.6 候选版

[1.0.6 候选版](docs/releases/1.0.6.zh-CN.md)更新了服务器公钥。以下下载链接仍为已发布的 1.0.5，旧版无法用新密钥建立授权。

**简体中文** | [English](README.en.md)

TZ Desktop 是基于 Telegram Desktop 定制的 Windows x64 即时通信客户端，默认使用简体中文，连接天泽集团的 TZ 服务。

## Windows x64 下载

[1.0.5 LTO 正式版](https://github.com/dayou0168/tz-desktop/releases/tag/1.0.5) 已发布。安装版和便携版任选一个，再下载校验文件。

| 文件 | 用途 |
|---|---|
| [TZ-1.0.5-Setup.exe](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-Setup.exe) | **安装版**，日常使用推荐下载此文件。 |
| [TZ-1.0.5-windows-x64.zip](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-windows-x64.zip) | **便携版**，完整解压后运行 `TZ.exe`，保留同目录的 `modules` 文件夹。 |
| [TZ-1.0.5-symbols.zip](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/TZ-1.0.5-symbols.zip) | 调试符号，仅供开发和崩溃分析。 |
| [SHA256SUMS.txt](https://github.com/dayou0168/tz-desktop/releases/download/1.0.5/SHA256SUMS.txt) | 以上三个文件的 SHA-256 校验值。 |

安装程序和便携包内的 `TZ.exe` 均未进行 Authenticode 签名。Windows 可能提示未知发布者。请从本仓库下载并按[校验步骤](docs/releases/1.0.5.zh-CN.md)核对文件。如果校验失败，请勿运行。

## 登录和修改密码

1. 使用管理员预先创建的 TZ 账号和初始密码登录。需要重置密码时，请联系管理员。
2. 打开 **设置 → 隐私与安全 → 修改登录密码**，输入当前密码，再输入两次新密码。新密码至少 8 个字符，且要与当前密码不同。
3. 修改后用新密码登录。TZ 登录密码与两步验证密码相互独立。

## 连接与开发

客户端使用 `tztg.tianze8.cc:2398`、DC2 和内置 RSA 公钥。公开分享链接使用 `https://tg.tianze8.cc/`。自建服务需要匹配客户端的接入地址和密钥。服务端和后台见 [TZ Server v1.0.8](https://github.com/dayou0168/tz-server/blob/main/README.zh-CN.md)。

- [1.0.5 更新与校验](docs/releases/1.0.5.zh-CN.md) · [项目接管与联调](docs/TZ_PROJECT_HANDOFF.zh-CN.md)
- [Windows x64 LTO 构建](docs/TZ_WINDOWS_1.0.5_LTO_CODEX.zh-CN.md) · [上游依赖说明](docs/building-win.md)

## 上游、许可证与第三方组件

TZ Desktop 是基于 [Telegram Desktop](https://github.com/telegramdesktop/tdesktop) 的衍生项目。Telegram Desktop 及其原始代码归相应上游作者和贡献者所有；本项目不是 Telegram 官方客户端，也不应被理解为由 Telegram 官方发布或背书。

本仓库代码按照 [GNU GPL v3（含 OpenSSL 链接例外）](LICENSE) 提供。第三方组件仍分别适用其各自许可证和声明；可参阅英文页保留的[第三方组件列表](README.en.md#third-party)、[`LEGAL`](LEGAL) 以及 [`Telegram/ThirdParty`](Telegram/ThirdParty) 中随源码提供的许可文件。
