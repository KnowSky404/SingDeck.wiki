# 快速开始

[English](Getting-Started) · [首页](Home-zh-CN)

需要 **稳定版 sing-box 1.14.0+ / 原生 Service API 4**。保留现有的出站和规则，不要公开私人配置或 API 密钥。

## 自动下载后本地使用

在已有 `services` → `type: api` 对象中，将 `dashboard` 设为：

```json
{
  "enabled": true,
  "path": "./singdeck-dashboard",
  "download_url": "https://github.com/KnowSky404/SingDeck/releases/latest/download/singdeck.zip",
  "update_interval": "24h"
}
```

1. 使用新的空目录，确保运行 sing-box 的用户有写入权限。相对路径基于核心工作目录，也可以使用绝对路径。
2. 重启 sing-box，等待下载完成。核心会下载、解压并在本地提供面板，无需使用 GitHub Pages。
3. 打开 `http://127.0.0.1:<API端口>/dashboard/`，根地址正常情况下会跳转到 `/dashboard/`。
4. 入口会识别 API 地址，将 API 服务的 `secret` 填入访问密钥并连接。手动填写 API 地址时不要包含 `/dashboard/`。

[完整配置示例](https://github.com/KnowSky404/SingDeck/blob/main/examples/sing-box-dashboard-download.json) · [官方面板配置字段](https://sing-box.sagernet.org/zh/configuration/service/api/#dashboard)

`latest/download/singdeck.zip` 跟随稳定版本，按 `update_interval` 检查更新。如需固定版本，使用版本下载地址，例如：

```text
https://github.com/KnowSky404/SingDeck/releases/download/v0.3.0/singdeck-v0.3.0.zip
```

已手动放入文件且没有核心 `.etag` 标记的目录，会按原样提供文件，不启用自动更新。已有受管目录改了下载 URL 后，也可能等到下个更新周期才重新下载。迁移时使用新目录，保留原文件作备份，不要手工伪造 `.etag` 或直接删除旧文件。

## 手动或离线安装

从[同一次发布](https://github.com/KnowSky404/SingDeck/releases/latest)下载 ZIP 与 `SHA256SUMS`，核对校验值后解压到 `dashboard.path`。目录下应直接包含 `index.html` 和 `assets/`。GitHub 自动生成的 **Source code** 压缩包不是编译后的面板。

发布附件包含 `singdeck-v<版本号>.zip`、固定文件名 `singdeck.zip` 和 `SHA256SUMS`。手动安装的文件不会由核心自动更新。

## 独立托管与远程实例

将 ZIP 内容放到静态 HTTPS 站点，再从入口连接 API。服务端 CORS 来源须填写准确的协议、主机和端口，不含路径。远程 API 需要可信 HTTPS，也可通过 SSH 隧道使用回环 HTTP。管理接口应保持私有并设置密钥。

[详细部署指南](https://github.com/KnowSky404/SingDeck/blob/main/docs/deployment.md) · [故障排查](Troubleshooting-zh-CN)
