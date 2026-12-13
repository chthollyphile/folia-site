# 部署指南

Folia 有两种主要运行方式：

- Web 版：适合浏览器、自托管和多端访问
- 桌面版：适合本地完整体验

开发和构建都要求 Node.js 24 或更高版本（主仓库 `.nvmrc` 为 `24`）。

## Web 版部署

### 前置条件

网页版构建时自带的在线音源是酷狗和 QQ 音乐，都可选。按需要准备这些外部依赖：

1. QQ 音乐：Vercel / Cloudflare 上用仓库自带的 serverless 入口；其他环境需要一个常驻的 QQ 音乐 API 服务
2. 酷狗 API 服务（可选）
3. 外部网页音源模块（可选，例如网易云）
4. AI 接口配置（AI 主题需要）
5. 同步服务（多端同步需要，见[部署同步服务](/guide/deploy-sync)）

### 网易云

网易云不再随 Folia 发布，`VITE_NETEASE_API_BASE` 已经没有作用。

- 桌面版：在模组市场安装网易云的社区音源模组，它接管 `netease` 这个平台。
- 网页版：经外部网页音源模块接入（`VITE_FOLIA_WEB_SOURCES`，Docker 是 `FOLIA_EXTRA_SOURCES`），接口见主仓库的 [`docs/folium/web-sources.md`](https://github.com/chthollyphile/folia-major/blob/main/docs/folium/web-sources.md)。

推荐用第三方维护的社区模组 [folium-netease](https://github.com/irtrdr/folium-netease)：同一个仓库发桌面版模组包、网页模块 `web.mjs`，以及 Docker 镜像 `ghcr.io/irtrdr/folium-netease-api`（网易云 API 服务，同时在 `/_folia/web.mjs` 提供模块）和一份 Compose 覆盖文件。逐步做法见 [部署 Web 版](/guide/deploy-vercel#netease) 和 [Docker 全栈部署](/guide/deploy-docker#接回网易云)。

模块必须能被页面 `import()`：同源，或带 CORS 头和 JavaScript 的 MIME 类型。网易云 API 自己发出的静态文件不带 CORS 头，所以 Vercel / Cloudflare 上把 `web.mjs` 放进仓库的 `public/` 同源发出，`apiBase` 再指向 API 服务。已经部署过 NeteaseCloudMusicApi Enhanced（api-enhanced，原来的 `VITE_NETEASE_API_BASE`）的，`apiBase` 直接填它的地址即可。

### 酷狗 API 的部署

Web 版的酷狗音乐功能使用独立的 [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi) 服务，主仓库不会自动提供公共实例。可按该项目文档选择以下方式：

- 直接运行 Node 服务：`npm install` 后执行 `npm run dev`，默认端口为 `3000`
- 将 KuGouMusicApi fork 到自己的 GitHub 账号后导入 Vercel，`Framework Preset` 选择 `Other`

注意: 本项目使用概念版接口，在 API 项目的环境变量中添加 `platform=lite`

服务部署完成后，在 Folia Web 项目中设置：

```env
VITE_KUGOU_API_BASE=https://your-kugou-api.example.com
```

该变量只在 Web 版构建时使用。桌面版在 Electron 主进程中调用内置模块，不需要启动酷狗 HTTP 服务。

### QQ 音乐 API 的部署

QQ 音乐由 npm 包 `@yakult-green-tea/qq-music-api` 提供，有两种形态：

- **Serverless**：仓库自带 Vercel（`api/qq.js`）和 Cloudflare Worker 的入口。填 `VITE_QQ_API_BASE=/api/qq`，再配服务端密钥 `QQ_SESSION_SECRET`（不加 `VITE_` 前缀）。支持微信扫码和手机 QQ 扫码（网页登录），播放前必须登录；Cloudflare 绑定 Durable Object 后还支持 QQ 音乐 App 扫码。
- **常驻 Node 进程**：Docker 容器、裸 Node，或 Electron 主进程内嵌。功能最完整，支持手机 QQ、微信和 QQ 音乐 App 扫码。填完整地址：

```env
VITE_QQ_API_BASE=https://your-qq-api.example.com
```

留空时 QQ 入口仍然可见，但该 Provider 不可用。完整步骤、平台差异和排错方法见主仓库的 [QQ 音乐部署指南](https://github.com/chthollyphile/folia-major/blob/main/docs/qq-music-deployment.md)，Docker 镜像和装置状态说明见 [`deploy/docker/qq-api/README.md`](https://github.com/chthollyphile/folia-major/tree/main/deploy/docker/qq-api)。桌面版在主进程内直接启动该包，不需要单独部署。

### 歌词中转与匿名歌词保底

`/api/lyric-proxy` 是站点自己的歌词中转，Vercel（`api/lyric-proxy.js`）、Cloudflare Worker 和 Docker 的 backend 共用主仓库 `shared/lyricRelay.mjs` 的规则。它有两种用途：

- 网页版自带音源的请求（QQ 的 musicu、酷狗的签名搜索、封面），按 `shared/lyricProxyHosts.mjs` 的放行表转发；
- 匿名歌词保底的请求（地址带 `use=fallback`），按 `shared/lyricFallbackHosts.mjs` 的放行表转发。

两种都只放行表里列出的接口，不转发页面的 cookie、`authorization` 等凭据头，也不跟随重定向（封面例外，且每一跳都要重新过表）。

匿名保底带哪几家由 `FOLIA_LYRIC_FALLBACK_PLATFORMS` 决定（逗号隔开的 `netease`、`qq`、`kugou`，空是一家都不带）。不设时：Vercel / Cloudflare 的网页构建带 `qq,kugou`，Docker 镜像（`APP_RELEASE_CHANNEL=docker`）和桌面版带三家。这个变量构建时决定页面编进哪几家，运行时决定中转放行哪几家：Vercel 上一个项目变量两处都读到；Cloudflare 上构建变量和 Worker 变量要设成同一个值；Docker 用 Compose 覆盖文件给 `backend` 设，见 [Docker 全栈部署](/guide/deploy-docker#匿名歌词保底)。

### 一键部署到 Vercel

可以直接使用：

[Deploy with Vercel](https://vercel.com/new/clone?repository-url=https://github.com/chthollyphile/folia-major)

部署后补齐环境变量，变量表见 [配置说明](/developer/configuration)。

服务端函数的源码在 `api-ts/`，`npm run build` 会先执行 `npm run build:vercel-api`（`tsc -p api-ts/tsconfig.json`）把它编译到 Vercel 实际使用的 `api/` 目录，再执行 `vite build`。修改接口时改 `api-ts/`，不要只改编译产物。

### 部署到 Cloudflare

项目仓库已经包含 Cloudflare 所需的基础入口：

- `wrangler.jsonc`
- `worker/index.ts`
- `dist/` 作为静态资源目录

典型流程：

```bash
npm install
npm run build
npx wrangler login
npx wrangler deploy
```

当前 `wrangler.jsonc` 配置会：

- 以 `./worker/index.ts` 作为 Worker 入口
- 以 `./dist` 作为静态资源目录，并按单页应用处理 404
- 对 `/api/*` 请求优先交给 Worker 处理

Worker 目前接管这些路由，其余请求回落到静态资源：

- `/api/generate-theme`
- `/api/generate-theme_openai`
- `/api/lyric-proxy`
- `/api/segment-lyrics`
- `/api/qq` 及其子路径

部署到 Cloudflare 时，同样需要配置和 Vercel 一致的环境变量，见 [配置说明](/developer/configuration)。`VITE_` 开头的变量在构建时读，要在 `npm run build` 的环境里设；`QQ_SESSION_SECRET`、AI 密钥等服务端变量设在 Worker 上；`FOLIA_LYRIC_FALLBACK_PLATFORMS` 两处都要设成同一个值。

### Docker 部署

如果希望一次部署前端、酷狗 API、QQ 音乐 API 和同步服务，可使用主仓库的 Docker Compose 堆栈：

```bash
docker compose config
docker compose pull
docker compose up -d --wait
```

要求 Docker Engine 24+ 与 Docker Compose v2。Compose 内部由 gateway 转发到各音源 API 容器，因此 Docker 部署不需要另外填写 `VITE_KUGOU_API_BASE` 或 `VITE_QQ_API_BASE`。默认地址：

- Web：`http://NAS-IP:18080`
- Sync Server：`http://NAS-IP:13000/health`

各音源 API 与 Folia Web API 不暴露宿主机端口，只能经 gateway 访问。堆栈不带网易云（Docker 1.4.0 起）；额外的音源后端用 Compose 覆盖文件加服务，再用 `FOLIA_EXTRA_SOURCES=<id>=<上游>` 让 gateway 反代 `/<id>/` 并把它的网页模块写进 `/runtime-config.js`。完整说明见[Docker 全栈部署](/guide/deploy-docker)与[主仓库 Docker 文档](https://github.com/chthollyphile/folia-major/tree/main/deploy/docker)。

### 本地开发

推荐使用 `vercel dev`，它会模拟 Vercel 的运行环境，从而支持 `api/` 目录下的 AI 主题接口功能：

```bash
npm install
cp .env.example .env.local
vercel dev
```

建议先在 Vercel 配置好环境变量，接入你的仓库 CI/CD 流水线，然后：

```bash
vercel env pull .env.local
```

这样就能保证本地开发环境和线上环境的一致性，避免一些环境变量导致的调试问题，也更方便做版本控制。

只做前端开发时，`npm run dev` 直接启动 Vite 即可；此时 `api/` 下的服务端函数不会被挂载，AI 主题接口不可用。

## 桌面版开发

### 启动 Electron 开发环境

```bash
npm install
npm run dev:electron
```

这会同时启动：

- Vite 前端开发服务器
- Electron 主进程

主进程会按需拉起内嵌的 QQ 音乐 API，并直接调用内置的 KuGouMusicApi 模块。网易云不随安装包提供，开发时要用的话装网易云的社区音源模组。

### 用构建产物运行桌面版

```bash
npm run dev:electron:dist
```

## 打包桌面版

```bash
npm run build:electron
```

当前 `electron-builder` 配置覆盖：

- Windows：`nsis`
- macOS：`dmg` 与 `zip`，均包含 `x64` / `arm64`
- Linux：`tar.gz` / `deb` / `rpm`，可执行文件名为 `folia-major`

只想在 Linux 上验证打包目录结构时，可用 `npm run build:electron:dir`（等价于 `electron-builder --linux dir`）。

正式发布走 Realeco / Limo / Cielo 三条通道，触发条件见[技术说明](/developer/technical#发布与更新通道)。

## 运行时注意事项

### 网易云音源

桌面版和 Web 版都不带网易云：桌面版经模组市场的社区音源模组接管，Web 版经外部网页音源模块接入，见上文 [网易云](#网易云)。

### 本地集成接口

桌面版还会按设置开放两个本机接口：

- Stage API：默认 `http://127.0.0.1:32107`，Bearer Token 鉴权，见 [Stage API](/developer/stage-api)
- 歌词接口：固定 `http://127.0.0.1:32109/v1/lyric`，无鉴权只读，见[歌词接口](/developer/lyric-api)

两者都只监听回环地址，不要通过端口转发或反向代理暴露到不可信网络。

### Linux 图形兼容

桌面版在 Linux 下包含若干图形兼容分支，可通过不同脚本使用更保守的渲染模式：

```bash
npm run dev:electron:dist:swiftshader
npm run dev:electron:dist:software
```

它们分别通过 `FOLIA_LINUX_GRAPHICS_MODE=swiftshader` 与 `software` 生效。如果你要排查 Wayland / Vulkan / 驱动兼容问题，这两个脚本会很有帮助。

## 验证

```bash
npm run typecheck   # 类型检查
npm run test        # Vitest 单元测试
npm run test:ui     # Playwright UI 测试
```
