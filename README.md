# NapCat-Docker（复活存档）

> **原仓库 [`NapNeko/NapCat-Docker`](https://github.com/NapNeko/NapCat-Docker) 已于 2026-11 随主仓库一起删除**，
> Docker Hub 上的 `mlikiowa/napcat-docker` 也一并消失。本仓库按原样恢复它，并提供可用的镜像构建流程。
>
> 镜像现在发布在 **GHCR**（原 Registry 不可恢复）：
>
> ```bash
> docker pull ghcr.io/xueyuanpang-google/napcat-docker:v4.18.42   # 或 :latest
> ```
>
> 想用**原版镜像本体**，请到主仓库 Release 里下载 `napcat-docker-<版本>-<架构>.tar` 后 `docker load`
> ——那是唯一幸存的原版。本仓库构建出来的是"按原始步骤重建的同款镜像"。

## 与上游的差异

| 位置 | 改动 | 原因 |
|:-|:-|:-|
| `Dockerfile` | `FROM ghcr.io/xueyuanpang-google/napcat-docker:base` | 原 `mlikiowa/napcat-docker:base` 已删除 |
| `base/Dockerfile` | 自建 base，并补回 `ffmpeg`、加入 Linux QQ 运行时 | 基镜像消失；腾讯的 linuxqq 下载链接已全部 404 |
| `get_artifacts.sh` | 从 `XueyuanPang-Google/NapCatQQ` 的 Release 取 `NapCat.Shell.zip` | 原仓库 Release 已不存在 |
| `.github/workflows` | `base.yml` / `docker-publish.yml` 推 GHCR | 原工作流推 Docker Hub，凭据与仓库都已失效 |

其余文件（`entrypoint.sh`、`templates/`、`compose/`）与存档镜像内的内容一致。

---

# 用法

# 启动容器

### 获取日志/查看Token

`docker logs <容器名>`

示例 `docker logs napcat`，默认登录 Token 请查看日志。

### 命令行运行

```bash
docker run -d \
  -e NAPCAT_GID=$(id -g) \
  -e NAPCAT_UID=$(id -u) \
  -p 3000:3000 \
  -p 3001:3001 \
  -p 6099:6099 \
  --name napcat \
  --restart=always \
  ghcr.io/xueyuanpang-google/napcat-docker:latest
```

Windows 下建议直接：

```bash
docker run -d -p 6099:6099 -p 3001:3001 --name napcat --restart=always ghcr.io/xueyuanpang-google/napcat-docker:latest
```

### docker compose 运行

```yaml
# docker-compose.yml
services:
  napcat:
    image: ghcr.io/xueyuanpang-google/napcat-docker:latest
    container_name: napcat
    restart: always
    environment:
      - NAPCAT_UID=${NAPCAT_UID}
      - NAPCAT_GID=${NAPCAT_GID}
      - WEBUI_TOKEN=${WEBUI_TOKEN}
      - MODE=${MODE}
    ports:
      - 3000:3000
      - 3001:3001
      - 6099:6099
    volumes:
      - ./napcat/config:/app/napcat/config
      - ./napcat/qq:/app/.config/QQ
```

环境变量：`NAPCAT_UID`/`NAPCAT_GID`（文件权限）、`WEBUI_TOKEN`（WebUI 登录令牌）、`WEBUI_PREFIX`、`MODE`（一次性套用 onebot11 模板）、`ACCOUNT`（快速登录指定 QQ）。

## 机器人框架模板

[AstrBot](./compose/astrbot.yml) · [Koishi](./compose/koishi-compose.yml) · [qq-ai-bot](./compose/qq-ai-bot.yml) · [WebSocket](./compose/ws.yml)

## 支持的平台

- Linux / amd64
- Linux / arm64

## 构建

- `base` 工作流：构建并推送 `ghcr.io/<owner>/napcat-docker:base`
- `docker-publish` 工作流：指定版本（留空取最新）→ 下载该版 `NapCat.Shell.zip` → 构建并推送 `:<版本>` 与 `:latest`

## 致谢

Internet Archive、存活的分叉 [j-dank/NapCat-Docker](https://github.com/j-dank/NapCat-Docker)（原始文件来源），以及主仓库存档。
版权归 NapCat 原作者所有。
