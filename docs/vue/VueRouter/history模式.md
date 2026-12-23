### 一、概述

Vue Router 创建路由实例时的 **`history` 选项决定路由工作在哪种模式下**：路径直接写进 URL（`https://example.com/user/1`）还是带 `#`（`https://example.com/#/user/1`），甚至完全不体现 URL。Vue Router 4 提供三种模式，分别由三个函数创建：

- `createWebHistory()` —— **HTML5 模式**，URL 干净、SEO 友好，是官方推荐的模式；
- `createWebHashHistory()` —— Hash 模式，无需服务端配置；
- `createMemoryHistory()` —— Memory 模式，用于 SSR、Node 等非浏览器环境。

HTML5 模式的代价是：**服务器必须配合做「回退」配置**，否则刷新页面或直接访问子路径会得到 404。所以这篇文档覆盖两条线：三种模式的选型与用法，以及 HTML5 模式在 Vite 环境下从开发到部署的完整配置。

> 📖 [Vue Router - History 模式](https://router.vuejs.org/guide/essentials/history-mode.html)
> 📖 [Vite - appType 配置](https://vite.dev/config/shared-options.html#apptype)
> 📖 [Vite - 部署静态站点](https://vite.dev/guide/static-deploy)

### 二、三种 history 模式

选哪种模式，取决于应用运行在什么环境、URL 是否需要被服务器感知。三个创建函数都作为 `history` 选项传入 `createRouter()`。

#### 1. HTML5 模式（推荐）

`createWebHistory()` 创建 HTML5 模式，官方称之为「单页应用最常用的 history 模式」。URL 就是一个真实的路径：

```js
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  history: createWebHistory(),
  routes: [
    // ...
  ],
})
```

它用 `history.pushState()` 切换路由，URL 形如 `https://example.com/user/id`。代价是服务器必须配置回退（见第三、五章），否则直接访问或刷新子路径会 404。

#### 2. Hash 模式

`createWebHashHistory()` 创建 Hash 模式。真实路径放在 `#` 后面，而这部分**永远不会发给服务器**，所以不需要任何服务端配置：

```js
import { createRouter, createWebHashHistory } from 'vue-router'

const router = createRouter({
  history: createWebHashHistory(),
  routes: [
    // ...
  ],
})
```

官方文档明确指出它的缺点是**对 SEO 有负面影响**；同时官方建议从 `file://` URL 加载应用时（如 Electron）使用 Hash 模式，因为 HTML5 模式无法可靠地修改 `file://` 协议的 URL 路径。

#### 3. Memory 模式

`createMemoryHistory()` 创建 Memory 模式，它不假设浏览器环境：**不与 URL 交互，也不自动触发初始导航**（`app.use(router)` 之后需要手动 push 初始路由）。适合 Node 环境与 SSR，以及应用加载自 `about:` 类 URL 的场景（如 `srcdoc` 的 iframe，浏览器不允许其他模式修改这类 URL）：

```js
import { createRouter, createMemoryHistory } from 'vue-router'

const router = createRouter({
  history: createMemoryHistory(),
  routes: [
    // ...
  ],
})
```

官方不建议在浏览器应用中使用它：没有 history 记录，用户无法前进和后退。

#### 4. 选型对比

| 对比项 | HTML5 模式 | Hash 模式 | Memory 模式 |
| --- | --- | --- | --- |
| 创建函数 | `createWebHistory()` | `createWebHashHistory()` | `createMemoryHistory()` |
| URL 形态 | `example.com/user/1` | `example.com/#/user/1` | 不体现在 URL 上 |
| 服务端配置 | 必须配回退，否则刷新 404 | 无需任何配置 | 无需配置 |
| 前进/后退 | 支持 | 支持 | 无历史记录 |
| SEO | 友好（URL 即真实路径） | 较差（官方明确指出） | 与 SEO 无关（无 URL） |
| `file://` 协议 | 无法可靠工作 | 可用（Electron 推荐） | 可用 |
| 适用场景 | 正式上线的 Web 应用 | 无法改服务器配置的静态空间 | SSR、Node 环境、`srcdoc` iframe |

### 三、核心原理：为什么刷新会 404

**hash 路由刷新永远安全，HTML5 路径会真的发给服务器**——这就是 404 的根源，也是两种 Web 模式最本质的差别。

浏览器发给服务器的请求路径，两种模式下完全不同：

| 路由模式 | 访问 `用户页` 的 URL | 服务器收到的路径 |
| --- | --- | --- |
| Hash 模式 | `https://example.com/#/user/1` | `/`（`#` 后面的内容不发给服务器） |
| HTML5 模式 | `https://example.com/user/1` | `/user/1`（真实路径） |

Hash 模式下服务器永远只收到 `/`，返回 `index.html` 就万事大吉。HTML5 模式下服务器收到了 `/user/1`，而磁盘上并不存在这个文件，于是返回 404：

```text
刷新 https://example.com/user/1 时：

没配回退：
  请求 GET /user/1 → 磁盘上没有这个文件 → 404 Not Found ❌

配了回退（fallback）：
  请求 GET /user/1 → 匹配不到静态文件 → 返回 index.html（HTTP 200）
  → 浏览器加载应用 → Vue Router 解析路径 /user/1 → 渲染用户页 ✅
```

所以服务端配置只有一条原则：**匹配不到静态文件的请求，一律返回 `index.html`**。注意点有两个：已存在的静态文件（js、css、图片）必须优先正常返回；回退返回的是 HTTP 200 而非重定向，URL 保持不变。

### 四、项目内配置：路由 base 与 Vite 环境

项目内要做两件事：用 `createWebHistory()` 创建路由，以及需要时对齐 `base`。开发环境的回退 Vite 已经帮你做好了。

#### 1. 创建 HTML5 模式路由

`createWebHistory(base?)` 接受一个可选的 base 路径参数。结合 Vite 使用时传入 `import.meta.env.BASE_URL`——它的值就是 Vite `base` 配置的值（默认 `'/'`），这样路由 base 会自动跟随构建配置，部署到子路径时这一行不用改：

```ts
// src/router/index.ts
import { createRouter, createWebHistory } from 'vue-router'

const router = createRouter({
  // BASE_URL 等于 vite.config 里的 base 配置值
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    // ...
  ],
})

export default router
```

#### 2. 开发服务器：Vite 默认已支持，别关掉

Vite 的 `appType` 配置默认值就是 `'spa'`，含义是：dev server 包含 HTML 中间件并启用 SPA 回退，`vite preview` 预览构建产物时同样启用。所以**开发环境刷新子路径天然不会 404**，无需任何配置。

`appType` 的三个取值：

| 取值 | 行为 |
| --- | --- |
| `'spa'`（默认） | 启用 SPA 回退，HTML5 模式刷新不 404 |
| `'mpa'` | 保留 HTML 中间件，不启用 SPA 回退 |
| `'custom'` | 不注入任何 HTML 中间件，回退需自己实现（SSR 场景用） |

> ⚠️ **注意：** 如果项目被改成了 `appType: 'mpa'` 或 `'custom'`，开发环境刷新子路径就会 404。HTML5 模式的 SPA 项目保持默认即可。

> 💡 **提示：** Vite 没有 `server.historyApiFallback` 这个配置项——那是 webpack-dev-server 的选项。Vite 的等价开关就是 `appType: 'spa'`，从 webpack 项目迁移过来时别在 vite.config 里找错地方。

#### 3. `base`：部署在域名子路径时才需要配

Vite 的 `base` 决定构建产物里所有资源引用的公共前缀，默认 `'/'`。应用部署在 `https://example.com/app/` 这类子路径时，必须让 `base` 与之一致：

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  base: '/app/', // 与部署子路径保持一致，末尾带斜杠
  plugins: [vue()],
})
```

### 五、生产环境的服务端配置

生产环境的核心配置只有一条：**把匹配不到静态文件的请求回退到 `index.html`**。下面按服务器类型给出写法，均为 Vue Router 官方文档提供的配置。

#### 1. Nginx（最常见）

`try_files` 从左到右尝试：先找文件本身 `$uri`，再找目录 `$uri/`，都找不到就回退到 `/index.html`：

```nginx
server {
  listen 80;
  server_name example.com;
  root /usr/share/nginx/html;
  index index.html;

  location / {
    try_files $uri $uri/ /index.html;   # 命中不了静态文件就回退
  }

  # 带哈希指纹的静态资源长缓存（文件名变了缓存自然失效）
  location /assets/ {
    expires 1y;
    add_header Cache-Control "public, immutable";
  }
}
```

用 Docker 部署时，把上面的配置放进 `/etc/nginx/conf.d/default.conf` 即可。配合多阶段构建，一个文件就能完成「构建 + 运行」：

```dockerfile
# 阶段一：用 Node 构建产物
FROM node:20-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# 阶段二：只用 Nginx 托管 dist 产物
FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
```

#### 2. Apache

把 `.htaccess` 放在站点根目录（需要开启 `mod_rewrite`）：

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . index.html [L]
</IfModule>
```

规则含义：请求的不是真实文件（`!-f`）也不是真实目录（`!-d`）时，重写到 `index.html`。更简单的替代方案是启用 Apache 的 `FallbackResource /index.html` 指令，一行完成同样的回退。

#### 3. Node.js（Express）

官方推荐使用 [connect-history-api-fallback](https://github.com/bripkens/connect-history-api-fallback) 中间件，注意它必须挂在静态文件中间件**之前**：

```js
import express from 'express'
import history from 'connect-history-api-fallback'

const app = express()

app.use(history()) // 先注册回退：把非静态资源请求改写到 /index.html
app.use(express.static('dist')) // 再托管构建产物

app.listen(3000)
```

不想装中间件的话，放在 `express.static` 之后的兜底中间件同样有效（前面都没匹配到的请求会走到这里）：

```js
import express from 'express'
import path from 'node:path'

const app = express()
const dist = path.resolve('dist')

app.use(express.static(dist))
// 兜底：所有未命中的 GET 请求都返回 index.html
app.use((req, res, next) => {
  if (req.method !== 'GET') return next()
  res.sendFile(path.join(dist, 'index.html'))
})

app.listen(3000)
```

> ⚠️ **注意：** 如果同一台服务器还承载后端 API，API 路由必须注册在回退逻辑**之前**（Nginx 中给 `/api/` 单独写 `location` 块），否则 `/api/users` 这类请求会被回退成 `index.html`。

#### 4. 静态托管平台

Vercel 在项目根目录放 `vercel.json`：

```json
{
  "rewrites": [{ "source": "/:path*", "destination": "/index.html" }]
}
```

Netlify 在 `public/` 目录放 `_redirects` 文件（构建时会随产物一起部署）：

```text
/* /index.html 200
```

主流平台（Vercel、Netlify、Cloudflare Pages 等）检测到 Vite 项目后通常已自动识别输出目录，但**回退规则一般仍需按上面方式声明**。

### 六、子路径部署：三处配置保持一致

子路径部署（`https://example.com/app/`）的关键是**让 `base`、路由回退目标、服务器目录三者对齐**：

```ts
// vite.config.ts —— 第 1 处：资源公共前缀
export default defineConfig({
  base: '/app/',
  plugins: [vue()],
})
```

```ts
// src/router/index.ts —— 第 2 处：路由 base 自动跟随，无需改动
history: createWebHistory(import.meta.env.BASE_URL), // 即 '/app/'
```

```nginx
# 第 3 处：服务器回退目标也要带上子路径
location /app/ {
  try_files $uri $uri/ /app/index.html;
}
```

把 `vite build` 产出的 `dist/` 上传为服务器的 `app/` 目录（与 `base` 同名），三处即全部对齐。

> ⚠️ **注意：** HTML5 模式部署**不要用 `base: './'`（相对路径）**。相对 base 会让资源引用相对于当前页面路径解析，而路由路径会层层加深（如 `/user/1/orders`），刷新时资源就会解析到错误层级导致白屏。子路径场景一律写绝对路径 `'/app/'`。

### 七、常见问题与注意事项

#### 1. 开发正常，生产刷新 404

生产服务器没配回退。Vite dev server 默认已带 SPA 回退，所以本地一切正常；`vite build` 出来的只是静态文件，`vite preview` 也自带回退，但 Nginx / Apache / CDN 上的真实部署需要按第五章手动配置。

#### 2. 开发环境也刷新 404

检查 `appType` 是否被改成了 `'mpa'` 或 `'custom'`，改回 `'spa'`（或删掉该项用默认值）。

#### 3. 页面白屏，控制台一堆资源 404

`base` 与实际部署路径不一致，或用了相对 base。对照第六章，让 `base` 与部署子路径严格一致，并确认资源请求 URL 的前缀是否正确。

#### 4. 服务端不再返回 404，需要前端兜底页

回退开启后，任何路径都返回 `index.html`（200），服务器层面的 404 就不存在了。真正「不存在的路由」要在应用内加 catch-all 路由显示 404 页：

```ts
// routes 最后追加一条 catch-all
const router = createRouter({
  history: createWebHistory(import.meta.env.BASE_URL),
  routes: [
    // ...
    { path: '/:pathMatch(.*)', component: NotFoundPage }, // 未匹配任何路由时渲染
  ],
})
```

#### 5. 改版后用户看到的还是旧页面

`index.html` 被浏览器强缓存了。构建产物（`assets/` 下带哈希指纹的文件）可以长缓存甚至 `immutable`，但 **`index.html` 必须禁用强缓存**（`Cache-Control: no-cache`），否则发新版后用户拿不到新文件引用。Nginx 写法：

```nginx
location = /index.html {
  add_header Cache-Control "no-cache";
}
```

### 八、总结

- 模式由 `history` 选项决定：HTML5（`createWebHistory`，推荐）／Hash（`createWebHashHistory`，无需服务端配置）／Memory（`createMemoryHistory`，SSR 与非浏览器环境）。
- 404 的根源：HTML5 模式下路由路径是真实请求路径，服务器上没有对应文件；解法只有一条——匹配不到静态文件的请求返回 `index.html`。
- 路由 base 用 `createWebHistory(import.meta.env.BASE_URL)` 自动跟随 Vite `base`；开发与预览环境的回退由默认的 `appType: 'spa'` 提供，Vite 没有 `server.historyApiFallback` 选项。
- 生产环境按服务器类型配置回退：Nginx 是 `try_files $uri $uri/ /index.html;`。
- 子路径部署对齐三处：Vite `base`、路由 base、服务器回退目标；不要用相对 base `'./'`。
- 服务端不再产生 404，需在应用内用 `/:pathMatch(.*)` 路由渲染 404 页；缓存策略是 `assets/` 长缓存、`index.html` 用 `no-cache`。
