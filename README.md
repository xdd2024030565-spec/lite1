# 网址储存项目

用于储存和管理网址。

## 访问地址

- 🚀 **国内加速地址（帽子云）**: https://lite1-3d8c30u.maozi.io/
- 📦 GitHub Pages 原始地址: https://xdd2024030565-spec.github.io/lite1/

## 站内导航

左侧导航「工具」分组下可直接进入各配套页面：

- 📚 阅读器 `reader.html`（书架 / 正文，顶栏有「⌂ 回首页」）
- 🤖 AI 助手 `ai.html`
- 🗨️ **网页聊天（2026-11-29 新增）** https://webchat-10i3d8c30u.maozi.io/ —— 兼容版网页聊天，DeepSeek / Grok 网页版登录态经 Worker 反代复用；那边顶栏有「⌂ 返回」回到本站首页，右下角有 CF 节点悬浮球可刷新网络

## 加速方案

通过帽子云（maoziyun）部署，国内访问速度大幅提升。
- 帽子云部署地址: https://lite1-3d8c30u.maozi.io/

## Cloudflare 加速（备用）

通过 Cloudflare Worker 反向代理 + CDN 缓存加速。
- Worker 代理地址: https://wangzhi-proxy.xdd2024030565.workers.dev/
- 自定义域名: https://nav.yongjiu.ccwu.cc/

## 网址图标（favicon）多源兜底（2026-12-13）

图标原来只走 `www.google.com/s2/favicons`，国内网络下经常取不到，表现为「有时候图标不加载」。现在改为三级源级联，任一源成功即停：

| 顺序 | 源 | 说明 |
|---|---|---|
| 1 | `api.xinac.net/icon/?url=` | 最快（实测 0.05–0.11s） |
| 2 | `favicon.im/<domain>?larger=true` | 覆盖率最好（实测 34/34），主力兜底 |
| 3 | `favicon.splitbee.io/?url=` | 补长尾 |

- `index.html` 内 `FAV_SRC` + `favIcon`/`favOnload`/`favOnerror`：图片带 `data-fs`/`data-fd`，`onerror` 或 2.6s 超时就切下一个源，全失败保留首字母兜底
- 占位图按 `naturalWidth <= 16` 识别（几个源对不存在的域名会返回 200 的灰色占位图）
- 命中源记在 `FAV_HIT[域名]`，重渲染不再从第一源重试
- `loading="lazy"` 的离屏图用 `IntersectionObserver` 进视口后才计时；`MutationObserver` 接管新插入的图片，无需在 `renderCard`/`foldStackHtml` 里插桩
- `folds.js`（遗留独立文件，页面已不引用）同步把 `getFavUrl` 换成 `favicon.im`

## 阅读器（reader.html）

lite1 为印刷 / 编辑风美化版（2026-12-27 起，衬线标题、直角细线、暖纸底、朱砂强调，去除圆角卡片与阴影）；lite 仓库保持字符化极简版，两者功能一致、仅视觉不同：

- 📖 站内入口: https://lite1-3d8c30u.maozi.io/reader.html
- 📄 纯HTML模式（无需脚本）: https://reader.yongjiu.ccwu.cc/reader/web/list

书库为卡片式书架（统计头 / 分类筛选 / 搜索 / 进度条 / 底部操作单），阅读页为「书名 + 章名」双行顶栏与悬浮底栏，目录带章序号并自动定位当前章，设置面板带实时预览。纯 ES5 + 单文件内联脚本，无需构建，老设备 / 墨水屏可用。

**回首页入口**（2026-11-29）：书架页顶栏「⌂ 回首页」与阅读页顶栏「⌂ 首页」，点击先保存阅读进度再跳回 `index.html` 网址储存首页；相对路径，部署在根目录或子目录都可解析。

**印刷 / 编辑风美化**（2026-12-27）：重写 `reader.html` 样式表——暖纸底 `#f3efe6`、衬线标题、直角细线分隔、朱砂强调 `#9c3528`；卡片 / 按钮 / 弹层去掉圆角与阴影，工具条改为上下细线表格、分类筛选改为下划线页签、搜索框改为底线输入；五套阅读主题（纸白 / 羊皮 / 护眼 / 夜间 / 纯黑）同步换色板，保留全部原有 class / id 与交互行为。

**批量导入 + 按文件名自动命名**（2026-12-27）：导入文件选择框支持多选，多个 TXT/MD 顺序串行上传并显示 `上传中 i/n《书名》` 进度与成功/失败汇总；新增并默认勾选「按文件名自动命名（忽略上方标题；批量时必然按文件名）」，单文件可取消勾选改用手填标题。同时为 `ajax()` 补上 `onerror`/`ontimeout` 提示，网络故障不再静默。


## AI 助手（ai.html）

内置多提供商对话，支持工具调用、MCP、流式输出。

### 模型：选择与配置彻底分开（2026-10-31）

以前「模型」这一页把两件事混在一起：点一下提供商既会切换、又会弹出设置框（同一次点击绑了两套处理），
想换个模型还得跑到侧栏去拉下拉框。现在按主流形态拆开：

- **选择（对话内）**：输入框上方常驻「当前模型」按钮，顶栏状态条也可点，两处都弹出模型浮层——
  桌面是顶部下拉、手机是底部抽屉；支持搜索、按提供商分组、每项显示提供商可用状态（未设 Key 会标红）、当前项打勾。
  **模型是会话级的**：在 A 对话里换模型不会影响 B 对话；新对话继承上一次用的模型。
- **配置（侧栏「提供商」）**：只负责增删改——添加/编辑提供商、拉取模型、测试连通性、设为默认。
  点整行 = 打开编辑框，**不会再顺手切换提供商**；「设为默认」是独立按钮。

### 界面与交互（2026-10-31 打磨）

- **欢迎屏**：新建/空对话不再是一片空白，而是给出当前模型、配置提示与四张入口卡（提供商与 API Key / 能力市场 / 技能 / 内置工具）＋快捷操作；未配置 Key 时顶部有明确提示条
- **主题切换可用**：右上角 `◐` 在 深色 → 浅色 → 跟随系统 之间循环。此前该按钮**完全没有绑定事件**，`data-theme` 恒为 `auto`，而样式表只写了 `[data-theme=light]`，浅色主题根本进不去
- **顶栏自适应**：窄屏（≤680px）隐藏标题文字与 CTX 芯片（顶部细条已表示用量）、NEW/SETTINGS 收成图标按钮，保证不换行不溢出；按钮高度统一 ≥30px 便于点按
- **消息操作**：每条消息悬停（触屏常显）出现 复制 / 重新生成 / 删除，用户消息另有 编辑重发
- **会话列表**：显示消息条数，支持重命名；**删除前二次确认**（对话只存本机，误触即永久丢失）
- **连点新建不再堆空对话**：当前对话本来就空时直接复用
- **导出对话**：会话面板「导出」把当前对话存成 Markdown（含思考过程与工具调用）
- **快捷键**：`Enter` 发送 · `Shift+Enter` 换行 · `Esc` 停止生成 / 关浮层 · `Ctrl/Cmd+K` 新对话 · `/` 聚焦输入框
- **回到底部**：向上翻阅历史时右下角出现悬浮按钮

### 顺带修掉的问题

- 4 个从未定义的 CSS 变量（`--danger`/`--fg2`/`--bg2`/`--border`，共 27 处引用），导致**错误提示不变红、工具结果底色透明、思考框没边框**；已统一别名为现行设计令牌，随主题切换
- 顶栏标题在窄屏被挤到折行，把 48px 顶栏撑破（`AI Console` 断成两行）；已加 `white-space:nowrap` 并在窄屏隐藏
- 状态条没有「已配置 / 未配置」的视觉区分（`.chip.off` 从未定义）；现用状态点 + 虚线边框区分，点击可直达模型页
- `#toolStatus` 元素不存在，工具数量统计永远不显示；已在模型面板补上
- 模型**返回空响应**时界面毫无反应（用户只看到自己那句话悬着）；现明确提示并给出重试
- 流式接口返回非 SSE（部分代理出错时回 200 + 普通 JSON）会抛「r.body 为空」；已兜底解析
- 只有思考过程（`reasoning_content`）的阶段没有实时反馈，界面像卡住；现在同样会刷新

### DeepSeek 网页版（内置）

`ai.html` 里内置了一个 **不可删除** 的「DeepSeek 网页版」提供商，置顶但不用作默认。
它通过自建 Cloudflare Worker 反代 `chat.deepseek.com`，把网页版免费额度转成 OpenAI 兼容接口。

- 反代代码：`worker/deepseek/deepseek-web.js`（含 PoW WASM 求解）
- 部署说明：`worker/deepseek/README.md`
- 不支持的：**function calling**（网页版没有工具能力），前端已标记 `noTools`
- **token 在 Worker 的 secret 里，不在前端**。换 token 只改 `DEEPSEEK_TOKENS`，改 `ai.html` 无效
- token 本身无有效期，只要不在网页版退出登录 / 改密码 / 被官方吊销就一直可用

### 联网搜索开关（2026-11-07）

对话页输入框上方常驻一个「联网搜索 开/关」按钮，只在使用内置「DeepSeek 网页版」时出现
（其它 OpenAI 兼容接口没有 `search_enabled` 这个字段，故对该类提供商隐藏）。

- **开启时**：请求体带 `search_enabled: true`，Worker 原样转发给 `chat.deepseek.com`，
  模型会先检索网页再作答；关闭时回到纯对话。
- **前端只负责传参**，检索由上游网页版完成；Worker 侧无需改动（`worker/deepseek/deepseek-web.js`
  与 `-rt` 版本早已支持 `body.search_enabled`，也可由环境变量 `SEARCH=enabled` 全局强制开启）。
- 状态存在 `settings.webSearch`，与温度等设置一起持久化；设置页「生成」页签也有同名开关，
  两者改的是同一个值。

### 增量模式 / 单次对话（2026-11-07）

对话页顶部还有两个**完全独立**的开关（都可单独开关，互不依赖，和联网搜索一样是各自的功能位）：

| 开关 | 作用 | 实现 |
|---|---|---|
| **增量模式** | 不再每轮把整段历史拼进 prompt，只发本次输入 | Worker 只保留本轮 `user` 消息，用 `parent_message_id` 串到上一轮回答，上下文交给上游会话记忆 |
| **单次对话** | `chat.deepseek.com` 里始终只有同一个对话 | Worker 在 `persistent` 模式下永不复用过期重建，钉死同一个 `chat_session` |

两者组合后就是「像网页版正常聊天一样」：只发增量、由上游维持上下文，而不是反复重发全量。

- 实测：开启增量后第 2 轮耗时从 ~3.5s 降到 ~1.5s，且 6 轮历史后仍能准确回答「一共记住了几个编号」
- 请求体字段：`incremental: true` / `single_chat: true`（仅内置网页版提供商下发）
- **会话隔离**：前端会带 `conversation_scope`（本设备随机 id），Worker 按 `token + scope` 分会话池，
  避免 lite / lite1 / 多个标签页的上下文互相污染

### 选择固定对话（2026-11-07）

网页版模型下点「＋ 新对话」先弹出会话列表（`GET /v1/sessions`，取该账号最近 50 条，
带 `[DSH#xxx]` 标记的会高亮为「固定」）。选中后可：

- **导入最近 N 条作上下文**（`GET /v1/sessions/messages?id=…&limit=N`，默认 5、上限 200），
  只取 `RESPONSE` 片段作正文、`THINK` 单独放 `reasoning`，不会把思考混进黑历史；
- **该对话绑定这个上游会话**：之后每条消息都带 `pinned_session_id`，Worker 无条件钉死它，
  消息写回同一个网页版对话（实测会话数不变、新消息确实落进去）；
- 更早的聊天仍只存在浏览器本地，不会动上游记录。

注意 `pinned_session_id` 是**绑定**语义，即使没开「单次对话」也会生效——否则用户选的
对话根本没被写入。

```bash
cd worker/deepseek
npx wrangler secret put DEEPSEEK_TOKENS   # 网页版 token，多个用逗号分隔
npx wrangler deploy
```

## 多站点路由（2026-11-14）

同一个 Worker（`deepseek-web`）现在按站点前缀路由，供前端「网页兼容版」切站使用：

| 路径 | 上游 | 说明 |
|---|---|---|
| `/deepseek/v1/*` | chat.deepseek.com | 与老路径完全等价 |
| `/grok/v1/*` | grok.com | Grok 网页版（NDJSON 逐行翻译成 OpenAI chunk，纯对话） |
| `/grok/v1/sessions` | grok.com | Grok 网页版对话列表（只读，`{object:'list',data:[…]}`） |
| `/grok/v1/sessions/messages?id=&limit=` | grok.com | 单个对话最近 N 条消息（只读） |
| `/v1/*`、`/chat/completions` | chat.deepseek.com | legacy，等价于 `/deepseek/v1/*` |
| `/health` | — | 不带口令只回 `{ok, sites}`；带 `Authorization` 才回 token 数量等细节 |

- 路由拆分在 `worker/deepseek/lib/route.js`，CORS/JSON 响应在 `lib/http.js`，
  OpenAI chunk 输出在 `lib/sse.js`，token 轮询在 `lib/pool.js`
- Grok 适配器在 `worker/deepseek/sites/grok.js`：请求 `POST /rest/app-chat/conversations/new`，
  Cookie 用 `sso`，上游逐行 JSON 的 `result.response.token` 翻成 `delta.content`
  （`isThinking` 走 `delta.reasoning_content`），`isFinal` 收尾；
  `x-statsig-id` 默认内置固定值，被拒时可用 secret `GROK_STATSIG_ID` 覆盖
- Grok 的只读接口在 `worker/deepseek/sites/grok-sessions.js`（与聊天分开，便于控制单文件长度）：
  列表走 `GET /rest/app-chat/conversations?pageSize=&orderBy=LAST_UPDATE`；
  历史分两步——先 `GET /rest/app-chat/conversations/{id}/response-node?includeThreads=true`
  拿 `responseId`/`sender` 骨架定顺序，再 `POST /rest/app-chat/conversations/{id}/load-responses`
  （body `{"responseIds":[…]}`，按 50 个一批分批请求）取正文；正文在 `message`，思考在
  `thinking_trace` 或 `agent_thinking_traces[].thinking_trace`。上游不保证返回顺序，按骨架重排后再截取尾部
- 读接口一律不重试：凭证失效（401/403）映射成 401，其余上游失败返回 502 让前端显示「读取失败 + 重试」
  ——不把失败伪装成空列表，否则用户分不清「真没有历史」和「额度用完/被风控」。
  Grok 没有服务端 `limit` 参数，只用「少要几条」控制成本
- 读接口与聊天共用同一套凭证与指纹头：`GROK_TOKENS` 优先，退回请求头里的 Bearer（设置里填的 sso），
  `x-statsig-id` 认 secret `GROK_STATSIG_ID`
- Grok 凭证：写在 GitHub 仓库 secret `GROK_TOKENS`，部署流程在 `wrangler deploy` 时作为普通变量注入
  （CI 那把 Cloudflare token 没有 Workers secret 写权限，`wrangler secret put` 会报 7003，
  所以走「随部署上传变量」这条路；值不落仓库、日志按字段脱敏）
- 聊天请求必须同时带 `modelName` 与 `modelMode`：模式由 `POST /rest/models` 按 token 读取并缓存 10 分钟，
  只发模型名会被上游回「This model is temporarily unavailable」
- Grok 凭证走同一条注入路径：部署时从仓库 secret 读 `GROK_TOKENS`，
  写进临时 `wrangler.ci.toml` 的 `[vars]` 再上传；日志按字段脱敏
- 健康检查只读配置、不打上游，避免消息配额被探测请求吃掉
- 单元测试：`cd worker/deepseek && node --test tests/*.test.mjs`
  （覆盖路由拆分、事件翻译、请求体字段、上游非流式兜底、Grok 只读接口的列表归一化与两步取数、鉴权与健康检查）
