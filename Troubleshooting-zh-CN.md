# 故障排查

[English](Troubleshooting) · [首页](Home-zh-CN)

## 切换或更新后仍显示旧面板

在 Windows／Linux 的 Firefox 中，**先按 Ctrl + Shift + R 强制刷新**。已确认的迁移案例中，sing-box 已返回 SingDeck，普通浏览器窗口仍显示旧面板，强制刷新后恢复，无需重新安装文件或修改入口。

如果仍显示旧页面：

1. 使用新的隐私窗口测试。如果能打开 SingDeck，检查普通窗口的缓存或旧面板留下的 Service Worker。
2. Firefox 地址栏打开 `about:debugging#/runtime/this-firefox`，在 **Service Workers** 下找到当前面板来源的记录（若存在），点击“注销／Unregister”。关闭该来源的所有标签页，重新打开并强制刷新，不要注销其他应用。[Firefox 官方说明](https://firefox-source-docs.mozilla.org/devtools-user/about_colon_debugging/)
3. 对比服务端实际返回的内容，将示例端口换成你的 API 端口：

   ```sh
   curl --noproxy '*' -fsS http://127.0.0.1:9090/dashboard/ | head -c 600
   ```

   标题包含 **SingDeck**，说明这次请求已拿到 SingDeck HTML。浏览器仍不同时，再查缓存、代理或本地转发路径。WSL 环境中，可分别对比 Windows 和 WSL 的返回结果，再判断是否访问了同一监听服务。

API 根地址 `/` 跳转到 `/dashboard/` 是正常行为，不代表选择或跳转到官方面板。SingDeck 里填写的 API 地址是 `http://127.0.0.1:9090` 这样的来源地址，不包含 `/dashboard/`。

## 核心仍提供旧文件或没有下载

- 检查 `dashboard.path`。明确填写的绝对路径就是资源目录；相对路径／默认路径基于核心工作目录。官方 systemd 启动命令使用 `-D /var/lib/sing-box` 时，未设置面板路径通常对应 `/var/lib/sing-box/dashboard`。
- 使用 `systemctl show sing-box.service -p ExecStart` 确认生效的启动命令，并查看核心日志中的面板下载错误。分享输出前请遮盖密钥。
- 已有文件但没有 `.etag` 的目录，会被视为用户提供的面板，不自动更新。
- 已有受管目录的 `.etag` 较新时，可能等到 `update_interval` 到期才下载，即使已更换下载 URL。这是核心侧的更新周期，与浏览器缓存不同。
- 迁移时配置新的可写目录，保留旧目录作备份；运行服务的用户须有写入权限。不要伪造 `.etag` 或删除私人配置。
- 确认核心所在网络能访问 GitHub 发布资产；需要代理时按[官方 HTTP client 配置](https://sing-box.sagernet.org/zh/configuration/shared/http-client/)设置 `dashboard.http_client`。

## 连接与数据问题

| 现象 | 检查事项 |
| --- | --- |
| 身份验证失败 | 输入 API 服务当前的 `secret`，密钥不会持久保存 |
| 连接中断 | API 地址、可信 TLS、准确 CORS 来源、浏览器本地网络权限 |
| 远程 HTTP 被拒绝 | 使用 HTTPS 或回环 SSH 隧道，不要关闭证书检查 |
| 刷新后要求重新输入密钥 | 正常：刷新和退出都会清除仅在内存中的密钥 |
| 核心配置 INFO，仍可查看 DEBUG／TRACE | 原生 API 日志流可以提供更多级别；面板默认 INFO 及以上筛选，不修改核心配置 |
| 没有 Blocked 状态筛选 | API 4 根据关闭时间提供 Active／Closed，没有独立 Blocked 标记 |
| 部分关闭记录消失 | 核心与面板都只保留有限历史，重新连接按服务端快照重置 |
| API 不受支持 | 确认稳定版核心 1.14.0+ 与 API 4，其他修订需先验证兼容性 |

[快速开始](Getting-Started-zh-CN) · [详细部署指南](https://github.com/KnowSky404/SingDeck/blob/main/docs/deployment.md)
