# deepseek-web —— DeepSeek 网页版反代（Cloudflare Worker）

把 `chat.deepseek.com` 的网页私有接口，反代成 **OpenAI 兼容**接口，
供 `ai.html` 里内置的「DeepSeek 网页版」提供商直接调用。

> 逻辑参考开源实现：`snake-aabb-wtf/deepseek-web2api-free`、`Fly143/deepseek-free-api`。

## 它解决什么问题

DeepSeek 官方 API（`api.deepseek.com`）要充值，而网页版 `chat.deepseek.com` 只要登录就能免费用。
但网页版接口有三道门槛，浏览器没法直接用：

1. **CORS**：`chat.deepseek.com` 不允许跨域，前端直连必被拦。
2. **PoW 工作量证明**：每次请求都要带 `X-DS-PoW-Response` 头，是 `DeepSeekHashV1` 挑战，
   需要用官方前端同款的 WASM（`sha3_wasm_bg.wasm`）现场解算，不是简单 hash。
3. **私有协议**：请求体字段（`chat_session_id` / `parent_message_id` / `prompt` …）和
   响应是自定义 SSE 事件流，不是 OpenAI 格式。

本 Worker 把这三件事全包了：**对外是标准 OpenAI 接口，对内自动 PoW + 协议转换。**

## 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/health` | 健康检查，返回已配置 token 数量 |
| GET | `/v1/models` | 模型列表（`deepseek-chat`、`deepseek-reasoner`） |
| POST | `/v1/chat/completions` | 对话，支持 `stream: true/false` |

请求/响应完全遵循 OpenAI Chat Completions 规范，所以任何 OpenAI SDK 都能直接指向它。

## 模型与能力

| model | 深度思考 | 说明 |
|---|---|---|
| `deepseek-chat` | 关（`THINKING=auto` 时） | 日常对话，快 |
| `deepseek-reasoner` | 开 | 思考过程放在 `reasoning_content` 字段 |

**不支持 function calling**（工具调用）——网页版没有这个能力。
前端 `ai.html` 已把该提供商标记为 `noTools: true`，不会下发工具定义。

## ✅ 现状：已成功部署并验证（2026-11-07）

线上 `https://deepseek-web.yongjiu.ccwu.cc` 跑的就是本仓库的 `deepseek-web.js`：

```json
{"status":"ok","service":"deepseek-web","runtime":"wasm-sha3","tokens":1,"tokenSource":"secret","model":"deepseek-chat"}
```

已验证通过的项目：

| 项目 | 结果 |
|---|---|
| 非流式对话 | `1+1` → 正常返回 `2` |
| 流式对话（SSE） | 正常分块推送 |
| **联网搜索**（`search_enabled: true`） | 返回实时天气并带 `[citation:N]` 引用，证实上游确实检索了网页 |
| 搜索关闭对照 | 模型答「无法提供实时天气」——开关确实起作用 |
| CORS 预检 | 回 `access-control-allow-origin`，`lite1-3d8c30u.maozi.io` 等白名单来源可直连 |

### 历史问题（已解决）

此前部署从未成功，根因是仓库没配 `CF_API_TOKEN`，`.github/workflows/deploy-deepseek.yml`
在第一步 `Check secrets` 就退出（5 次运行全部失败），线上一直是更早手工部署的测试桩
（返回 `SHA3 worker test OK: function`）。2026-11-07 改用 REST API 直接部署后已恢复正常。

### 两种部署方式

**A. 本机直接跑 REST API（推荐，不依赖 wrangler）**

```bash
cd worker/deepseek
CF_TOKEN=<Cloudflare API Token，需 Workers Scripts:Edit> \
DS_TOKEN=<DeepSeek 网页版 token> \
node deploy-api.mjs
```

脚本只依赖 Node 标准库，上传 `deepseek-web.js` + `sha3_wasm_bg.wasm` 并写入 `DEEPSEEK_TOKENS` secret。

**B. GitHub Actions**（仓库 Settings → Secrets and variables → Actions 添加）：

| Secret | 必填 | 说明 |
|---|---|---|
| `CF_API_TOKEN` | ✅ | Cloudflare API Token，权限需含 **Workers Scripts:Edit** |
| `CF_ACCOUNT_ID` | 可选 | 不填用内置默认值 |
| `DEEPSEEK_TOKEN` | 可选 | 网页版 token；**不填也能用**，见下 |

配好后到 Actions 手动跑一次 `Deploy DeepSeek Web Worker`（或往 `worker/deepseek/**` 推一次提交），
工作流最后会自动打 `/health` 与 `/v1/models` 做冒烟检查。

### token 的两种放法（任选其一）

1. **Worker secret**：配 `DEEPSEEK_TOKEN` 仓库 secret，部署时写入 Worker 的 `DEEPSEEK_TOKENS`。
2. **前端携带**：不配 secret，在 `ai.html` 里把网页版 token 填进「DeepSeek 网页版」提供商的 **API Key**。
   Worker 从 `Authorization: Bearer <token>` 取用 —— **改完即生效，不用重新部署**。

访问 `https://deepseek-web.yongjiu.ccwu.cc/health` 可看到当前来源：

```json
{"status":"ok","service":"deepseek-web","runtime":"wasm-sha3","tokens":0,"tokenSource":"header",...}
```

`tokenSource` 取值：`secret` / `header` / `none`。

## 2026-10-31 修复记录

| 问题 | 说明 |
|---|---|
| **线上是测试桩** | 部署从未成功（缺 `CF_API_TOKEN`）。工作流改为失败时在 Summary 里给出可操作指引 |
| **纯 JS SHA3 算的 PoW 被服务端拒绝** | 先前「纯 JS SHA3-256 替换 WASM」把 PoW 判定改坏了：服务端一律回 `40301 INVALID_POW_RESPONSE`。已**恢复官方 WASM（`wasm_solve`）**，并用真实 token 打真实 `chat.deepseek.com` 验证通过（非流式 + 流式 96 个 chunk） |
| **`deepseek-web-final.js` 缺 3 个常量** | `DEFAULT_MODEL` / `DEEPSEEK_BASE` / `BROWSER_HEADERS` 被删但仍被引用，一跑就 `ReferenceError`（该文件是未纳入版本管理的半成品） |
| **token 检查排在路由前面** | 没配 token 时连 `/v1/models` 都回 503、未知路径也回 503 而不是 404；已改为**先路由，只有 `/v1/chat/completions` 才要 token** |
| **`wasmModule` 形态假设单一** | 现在同时兼容 Cloudflare 的 `WebAssembly.Module` 与 Node 的已实例化导出，便于本地直接测 |

本地验证（不需要部署，直接调 worker 的 `fetch`）：

```bash
DS_TOKEN='<网页版 token>' node --experimental-wasm-modules _dsfinal.mjs
# health / models / 非流式对话 / 流式对话 —— 6 项全过
```

## 部署

```bash
cd worker/deepseek

# 1. 配置 token（换成自己的网页版 token）
npx wrangler secret put DEEPSEEK_TOKENS
#    多个 token 用英文逗号分隔，可做账号池轮询

# 2. 可选：本代理的访问口令
npx wrangler secret put PROXY_KEY

# 3. 部署
npx wrangler deploy
```

部署后在 Cloudflare Dashboard 加自定义域路由（两种都行）：

```
deepseek-web.yongjiu.ccwu.cc/*  ->  deepseek-web     # 独立子域，wrangler.toml 默认用它
ai.yongjiu.ccwu.cc/dsweb*       ->  deepseek-web     # 路径路由，复用已有子域
```

域名必须和 `ai.html` 里的常量一致（目前指向前者）：

```js
const DS_WEB_BASE = 'https://deepseek-web.yongjiu.ccwu.cc/v1';
```

### 拿网页版 token

1. 浏览器登录 `chat.deepseek.com`
2. 打开开发者工具 → Console，执行：

```js
JSON.parse(localStorage.getItem("userToken")).value
```

3. 输出形如 `xxxxxxxx...xxxx::47`。**只有 `::` 之前的部分是 token 本体**，
   `::47` 是复制时带出的噪声，不是 token 的一部分。

## 换 token 只改这一个地方

**改 `ai.html` 没有任何用。** Worker 只读自己的 `DEEPSEEK_TOKENS` secret，
前端发来的 `Authorization` 头它不看（除非你另外配了 `PROXY_KEY` 做访问口令校验）。
`ai.html` 里那个提供商的 `key` 字段保持为空是正确的。

```bash
cd worker/deepseek
npx wrangler secret put DEEPSEEK_TOKENS   # 粘贴新 token，回车
npx wrangler deploy
```

secret 是整串覆盖，不需要先删除。多个 token 用英文逗号分隔，失效一个会自动换下一个。

### token 会过期吗

**token 本身不含有效期**（解码后是 48 字节随机数据，没有时间戳）。
它失效的可能性有三种，都发生在 DeepSeek 服务端：

1. 你在网页版**退出登录** —— 立即失效
2. 你在网页版**改密码** —— 旧会话通常失效
3. 官方**主动吊销**长期不活跃的会话

没有可预测的固定时长，所以不承诺「永久有效」。判断当前 token 是否还活着：

```bash
# 1) Worker 是否部署好、secret 有没有配上（只看条数，不验证 token 有效性）
curl https://ai.yongjiu.ccwu.cc/dsweb/health
# {"status":"ok","tokens":1,"model":"deepseek-chat"}   ← tokens 为 0 说明 secret 没配

# 2) token 本身是否还有效（直连 DeepSeek，不经过 Worker）
curl -H "Authorization: Bearer <TOKEN>" https://chat.deepseek.com/api/v0/users/current
# 返回 code:0 + 账号信息 = 有效；返回 401/403 = 已失效
```

失效了就回到上面「换 token 只改这一个地方」重新设置。

## 配置项（`wrangler.toml` 的 `[vars]`）

| 变量 | 默认 | 说明 |
|---|---|---|
| `ALLOW_ORIGIN` | 见文件 | 允许跨域的前端来源，英文逗号分隔 |
| `THINKING` | `auto` | `auto` 按 model 名判断 / `enabled` / `disabled` |
| `SEARCH` | `auto` | 是否开启联网搜索：`auto` / `enabled` / `disabled` |

## 上游协议要点（改代码时看这里）

```
BASE = https://chat.deepseek.com
请求头：Authorization: Bearer <token>
        x-client-version: 2.3.0 / x-client-platform: web
        Origin + Referer: https://chat.deepseek.com
        X-DS-PoW-Response: base64(JSON{algorithm,salt,challenge,answer,signature,target_path})
```

三个端点：

1. `POST /api/v0/chat/create_pow_challenge` — 拿挑战
2. `POST /api/v0/chat_session/create` — 建会话，取 `chat_session.id`
3. `POST /api/v0/chat/completion` — 发消息，返回 SSE 事件流

**SSE 正文解析有三种形态**（`makeParser()` 已全部处理，这是最容易踩坑的地方）：

```jsonc
// 1. 快照：新 fragment 开始
{"v":{"response":{"fragments":[{"id":2,"type":"THINK","content":"We"}]}}}

// 2. 追加整个 fragment 数组（思考→正文时用它切换段）
{"p":"response/fragments","o":"APPEND","v":[{"id":3,"type":"RESPONSE","content":"2"}]}

// 3. 段内增量碎片
{"p":"response/fragments/-1/content","o":"APPEND","v":" need"}
{"v":" answer"}
```

> 踩坑记录：只认第 1 种会导致正文被截断（只回「我是」就停）；
> 把第 2 种的 JSON 数组当正文追加，会让思考内容混进正文、`content` 变空。
> 两者都已修复并有回归测试覆盖。

## 本地自测（不部署也能验证）

```bash
# 模拟 Workers 环境：把 wasm 的导入方式换成本地读文件
cp deepseek-web.js _t.mjs
sed -i "s|^import wasmModule from './sha3_wasm_bg.wasm';|import { readFileSync } from 'node:fs';\nconst wasmModule = readFileSync('./sha3_wasm_bg.wasm');|" _t.mjs
sed -i "s|^export default {|const HANDLER = {|" _t.mjs
echo 'export default HANDLER;' >> _t.mjs

cat > _r.mjs <<'EOF'
import handler from './_t.mjs';
const env = { DEEPSEEK_TOKENS: '<你的token>', ALLOW_ORIGIN: '*' };
const r = await handler.fetch({
  url: 'https://w/v1/chat/completions', method: 'POST',
  headers: new Headers({}),
  json: async () => ({ model: 'deepseek-chat', stream: false,
    messages: [{ role: 'user', content: '用一句话介绍你自己' }] }),
}, env);
console.log(await r.text());
EOF

node _r.mjs
```

## 安全提醒

- `DEEPSEEK_TOKENS` 一定要走 `wrangler secret put`，**不要写进 `wrangler.toml`**（会被提交到仓库）。
- 该 token 等同你的 DeepSeek 账号登录态，泄露后请立刻在网页版退出登录使其失效。
- 建议设置 `PROXY_KEY`，避免被陌生人白嫖你的额度。

### 不想用 wrangler？用 REST API 直接部署

`wrangler` 依赖 esbuild，在 Android/Termux 这类环境 `npm i -g wrangler` 会因 esbuild
postinstall 失败而装不上。仓库里带了等价脚本：

```bash
cd worker/deepseek
CF_TOKEN=<Cloudflare API Token> DS_TOKEN=<网页版 token，可选> node deploy-api.mjs
```

它会 `PUT /accounts/{acct}/workers/scripts/deepseek-web`，上传 `deepseek-web.js` +
`sha3_wasm_bg.wasm`，写入 `ALLOW_ORIGIN/THINKING/SEARCH` 变量与 `DEEPSEEK_TOKENS` secret。
token 只从环境变量读，不会落盘。

## 已验证（2026-10-31 实机）

- `GET /health` → `{"status":"ok","service":"deepseek-web","runtime":"wasm-sha3","tokens":1,"tokenSource":"secret",...}`
- `GET /v1/models` → deepseek-chat / deepseek-reasoner，且**无需 token**
- `POST /v1/chat/completions`（非流式）→ 标准 OpenAI 格式
- `POST /v1/chat/completions`（流式）→ 137 个 chunk + `[DONE]`，`delta.content` 正常
- CORS：`Origin: https://lite1-3d8c30u.maozi.io` → `access-control-allow-origin: https://lite1-3d8c30u.maozi.io`
- 线上站点 <https://xdd2024030565-spec.github.io/lite1/ai.html> 实测可正常对话

## CORS 白名单（踩过两次的坑，改域名必看）

症状：**页面能打开，但里面全是离线的** —— 列表停在快照、阅读器不拉云端、悬浮球显示「不连接」。
静态文件照常加载，只有 XHR/fetch 被浏览器拦掉，所以看起来像断网，其实网络是通的。

机制：`ALLOW_ORIGIN` 是**精确匹配**的逗号分隔名单，未命中的来源会回第一个来源
（`lib/http.js:13`：`allow = (... indexOf(origin) >= 0) ? origin : (list[0] || '*')`），
浏览器发现响应的 `Access-Control-Allow-Origin` 不是自己，直接拒绝。

已踩过的两次：

| 时间 | 漏掉的来源 | 表现 |
|---|---|---|
| 2026-12-12 | `lite.yongjiu.ccwu.cc`、`webchat.yongjiu.ccwu.cc` | 两个自定义域下 DeepSeek/Grok 全线不可用 |
| 更早 | `lite-3d8c30u.maozi.io` | 帽子云域名下跨域无法使用（见 webchat-lite v2.4.1） |

**当前白名单**（三处必须同步：`wrangler.toml`、`deploy-api.mjs`、本节）：

```
https://nav.yongjiu.ccwu.cc
https://lite.yongjiu.ccwu.cc
https://lite1-3d8c30u.maozi.io
https://lite-3d8c30u.maozi.io
https://webchat.yongjiu.ccwu.cc
https://webchat-10i3d8c30u.maozi.io
https://xdd2024030565-spec.github.io
```

排查纪律：

- **不要只用 `curl` 验证**。`curl` 不校验 CORS，线上挂了它也回 200，最容易误判成「服务正常」。
  要用真实浏览器在页面上下文里 fetch（CDP / DevTools 的 Console 都行）。
- 建议加一条快速自检：`curl -s -D - -o /dev/null -H "Origin: https://<你的域名>" https://deepseek-web.yongjiu.ccwu.cc/health | grep -i access-control-allow-origin`
  —— 回显的必须**正好是你的域名**（或 `*`），回显成别的域名就是没放行。
- 新增域名后必须 `wrangler deploy`（或跑 `deploy-api.mjs`）才生效，只改仓库文件不算数。
