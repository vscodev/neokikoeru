# WebDAV

You can expose Neokikoeru as a WebDAV server and access your media library from third-party WebDAV clients.

## Connection Information

| Name     | Value                     |
|----------|---------------------------|
| URL      | `http[s]://host:port/dav` |
| Host     | `host`                    |
| Path     | `/dav`                    |
| Protocol | `http[s]`                 |
| Port     | `port`                    |
| Username | Same as the web UI        |
| Password | Same as the web UI        |

> [!NOTE]
> The WebDAV service in Neokikoeru is read-only. If you need full WebDAV functionality, try another program by the same author,
> [Drive2dav](https://github.com/vscodev/drive2dav).
