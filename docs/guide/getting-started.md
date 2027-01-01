# 快速开始

## 下载安装

Neokikoeru 使用 Go 语言开发，支持跨平台，只需前往 [Releases](https://github.com/vscodev/neokikoeru/releases)
页面下载适用于你平台的二进制文件即可执行，无需额外依赖。

## 开始使用

启动 Neokikoeru 服务：

```sh
$ neokikoeru serve
```

程序默认监听 `5233` 端口，启动服务后通过浏览器访问 `http://localhost:5233` 即可。如果一切正常，你将会看到如下图所示的页面。

![login](/images/login.webp)

> [!NOTE]
> 首次运行程序需要先进行初始化。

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
