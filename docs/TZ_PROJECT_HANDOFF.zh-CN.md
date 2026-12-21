# TZ Desktop 1.0.5 接管与联调

## 当前发布基线

| 项目 | 发布标签与提交 | 交接材料 |
|---|---|---|
| Windows x64 | [1.0.5](https://github.com/dayou0168/tz-desktop/releases/tag/1.0.5) · `aaa98229e2557de24866b63d6ab0b0fd064aaaee` | [安装包、便携包、符号及校验](releases/1.0.5.zh-CN.md) |
| 服务端与后台 | [v1.0.8](https://github.com/dayou0168/tz-server/releases/tag/v1.0.8) · `c207b22faedcbf1e5817d15ec91d3e72df4eae16` | [项目状态](https://github.com/dayou0168/tz-server/blob/main/docs/PROJECT_STATE.md) · [运维接管](https://github.com/dayou0168/tz-server/blob/main/docs/TAKEOVER.md) |

两个公开仓库都以 `main` 为默认分支，版本独立发布。复现发布版请按标签取源码。部署现场的实际版本、数据、网络和验收结果要单独记录。[2026 年 7 月的交接快照](https://github.com/dayou0168/tz-desktop/blob/1.0.5/docs/TZ_PROJECT_HANDOFF.zh-CN.md)仅供追溯。

## 新电脑接管

只需使用客户端时，从[下载页](../README.md)选择安装版或便携版。需要复现构建时，在新目录执行以下命令。

```powershell
git clone --recursive --branch 1.0.5 https://github.com/dayou0168/tz-desktop.git
Set-Location tz-desktop
git rev-parse HEAD
git describe --tags --exact-match
git submodule status --recursive
.\Telegram\build\tz\verify-tz-client.ps1
```

核对提交、版本和子模块后按 [Windows LTO 构建指南](TZ_WINDOWS_1.0.5_LTO_CODEX.zh-CN.md)操作。`1.0.5` 的发布说明记录了本地 MSVC 2022 构建。[Windows 工作流](../.github/workflows/tz-windows-release.yml)由手动触发，上传 Actions 构建产物，发布文件以 GitHub Release 为准。

## 客户端与服务端约定

| 核对项 | 预期 |
|---|---|
| 网络 | `tztg.tianze8.cc:2398` 直连 MTProto TCP，DC2，服务端私钥须与客户端内置公钥配对 |
| 链接 | `https://tg.tianze8.cc/` 提供邀请和用户名页面，`tz://` 唤起客户端 |
| 协议 | [客户端 Layer 225](../Telegram/SourceFiles/mtproto/scheme/api.tl) 在服务端 Layer 225–228 兼容范围内，服务端主层为 228 |
| 登录 | 默认使用管理后台预创建账号。修改登录密码使用 `TZ_LOGIN_PASSWORD_V1`，与两步验证独立 |
| 更新 | Windows 构建参数 `DESKTOP_APP_DISABLE_AUTOUPDATE=ON`，从 Release 下载并校验新版本 |

## 联调清单

用两个隔离测试账号记录每项的版本、时间、实际结果与失败现象。源码检查和文件校验只覆盖静态内容。

- 分别测试全新安装、便携启动、中文首屏、版本显示和卸载。
- 验证首登、错误密码、修改密码、旧密码失效、新密码重新登录和管理员重置。
- 互发文字、图片、视频、文件、Reaction 和贴纸，检查私聊、群聊、已读状态和多设备同步。
- 离线收发后重连并重启，确认消息补齐且无重复。
- 测试已注册和未注册 `tz://` 时的邀请页、用户名链接和浏览器回退。
- 若使用通话，单独验证双端音频。若连接失败，分别检查直连端口、DC、公钥配对与 HTTPS。

服务端安装、备份和回滚以[服务端部署文档](https://github.com/dayou0168/tz-server/blob/main/README.zh-CN.md)为准。交接记录中省略手机号、密码、令牌、私钥、会话、消息正文和完整邀请链接。
