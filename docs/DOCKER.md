# Docker 下载与使用

镜像仓库：[Docker Hub · xrbzy/mdcx-rust](https://hub.docker.com/r/xrbzy/mdcx-rust)。

本页介绍容器部署、目录挂载和更新。刮削模式、配置方案、离线资料及通知操作见[功能与使用](https://github.com/xiarenyyds/MDCx-Rust/blob/main/docs/USAGE.md)。

支持 `linux/amd64` 和 `linux/arm64`，适用于对应架构的 Linux 服务器、NAS，以及安装了 Docker 的 Windows、macOS。Docker 自动选择设备架构。镜像已包含 CLI 后台、Web 界面和 FFprobe，无需另行下载程序压缩包或安装桌面环境。

## 下载镜像

使用 `latest` 获取最新正式版：

```sh
docker pull xrbzy/mdcx-rust:latest
```

需要固定版本时，将 `latest` 替换为 [Docker Hub Tags](https://hub.docker.com/r/xrbzy/mdcx-rust/tags) 中的版本标签。拉取镜像只下载文件，启动后才能使用。

## 使用 Docker Compose 启动

先创建用于保存配置的目录，并准备媒体目录。将以下内容保存为 `compose.yaml`，把左侧宿主机目录和访问令牌改成自己的值：

```yaml
services:
  mdcx:
    image: xrbzy/mdcx-rust:latest
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      TZ: Asia/Shanghai
      MDCX_SERVER_TOKEN: "replace-with-your-random-token-at-least-16-characters"
    volumes:
      - /你的数据目录:/data
      - /你的媒体目录:/media
```

在该文件所在目录运行：

```sh
docker compose pull
docker compose up -d
```

浏览器打开 `http://主机地址:8080`，输入上面设置的访问令牌。令牌至少 16 个字符；可使用 `openssl rand -hex 32` 生成。关闭网页不会停止刮削，后台由容器继续运行。

登录信息保存在当前浏览器，刷新、关闭标签页或重启浏览器后，访问相同地址即可自动验证并恢复主页；令牌失效时清除保存记录并返回登录页，临时断网保留登录信息。清除该网站数据也会清除登录信息。

容器默认以 UID/GID `1000:1000` 运行，配置和媒体目录都需要对该用户可读写。如需使用其他用户，在 `mdcx` 服务下增加 `user: "实际UID:实际GID"`。

## 目录与设置

| 宿主机挂载 | 容器内路径 | 用途 |
| --- | --- | --- |
| 数据目录 | `/data` | 持久保存程序、配置、数据库、任务状态和日志 |
| 媒体目录 | `/media` | 读取媒体，并写入 NFO、封面等文件 |

网页中填写容器内路径，例如 `/media/movies`，而非宿主机原路径。首次使用选择媒体目录，配置网站、优先级、代理、Cookie 和 API 令牌，再保存设置。

镜像默认使用 `/data` 作为数据目录，无需额外设置环境变量。全局设置保存在 `/data/config/global.json`，默认刮削方案为 `/data/config/config.json`，其他方案为 `/data/config/方案名.json`；数据库、日志和缓存也位于 `/data` 下。保存或另存配置不要求配置中记录的媒体目录当前可用，实际业务操作仍检查媒体目录。

## 应用内更新

首次使用本版镜像后，可在网页左下角「检查更新」中下载并安装新版，无需每次重新拉取镜像。更新使用对应架构的完整 CLI＋Web 服务版包，后台、网页和媒体组件一起更新；等待当前任务结束后重启服务，刷新网页即可继续使用。

容器从镜像初始化 `/data/program/mdcx-server`，运行组件释放到 `/data/.components/`；`/data/runtime/` 单独保存任务和升级状态。升级后的程序保存在资料卷中，保留相同 `/data` 挂载时，重启或重建容器会继续使用该版本；资料卷需要可写并允许执行程序。安装前备份程序、配置和数据库，新版启动失败时回退，确认启动成功后删除旧程序和本次升级资料快照。解包后的运行组件在新版确认启动成功后只保留当前版本，换镜像启动同样适用；旧 `.runtime/components/` 中的组件在确认成功后清理，仍被进程占用的目录在退出后的后续维护中清理，腾空后删除旧目录。

基础系统库、显卡驱动或容器入口需要更新时，仍须拉取新版镜像；运行环境不兼容时，应用内更新会提示更新镜像。旧镜像需先手动升级一次到支持该功能的版本。镜像更新提示与应用版本检查相互独立，容器启动不会自动联网安装新版。

## 媒体目录与网络

多个媒体目录可分别挂载到 `/media/movies`、`/media/series`，也可直接挂载到 `/movies`、`/series` 等自定义位置。在软件中选择对应的容器内目录即可，无需额外声明媒体根目录；目录是否可读写由挂载方式和容器运行用户的文件权限决定。

容器中的 `127.0.0.1` 指向容器自身。使用宿主机代理时，应填写容器能访问的宿主机地址。

| 环境变量 | Docker 中的默认值或要求 |
| --- | --- |
| `MDCX_SERVER_TOKEN` | Web 访问令牌，建议在 Compose 中固定设置，至少 16 字符 |
| `TZ` | `Asia/Shanghai` |
| `MDCX_BIND` | `0.0.0.0:8080`，通常无需修改 |

未设置访问令牌时，后台自动生成并保存到 `/data/runtime/server-token`，可从宿主机读取。

## 连接 Emby／Jellyfin 媒体助手

1. 在媒体服务器安装对应的 MediaAssistant 插件并重启，在插件设置中生成访问令牌。
2. 打开 MDCx“媒体助手 → 连接设置”，填写容器能访问的 Emby／Jellyfin 地址和插件访问令牌，点击“开始连接”。反向代理需支持 WebSocket。
3. 按需添加路径映射：“MDCx 目录”填写本容器可访问的媒体根目录，“媒体库目录”填写媒体服务器使用的对应根目录。两者指向同一份媒体，例如 `/media/movies` 与 `/movies`。
4. 使用 115 直链提取章节时，完成“115 配置”中的登录或授权，并在同组映射填写“115 网盘目录”；留空则读取本地视频或 STRM 对应的视频。

媒体路径相同且 MDCx 可访问时无需配置映射；路径不同时，在媒体助手中添加对应的根目录映射。

插件单独从 [MediaAssistant](https://github.com/xiarenyyds/MediaAssistant) 下载，Emby 使用 `MediaAssistant.dll`，Jellyfin 使用 `MediaAssistant.Jellyfin.dll`。插件访问令牌与 Web 登录令牌分别配置，连接设置全局保存，重启自动恢复。详细设置见[插件安装说明](https://github.com/xiarenyyds/MediaAssistant/blob/main/docs/INSTALLATION.md)。

## 章节截图的 GPU 加速

章节截图自动尝试可用的显卡解码，不支持当前视频或初始化失败时回退到 4 线程 CPU。同一部影片回退后不再逐张重试失败设备；没有显卡也能使用完整软件解码，包括 AV1 10 位。

Intel／AMD 显卡使用 VA-API。在上面的 `mdcx` 服务下增加设备映射和显卡设备的用户组编号：

```yaml
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "你的render组编号"
      - "你的video组编号"
```

在宿主机用 `ls -ln /dev/dri` 查看设备所属组编号，填写对应数字，保证容器用户可读写渲染设备。镜像包含 Mesa、Intel 完整媒体驱动（含 AV1 所需内核）及旧版 Intel VA-API 驱动；实际支持的编码取决于显卡和宿主机驱动。Unraid 中应添加类型为“设备”的 `/dev/dri` 映射，填写环境变量不能代替设备映射。macOS／Windows 上的 Docker 虚拟机通常不能直接使用宿主机显卡，仍会回退 CPU。

NVIDIA 显卡需要宿主机安装 NVIDIA 驱动与 NVIDIA Container Toolkit，并在 Compose 的 `mdcx` 服务下增加 `gpus: all`（需要支持该字段的 Docker Compose 版本）。镜像按需使用 NVDEC；驱动或设备不可用时使用 CPU。

排查驱动或希望强制使用 CPU 时，可在 `environment` 中设置 `MDCX_BIF_HWACCEL: "none"`，默认自动检测。

## 日常管理与更新

```sh
# 查看容器状态。
docker compose ps

# 查看后台日志。
docker compose logs --tail=100 -f mdcx

# 停止或重新启动。
docker compose stop
docker compose start

# 修改部署参数后重新创建容器。
docker compose up -d
```

业务日志也可在网页“日志管理”中查看，文件保存在宿主机数据目录的 `logs/` 下，按 20 MB 分卷并保留 7 天。镜像不包含 Shell，无需进入容器操作。

更新前停止任务并备份数据目录。固定版本部署先修改 `image` 为目标版本；使用 `latest` 时无需改标签，再执行 `docker compose pull` 和 `docker compose up -d`。保留原有配置及媒体挂载，配置和数据库会继续使用。停止或移除容器不会删除宿主机挂载目录。

[主程序首页](https://github.com/xiarenyyds/MDCx-Rust) · [安装与使用](https://github.com/xiarenyyds/MDCx-Rust/blob/main/docs/INSTALLATION.md) · [功能与使用](https://github.com/xiarenyyds/MDCx-Rust/blob/main/docs/USAGE.md) · [更新日志](https://github.com/xiarenyyds/MDCx-Rust/releases)
