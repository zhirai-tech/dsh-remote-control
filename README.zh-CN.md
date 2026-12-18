[English](README.md) | **简体中文** | [个人网站](https://zhirai.cloud)

# DSH 远程控制

用手机浏览器接管 DeepSeek Harness 桌面端：扫码配对、用动态解锁码解锁桌面、一键锁屏、浏览工作区文件并接收语音提示。

**状态：** BETA · **最新 Release：** [v0.3.0](https://github.com/zhirai-tech/dsh-remote-control/releases/tag/v0.3.0) · **许可证：** 专有（UNLICENSED）

> **兼容性说明：** 公开的 v0.3.0 构建面向 DeepSeek Harness 0.2.x，使用 `connection.authenticatedUrl` API。DSH 0.3 已移除该 API，因此尚未验证与本机 DSH 0.3.x 的兼容性。本地存在更新的 0.4.x 源码树，但尚未进入本仓库。

## 功能

- 局域网（直连）与公网访问（内置 Cloudflare 隧道）
- 手机浏览器扫码配对；连接期间桌面显示接管遮罩
- 基于时间的动态解锁码（TOTP），配对密钥一次性生成
- 手机端一键锁定电脑、浏览工作区文件
- 语音提醒、授权语音/振动、手机 Wake Lock
- 防休眠、隧道自动重连（v0.3.0）

## 环境要求

- DeepSeek Harness 0.2.x（v0.3.0；见上方兼容性说明）
- 锁屏/桌面遮罩功能需要 Windows 桌面
- 同一局域网内的手机浏览器，或可用的 Cloudflare 隧道
- 仓库内置 `bin/cloudflared.exe`，见[第三方声明](docs/THIRD-PARTY-NOTICES.zh-CN.md)

## 安装

```bash
dsh plugin --profile <profile> add github:zhirai-tech/dsh-remote-control#v0.3.0
```

然后重启你使用的 `profile`。本地克隆安装：

```bash
dsh plugin --profile <profile> add "file:<本仓库绝对路径>"
dsh <profile> --no-open
```

重启后在插件设置中**手动启用**，选择本地或远程模式，用手机浏览器扫描插件显示的二维码。服务默认监听端口 7466。

## 安全

- 默认关闭，只有用户在设置中启用后才启动。
- 配对码一次性；配对后保存共享密钥。
- 解锁码只显示在手机，不在桌面显示。
- 遮罩只作用于 Harness 窗口，系统级安全仍依赖系统锁屏。
- 代理只注入本机认证，不会把 Harness API token 暴露给手机。

## 已知限制

- 已发布的 v0.3.0 尚未验证 DSH 0.3.x 兼容性（见上）。
- 桌面遮罩不是系统级键盘锁或安全沙箱。
- 远程模式需要能访问 Cloudflare 的网络；内置 quick tunnel 不需要账户或付费套餐。
- 当前仓库快照尚未包含真实界面截图。

## 文档与许可

- [架构与安全说明](docs/SPEC.md)
- [版本记录](CHANGELOG.md)
- [第三方声明](docs/THIRD-PARTY-NOTICES.zh-CN.md)

这是专有分发构建，不是开源仓库。详见 [LICENSE](LICENSE)；未经书面许可，不得复制、修改或再分发。

---

## 作者与联系方式

**ZHIRAI · 智睿科技 · 独立开发者**

- 个人网站：[zhirai.cloud](https://zhirai.cloud)
- GitHub：[github.com/zhirai-tech](https://github.com/zhirai-tech)
- 邮箱：[xtang3125@gmail.com](mailto:xtang3125@gmail.com)
