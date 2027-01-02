# Getting Started

## Download and Install

Neokikoeru provides a cross-platform desktop app with a graphical interface. Go to the
[Releases](https://github.com/vscodev/neokikoeru/releases) page and download the installer for your platform and architecture:

| Platform | Installer                                                        |
|----------|------------------------------------------------------------------|
| Windows  | `.exe` installer (amd64 / arm64)                                 |
| macOS    | `.dmg` installer (amd64 / arm64)                                 |
| Linux    | `.deb` or `.rpm` package, or `.tar.gz` archive (amd64 / arm64)   |

Install and launch Neokikoeru as usual for your system.

## Start Using It

On first launch, the setup wizard guides you through the initial configuration:

1. **Database**: SQLite is used by default; you can also choose MySQL or PostgreSQL, fill in the connection details, and click **Test connection** to verify.
2. **Server**: set the listening address, port, and IP extractor. The defaults are usually fine (`0.0.0.0:5233`).
3. **Administrator**: set the administrator username and password.

Click **Finish setup** and the service starts automatically. The Dashboard shows the service status and access addresses; click **Open in browser** to open the Web UI (default `http://localhost:5233`) and sign in with the administrator account you just created. If everything works, you will see a page like the one below.

![login](/images/login.webp)

> [!NOTE]
> Closing the main window keeps the app in the system tray and the service keeps running. You can start or stop the service, or quit the app, from the Dashboard or the tray menu.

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

Once it is running, visit `http://localhost:5233` and follow the on-page guide to complete the initial setup.
