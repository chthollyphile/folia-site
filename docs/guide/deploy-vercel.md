# 部署 Web 版

这篇是给普通用户看的版本，会尽量把每一步都写清楚。

如果你不想折腾部署，最省事的方式仍然是直接使用桌面版。Web 版更适合这些情况：

- 想在浏览器里使用
- 想在手机和平板上使用
- 想对外分享一个可直接打开的页面

想在自己的 NAS 或服务器上一次部署全部服务，请看 [Docker 全栈部署](/guide/deploy-docker)。本页讲 Vercel 和 Cloudflare。

## 先说结论

部署一个 Folia 网站本身不需要任何额外服务：不配音源也能打开，本地音乐、Navidrome 和 AI 主题照常可用。在线音源按需要加：

| 平台 | Web 版怎么接 | 需要额外部署吗 |
| --- | --- | --- |
| QQ 音乐 | 仓库自带的 serverless 入口：`VITE_QQ_API_BASE=/api/qq` 加一个 `QQ_SESSION_SECRET` | 不需要 |
| 酷狗 | 自己部署 [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)，填 `VITE_KUGOU_API_BASE` | 需要 |
| 网易云 | 不再随 Folia 发布；推荐社区模组 [folium-netease](https://github.com/irtrdr/folium-netease) 的网页模块，见 [可选：接入网易云](#netease) | 需要 |

::: tip 0.8.3 起网易云不再内置
以前的 `VITE_NETEASE_API_BASE` 已经没有作用，可以从项目的环境变量里删掉。网易云改为经外部网页音源模块接入。
:::

没有接某个平台时，歌词仍可以经「匿名歌词保底」从平台的网页接口取到，见 [匿名歌词保底](#lyric-fallback)。

> [!warning]
> 注意，由于酷狗服务器的播放节点默认使用HTTP和错配的CDN证书，而PWA/安全上下文要求不能在 HTTPS 中混入 HTTP，因此相关的网络请求会自动升级到HTTPS
> 这在某些情况下，会导致酷狗播放失败。此时可以考虑手动访问 https://fs.youthandroid2.kugou.com/，然后信任此站点，有一定概率可以缓解该问题
> 若仍然出现错误，则可能是你附近的酷狗CDN的配置不再支持 HTTPS，此问题尚无较解决方法，如果持续出现此现象，请考虑使用 QQ 音乐

如果你还想使用 AI 主题，还要准备一组 AI 接口配置。

目前常用的部署路线有两条：

- `Vercel`：更适合普通用户，界面友好，步骤更省心
- `Cloudflare`：也支持，适合本来就在用 Cloudflare 的用户

如果你只是想最快部署成功，建议优先选 Vercel。

## 开始前你要准备什么

- 一个 GitHub 账号
- Vercel 路线：一个 Vercel 账号；Cloudflare 路线：一个 Cloudflare 账号，以及本机可运行 Node.js 24 或更高版本
- 想用 QQ 音乐：一个随机字符串作为 `QQ_SESSION_SECRET`（例如 `openssl rand -hex 32` 的输出）
- 想用酷狗：一个可访问的 KuGouMusicApi 地址
- 想用网易云：一个网易云 API，可以是以前部署过的 api-enhanced，或者一台能跑 Docker 的服务器，见下文
- 想用 AI 主题：Gemini Key，或者 OpenAI / DeepSeek / 其他兼容接口的 Key、URL、模型名

## QQ 音乐

Vercel 和 Cloudflare 上的 QQ 音乐不需要单独部署 API，用仓库自带的 serverless 入口即可：

```bash
VITE_QQ_API_BASE=/api/qq
QQ_SESSION_SECRET=一串随机字符串
```

`QQ_SESSION_SECRET` 是服务端密钥，**不要加 `VITE_` 前缀**。这种形态支持微信扫码和手机 QQ 扫码登录，播放前必须先登录；不支持 QQ 音乐 App 扫码（Cloudflare 绑定 Durable Object 后可以支持）。完整步骤、平台差异和排错方法见主仓库的 [QQ 音乐部署指南](https://github.com/chthollyphile/folia-major/blob/main/docs/qq-music-deployment.md)。

不填 `VITE_QQ_API_BASE` 时，QQ 入口可见但不可用。

## 可选：部署酷狗 API

Web 版的酷狗搜索、播放、歌词和登录依赖独立的 [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi)。主仓库不提供默认公共地址；不配置时，其他已启用的功能仍可使用。

### 方法 A：部署到 Vercel

1. Fork [KuGouMusicApi](https://github.com/MakcRe/KuGouMusicApi) 到自己的 GitHub 账号。
2. 在 Vercel 中导入这个 fork 的仓库。
3. `Framework Preset` 选择 `Other`，然后点击部署。
4. 本项目使用概念版接口，在 API 项目的环境变量中添加 `platform=lite`。

部署完成后记下服务根地址，例如：

```text
https://your-kugou-api.vercel.app
```

### 方法 B：自托管 Node 服务

```bash
git clone https://github.com/MakcRe/KuGouMusicApi.git
cd KuGouMusicApi
npm install
npm run dev
```

服务默认监听 `3000` 端口。若 Folia 和 API 不在同一台机器，请使用服务器的公网域名或 IP；生产环境建议通过 HTTPS 反向代理提供服务。

### 在 Folia 中填写地址

在 Folia Web 项目的环境变量中添加：

```bash
VITE_KUGOU_API_BASE=https://your-kugou-api.example.com
```

修改环境变量后需要重新部署 Folia。若使用 [Docker 全栈部署](/guide/deploy-docker)，酷狗 API 已由 `kugou-api` 容器提供，不需要单独填写这个变量。

## 可选：接入网易云 {#netease}

网易云不再随 Folia 发布。推荐用第三方维护的社区模组 [folium-netease](https://github.com/irtrdr/folium-netease)（不是 Folia 官方项目，问题请到它的仓库反馈）。它为网页版提供两样东西：

- 网页音源模块 `web.mjs`（在它的 [Releases](https://github.com/irtrdr/folium-netease/releases) 里）：Folia 网页版启动时加载它，网易云就出现在平台列表里；
- Docker 镜像 `ghcr.io/irtrdr/folium-netease-api`：模块要请求的网易云 API 服务。

Vercel 和 Cloudflare 上不能运行这个镜像，需要放在一台能跑 Docker 的服务器上；已经有 api-enhanced 部署的可以直接用它。

### 第 1 步：运行网易云 API

::: tip 已经有 api-enhanced 部署
如果你以前给 Folia 部署过 NeteaseCloudMusicApi Enhanced（api-enhanced，也就是原来填在 `VITE_NETEASE_API_BASE` 里的那个地址），它还能用，直接把它的地址当作第 3 步的 `apiBase`，跳过这一步。
:::

没有的话，在服务器上运行 folium-netease 的镜像：

```bash
docker run -d --name folium-netease-api --restart unless-stopped \
  -p 3000:3000 ghcr.io/irtrdr/folium-netease-api:latest
```

然后用反向代理给它一个 HTTPS 地址，例如 `https://netease-api.example.com`。Folia 站点是 HTTPS 的，浏览器不允许它请求 HTTP 的接口。

打开 `https://netease-api.example.com/`，能看到 API 的说明页就说明跑起来了。

### 第 2 步：把 `web.mjs` 放进你的 Folia 仓库

模块必须从页面能 `import()` 的地址加载：同源，或者带 CORS 头和 JavaScript 的 MIME 类型。GitHub Release 的附件和这个 API 容器自己发出的 `/_folia/web.mjs` 都不带 CORS 头，不能直接填。最简单的做法是把它放进你自己的 Folia 仓库（Vercel 一键部署时已经在你的 GitHub 账号下创建了这个仓库）：

1. 从 folium-netease 的 Releases 下载 `web.mjs`；
2. 放到仓库的 `public/netease/web.mjs`，提交并推送。

构建后它就在你站点的 `/netease/web.mjs`，和页面同源。

### 第 3 步：填写环境变量

```bash
VITE_FOLIA_WEB_SOURCES=[{"module":"/netease/web.mjs","apiBase":"https://netease-api.example.com"}]
```

这是构建时变量，改了要重新部署。部署后在浏览器控制台里如果看到 `[ExternalWebSources]` 开头的一行，说明模块没加载成功，那一行会写原因。

::: warning
外部模块在页面里运行，能读写页面的 localStorage（包括其他平台的登录态）。只接入你信任的模块。folium-netease 更新时，记得同时更新服务器上的镜像和仓库里的 `web.mjs`。
:::

## 匿名歌词保底 {#lyric-fallback}

某个平台没有音源或暂时用不了时，网页会自己匿名去平台的网页接口取歌词、歌曲信息和副歌，只用于歌词匹配，不搜歌、不放歌、不登录。请求经站点自己的 `/api/lyric-proxy` 转发，它只放行固定的几条接口，页面的 cookie 不会转给平台。结果在歌词页标「匿名」，用户可以在「设置 → 歌词」或命令面板里用「匿名歌词与信息保底」整个关掉。

Vercel 和 Cloudflare 上的构建默认只带 QQ 音乐和酷狗两家：公共站点所有人共用一个出口，网易云的风险不值得。自己用的站点想加上网易云，或者想少带几家，设环境变量：

```bash
FOLIA_LYRIC_FALLBACK_PLATFORMS=netease,qq,kugou
```

逗号隔开的 `netease`、`qq`、`kugou`，设成空是一家都不带。这个变量构建时决定页面里编进哪几家，运行时决定 `/api/lyric-proxy` 放行哪几家：

- Vercel：一个项目变量两处都能读到，改了重新部署即可；
- Cloudflare：页面的构建变量和 Worker 的变量分开设，两处要设成同一个值。

## 方案一：部署到 Vercel

这是最推荐给普通用户的做法。

### 第 1 步：登录 GitHub 和 Vercel

1. 打开 [GitHub](https://github.com/) 并登录。
2. 打开 [Vercel](https://vercel.com/) 并登录。
3. 如果 Vercel 提示你绑定 GitHub，按页面提示授权即可。

### 第 2 步：打开一键部署入口

直接打开这个链接：

[Deploy with Vercel](https://vercel.com/new/clone?repository-url=https://github.com/chthollyphile/folia-major)

打开后，Vercel 一般会显示一个新建项目页面，有仓库来源 `chthollyphile/folia-major`、项目名称输入框和部署按钮。

### 第 3 步：创建项目

1. 在 `Project Name` 里填一个你喜欢的名字，例如 `folia-player`，它会影响默认访问地址。
2. 如果页面让你选择 Team，就选你自己的个人账户。
3. 先不要急着点完成，继续往下看环境变量部分。

### 第 4 步：填写环境变量

在 Vercel 创建项目页面里，找到 `Environment Variables` 区域，把需要的变量一项一项填进去。

#### 常用变量

| 变量名 | 作用 | 是否必须 |
| --- | --- | --- |
| `VITE_AI_PROVIDER` | AI 提供商，`google` 或 `openai` | 用 AI 主题时必须 |
| `VITE_QQ_API_BASE` | 填 `/api/qq` 用仓库自带的 QQ 音乐入口；留空时 QQ 不可用 | 否 |
| `QQ_SESSION_SECRET` | QQ 登录态的加密密钥，不加 `VITE_` 前缀 | 用 `/api/qq` 时必须 |
| `VITE_KUGOU_API_BASE` | KuGouMusicApi 地址；不使用酷狗时留空 | 否 |
| `VITE_FOLIA_WEB_SOURCES` | 外部网页音源模块（如网易云），见 [可选：接入网易云](#netease) | 否 |
| `FOLIA_LYRIC_FALLBACK_PLATFORMS` | 匿名歌词保底带哪几家，不设是 `qq,kugou`；见 [匿名歌词保底](#lyric-fallback) | 否 |

#### 只有使用 Gemini 时才需要

| 变量名 | 作用 |
| --- | --- |
| `GEMINI_API_KEY` | Gemini API Key |

#### 只有使用 OpenAI 兼容接口时才需要

| 变量名 | 作用 |
| --- | --- |
| `OPENAI_API_KEY` | 接口 Key |
| `OPENAI_API_URL` | 接口地址，可填 base URL 或完整 `chat/completions` 地址 |
| `OPENAI_API_MODEL` | 模型名 |
| `OPENAI_API_TEMPERATURE` | 可选，范围 `0`–`2`，留空按 `0.7` 处理 |

完整变量表见 [配置说明](/developer/configuration)。

### 第 5 步：照着示例填写

#### 情况 A：QQ 音乐 + Gemini

```bash
VITE_QQ_API_BASE=/api/qq
QQ_SESSION_SECRET=一串随机字符串
VITE_AI_PROVIDER=google
GEMINI_API_KEY=你的_Gemini_Key
```

#### 情况 B：QQ 音乐 + 网易云 + OpenAI 官方接口

```bash
VITE_QQ_API_BASE=/api/qq
QQ_SESSION_SECRET=一串随机字符串
VITE_FOLIA_WEB_SOURCES=[{"module":"/netease/web.mjs","apiBase":"https://netease-api.example.com"}]
VITE_AI_PROVIDER=openai
OPENAI_API_KEY=你的_OpenAI_Key
OPENAI_API_URL=https://api.openai.com/v1
OPENAI_API_MODEL=gpt-4o
```

#### 情况 C：酷狗 + DeepSeek 或其他兼容接口

```bash
VITE_KUGOU_API_BASE=https://your-kugou-api.example.com
VITE_AI_PROVIDER=openai
OPENAI_API_KEY=你的_API_Key
OPENAI_API_URL=https://api.deepseek.com
OPENAI_API_MODEL=deepseek-v4-flash
```

### 第 6 步：重点检查这几个字段有没有填错

- `VITE_QQ_API_BASE` 填的是 `/api/qq`（以斜杠开头），并且配了 `QQ_SESSION_SECRET`
- `VITE_FOLIA_WEB_SOURCES` 是合法的 JSON 数组，引号都是英文半角
- `VITE_AI_PROVIDER` 只填 `google` 或 `openai`
- 如果填的是 `google`，就一定要有 `GEMINI_API_KEY`
- 如果填的是 `openai`，就一定要有 `OPENAI_API_KEY`、`OPENAI_API_URL`、`OPENAI_API_MODEL`

### 第 7 步：点击部署

确认无误后点击 `Deploy`，等待 Vercel 拉取仓库、安装依赖、构建并发布。成功后会出现 `Deployment completed` 和一个可以点击打开的网址。

### 第 8 步：第一次打开站点

打开部署好的网址后，建议马上做这几件事：

1. 看首页是否能正常打开
2. 登录 QQ 音乐（或你接入的其他平台），搜索一首歌
3. 打开一首歌，确认播放页能进入
4. 试一下 AI 主题，确认 AI 环境变量是否正确

### 如果搜索或登录失败，先看这里

- QQ 音乐：打开 `https://你的站点/api/qq/login/channels`，应该返回 JSON，里面有 `"configured":true`。返回的是 Folia 页面，说明 `/api/qq` 的入口没生效；`configured` 是 `false` 说明没配 `QQ_SESSION_SECRET`。
- 酷狗：检查 `VITE_KUGOU_API_BASE` 是否能从外网访问、是否是 HTTPS。
- 网易云：看浏览器控制台里 `[ExternalWebSources]` 开头的那一行；确认 `https://netease-api.example.com/` 能打开。

改了变量后要重新部署，见第 9 步。

### 如果 AI 主题失败，先看这里

常见原因：

- `VITE_AI_PROVIDER` 填错
- API Key 填错
- `OPENAI_API_URL` 不是兼容的地址
- `OPENAI_API_MODEL` 填了不存在的模型名

### 第 9 步：修改环境变量后怎么重新生效

Vercel 改了环境变量之后，需要重新部署一次：

1. 进入你的 Vercel 项目
2. 打开 `Deployments`
3. 找到最新一次部署
4. 点击 `Redeploy`

### 第 10 步：换成你自己的域名

如果你不想使用 `*.vercel.app` 地址，可以在项目的 `Settings → Domains` 里添加自己的域名，再按 Vercel 提示去域名服务商那里配置解析。

## 方案二：部署到 Cloudflare

如果你本来就在使用 Cloudflare，也可以走这条路线。仓库首页也有 [一键部署到 Cloudflare](https://deploy.workers.cloudflare.com/?url=https://github.com/chthollyphile/folia-major) 的按钮；下面是用命令行部署的步骤。

### 第 1 步：下载项目代码并安装依赖

需要 Node.js 24 或更高版本。

```bash
git clone https://github.com/chthollyphile/folia-major.git
cd folia-major
npm install
```

要接网易云时，把 `web.mjs` 放到 `public/netease/web.mjs`，和 Vercel 路线一样。

### 第 2 步：登录 Cloudflare

```bash
npx wrangler login
```

浏览器会自动打开 Cloudflare 授权页面，按提示授权即可。

### 第 3 步：准备环境变量

变量和 Vercel 一样，分成两类：

- **构建时变量**（`VITE_` 开头的，以及 `FOLIA_LYRIC_FALLBACK_PLATFORMS`）：在执行 `npm run build` 的环境里设置，例如项目根目录的 `.env.local`。改了要重新构建。
- **Worker 变量**（`QQ_SESSION_SECRET`、`GEMINI_API_KEY`、`OPENAI_API_*`，以及 `FOLIA_LYRIC_FALLBACK_PLATFORMS`）：在 Worker 的「变量和机密」里设置，密钥保存为 Secret。

`FOLIA_LYRIC_FALLBACK_PLATFORMS` 两处都要设，并且设成同一个值。

### 第 4 步：构建并部署

```bash
npm run build
npx wrangler deploy
```

Cloudflare 会把 `dist/` 作为静态资源，`worker/index.ts` 作为 Worker 入口（AI 主题、歌词中转、歌词分词和 `/api/qq`）。部署成功后，终端会输出一个可访问的网址，按 Vercel 路线第 8 步的方法检查即可。

### Cloudflare 路线最容易卡住的地方

- 没有先登录 `wrangler`
- 构建时变量写进了 Worker 变量里（`VITE_` 变量只在构建时生效）
- 改了构建时变量却没有重新 `npm run build`

## 什么时候适合用 Web 版

Web 版更适合：

- 你主要在浏览器里听歌
- 你希望多设备访问同一个地址
- 你想对外分享一个可直接打开的页面

## 什么时候不适合用 Web 版

下面这些场景更推荐桌面版：

- 想直接开箱即用
- 想使用遥控窗口
- 想录制视频
- 想使用 Stage API 的完整桌面集成
- 想用更多平台（桌面版可以在模组市场安装音源模组，包括网易云）

## 一句话排错表

| 问题 | 最先检查什么 |
| --- | --- |
| QQ 音乐登录不了 | `VITE_QQ_API_BASE=/api/qq` 和 `QQ_SESSION_SECRET` |
| 酷狗搜不到歌 | `VITE_KUGOU_API_BASE` 是否能公网访问、是否 HTTPS |
| 网易云没出现 | 浏览器控制台的 `[ExternalWebSources]`、`web.mjs` 是否同源 |
| AI 主题报错 | AI 提供商、Key、URL、模型名 |
| 改了环境变量没生效 | 是否重新部署 |
| Cloudflare 部署命令失败 | 是否已执行 `npx wrangler login` |

## 相关文档

- 开发者版部署说明：[/developer/deploy](/developer/deploy)
- 环境变量说明：[/developer/configuration](/developer/configuration)
- 快速开始：[/guide/quick-start](/guide/quick-start)
