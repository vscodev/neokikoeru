# Getting Started

## Download and Install

Neokikoeru is written in Go and runs cross-platform. Just download the binary for your platform from the
[Releases](https://github.com/vscodev/neokikoeru/releases) page and run it — no extra dependencies required.

## Start Using It

Start the Neokikoeru service:

```sh
$ neokikoeru serve
```

The program listens on port `5233` by default. Once the service is running, open `http://localhost:5233` in your browser.
If everything works, you will see a page like the one below.

![login](/images/login.webp)

> [!NOTE]
> The first run requires initialization.

## Docker Deployment

Create a working directory, for example `neokikoeru`.

```sh
$ mkdir neokikoeru
$ cd neokikoeru
```

Create a `docker-compose.yml` file with the following content:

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

Then run:

```sh
$ docker compose up -d
```
