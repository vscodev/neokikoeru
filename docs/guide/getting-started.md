# 快速开始

## 下载安装

Neokikoeru 提供跨平台的桌面端图形界面，请前往 [Releases](https://github.com/vscodev/neokikoeru/releases)
页面下载适用于你平台和架构的安装包：

| 平台    | 安装包                                                  |
|---------|---------------------------------------------------------|
| Windows | `.exe` 安装包（amd64 / arm64）                          |
| macOS   | `.dmg` 安装包（amd64 / arm64）                          |
| Linux   | `.deb`、`.rpm` 安装包或 `.tar.gz` 压缩包（amd64 / arm64） |

下载后按系统常规方式安装并启动 Neokikoeru 即可。

## 开始使用

首次启动会进入初始化向导，依次完成以下配置：

1. **数据库**：默认使用 SQLite；也可以选择 MySQL 或 PostgreSQL 并填写连接信息，点击「测试连接」确认可用。
2. **服务器**：设置监听地址、端口和 IP 提取器，一般保持默认即可（默认监听 `0.0.0.0:5233`）。
3. **管理员**：设置管理员用户名和密码。

点击「完成安装」后服务会自动启动。在仪表板中可以看到服务状态与访问地址，点击「打开浏览器」即可打开 Web 界面（默认 `http://localhost:5233`），使用刚才创建的管理员账号登录。如果一切正常，你将会看到如下图所示的页面。

![login](/images/login.webp)

> [!NOTE]
> 关闭主窗口后程序会驻留在系统托盘，服务继续运行；可以在仪表板或托盘菜单中启动/停止服务，或退出程序。

## Docker 部署

创建一个工作目录，例如 `neokikoeru` 。

```sh
$ mkdir neokikoeru
$ cd neokikoeru
```

新建 `docker-compose.yml` 文件并填入以下内容：

```yaml
name: neokikoeru

services:
  server:
    image: vscodev/neokikoeru:latest
    ports:
      - "5233:5233"
    volumes:
      - "./data/:/var/lib/neokikoeru/"
    environment:
      - TZ=Asia/Shanghai
      - PUID=0
      - PGID=0
      - UMASK=022
    restart: unless-stopped
```

然后运行：

```sh
$ docker compose up -d
```

启动后访问 `http://localhost:5233`，按页面引导完成初始化即可。
