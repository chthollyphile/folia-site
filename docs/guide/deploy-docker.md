# Docker 全栈部署

本指南使用 Docker Compose 一次部署完整的 Folia Web 服务：Web 网关、Folia Web API、酷狗 / QQ 音乐接口，以及独立的同步服务。

::: tip 网易云
从 0.8.3（Docker 堆栈 1.4.0）起，网易云不再随 Folia 发布，堆栈里没有网易云的服务。要用网易云，推荐加装社区模组 folium-netease 的镜像，见下方 [接回网易云](#接回网易云)。从旧版本升级请看 [从带网易云的旧版本升级](#从带网易云的旧版本升级)。
:::

适合 NAS、VPS、软路由或已有 Docker 环境的自托管用户。部署完成后，只有 Web 网关和同步服务会开放宿主机端口；其余服务仅在 Docker 网络中互通。

## 开始前准备

- Docker Engine 24 或更高版本
- Docker Compose v2
- 一台可运行 Docker 的服务器或 NAS

不需要克隆 Folia 源码。新建一个空目录并下载 Compose 文件与环境变量模板：

```bash
mkdir folia-docker
cd folia-docker

curl -fL \
  https://raw.githubusercontent.com/chthollyphile/folia-major/main/deploy/docker/compose.yaml \
  -o compose.yaml
curl -fL \
  https://raw.githubusercontent.com/chthollyphile/folia-major/main/deploy/docker/.env.example \
  -o .env
```

也可以直接在浏览器下载这两个文件，放到同一个目录中：

```text
folia-docker/
├── compose.yaml
└── .env
```

## 配置并启动

先生成同步服务 Token：

```bash
openssl rand -hex 32
```

编辑 `.env`，把上一步生成的值填入 `SYNC_TOKEN`。至少要确认以下配置存在：

```env
FOLIA_IMAGE_NAMESPACE=papersman
SYNC_TOKEN=粘贴至少八位的随机字符串
```

AI 配置可以先留空，不影响搜索、播放和歌词等功能；需要生成 AI 主题时，再在 `.env` 中填写相应的 API Key。未设置 `FOLIA_STACK_VERSION` 和 `FOLIA_SYNC_VERSION` 时，将使用 `latest` 镜像标签。

验证配置并启动全部服务：

```bash
docker compose config
docker compose pull
docker compose up -d --wait
docker compose ps
```

默认访问地址：

- Folia Web：`http://服务器 IP:18080`
- 同步服务健康检查：`http://服务器 IP:13000/health`

酷狗、QQ 音乐与 Folia Web API 不会暴露宿主机端口，不能绕过 Web 网关直接访问。同步服务也与 Web 内部服务隔离。

QQ 音乐容器会把扫码登录的装置状态持久化到一个独立的 `qq-api-state` 卷，因此重启容器不需要重新绑定装置。

## 环境变量说明

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `FOLIA_IMAGE_NAMESPACE` | 模板为 `papersman` | Docker Hub 镜像命名空间，必填 |
| `FOLIA_STACK_VERSION` | `latest` | Web 堆栈四个镜像（网关、Web API、酷狗、QQ）共用的版本 |
| `FOLIA_SYNC_VERSION` | `latest` | Sync Server 的独立版本 |
| `FOLIA_HTTP_BIND` / `FOLIA_HTTP_PORT` | `0.0.0.0` / `18080` | Web 网关监听地址与端口 |
| `FOLIA_AI_PROVIDER` | `google` | AI 提供商：`google`、`gemini` 或 `openai` |
| `GEMINI_API_KEY` | 空 | Gemini / Google AI 的 API Key |
| `OPENAI_API_KEY` | 空 | OpenAI 兼容接口的 API Key |
| `OPENAI_API_URL` | `https://api.openai.com/v1` | OpenAI 兼容接口地址 |
| `OPENAI_API_MODEL` | `gpt-4o` | 使用的模型名称 |
| `OPENAI_API_TEMPERATURE` | `0.7` | AI 主题生成温度 |
| `FOLIA_FORWARD_CLIENT_IP` | `false` | 是否向音乐平台转发浏览器 IP |
| `QQ_AUTH_SESSION_PATH` / `QQ_SESSION_SECRET` | 空 | 两项同时设置后，QQ 登录态加密保存到 `qq-api-state` 卷，跨重启恢复 |
| `NAVIDROME_URL` / `NAVIDROME_USERNAME` / `NAVIDROME_PASSWORD` | 空 | 三项都填后，新打开的浏览器自动登录这个 Navidrome |
| `NAVIDROME_PRESET_ALLOW` | `private` | 允许读取 Navidrome 预置凭据的来源：逗号分隔的 IP/CIDR，`private` 是局域网，`any` 不限制 |
| `FOLIA_TRUSTED_PROXIES` | 空 | Folia 前面还有反向代理时填代理的 IP/CIDR，网关才能还原真实来源 |
| `FOLIA_EXTRA_SOURCES` | 空 | 额外的音源后端，`<id>=<上游>`，逗号分隔；见 [接入额外的音源后端](#接入额外的音源后端) |
| `FOLIA_SYNC_BIND` / `FOLIA_SYNC_PORT` | `0.0.0.0` / `13000` | 同步服务监听地址与端口 |
| `FOLIA_SYNC_DATA_DIR` | `./data/sync` | Sync Server SQLite 数据持久化目录 |
| `SYNC_TOKEN` | 无 | 同步客户端 Bearer Token，至少八位，必填 |
| `DASHBOARD_TOKEN` | 空 | 同步服务隐藏看板的 Token |

## 配置 AI 主题

AI 主题仅在生成主题时需要；不配置不会影响音乐播放。选择一种提供商，在 `.env` 中填写相应的变量即可。

### Gemini / Google

`FOLIA_AI_PROVIDER` 可以填 `google` 或 `gemini`，两者都会使用 Gemini。当前服务端使用 `gemini-3-flash-preview` 模型：

```env
FOLIA_AI_PROVIDER=google
GEMINI_API_KEY=你的_Gemini_API_Key
```

### OpenAI 或兼容接口

OpenAI、DeepSeek 等兼容 Chat Completions API 的服务都使用以下变量。`OPENAI_API_URL` 可填写 API Base URL，也可填写完整的 `chat/completions` 地址；`OPENAI_API_TEMPERATURE` 的有效范围是 `0` 到 `2`，省略或填写无效值时使用 `0.7`。

OpenAI 官方接口示例：

```env
FOLIA_AI_PROVIDER=openai
OPENAI_API_KEY=你的_API_Key
OPENAI_API_URL=https://api.openai.com/v1
OPENAI_API_MODEL=gpt-4o
OPENAI_API_TEMPERATURE=0.7
```

其他 OpenAI 兼容服务示例：

```env
FOLIA_AI_PROVIDER=openai
OPENAI_API_KEY=你的_API_Key
OPENAI_API_URL=https://api.deepseek.com
OPENAI_API_MODEL=deepseek-v4-flash
OPENAI_API_TEMPERATURE=0.7
```

部分模型会限制温度值；例如模型要求固定温度时，请按其服务商文档调整该项。AI 密钥只会传给后端容器，不会写入前端静态文件。修改 `FOLIA_AI_PROVIDER` 后，可只重建 Web 网关：

```bash
docker compose up -d --force-recreate gateway
```

通常应保持 `FOLIA_FORWARD_CLIENT_IP=false`，避免登录地点显示为局域网或未知。只有为了兼容旧部署行为时，才建议改为 `true`。

## 接回网易云

网易云由第三方维护的社区模组 [folium-netease](https://github.com/irtrdr/folium-netease) 提供（不是 Folia 官方项目，问题请到它的仓库反馈）。它发布 Docker 镜像 `ghcr.io/irtrdr/folium-netease-api`：一个网易云 API 服务，同时在 `/_folia/web.mjs` 提供 Folia 网页版的音源模块。仓库里还有一份现成的 Compose 覆盖文件，放在 `compose.yaml` 旁边一起启动即可：

```bash
curl -fL \
  https://raw.githubusercontent.com/irtrdr/folium-netease/main/docker/compose.netease.yaml \
  -o compose.netease.yaml

docker compose -f compose.yaml -f compose.netease.yaml pull
docker compose -f compose.yaml -f compose.netease.yaml up -d --wait
```

启动后打开 Folia，平台列表里会出现网易云。

- 以后每次 `pull`、`up` 都要带上 `-f compose.yaml -f compose.netease.yaml`。
- 覆盖文件在网关的环境变量里直接写了 `FOLIA_EXTRA_SOURCES: netease=http://netease-api:3000`，会盖掉 `.env` 里的同名变量。如果你还接了别的音源后端，把它们用逗号接在覆盖文件的这一行后面。
- 镜像版本由 `.env` 里的 `FOLIUM_NETEASE_VERSION` 决定，不写就是 `latest`；想固定版本就填它 Release 的版本号（如 `1.0.0`）。
- `.env` 里的 `FOLIA_FORWARD_CLIENT_IP` 和 `ENABLE_GENERAL_UNBLOCK`（网易云 API 的通用解锁，默认 `false`）会传给这个网易云容器。

桌面版不需要这些：在模组市场里安装网易云的社区音源模组即可。

## 接入额外的音源后端

网页版不运行模组，它的在线平台是构建时带上的几家。别的平台可以由维护者提供一个后端镜像，由网关反代，网页启动时加载它提供的网页音源模块。上面的网易云就是这样接进来的。

`FOLIA_EXTRA_SOURCES` 写 `<id>=<上游>`，多项用逗号分隔：

- `<id>` 是网关上的路径前缀 `/<id>/`：小写字母开头，只含字母和数字，最长 32 个字符，不能是 `kugou`、`qq`、`api`、`healthz`、`assets`。
- `<上游>` 是 `http://主机[:端口]` 或 `https://主机[:端口]`，不带路径和结尾斜杠；通常写 Compose 服务名。
- 后端容器要在自己的 `/_folia/web.mjs` 提供模块，其余路径是模块要请求的接口。
- 任何一项格式不对，网关会拒绝启动，并在日志里说明是哪一项。

服务本身写在一个 Compose 覆盖文件里，启动时用 `-f` 带上。覆盖文件怎么写、模块的接口约定，见 [主仓库 Docker 文档的「接入额外的音源后端」](https://github.com/chthollyphile/folia-major/tree/main/deploy/docker#接入额外的音源后端)。

::: warning
外部模块在页面里运行，能读写页面的 localStorage（包括其他平台的登录态）。只接入你信任的镜像。
:::

## 匿名歌词保底

某个平台没有音源（比如没接网易云）或暂时用不了时，网页会自己匿名去平台的网页接口取歌词、歌曲信息和副歌，只用于歌词匹配和本地歌、Navidrome 歌的信息匹配，不搜歌、不放歌、不登录。请求经网关的 `/api/lyric-proxy` 交给 Web API，它只放行固定的几条接口，页面的 cookie 不会转给平台。结果在歌词页标「匿名」。

Docker 版默认带三家：网易云、QQ 音乐、酷狗。用户可以在网页的「设置 → 歌词」或命令面板里用「匿名歌词与信息保底」整个关掉。不需要额外的容器或变量。

部署者想少带几家（例如不让这台机器去访问网易云），给 `backend` 设环境变量 `FOLIA_LYRIC_FALLBACK_PLATFORMS`（逗号隔开的 `netease`、`qq`、`kugou`；设成空是一家都不放）。`compose.yaml` 没有把它从 `.env` 传进去，要用一个覆盖文件，例如 `compose.lyric-fallback.yaml`：

```yaml
services:
  backend:
    environment:
      FOLIA_LYRIC_FALLBACK_PLATFORMS: qq,kugou
```

```bash
docker compose -f compose.yaml -f compose.lyric-fallback.yaml up -d --wait
```

之后中转会拒绝没列出的那家，不会有请求发到那家平台。网页里编进去的仍是三家，没放行的那家每次都会被拒绝、拿不到结果。

## 配置 HTTPS

`http://服务器 IP:18080` 可以用于在线搜索、播放、歌词和大部分视觉功能，但局域网 IP 上的普通 HTTP 不属于浏览器安全上下文。以下功能会不可用或降级：

- 本地音乐目录导入、重扫与授权恢复
- PWA 安装和离线运行
- 封面二进制持久缓存
- 音频输出设备选择
- 标准剪贴板 API

若要正式使用本地音乐，建议通过 NAS 或服务器现有的反向代理终止 HTTPS：

```text
https://folia.example.com/  ->  http://127.0.0.1:18080
https://sync.example.com/   ->  http://127.0.0.1:13000
```

反向代理应传递以下请求头，并把 HTTP 重定向到 HTTPS：

```text
Host
X-Forwarded-Host
X-Forwarded-Proto: https
X-Forwarded-For
```

如果反向代理运行在宿主机上，可以将 `FOLIA_HTTP_BIND` 和 `FOLIA_SYNC_BIND` 改为 `127.0.0.1`，避免服务被绕过。请使用浏览器信任的完整证书链；未安装根证书的自签名证书仍不属于可信安全上下文。应用也不支持部署在 `/folia/` 这类子路径下，建议使用独立域名或子域名。

> [!TIP]
> HTTPS 也不能让不支持 File System Access API 的浏览器获得目录选择能力。需要导入本地目录时，请使用桌面版 Chromium 系浏览器。

HTTP 与 HTTPS 是不同的 origin。切换到 HTTPS 后，HTTP 下保存的登录态、设置、本地曲库索引和 IndexedDB 数据不会自动迁移。

## 在 Folia 中接入同步服务

部署完成后，在 Folia 的同步设置中填写同步服务地址，例如 `https://sync.example.com`，并填入 `.env` 中的 `SYNC_TOKEN`。具体设置步骤可参考 [部署同步服务](/guide/deploy-sync#部署完成后-如何接入-folia)。

## 更新、回滚与备份

拉取 `.env` 指定版本的最新镜像并更新服务：

```bash
docker compose pull
docker compose up -d
```

用了覆盖文件（如 `compose.netease.yaml`）时，两条命令都要带上 `-f compose.yaml -f 覆盖文件`。

默认的 `latest` 不会自动更新，仍需手动执行上述命令。需要回滚时，在 `.env` 中设置此前使用的 `FOLIA_STACK_VERSION` 或 `FOLIA_SYNC_VERSION`（如 `A.B.C`），然后再次执行更新命令。

同步服务数据保存在 `FOLIA_SYNC_DATA_DIR`。备份前建议先停止同步服务：

```bash
docker compose stop sync-server
tar -czf folia-sync-backup.tar.gz ./data/sync
docker compose start sync-server
```

### 从带网易云的旧版本升级

Docker 堆栈 1.3.x 及更早（Folia 0.8.2 及更早）自带 `netease-api` 服务。升级到 1.4.0 及以后：

1. **重新下载 `compose.yaml`**（命令见[开始前准备](#开始前准备)）。旧文件仍引用 `folia-netease-api` 镜像，这个镜像已经不再发布新版本。
2. 对照新的 [`.env.example`](https://github.com/chthollyphile/folia-major/blob/main/deploy/docker/.env.example)，在 `.env` 里加上 `FOLIA_EXTRA_SOURCES=`。不打算接回网易云时，`ENABLE_GENERAL_UNBLOCK` 可以删掉；用 folium-netease 时它仍然有效。
3. 要继续用网易云，按 [接回网易云](#接回网易云) 下载覆盖文件；不用就跳过。
4. 拉取并启动，同时清掉旧的 `netease-api` 容器：

   ```bash
   docker compose pull
   docker compose up -d --wait --remove-orphans
   ```

   用覆盖文件时两条命令都加上 `-f compose.yaml -f compose.netease.yaml`。

## 排查问题

查看容器状态、日志和健康检查：

```bash
docker compose ps
docker compose logs --tail=200 gateway backend kugou-api qq-api sync-server
curl http://127.0.0.1:18080/healthz
curl http://127.0.0.1:18080/api/healthz
curl http://127.0.0.1:18080/qq/login/status
curl http://127.0.0.1:13000/health
```

如果浏览器能打开网页但目录导入或音频设备选择不可用，优先检查是否正通过可信 HTTPS 域名访问。若容器无法启动，先执行 `docker compose config` 检查 `.env` 是否已填写 `FOLIA_IMAGE_NAMESPACE` 与 `SYNC_TOKEN`。网关反复重启时用 `docker compose logs gateway` 看日志：`FOLIA_EXTRA_SOURCES` 写错会在这里说明；接入的后端主机名解析不到时 nginx 也起不来。

更多 Web 部署路线可查看 [部署 Web 版](/guide/deploy-vercel)，仅部署同步服务可查看 [部署同步服务](/guide/deploy-sync)。
