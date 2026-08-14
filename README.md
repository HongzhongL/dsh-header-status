# Header Status（标题栏状态条）

标题栏右侧常驻状态条：**API 余额**（多 Provider 自动发现）、**会话统计徽章**（轮次/步数、LLM/工具耗时、首 token/速度、缓存命中、token 用量）、**会话日志下载**。

由动态插件正式化而来（原 `bal-1/pkg-12`），打包为可挂载的双面包正式插件，随 profile 重启后依然生效。

## 目录结构

```
dsh-header-status/
├── package.json        # main → node 半；exports["./client"] → 浏览器半；dsh.client + dsh.bundle 清单
├── cordis.patch.yml    # bundle patch：把插件挂进 profile 层栈（id + name 平面条目）
├── lib/
│   ├── index.js        # node 半：余额查询 + GET /api/header-status/balance 路由
│   └── client.js       # 浏览器半：标题栏 UI（AMD bundle 形式）
└── README.md
```

## 挂载方法

DSH profile 里的第三方插件必须以**裸包名**挂载：客户端插件表用 loader 条目的
`name` 同时做 `require.resolve('<name>/package.json')` 和启动图 id，路径型
`name` 会静默跳过 client 半。因此先打包并装进 profile 的 node_modules：

1. 打包：

   ```sh
   npm pack   # 生成 dsh-header-status-<version>.tgz
   ```

2. 把包加进 profile 依赖（`dsh plugin` 转发给 pnpm）：

   ```sh
   dsh plugin --profile web add ./dsh-header-status-0.1.1.tgz
   ```

3. 在 profile 的 `package.json` 里把 `"dsh-header-status"` 追加到
   `dsh.profile.bundles`。若部署了 `dsh-hotswap`，其 bundle syncer 会
   热挂载条目（无需重启）；否则重启 `dsh web`。

4. 刷新 Web 页面。刷新后标题栏右侧即出现状态条。

> 客户端启动图的 row id 取自 loader 条目的 `name`，必须与
> `lib/client.js` 里 `window.__ModuleLoader__.load({ id })` 注册的 id 一致
> （这里都是 `dsh-header-status`）。

## 工作机制

- **余额**：Host 半遍历 `llm.listConfigurableProviders()` → `settings` 解析 profile（`apiKeyEnv`/`baseURL`）→ `credentials` 解析 API Key → 识别余额端点（DeepSeek `/user/balance`、Moonshot、智谱、OpenRouter、SiliconFlow）→ 通过 `subprocess` 跑 `node` 发起带 `Authorization` 头的请求（本机 curl/.NET TLS 不可用，Node OpenSSL 栈可用）→ 通过 Host 路由 `GET /api/header-status/balance` 供浏览器半同源拉取。浏览器半每 2 分钟自动刷新，胶囊内 ↻ 手动刷新。
- **统计**：浏览器半直接读会话投影 `sessionStats` / `tokenUsage`，实时更新。
- **下载**：浏览器半创建 `<a download>` 指向官方 `GET /api/session.export?sessionId=…&includeDescendants=true`，与原生按钮同端点。

## 依赖的服务

`llm`、`settings`、`credentials`、`subprocess`（node 半，inject）；`webServer`（node 半，`ctx.get` 可选——非 Web 部署下仅不注册路由，不报错）；`slots`、`timer`（浏览器半）。

## 注意

- 浏览器半的 client bundle 由 DSH 的 Web 插件表（`dsh.client` 清单）自动发现与加载；`package.json` 中 `dsh.client.platform: "web"` 不可省略。
- 样式以 `document` 注入（`data-plugin-css="dsh-header-status"` 去重），随插件卸载自动移除。
- 余额数据不包含任何机密：API Key 只在 Host 侧解析与使用，从不进入 HTTP 响应或浏览器。
