# DSH 远程控制

用手机控制 DeepSeek Harness：扫码配对、局域网或隧道、桌面遮罩。

<p>
  <a href="https://zhirai.cloud/#work/dsh-remote-control"><img src="https://img.shields.io/badge/project-zhirai.cloud-0b7285" alt="project"></a>
  <a href="https://github.com/zhirai-tech/dsh-remote-control/releases"><img src="https://img.shields.io/badge/version-v0.3.0-2f9e44" alt="version"></a>
  <img src="https://img.shields.io/badge/license-Custom-868e96" alt="license">
  <img src="https://img.shields.io/badge/access-free-1971c2" alt="access">
</p>

> 项目主页：https://zhirai.cloud/#work/dsh-remote-control · [更新记录](https://github.com/zhirai-tech/dsh-remote-control/releases) · [English](README.md)

在电脑上跑 Harness，人不在跟前时用手机接管：扫码配对，走局域网直连或者自带的 Cloudflare 隧道。

连上后电脑端窗口会盖上遮罩，手机可以一键锁屏；解锁用一次性的 TOTP 动态码。

## 功能特性

- 局域网直连与 Cloudflare 隧道两种接入
- 二维码配对，连接后桌面显示接管遮罩
- TOTP 限时解锁码，配对密钥只用一次
- 手机端一键锁屏与工作区文件浏览
- 语音提醒、授权语音与震动、手机 Wake Lock
- 防休眠与隧道自动重连（v0.3.0）

## 环境要求

| 项 | 要求 |
| --- | --- |
| 支持平台 | Windows / DeepSeek Harness |
| 技术栈 | Node.js / Cloudflare Tunnel |
| DeepSeek Harness | 0.2.x（v0.3.0 构建；0.3.x 尚未验证） |
| 系统 | Windows 桌面（锁屏和遮罩功能需要） |
| 手机 | 与电脑同局域网的浏览器，或者可用的隧道 |
| 内置依赖 | 仓库自带 bin/cloudflared.exe |

## 安装

1. **装插件**

   ```bash
   dsh plugin --profile <profile> add github:zhirai-tech/dsh-remote-control#v0.3.0
   ```

2. **从本地目录装（可选）**

   ```bash
   dsh plugin --profile <profile> add "file:<仓库绝对路径>"
   dsh <profile> --no-open
   ```

3. **启用插件** — 重启 profile 后进设置，手动启用，选本地或远程模式。

4. **扫码连接** — 用手机浏览器扫插件显示的二维码。服务默认监听 7466 端口。

## 使用

- 不想自己编译：直接下 [发布包](https://github.com/zhirai-tech/dsh-remote-control/releases/download/v0.3.0/dsh-remote-control-0.3.0.zip)
- 运行环境：Windows / DeepSeek Harness
- 用手机浏览器扫插件显示的二维码。服务默认监听 7466 端口。

## 常见问题

**Q：安全性怎么保证？**

插件默认关闭，要手动启用；配对码一次性，配完只存共享密钥；解锁码显示在手机上而不是电脑上；代理会注入本地鉴权，不会把 Harness 的 API token 交给手机。

**Q：桌面遮罩等于系统锁屏吗？**

不等于。遮罩只盖住 Harness 窗口，系统级保护还得靠 Windows 自己的锁屏。

**Q：远程模式要付费吗？**

不用。自带的 quick tunnel 不要求 Cloudflare 账号或付费套餐，但需要能出网。

**Q：支持 Harness 0.3.x 吗？**

这个发布构建只在 0.2.x 上验证过，0.3.x 的兼容性还没测。

## 更新记录

| 版本 | 日期 | 内容 |
| --- | --- | --- |
| `v0.3.0` | 2026-12-17 | 防休眠与隧道自动重连 |
| `v0.2.6` | 2026-12-03 | TOTP 解锁码有效期改为 60 秒 |

完整记录见 [Releases](https://github.com/zhirai-tech/dsh-remote-control/releases)。

## 已知问题

- 只在 Harness 0.2.x 上验证过，0.3.x 未测

## 许可

Custom (see LICENSE)

## 作者与联系

智睿工作室（ZHIRAI Studio）· <https://zhirai.cloud> · [全部作品](https://zhirai.cloud/#works)

## 更多文档

- [STANDARD.md](STANDARD.md)
- [docs/SPEC.md](docs/SPEC.md)
- [docs/THIRD-PARTY-NOTICES.md](docs/THIRD-PARTY-NOTICES.md)
- [CHANGELOG.md](CHANGELOG.md)
