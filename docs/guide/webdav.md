# WebDAV

你可以将 Neokikoeru 映射成 WebDAV 服务器，支持通过第三方 WebDAV 客户端连接并访问你的媒体库。

## 连接信息

| Name   | Value                     |
|--------|---------------------------|
| URL    | `http[s]://host:port/dav` |
| 主机   | `host`                    |
| 路径   | `/dav`                    |
| 协议   | `http[s]`                 |
| 端口   | `port`                    |
| 用户名 | 与网页端一致              |
| 密码   | 与网页端一致              |

> [!NOTE]
> Neokikoeru 的 WebDAV 服务是只读的，如果你需要完整的 WebDAV
功能，可以试试作者开发的另一款软件——[Drive2dav](https://github.com/vscodev/drive2dav)。
