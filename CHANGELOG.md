# 更新日志

本文件从 v1.6.0 起记录；更早版本（v1.1.0 – v1.5.2）的发布说明在 GitHub Releases。

## v1.10.4 — 会话列表不再把手机挂在加载里

### 1. 症状

远端（经中继）打开「全部会话」时一片空白，只看到加载状态，等多久都不出。

### 2. 根因

`/taskwatch/chat/sessions` 以前是**同步等** `sessionController.list()` 返回的。这个调用
要给每个会话读一遍持久化日志生成摘要，而且会和**正在跑的 agent** 抢会话锁 —— 本机 273 个
会话实测 6.6 / 12.9 / 33.2 秒（跑着任务时最慢），结果随机器忙闲大幅波动。局域网里只是"慢"，
经中继出门后就直接超时，页面以为没有会话。

### 3. 改法

- 插件侧改成 stale-while-revalidate：有旧结果先给旧结果（响应用 0.05 秒），重建在后台单飞
  跑；宿主启动 4 秒后预热一次。过期阈值 60 秒。
- 冷启动不能让手机无限等：服务端最多等 8 秒，之后返回 `{ sessions: [], reading: true }`；
  页面看到 `reading` 就隔一秒再问，最多 20 秒，而不是当场显示「没有匹配的会话」。
- 失败保留旧列表，只把错误一并带回 —— 列表旧一分钟也比空白强。

### 4. 验证

- 同一台机器实测：重载插件后第一次 28.5 秒（后台建），之后三次 0.05 / 0.08 秒，
  `cached: true`、`age` 递增，行数 274 与改造前一致。

## v1.10.3 — 首屏的虎鲸：入场、声纳与第一次数据

### 1. 品牌标会「浮出水面」了

- 首页 52px 虎鲸入场：淡入 + 上浮 3px（320ms），外圈散开一圈 12px 的「声纳」（1.1 秒，
  只响一次），之后停在 7 秒一拍的极缓漂浮（≤2px）。对话空态的 64px 虎鲸同样补一圈进场
  声纳，呼吸保持原样。
- 入场全部由 JS 类门控（`.home-hero.boot` / `.brand.appear`）：没有 JS 时页面就是一张
  静态图、内容一样不少；`prefers-reduced-motion: reduce` 下全部压平，图标 opacity 仍为 1。

### 2. 第一次读到数据不再硬切

- 首屏「在跑」的几行在第一次出现时逐条上浮（240ms，错开 45ms）；之后 5 秒一轮的重绘
  不再重放，滚动与读数照旧。

### 3. 验证

- 新增 `scripts/check-motion.mjs`（14 项）：JS 门控入场、图标仍是 52×52（只动
  transform / opacity / box-shadow）、入场后仍在漂浮、reduced-motion 压平、无 JS 静态兜底、
  空态 `.appear` + `breathe` + `heroRing`。
- 新增 `scripts/shoot-motion.mjs`：从页面加载起抓帧，录 0.45 倍慢放的入场与声纳，合成
  `docs/assets/motion-entry.gif`（真实渲染，非合成动画）。
- `npm run check` 全量通过（含改后重新生成的 `docs/demo.html` 与截图）。

## v1.10.2 — 状态轮询不再被慢采集拖成「断线」

### 1. 采集改为「先回旧的、后台刷新」

- `/taskwatch/data` 的采集（`snapshotCached`）过去是「缓存过期就等新的一份，并发请求
  共享同一个 Promise」。DSH 忙的时候，一次采集会卡到 **12–27 秒**，而手机每 5 秒轮询
  一次、8 秒超时 —— 几乎每轮都失败，页面把它判成断线，表现就是「隔一会儿就重连」。
- 现在过期的快照**立即返回**，刷新在后台继续（stale-while-revalidate）。数据最多迟
  一轮；轮询不再等采集。ETag 逻辑不变。
- 慢采集会写一行证据到 `~/.dsh/taskwatch-snapshot-slow.log`（耗时 + 分段 + 条数，
  不含会话内容）。

### 2. 子代理树不再阻塞快照

- 分段计时定位到元凶：`subagents.listDescendants()` 在 agent 跑着时要等宿主那把树锁，
  单次 **12.4 秒**，而它只是首页的一层展示。
- 改成「拿上次的列表、后台再刷」（5 秒 TTL，后台单飞），快照里**不再 await** 它；
  冷启动第一屏暂时没有子代理列表，几秒内补上。

### 3. 实测（公网链路，插件 v1.10.2）

- 修复前：`/data` 本机直连 6ms / 30s 超时交替出现；600 秒浸泡实验里 SSE 在 449 秒被
  掐断，重连 3/3 失败（TTFB 12.5s 或没有）。
- 修复后：60 次轮询 **60/60 成功**，p50 169ms、p95 579ms；600 秒空闲 SSE 全程未断，
  50 条心跳最大间隔 12.5 秒；重连 3/3 成功（TTFB 149 / 124 / 131ms）。

## v1.10.1 — 远端外壳可核对，更新链路不再靠运气

### 1. 每份外壳都有指纹

- `/healthz`、`/taskwatch`、`/taskwatch/shell.json`、`/taskwatch/lan.json` 现在都带
  页面外壳的字节数与 SHA-256（`x-shell-build` / `x-shell-sha256` / `x-shell-sync`）。
  远端跑的是哪一版，一条 `curl -I` 就能看出来，不用再比文件大小。
- 中继启动时打印外壳指纹；`public/shell.json` 与当前文件对不上会直接警告：这份外壳
  不是同步进来的。2026-11-25 的旧壳事故就属于这一类 —— HTTP 200、PWA 照常渲染，
  只是少了一个月的界面。

### 2. 页面更新链路写成确定的

- 注册 SW 带 `updateViaCache:'none'`，绕开浏览器对 `sw.js` 的 HTTP 缓存；加载时、
  切回前台、每 30 分钟主动 `registration.update()`；新 SW 接管后页面重载一次
  （只在原来就有 controller 时，首次安装不白刷，`sessionStorage` 防循环）。
- 导航请求显式 `cache:'no-store'`，SW 缓存升到 `taskwatch-v43`。

### 3. 中继 v1.2.2

- `node scripts/sync-shell.mjs --check ../dsh-taskwatch`：逐字节比对中继 `public/`
  与插件 `lib/`，并核对 `shell.json` 的指纹；发版前跑一次，不一致退出 1。
- 同步时记录来源、插件版本、逐文件 SHA-256 与同步时间，供上面那组响应头核对。

## v1.10.0 — 运行看得见进度，连接不再空转

### 1. 简洁模式：输入区只留「+ / 输入框 / 发送」

- 抽屉「显示设置」新增**简洁模式**（`localStorage['tw-simple']`，**默认关** —— 升级不替
  任何人改界面）。打开后：指标行两行与指标明细不再占位，附件与拍照合并成一个「+」
  （点开还是**拍照 / 选图片 / 导入文件**三项，能力一个不少），空队列那句
  「正在运行 · 队列为空」也不再占一行；真排上队了照常出现。
- 只切 `<html>` 上的一个类，布局全交给 CSS：不刷新、不重载数据、不动任何状态。

### 2. 运行条：跑到第几步、正在干什么、已经多久

- 会话页在 header 下新增一条 44px 的**运行条**，只在有任务运行时出现：`第 3 步 ·
  正在修改文件` 右侧是 `已跑 1 分 37 秒`。步数按本轮的 `step/start` 数出来；当前动作取
  最近一个**没有结果**的 `tool/call`；`turn/end` 与切到首页都收起。
- **不画百分比进度条**：宿主只给"第几步"，不给"一共几步"。没有分母还画一条 60%，
  是在编。
- 时长改由**本地 1 秒计时器**刷（首页「在跑」区的已跑时长同样）：以前只在渲染时算一次，
  节奏就是快照轮询的 5 秒，看着像"卡住不动然后跳一下"。

### 3. 连接稳定性：三处会让"重连"永远停不下来的地方

- **心跳**：宿主 `/taskwatch/chat/stream` 每 12 秒写一条 `: ping`。移动网络、SSH 隧道、
  反向代理都会把长时间没有字节的连接当死连接掐掉（nginx 默认 60s），而模型思考与长
  工具调用之间本来就可能几十秒没有新帧。没有心跳，页面每次断流都要重连 + 重画。
- **重连不再整屏重绘**：重连常常拿回一份**一模一样**的快照（cursor 未变）—— 这时直接
  跳过 `renderAll()`，只同步标题。滚动位置、展开的卡、正在读的那一段都不会被打断。
- **「重连中」不再一闪一闪**：事件流断开不足 5 秒不翻黄（手机切网常用几百毫秒就回来），
  首次连接显示「连接中」而不是「重连中」；超过 5 秒才写「断开 N 秒，正在重连」。
- **审批流不再空转**：中继能力表里没有 `approvals-stream` 就**不开**这条连接（审批数量
  本来就有 5 秒轮询兜底）；连续 4 次失败即停止重试并记下原因。以前的写法是每 30 秒
  撞一次 404，永不停止，看起来就是"一直在重连"。
- **连接诊断**（抽屉 → 连接诊断）：状态轮询 / 会话事件流 / 审批事件流 / 最后一条事件 /
  中继能力，一屏看完，附「立即重试全部连接」。说不清为什么老在重连时，先看这一屏。

### 4. 中继 v1.2.0：远端成为完整控制面

- `dsh-in-hand-relay` 升到 **1.2.0**：白名单从 16 条扩到 35 条（新增 19 条），远端终于
  能**批准 / 回答 / 重排队列 / 撤销设备 / 配通知 / 订推送 / 点星**；此前这些在远端的
  表现是 404，页面只能报「宿主没有注册这个接口」。
- `/taskwatch/lan.json` 与 `/healthz` 增加 `capabilities` 能力声明；审批事件流按
  `stream: true` 转发。页面据此判断「远端能不能批准」，旧中继上会直接说清是版本问题，
  并把升级到 1.2.0 写在卡片上。
- 安全口径同步写进中继 SECURITY.md：白名单现在是**完整控制面**，持有配对 cookie 的人
  等于持有这台机器的终端。

### 5. 其他

- SW 外壳 `taskwatch-v42`（新页面不进已安装的 PWA，用户就看不到运行条与简洁模式）。
- 版本号 1.10.0，`check-star` 断言同步。

### 测试

- 新增 `check-simple.mjs`（18 项）：默认不是简洁 → 打开后指标/附件/相机真的不显示、
  「+」≥44px、菜单三项都在、偏好持久化、360 宽不溢出。
- 新增 `check-progress.mjs`（7 项）：运行条出现并说清第几步/在干什么、时长 2 秒内前进、
  重连拿回同一份快照时旧 DOM 节点仍在（不重绘）、不重复消息、首页不常驻运行条。
- `npm run check` 31 条链全绿。

## v1.9.1 — 远端扫码的前提说清楚；中继能认这张票了

### 1. 面板把前提说出来

- `lib/client.js` 的配对面板：配了 `publicUrl`、但本机探不到中继时，在远端那张码下面补一句
  —— 票由中继兑现，服务器那份必须和这台电脑用同一个票据密钥（`TASKWATCH_TICKET_SECRET`，
  或复制 `~/.dsh/taskwatch-ticket.key`）、且不低于 v1.1.0，否则扫完会落到配对页。
- 这条以前只写在文档里：用户扫完一圈才发现，现在扫码前就能看到。状态截图
  `docs/screenshots/current/pair-panel-remote.png`（域名换成示例域名、中继状态是构造的；
  面板组件、二维码与其余字段来自真实宿主）已进 README 与 README.en。

### 2. 中继 v1.1.0：认 v3 票

- `dsh-in-hand-relay` 升到 **1.1.0**：v3 票据（HMAC + 受众 `remote` + 严格一次性）、
  `/taskwatch/lan.json` 的 `ticketVersions` 能力声明、`/healthz` 的同名响应头、
  密钥解析顺序（`TASKWATCH_TICKET_SECRET` → `~/.dsh/taskwatch-ticket.key` → 生成）、
  v2 过渡到 2027-01-01。之前它只有进程内 Map，只认自己签的随机串。
- 这一版之后，「中继跑在服务器上」也能扫码 —— 只要两边用同一个票据密钥。

### 3. 部署脚本：把密钥送过去

- `install-relay.sh` 新增 `--ticket-secret-file <path>`（或环境变量
  `TASKWATCH_TICKET_SECRET`）：校验 ≥ 32 字符、写进 `/etc/taskwatch-relay/env`（幂等，
  不重新生成令牌）、服务在跑时重启一次让 env 生效；没给就在收尾打印三步照做的提示。
- `docs/deploy/README.md` 第 2 步新增「让扫码也能用：共享票据密钥」。

### 4. 文档

- README / README.en：远端那节改成「能扫码，前提是中继 ≥ v1.1.0 且两边同密钥」，并保留
  没配时的 6 位码老路（`ssh -L` + 中继自己的配对页）。
- 版本号 1.9.1，`check-star` 断言同步。

### 测试

- `check-bundle.mjs` 新增一条静态断言：面板那句提示与 `TASKWATCH_TICKET_SECRET` 必须在。
- `npm run check` 29 条链全绿。

## v1.9.0 — 侧栏「手机配对」：扫码接入，6 位码退成兜底

### 1. 侧边栏多一条入口（桌面）

- `lib/client.js` 在 `sidebar.panellist` 里注册第二个条目：**「手机配对」**（id `in-hand-pair`，
  order 61，紧挨「掌上 DSH」）。图标是三个定位角 + 两块数据格的二维码线稿，和脉冲线同一套描边。
- 分成两条而不是塞进监控面板：监控是每天看的，配对是一年看两次的；混在一起会让二维码
  每次占掉监控半屏。

### 2. 扫一下就连上（新能力）

- 二维码里装的不是 6 位码（那还得再输一遍），是**一张一次性换路票据**：v3、受众 `remote`、
  60 秒、用后即焚，拼在局域网入口地址后面。手机扫到 → 中继当场兑换 → 种 30 天 cookie →
  302 回 `/taskwatch`，全程零输入。
- **中继一行代码都不用改**：票据密钥两边共用（`<home>/.dsh/taskwatch-ticket.key`），这是
  v1.7.2 换路票据就有的前提；受众按"谁兑现"算，中继的端口和宿主不同就是 `remote`。
- 码 60 秒一换、到期**自动换新**，面板开着不动也一直是"随时能扫"的状态；另有「换一张」
  和「复制链接」（一次性 URL，60 秒内有效）。
- 6 位码不删，退成兜底：面板直接向**本机**中继的 `/taskwatch/pair/new` 取一个码显示出来
  （2 分钟、5 次、一次性），不用再切到中继的配对页。

### 3. 宿主：三条新路由（`lib/index.js` 的 L2 段）

- `GET /taskwatch/pair/info`（只读）：有哪几条路、每条为什么不能用、中继活没活、开了没有、
  认哪几版票、配置里的 `lanUrl` 是否已经不再是这台机器的网卡、设备列表。**不回任何票据或码**。
- `POST /taskwatch/pair/link`：签票 + 画二维码（SVG 由宿主生成，页面不画）。
- `POST /taskwatch/pair/code`：向本机中继转一手取 6 位码；中继不在本机 `409 no-relay`，
  中继拒绝 `502 relay-error`，绝不编一个码出来。
- 两条写路由都是 POST + 同源 + `application/json`（跨站表单发不出这个 content-type）；
  三条都过设备闸门，撤销后一律 401。
- **中继地址不写死、也不要求手抄**：先用配置项 `lanUrl`，再问中继自己的 `/taskwatch/lan.json`
  （免鉴权、无凭据）拿它**当前**报的局域网地址；配置那条打不开时退回**同端口的回环地址**
  再问一次（路由器换 IP 后中继还在本机同一个端口），并在 `relay.viaFallback` 里标明这是猜回来的。

### 4. 二维码渲染（零依赖）

- `lib/vendor/qrcode.js`：vendored 的 `qrcode-generator@2.0.4`（MIT，单文件、无 import，
  **逻辑一字未改**，只改扩展名并加 provenance 注释）。
- `lib/qr.js`：包装层，只暴露 `qrMatrix(text)` / `qrSvg(text, {size, margin, ecl, label})`。
  **整数像素几何**（`W = (模块数 + 2*margin) * unit`，不做 CSS 缩放），白底 + 4 模块静区
  （深色主题下也能扫），行内连续黑格合并成一条路径，同输入逐字节相同。
- 127 字符的真实票据 URL → version 8、49 模块；默认 `size=240` 时实际 **228×228px**。

### 5. 文档与截图

- README 新增「手机配对（侧栏「手机配对」）」一节 + `docs/screenshots/current/pair-panel.png`；
  授权那行与「30 秒上手」「局域网直连 / 手机怎么进」改成扫码优先、6 位码兜底。
- 远端部署的边界写清楚了：扫码与取码都要求**中继与宿主同机**（面板只问 `lanUrl` 与同端口
  的 `127.0.0.1`，票用本机 `~/.dsh/taskwatch-ticket.key` 签）。中继跑在服务器上
  （`docs/deploy/` 那套）时用中继自己的配对页 + `ssh -L` 拿 6 位码 —— README、README.en、
  `docs/deploy/README.md` 三处都点了名，免得扫完一圈落到配对页。
- API 表补三条：`pair/info`（只读）、`pair/link`、`pair/code`。
- README.en 补同一节（Phone pairing）与安装步骤第二步。

### 测试

- `check-qr.mjs` **63 条**：与 `node-qrcode` 逐格对拍 7 个用例（短串 / 真实票据 URL / 版本边界 /
  1200 字节上限；两家库的掩码偏好不同，不同时固定版本再试 8 种掩码，必须恰好一种逐格相同）、
  金标准矩阵（CI 上无 node-qrcode 也能钉）、三定位图形 / 时序图形 / 静区 / 整数几何 / 确定性、
  20 条错误路径。
- `check-pair.mjs` **47 条**：用假中继跑真实 HTTP。签出来的票用 `ticket.js` 自己按 `aud=remote`
  验过、按 `aud=lan` 必须失败（跨入口重放）；返回的 SVG 与 `qrSvg(url)` **逐字节相同**；
  取码确实打到 `127.0.0.1` 且不带代理头；中继没跑 / 只监听回环 / 没配 `publicUrl` 三种情况都
  给出明确原因；四条门禁（GET 405、表单 415、跨站 403、坏 JSON 400）；撤销后 401。
- `npm run check` 从 27 条链到 29 条，全绿。

## v1.8.28 — 首屏改成对话式；README 首屏换白底「电脑 + 手机」

### 1. 打开就是对话（页面）

- **顶部改成居中品牌块**：52px 鲸鱼标 + 「掌上 DSH」+ 一行 `待批准 N · 在跑 M`（有子代理时
  带一段「· 子代理 K」）。原来是左对齐的图标 + 名字一行。
- **底部常驻输入框**（以前只有会话页才有）：占位「说点什么，开一段新对话」。在首页按发送
  = 新建会话：`POST /taskwatch/chat/create` 拿到 id → 切进去 → 发出这一句。宿主没注册这个
  接口时如实报错，不假装发出去。
- 原来贴着屏幕底的两颗大按钮收成输入框上方的 chips（继续上次会话 / 全部会话），**id 没变**，
  点击逻辑原样复用。
- 首页时用 `html.home-mode` 收起队列条、指标行、附件托盘；会话页不受影响。
- 待批准卡仍在首屏第一眼的位置 —— 对话式首屏没有把产品核心动作挤走。

### 2. README 首屏（hero）

- **底色由深改白**。原来的深灰底（`#0f1115`）在 GitHub 上显得暗淡，看不清窗口里的结构；
  现在白底 + 1px 描边 + 极浅投影。**不再出暗色版**：`hero-{zh,en}-{light,dark}.webp` 四张
  收成 `hero-{zh,en}.webp` 两张，README 里的 `<picture>` 简化回单个 `<img>`。
- **左边照真实 DSH 桌面端结构渲染**：三个窗控；鲸鱼标 + `deepseek` + `HARNESS` 徽章；
  `+ 新会话`；插件 / 插件市场 / 自动化任务 / 掌上 DSH 四个导航；工作区标题 + 5 行工作区树；
  底部账号。主区：会话标题 + 「演示数据 · 非真实状态」、用户气泡、`已思考 ›`、工具步骤行、
  代码块、待批准卡、composer（`+` / 工作区内修改 / 模型名 / 蓝色发送键）。
- **右边手机是真截图**：`make-shots` 新增 `session-new` 场景，拍首页之外的另一屏「新会话
  首屏」——鲸鱼标 +「在这里跟我说话就行」+ 三个建议问题 + 统计行 + 输入框（390×844 @DPR2）。
- 中英各一张，各 54 KB / 51 KB；自检从 13 项加到 18 项。

### 测试

- `make-hero` 自检 **18 项 × 中英**：白底为 `rgb(255,255,255)`、窗口 880×528 / 手机 264×552
  几何、两物件不重叠、待批准卡不被裁、窗口内无元素越界、标题与会话名不截断、侧栏四个导航
  文案逐字比对。
- `check-home` 18 条断言改写：品牌块 52px 且与待办卡同轴、底部对话框可见、chips 形态、
  首页收起指标行。
- 同批修掉截图脚本的一个老问题：`make-shots` / `make-gifs` / `check-answer` 的静态服务器
  只认 `/taskwatch/icon-192.png`，而页面从 v1.8.24 起写的是相对路径 `../lib/icons/...`，
  所以 README 里那批截图和三个 GIF 的鲸鱼图标一直是破图。三个服务器现在两个路径都认，
  图已全部重拍。

## v1.8.27 — 附件图片/文件在手机上读不到：把完整 ref 带回去

同一位真机用户（issue #1）报的第二个问题：手机会话里图片位置显示「这份内容现在读不到了 ·
打开原图」，三张图全这样，桌面同一批图正常。他对着本机 3080 实测了三条通道：

| 请求 | 结果 |
|---|---|
| `?path=<绝对路径>&info=1` | 200，name/bytes/mime 都对 |
| `?id=<裸 hash>` | 404 `Attachment reference is invalid.` |
| `?id=sha256:<hash>` | 404 `Stored attachment metadata does not match its reference.` |

**根因**：宿主的 `readImage` / `readFileStream` 除了校验字节完整性，还会拿 ref 里的
`mediaType` / `bytes` / `width` / `height` 跟**探测到的真实元数据**逐项比；只送
`attachmentId` 时这四项是 `undefined`，必然不等，于是稳定 404。页面在解析附件时本来拿到了
完整 ref，却只留了 id 和名字。

**修法**（不动宿主，改我们自己两个文件）：消息里的完整 ref 用 `&ref=<JSON>` 原样带回，
服务端只收白名单字段、`attachmentId` 强制用 URL 里的 id，再交给 `readImage` /
`readFileStream`。`ref` 解析失败或循环引用就退回只送 id —— 不让一条消息整条崩。

**测试**：`check-files` 从 78 条加到 88 条。新增的一组不是正则断言，而是**起真实 http 服务 +
按宿主源码语义写的附件服务替身**（真实 PNG 字节、真实头部探测）：只送 id → 404；带完整
ref → 200 且字节逐字节相同；`ref` 里伪造 `attachmentId` 顶不掉 URL 的 id；额外键不往下传；
坏 JSON 不 500；文件分支同理。

## v1.8.26 — 提示措辞分流、丢弃如实说明、间距归栅格

真机验收（iPhone，v1.8.25）四条全过，反馈里有两个真问题，这版都改掉了。

**1. 「解析失败」和「手机端不支持」不该用同一句话**

v1.8.25 里所有渲染不出来的 `dsh-ui` 都标「围栏解析失败，按代码块显示」。可语法合法、只是手机端
没有的组件（`table` / `chart` / `mermaid` / `quiz`）也被这么说 —— 用户容易以为自己消息写坏了。

现在分开：

- JSON 本身坏掉 → 「dsh-ui 围栏解析失败，按代码块显示」
- 语法合法、类型不支持 → 「手机端不支持 table 这类组件，按原文显示」（最多列 3 个类型）

**2. 静默丢弃改成如实说明**

一张卡里只有部分节点不支持时，卡片底部会加一行「已隐藏 N 个手机端不支持的组件：table」。以前
是静默丢弃，用户不知道少了东西。

**3. 「回到最新」浮层不再抢表单的点击**

浮在日志上的「↓ 最新」按钮，会压住全宽「确认并发送」的右端。现在它跟可点的表单控件（`.gu-btn`
/ `.gu-opt`）包围盒相交时自动淡出让位（`.gu-clear`）—— 浮层永远不该挡住用户正要点的东西。

**4. 间距归 4/8 栅格**

- `--sp-*` 从 5 档补到 8 档（4 / 8 / 12 / 16 / 24 / 32 / 48 / 64）
- 正文排版节奏统一：`.md-h` 下边距 7→8、`.md-li` 左缩进 17→16 且上下 5→4、`.md-p` 3→4、
  `.md-bq` 9→8 / 11→12、`.tablewrap` 10→8、表格单元 `7px 10px`→`8px 12px`
- 计数徽标、连接入口药丸、`#tobottom` 角标里的 5/6/10px 一并归位
- 提交后的进度行不再重复写一遍「已提交」，只留按钮上的那一个（`.gu-progress:empty` 直接不占位）

测试：`check-genui` 从 36 条加到 43 条（两种措辞互斥、跳过说明的文案逐字、浮层让位逻辑、栅格
token 齐全）；`shots:genui` 从 4 张加到 6 张（新增不支持 / 部分丢弃两张，并对措辞与对比度断言）。

## v1.8.25 — 手机端支持 `dsh-ui` 确认表单围栏

来自 [issue #1](https://github.com/dingchenhui0618-arch/dsh-in-hand/issues/1)：桌面端装了 `dsh-genui`
之后，助手回复里的 `dsh-ui` 围栏会渲染成可交互表单，但手机上一直原样显示成代码块——因为
`page.html` 的围栏解析对所有语言一视同仁，全部交给 `codeNode(lang, body)`，`dsh-ui` 这个词在
源码里出现 0 次。那条 issue 把根因指到了具体行号，判断是对的。

**只做确认表单子集**，理由有两条：手机是窄屏，页面是零依赖单文件（一个 `page.html` 跑完整个
界面），把 dsh-genui 那套 React 渲染器搬进来不现实；而「确认」恰好是手机端最值得做的动作。

- 新增 `dsh-ui` 围栏分支：`text` / `radio` / `checkbox` / `input` / `textarea` / `submit` 六种组件
- 组聚合照 dsh-genui 的语义：`radio.group` / `checkbox.group` 只本地记录，`submit` 汇总成**一条**
  消息，格式逐字照抄它的 `action.inline` 模板（`[genui-action] … Component data: {answers, fields,
  total, answered}`），模型侧不用为手机端适配
- 「诚实交互」：`submit` 缺 `action` 渲染成禁用态；`groups` 成员没填完也禁用，并显示「已填 N/M」
- 去重：按「会话 + 围栏正文指纹」记在 `localStorage`（最多 200 条 LRU），提交后置灰「已提交」，
  刷新不重复发
- 坏规格安全降级：JSON 解析失败 / 未知 `type` / 超 200 节点 / 超 8 层嵌套 → 能画的照画，画不了
  的丢弃，原文一字不损留在代码块里，上面标一行「围栏解析失败，按代码块显示」
- **不做**判卷（`answer` / `explanation` / `quiz`）、图表、`mermaid`、`table`、`tabs`——类型表里没有
  就直接丢弃，桌面端继续用 dsh-genui
- 安全：模型文本只走 `textContent` / `setAttribute`，不拼 `innerHTML`，无 `eval` / `new Function`

新增 `scripts/check-genui.mjs`（36 条断言，已接进 `npm run check`）与 `npm run shots:genui`。
演示页新增一条带表单的演示消息（`scripts/make-demo.mjs`）。

## v1.8.24 — 点星授权改用 public_repo（实测修正）

v1.8.23 想「只申请空 scope」，结果真机上点星一直失败。用真实 GitHub 账号跑完整链路后定位到
根因：**空 scope 的 OAuth token 不能做 `PUT /user/starred`，而且 GitHub 回的是 `404 Not Found`
而不是 `403`** —— 错误信息长得像「仓库不存在」，非常容易误判成仓库名写错了。

- `DEVICE_SCOPES` 从 `''` 改为 `'public_repo'`。实测同一套流程返回 **204**，仓库星数 +1。
- README 与授权面板的说明同步改成事实：GitHub 只提供 `public_repo` 这一档，没有「只能点星」
  的更窄范围；token 仍然点完即丢弃、可随时撤销。
- `scripts/check-github-star.mjs` 的 scope 断言从「空 scope」改为「必须带 `scope=public_repo`」，
  防止以后有人把它改回去。
- 另外修掉一处文案风险：面板原先写「只申请点星这一项权限」，在 `public_repo` 下这不准确。

## v1.8.23 — 点星改为 GitHub 设备码授权

### 为什么换 token 必须在宿主做（2026-11-02）

v1.8.22 的「去点星」只是外链：用户被带到仓库页，还得自己找 Star 按钮。这一版按用户
原话做成「在页面里点一下、明确用自己的 GitHub 账号给仓库点星」——走 GitHub 官方的
OAuth Device Flow（OAuth App「掌上 DSH」，Device Flow 已开启）。

关键约束是 **CORS**：GitHub 的 `https://github.com/login/device/code` 与
`https://github.com/login/oauth/access_token` **不返回 CORS 头**，页面里直接 POST
会被浏览器跨域策略挡掉，拿不到设备码、也换不到 token。所以流程拆成两半：

- 页面只跟宿主说话：`POST /taskwatch/star/start` 拿 8 位码与授权页地址；
  `POST /taskwatch/star/poll` 等结果。页面里不出现任何 GitHub API 域名。
- 宿主（Node）用内置 `fetch` 申请设备码、轮询换 token，并在同一个 tick 里
  `PUT /user/starred/dingchenhui0618-arch/dsh-in-hand`。

### token 的生命周期

- 宿主内存里只有一条未完成流程：`{id, deviceCode, createdAt, expiresAt, interval}`。
  最多 5 条，超出淘汰最旧的；`expiresIn`（GitHub 默认 900 秒）＋60 秒缓冲后由定时器
  清理。`deviceCode` **从不返回页面**，`start` 的响应里只有 `flowId` / `userCode` /
  `verificationUri` / `expiresIn` / `interval`。
- `poll` 拿到 `access_token` 的那个 tick 里立刻调用 `starRepo`；无论 204、304 还是
  404 / 401 / 403，`finally` 都把 token 置 `null` 并删除流程。token 不写日志、
  不写文件、不进任何响应体，进程重启即全丢。
- 申请的是**空 scope**（`scope=`）：只够给公开仓库点星，不读私有仓库、不碰用户资料。
  随时可在 `github.com/settings/applications` 撤销这个授权。
- 只有**用户主动点击**并**在 GitHub 上亲自确认**才会发生点星；没有任何自动 / 批量 star。

### 改了什么

- 新增 `lib/github-star.js`：零依赖，`startDeviceFlow` / `pollDeviceFlow` /
  `starRepo` 三个纯函数，可注入 `fetchImpl`；`starRepo` 把 204 与 304 都算成功
  （304 = 早就点过，响应里 `already:true`），404 / 401 / 403 返回错误码而不抛。
- `lib/index.js` 新增两条 POST 路由（都过设备闸门与同源门禁）：
  `/taskwatch/star/start` 与 `/taskwatch/star/poll`；client_id 覆盖顺序为
  环境变量 `DSH_TASKWATCH_GITHUB_CLIENT_ID` > `~/.dsh/taskwatch-github.json` 的
  `clientId` > 模块常量。
- 页面抽屉里的点星入口从 `<a>` 改成按钮，打开授权面板：8 位码（等宽、大字号、
  自动分成 `XXXX-XXXX` 两段）+「复制」+「打开 GitHub 授权页」+「取消」+ 状态行；
  按 `interval` 轮询，`slow_down` 把间隔加 5 秒；成功显示「已点星 ✓」并写
  `taskwatch.starTapped`，取消 / 过期 / 失败各有独立文案与「重新发起 / 重试」。
  关面板会清 timer，不留后台循环。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v36`（整个面板与轮询都在外壳里，不升号
  已安装的 PWA 看不到），`docs/demo.html` 随 `npm run demo` 重新生成。
- 新增 `scripts/check-github-star.mjs` 并接进 `npm run check`：本地假 GitHub 覆盖
  正常链路、token 不外泄、304 / 404、denied / expired、flowId 不存在六组断言；
  `scripts/check-star.mjs` 同步改成验证「点入口打开面板、关面板停轮询」。
- README 的「安全说明」补了点星授权这条：空 scope、token 只在宿主内存停留数秒、
  用完即弃、可撤销、绝无自动点星。
- **新路由在 DSH 启动时注册：升级到 1.8.23 后必须重启 DSH，`/taskwatch/star/*`
  与页面里的授权面板才会生效 —— 不是装上就能用。**

## v1.8.22 — 抽屉里的点星入口与一次性提示

### 为什么只做外链（2026-11-02）

用户原话是「加一个产品内部自动给 GitHub 点星的按钮」。**自动点星不能做**：GitHub
的使用条款明确禁止自动 / 批量 star，脚本代点属于操纵互动指标；一旦被判定，受影响
的不只是这个仓库，同一个账号下的仓库与 **npm 发布权**都可能被连带处理。这个插件
本身就是靠 npm 分发的，冒这个风险不值得。

所以这一版只做**用户自己点的外链引导**：页面不请求 GitHub 授权、不存任何 token、
不调用一次 GitHub API，只记两个本地布尔标记（`taskwatch.starTapped` /
`taskwatch.starPromptDone`），不夹带身份信息。

### 改了什么

- 会话抽屉「操作」区最后（「切换到亮色 / 暗色」之后）新增一行
  **「给掌上 DSH 点个星」**：线性描边的星形 SVG（16px、currentColor、24 viewBox，
  与同区其它 `pico` 图标同一套），行高、间距、`data-act` 机制都与相邻项一致。
  点它是**真链接**（`<a target="_blank" rel="noopener noreferrer">`）而不是
  `window.open` —— iOS 的独立窗口里 `window.open` 常被当成非用户手势的弹窗拦掉，
  真链接的跳转不会。点完顺手收起抽屉并写下 `starTapped`。
- 首次「允许一次」提交成功后，在那张卡下面插一行轻量提示：
  「如果它替你省过一次等待，点个星就行。」+「去点星」/「不用了」，8 秒后自动淡出。
  - **插在刚处理的那张卡后面**，不做底部浮层：浮层会压住列表最后一行的按钮
    （自测截图里就压住了「提交回答」）；成功状态本来就把「批准 / 拒绝」那一排收
    了起来，这一行只占回其中一部分高度，下面的内容几乎不动。
  - 只出现一次：本次页面加载里的第二次「允许一次」不再出现；`starTapped` 或
    `starPromptDone` 任一存在时永久不再出现（点过星 / 说过不用了都不再打扰）。
  - 文案里没有感叹号，也没有「求」字；明暗两套只用现有令牌，不写死颜色。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v35`（入口与提示都在外壳里，不升号已安装
  的 PWA 看不到），`docs/demo.html` 随 `npm run demo` 重新生成。
- 新增 `scripts/check-star.mjs` 并接进 `npm run check`：静态断言入口文案、链接目标、
  页面里没有 `api.github.com` / `/user/starred` 与任何 GitHub API 调用、提示文案不含
  「求」与两种感叹号；再用真 Chrome + CDP 在演示页里断言入口与「主题」行同高、
  首次允许成功后提示出现且不压住按钮 / 输入框、第二次不出现、两个本地标记各自都
  能让提示不出现、8 秒后自动消失。

## v1.8.21 — 首屏重做：一张主图 + 三张录屏，README 不再开口要 star

### 为什么改（2026-11-02）

原话：「14 天只有 26 个独立访客，不是来了不点星，是没被看见；首屏没有抓人的东西」。

拆开是两件事：

1. 仓库首屏原来是一段加粗小标题、一张两列截图，然后直接进正文。访客要往下翻才知道
   这个插件在手机上长什么样、点一下会发生什么 —— 没有一张图能在一屏之内说服人。
2. 正文第一段之后紧跟着一句「用着还行的话，点个 ⭐ 就够了」。在还没让人看见产品之前
   先要 star，读者读到的是索取而不是价值。

### 改了什么

- 新增 `docs/assets/hero-zh-light.webp` / `hero-zh-dark.webp`（各 1280×560，34 KB / 34 KB）。
  左半是真实的手机首页截图（`docs/screenshots/current/home-pending.png`，露到「还有 1 件」
  与三条在跑的会话），右半是排版：主标题「掌上 DSH」、副标题「不用装 App。手机上把
  DSH 的待批准一次点掉。」、三条要点（首页就是待办 / 一次点击批准 / 没人的时候自动退回桌面）。
  配色只用产品自己的中性灰与 `#4176e6`，不加渐变、发光、3D 或悬浮卡片。
  生成脚本 `scripts/make-hero.mjs`：起临时 HTTP、真 Chrome + CDP、DPR2 抓帧后
  经 `clip.scale` 降采样到 1280×560，并自检画布尺寸、副标题必须一行、三条要点各 ≤14 字。
- 新增三张录屏 GIF（真 Chrome + CDP 逐帧抓，非合成动画），都在 `docs/assets/`：
  `flow-approve.gif`（4.1 s，240 KB）、`flow-sessions.gif`（6.1 s，495 KB）、
  `flow-theme.gif`（5.7 s，566 KB），宽 720，128 色。录制脚本 `scripts/make-gifs.mjs`
  起在 390×640、DPR2 的真页面上用 CDP 真实鼠标事件（`Input.dispatchMouseEvent`）点击，
  合成脚本 `scripts/build-gif.py` 用每帧真实时间戳当 GIF 延时。
  **演示数据条「演示数据 · 非真实状态」在每张片子的开头和结尾都在**，脚本里断言过。
- `README.md` 首屏按新顺序重排：居中 `<picture>`（明暗两版主图）→ 居中一行副标题 →
  flat-square 徽章行（CI / npm / license）→ 三张 GIF（`width="240"`）与一行说明
  （左：待批准一次点掉 · 中：抽屉里挑会话 · 右：字号与明暗）→ 原有的「形态就是一个网页」
  那段 → `## 30 秒上手`（步骤一字未改）。删掉了那句要 star 的引用块，以及原来的两列截图
  （首页截图已被主图与 GIF 覆盖，且那张是没有品牌行的旧版）。
- `README.en.md` 镜像同一结构，配英文文案。
- `lib/page.html`、`lib/index.js`、中继与 `scripts/check-*.mjs` 均未改动，因此
  `lib/sw.js` 的 `CACHE` 仍是 `taskwatch-v34`。

### 验收

- `npm run check` 退出码 0。
- 五个新资源都 ≤600 KB（上限 5 MB/文件）：主图 34 KB ×2，GIF 240 / 495 / 566 KB。
- 真 Chrome 渲染自查见 `_ui-review/round25/`：`hero-zh-light.png`、`hero-zh-dark.png`、
  `flow-*-frame-first.png`、`flow-*-frame-mid.png`。暗色主图逐像素扫过手机截图四周，
  没有近白像素（`>= 0xE8`）—— 深色底上不出现白边；副标题对比度 8.85:1，主标题 18.08:1。
- 录屏自查抓到并修掉的问题：连接胶囊一直挂在黄色「连接中 / 重连中」（demo 页把 `tick()`
  覆盖成空函数、也没有事件流端点，脚本按真实环境的「稳定」分支摆正两个状态位）；
  首页品牌行是一张破图（本地服务器没喂 `icon-192.png`）；点「切换到暗色」时抽屉被
  `scrollIntoView` 一把拽走（改成先用滚轮滑到字号那一排）。

## v1.8.20 — 首页恢复品牌图；计数行不再提子代理

### 为什么改（2026-11-02）

原话：「首页现在的样子是没有Harness的图标的 保留图标 子代理的内容隐藏首页」。

两件事：

1. 首页缺一个一眼能认出「这是谁的手机端」的标识。对话页空态有一张 64px 的虎鲸图，
   首页却从头到尾只有文字。
2. 首页计数行把「子代理 N」与「后台任务 / 今日轮次」并排。首页要回答的是
   「有没有事在等我、有什么在跑」；子代理数量属于并行视图与抽屉里的入口，
   放在概览的同一行里只会多一个不需要在这里决策的数字。

**首页从来没有过品牌图**：git 历史里没有任何 `home-brand` / `homeLogo` 提交，
对话页空态那张 64px 图也只存在于 `renderEmpty()`。所以这一条是**新增**，不是把删掉的
东西加回来；只是放在「恢复」这个标题下更贴近用户的原话。

### 改了什么

- `lib/page.html`：`<section id="home">` 最上方新增一行 `.home-brand` —— 28px 的
  `/taskwatch/icon-192.png` + 「掌上 DSH」。整行约 40px，左对齐，文字用 `--fs-2` +
  `--dim`；与 `#homeTodo` 之间只隔 `#home` 原有的 `gap`（`--sp-2`），不新增分隔线，
  也不带动效。图标沿用对话页 `.empty .brand` 的圆角做法（同比例收到 `--dsw-radius-sm`），
  明暗两套都不加白底或描边。`alt` 留空：旁边的文字已经说了名字，读屏再念一遍图标只是重复。
- `lib/page.html`：`renderHomeCounts()` 删除
  `if (t.subagents) bits.push('子代理 ' + t.subagents)` 这一行。`totals.subagents` 仍由
  宿主返回，数据层不动；抽屉里的「子代理 N」入口、子代理二级页、并行视图照旧显示。
- `lib/sw.js`：`CACHE` 升到 `taskwatch-v34`（首页在外壳里，不升号已安装的 PWA 会继续
  打开没有品牌行的旧首页）。
- `scripts/check-home.mjs`：新增四条断言 —— 品牌图存在且 `src` 指向
  `/taskwatch/icon-192.png`；切到 `#session/<id>` 后品牌行不可见、也没有被复制进
  对话页 / 子代理页；`totals.subagents=2` 时计数行仍不含「子代理」；计数行仍含
  「后台任务」与「今日」。新增 `scripts/shoot-home-brand.mjs`（`npm run shots:home-brand`）。

### 验收

- `npm run check` 退出码 0。`scripts/check-home.mjs` 16 条断言全过（原有 12 条 + 新增 4 条）。
- 截图（真 Chrome + CDP、DPR2、390 宽）：`_ui-review/round24/home-brand.png`、
  `home-brand-dark.png`、`home-idle.png`。自查：品牌行在标题下方 12px、高 40px，
  与第一张待办卡隔 8px（`--sp-2`）；暗色下图标为干净的圆角，没有白边 / 脏边；
  390 与 360 宽都没有横向溢出，首屏仍能看到「批准一次」。

## v1.8.19 — VAPID 私钥定长修复

### 为什么改（2026-11-02）

v1.8.18 的第一次 CI 红在 `check-webpush` 的「私钥应是 32 字节」，重跑即绿。当时当作测试偶然性记下了，深查后不是：

`ecdh.getPrivateKey()` 在标量的最高字节为 0 时会省掉前导零字节，返回 **31 字节**（P-256 的 `d` 落在 `[1, 2^248)` 区间时，概率约 1/256）。后果有两层：

- 落盘的私钥是 31 字节，`checkVapidKeys()` 判它长度不对；
- 更坏的一层是 ES256 签名要求**定长 32 字节标量**。真机撞到这一档，表现为「点了开启系统通知，订阅建不起来或者推送发不出去」，而且只在第一次订阅时发生，事后极难复现。

### 改了什么

- `lib/webpush.js`：新增 `padScalar32()`。`generateVapidKeys()` 输出恒为 32 字节；`vapidPublicFromPrivate()` 与 `checkVapidKeys()` 读入时同样补零 —— 已经落盘的 31 字节旧密钥不报废，补零后与原标量等价。
- `scripts/check-webpush.mjs`：新增回归用例。连跑 400 次生成，每次断言 32 字节；标量 1 的 31 字节形态补零后必须推出 P-256 生成点 G（对照 RFC 6090 A.1.1 的常数），并与 32 字节形态推出同一把钥匙。

### 不受影响

已生成的 `~/.dsh/taskwatch-vapid.json` 继续可用，订阅关系不变，页面与 Service Worker 均未改动。
## v1.8.18 — 会话面板：动作前置；移除德州扑克入口

### 为什么改（2026-11-02）

原话：「将左上角三横线点击以后 工作台和操作页面往上提 关闭实验功能德州的内容剔除掉」。

上一版的会话抽屉从上往下是：标题 → 搜索 → 字号 → **会话列表** → 工作台 → 操作 → 主题。
列表占了上半屏，想开个新会话、切入口、看设备，每次都要先滑过整段会话列表 ——
这些入口是"打开抽屉就要做的事"，却被放在最难够到的位置。

### 新的自上而下

1. 标题「会话」（带会话数）
2. **工作台**：工作区 / 插件 / 自动化
3. **操作**：子代理 / 开一个新会话 / 设备 / 入口 · 当前入口 / 通知 / 并行视图 / 主题
4. 搜索框
5. 字号三档 + 「只看对话」
6. 会话列表（运行中 / 最近）

只挪了字符串拼接顺序：`data-act` 的含义、事件的委托方式、所有 CSS 类名都没动。
搜索框与字号仍紧贴列表（它们作用于列表）。整块「工作台 / 操作」用一层 3% 前景色的
分组底色 + 上下发丝线和下面的「筛选 + 列表」分开 —— 前置之后动作区有 10 个入口，
给它一个明确的区块边界，读起来是一组入口而不是压住列表的一堵墙；分组标题仍是原来的
`16px 上 / 8px 下`节奏，明暗两套下都成立（暗色下用同一份 color-mix 规则，不另写一套）。

### 移除「实验功能：德州扑克」

- 抽屉里那一行 `<button data-act="poker">` **整行删除**，`[data-act="poker"]` 在
  面板 DOM 里已经不存在（`scripts/check-sheet.mjs` 按选择器数量断言）。
- `act === 'poker'` 的分支保留（已不可达），`#poker` 这个牌桌节点和 `pk*` 那段
  旧 JS 也保留：页面加载时会无条件执行 `$('poker').innerHTML = …`，删掉节点会
  在启动时直接抛错。真要清干净，得连牌桌 DOM、样式与 `pk*` 一起删，那是另一件事。

### 验收

- `npm run check` 全绿（退出码 0）。新增 `scripts/check-sheet.mjs`（已并入
  `npm run check`）：真 Chrome + CDP、DPR2、390/360 两档下断言
  「工作台」「操作」两个标题都排在 `#sessionList` 之前、面板里不存在
  `[data-act="poker"]`、搜索框仍在列表之前、字号在搜索框之后且列表之前、
  点「通知」仍进通知页。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v33`（抽屉结构在外壳里，不升号已装的
  PWA 会继续跑旧顺序）。
- 截图：`_ui-review/round23/sheet-new.png`、`sheet-new-dark.png`、`sheet-390.png`
  （`npm run shots:sheet`）。

## v1.8.17 — Web Push：不经过第三方的手机系统通知

### 为什么改（2026-10-30）

v1.8.15 起「有事情等你」能推到飞书，v1.8.16 能推到微信，但两条路都要经过别人的服务器：
群里多一条、微信里多一条，还都要一个 webhook 或 SendKey。手机自己就能做的事，没必要绕。
这一版用 **Web Push**：浏览器把订阅交给它自己的推送服务（Chrome 的 FCM、Safari 的 APNs），
由**系统**把通知递到锁屏。插件只存订阅、签 VAPID、加密正文 —— 不新增任何第三方账号，
不产生费用，运行时依赖仍然为零（`dependencies` 依旧缺省）。

### 加密与签名

- `lib/webpush.js`（新文件）：RFC 8291 的 `aes128gcm` 正文加密 + RFC 8292 的 VAPID，
  只用 `node:crypto`（ECDH P-256 + HKDF-SHA256 + AES-128-GCM）。记录头为
  `salt(16) | rs(4)=4096 | idlen(1)=65 | keyid(65)`，正文超过 4079 字节自动拆成多条记录。
- 与 **RFC 8291 附录 A 的测试向量逐字节一致**：`ecdh_secret` / `PRK_key` / `IKM` /
  `PRK` / `CEK` / `NONCE` 与整条正文全部比对，所以「能解开」不是自己解自己。
- VAPID 密钥在 `~/.dsh/taskwatch-vapid.json`（仅当前用户可读，**首次需要时**才生成，
  没开过系统通知的机器上不会出现这个文件）。JWT 用 ES256（`dsaEncoding:'ieee-p1363'`），
  claims 是 `{aud: endpoint 的 origin, exp: now+12h, sub: 仓库地址}`；请求头
  `Authorization: vapid t=<jwt>,k=<公钥>`，`TTL: 300`。
- 订阅存 `~/.dsh/taskwatch-push.json`（仅当前用户可读）：`{id, deviceId, endpoint,
  keys:{p256dh,auth}, origin, uaShort, createdAt, lastOkAt}`。`deviceId` 是设备账本里的
  12 位摘要（`twd` cookie 派生），不是 cookie 原值；上限 20 条、单设备 5 条。
- endpoint 只收 `https://`（本机 / 内网的 `http://` 留给自测）；推送服务回 404 / 410
  就删掉这条订阅，其余失败只留一行 `push failed`（不含地址）。

### 路由

`POST /taskwatch/push/subscribe`、`POST /taskwatch/push/unsubscribe`（带 `id` 删一条，
不带就删这台设备的全部）、`POST /taskwatch/push/test`、`GET /taskwatch/push/state`。
四条都在设备闸门内，响应只出 `maskPushEndpoint()` 的掩码（域名 + 尾部 6 字符）；
完整 endpoint 与 `keys` 不进任何响应，也不进审计和日志。

### 通知与设置页

- 标题 `N 件事等你`，正文沿用既有摘要口径（工具名 + 说明前 30 字，多条列 3 条），
  `tag` 固定 `taskwatch-pending`（同一批不叠成一列），点通知回订阅时的 `origin + #home`。
- SW 新增 `push` → `showNotification`、`notificationclick` → 已有窗口 focus 并导航、
  没有才 `openWindow`；`CACHE` 升到 `taskwatch-v32` —— 装到桌面的 PWA 用的是**旧 SW**，
  不升号它根本不会响应 push。
- 设置页新增「系统通知」区块：状态（不支持 / 未开启 / 已开启 N 台设备）、
  「开启系统通知」「发一条测试通知」「关闭此设备」。iOS 非主屏幕打开时只给
  「分享 → 添加到主屏幕 → 从主屏幕打开」三步，不显示开启按钮（iOS 16.4+ 才支持）；
  权限被拒时给恢复路径，**不再调 `requestPermission`**。

### 测试

`scripts/check-webpush.mjs`（新，13 组）：RFC 向量、记录头结构、独立解密器往返
（空 / 短 / 中文 / 4096 / 4097 字节）、本地假推送服务断言 Authorization / TTL /
Content-Encoding 并解密正文、endpoint 校验、410 删订阅、文件权限与 20 / 5 上限、
三件合并成一条、失败文案不含地址、页面与 SW 静态契约、不新增依赖。`npm run check` 全绿。

> 未验证：真实手机（安卓 / iOS）收到通知，以及真实 FCM / APNs 的互通。这两条只能在
> 真机上点一次「发一条测试通知」才算走通。

## v1.8.16 — Server酱：把通知推到个人微信

### 为什么改（2026-10-30）

v1.8.15 的通知主通道是飞书，而「有事情等你」最常发生在手机上。个人微信没有官方 API，
所以这一版把 **Server酱 的公众号消息**接成一条正经通道：用户只需要一个 SendKey。飞书
通道原样保留，行为不改（这次只加一种通道类型）。

### 通道与请求形状

- 新类型 `serverchan`：用户只粘贴 SendKey（`^[A-Za-z0-9_-]{10,64}$`，**不假设 32 位固定
  长度**），内部拼 `https://sctapi.ftqq.com/<SENDKEY>.send`，POST
  `application/x-www-form-urlencoded`，**只有 `title` 与 `desp` 两个字段**。
- `title` 与飞书标题同口径（`1 件事等你` / `3 件事等你`，测试消息取首行冒号前那段），
  超过 32 字自己截断并补 `…` —— 微信通知栏会截标题，不能交给它。
- `desp` 仍是摘要：工具名 + 原因前 30 字，多条只列前 3 条 + 「还有 N 件」；**不含**完整
  命令、路径与会话标题以外的内容。
- 超时 8 秒、最多 3 次（退避 1s / 3s）；失败审计只写一行 `notify failed`，不含 key。
- **只存 SendKey**，不存完整 URL；对外只出 `SCT…abcd`（首 3 + 末 4）。配置里若出现
  `type:'serverchan'` + `url`，一律忽略 URL、只认 `key`；只有 URL 没有 key 的条目直接丢弃。

### 设置页

- 类型从两项变三项：`飞书机器人` / `Server酱（推到微信）` / `通用 webhook`。
- 选 Server酱 时输入框 label 改「SendKey」，下方一行小字给扫码入口
  （`在 sct.ftqq.com 微信扫码登录后可复制 SendKey`）与「摘要会经过 Server酱」的克制说明，
  不弹窗、不用红字。
- 列表徽标「Server酱」、掩码 SendKey、启用 / 关闭 / 测试 / 删除，与飞书一致；
  「会收到什么」补一行「Server酱 会在微信里以公众号消息形式出现」。
- 页脚写清：个人微信没有官方 API，这条走 Server酱 的公众号消息；要完全私有可走企业微信
  应用消息（一句提及，不展开）。

### 测试

`scripts/check-notify.mjs` 追加 5 组：请求路径 `/<key>.send` + form + 只有 title/desp +
标题 32 字截断；SendKey 校验（`abc` / `SCT123` 被拒，`SCT` + 12 位通过）；页面与接口都不
出现完整 SendKey；配置里忽略 url 只认 key；关闭后零请求。`npm run check` 全绿。

> 未验证：真实 Server酱 发送（仓库里没有真实 SendKey）。用户自己粘贴 SendKey 后点
> 「发一条测试消息」才算这条路真正走通。

## v1.8.15 — 离屏通知（飞书 webhook / 通用 webhook）

### 为什么改（2026-10-30）

手机页要你主动看。开会、走路、睡前，你不打开就不知道有东西卡在那儿 —— 而
`approval/request` 与 `user-questions/request` 是有超时的，等看到时可能已经退回桌面。
这一版让宿主在**有事情等你**时往外推一条：飞书群机器人优先，另外收任意 JSON / 表单
webhook（Server 酱这一类）。推送是提醒，不是第二套审批入口：点开还是回到手机页处理。

### 触发与去重

- 两个闸的 `onPending` 各多一次 `notifyPoke()`；`onRelease` 也 poke 一次，用来在
  「等待清空」时重新武装。
- 1.2 秒合并窗口（`notify.debounceMs`，200–10000 钳制）：窗口内多次 poke 只发一条，
  同时出现三件就是 `3 件事等你`，不会连发三条。
- 一次等待期间只推一条：`armed=false` 后不再排定时器，直到待办清空才复位。切换开关 /
  删除通道只 poke 不重新武装（避免反复刷屏）；新增或启用通道会 `refresh()` 重新武装，
  让已经在等的事能送到刚配好的通道。
- 没有启用通道时**完全静默**：不排定时器、不发请求、不写日志、不写审计。

### 正文口径

- 单条：`1 件事等你：<工具名> · <说明前 30 字>…`；提问写成 `提问 · <标题>`。
- 多条：标题 `N 件事等你`，只列前 3 条，末尾 `还有 N 件`。
- **不含**完整命令、对话正文、目录路径、会话 id —— 用一条带 `rm -rf` 的 reason 正面断言
  它不会被带出去（`check-notify.mjs` 第一组）。

### 通道与发送

- `channels` 只存在于 `~/.dsh/taskwatch-notify.json`（`{version:1, channels:[…]}`），
  最多 8 条；**插件配置里的 `notify.channels` 会被明确忽略并 warn** —— 地址只能由用户
  在手机上粘贴，这一条优先于「配置里也能写 channels」的字面要求。
- 写盘后立刻收紧权限：POSIX `0600`；Windows `icacls <file> /inheritance:r /grant:r
  <user>:F`（best-effort，失败只 warn，不阻断保存）。
- 发送：超时 8 秒，最多 3 次，退避 1s / 3s；只有 2xx 算成功。失败只写一行审计
  `{kind:'notify', outcome:'failed', error:'notify failed', status}`，不含地址。
- 载荷：飞书 `{"msg_type":"text","content":{"text":…}}`；通用通道 `{title, content}`
  JSON，或 `format:'form'` 时的 `title` + `desp` 表单编码。

### 设置页（`#notify`）

- 抽屉新增「通知」入口；整屏页依次是：现在会不会推（肯定句横幅，含「当前不会推送」）→
  通道列表（掩码地址、开关、发一条测试消息、两步确认删除）→ 会收到什么 → 添加通道。
- 页面没有任何能展开完整地址的入口：列表只画宿主算好的 `masked`，响应里也没有 `url`
  字段；唯一的完整地址出现在添加时的输入框，保存成功即清空。
- 「发一条测试消息」是真发，结果写「成功 · HTTP 200 · 0.4 秒」或失败原因 / HTTP 码；
  失败也是一次 `200` 的结果汇报，不是服务器错误。
- 地址只收 `https://`；`http://` 仅 `127.0.0.1` / `10.` / `192.168.` / `172.16–31.`；
  带 userinfo 的地址直接拒。错误文案固定，不回显地址。

### 测试与截图

- 新增 `scripts/check-notify.mjs`（挂进 `npm run check`），七组：真实假 webhook 服务器
  收一条审批并断言形状与口径；三件合并成一条；全关时零请求；页面与响应的掩码断言；
  公网 `http://` 被拒；500 时不抛错、审计写 `notify failed`、回执无 URL；通知文件权限
  （Windows 断言 `icacls` 调用，POSIX 断言 `0600`）。另含正文 / 校验 / 载荷 / 重试 /
  静默 / 去重的纯函数用例，以及「日志里不出现地址」的总闸。
- `scripts/check-bundle.mjs`：`/taskwatch/notify` 归入只读、四条写路由归入非对话写，
  对话路由仍是 14 条。
- `scripts/make-demo.mjs`：演示页带一个已配置的假飞书通道（只给掩码）和一个关闭的通用
  通道，`format:'form'`；`npm run demo` 已重生成。
- `lib/sw.js` 缓存号 `taskwatch-v29` → `v30`；不升号时已安装的 PWA 会继续跑没有通知
  入口的旧外壳。
- 新截图 `docs/screenshots/current/notify.png`（另有添加表单 / 测试成功 / 暗色三张在
  本地评审目录）。

### 兼容

- 未改 `lib/client.js`、审批 / 提问失败的语义、票据与设备逻辑；`DSH_TASKWATCH_ROOTS`
  不变；没有新增依赖。
- `notify.enabled:false` 关掉整块功能；默认 `true`，但没有通道时行为与之前完全一致。
- `package.json` 版本 1.8.15，新增 `shots:notify`。

### 未验证

- 真实飞书群机器人的消息外观（包括手机端换行与「还有 N 件」的显示）—— 没有可用凭据，
  只用假服务器校验了请求体形状。
- 真实 Server 酱（form）转发到微信的效果；`title` / `desp` 字段按公开文档实现。
- Windows 上 `icacls` 收紧后的实际 ACL：只断言了命令参数，没有在另一台机器上复核。

## v1.8.14 — Release 补档脚本（默认 dry-run）

### 为什么改（2026-10-29）

v1.5.2 之后只打了 tag、没有建 GitHub Release：版本页停在 v1.5.2，安装说明与新版本对不上。
补档本身是二十多次 `gh release create`，手抄 CHANGELOG 段落容易漏、容易贴错版本，半自动脚本
又容易顺手把没核对过的版本发出去。这一版先交只读准备：一条命令列出「谁还没有 Release、
每个 tag 用哪段正文」，核对完再加两个开关补齐。

### 补档脚本（`scripts/publish-releases.mjs`）

- `node scripts/publish-releases.mjs [--from 1.8.0] [--to 1.8.13] [--apply] [--yes]`
- 默认 dry-run：只读 `git tag` 与 `gh release list`，逐个 tag 打印 `create` /
  `skip(已存在)` / `missing(无 CHANGELOG 段落)`；每行附带正文大小与生成后的标题行，
  正文由 `scripts/release-notes.mjs --out` 写到临时目录、读完即删，不重复它的取段逻辑。
- `--from/--to` 含端点，按语义化版本比较（不是字符串比较）；输出从新到旧。
- 浅克隆（CI 默认 `depth=1`）里本地 tag 不全时，用只读的 `git ls-remote --tags` 补齐，
  不 fetch、不改 `.git`。
- `--apply` 才执行 `gh release create <tag> --title "dsh-in-hand <tag>" --notes-file <临时文件> --verify-tag`；
  已有 Release 的 tag 跳过，重复跑不会建第二次。
- 三道防误发：默认只读；必须显式 `--apply`；`--apply` 还必须带 `--yes` 且 stdin/stdout
  都是交互终端，缺一条就打印提示后退出（退出码 3），一个 Release 都不建。
- 任一条 `missing`：dry-run 退出码 2；`--apply` 直接中止，且不创建任何 Release。
- 新增 `scripts/check-publish-releases.mjs` 并挂进 `npm run check`：五组断言（默认只读、
  假 gh 的 apply、缺 `--yes`/非终端拒绝、区间与语义化比较、缺段落中止）。测试里的所有
  gh 调用都指向临时目录里的假 gh，只记录参数，不联网、不碰真实 Release。
- `docs/RELEASING.md` 增「补发历史 Release」一节，并写明这一步会对外发布、执行前需要用户同意。

### 兼容

- 未改 `lib/`、`.github/workflows/*`、`client.js`；`scripts/` 本来就不进 npm 包，
  `files` 白名单未变。
- `package.json` 版本 1.8.14，scripts 增加 `release:publish`。

### 未验证

- 真实 `gh release create` 的线上效果：按要求没有执行 `--apply`，等用户点头后再补。
- GitHub Release 页面上的实际排版（本地只验证了正文来源、参数与幂等分支）。

## v1.8.13 — Release note 生成器（P6）

### 为什么改（2026-10-29）

每发一版都要手写 GitHub Release 正文：从 CHANGELOG 复制段落、再补安装命令和 changelog
链接，顺手就会漏一段或贴错版本号。这一版把它交给脚本：Release 正文从 `CHANGELOG.md`
的那一段直接生成，人只负责把 CHANGELOG 写清楚。

### 生成器（`scripts/release-notes.mjs`）

- `node scripts/release-notes.mjs [--version 1.8.13] [--out file.md] [--check]`；
  不带 `--version` 时取 `package.json` 的 version，`npm run release:notes` 是同一个入口。
- 取段：从 `## v1.8.13 — 标题` 到下一个 `## ` 级别标题或文件末尾；`###` 子标题属于该段，
  代码围栏里的 `## ` 也不算标题，段落不会被截断。正文原样保留 Markdown 结构，只收首尾空行。
- 输出固定三段：`## dsh-in-hand v1.8.13` 标题、CHANGELOG 该段正文、`---` 之后的
  `Install:` 与 `Full changelog:` 两行。包名与仓库地址都从 `package.json` 读，不写死。
- `--out` 写 UTF-8 无 BOM、LF 行尾的文件；不给就打到 stdout。
- `--check` 校验该版本段落存在，且标题行的版本号等于 `package.json`；任一不满足退出码 1，
  报错里同时点名两边版本（版本不存在时还会列出 CHANGELOG 里现有的几个）。
- 新增 `scripts/check-release-notes.mjs` 并挂进 `npm run check`：五组断言 —— 当前版本
  能生成、段落逐行不丢且至少 3 个该段关键词、`--check` 的两条失败路径、临时文件里的
  `###` 样例不截断、输出文件前 3 字节无 BOM 且不含 `\r\n`。
- 新增 `docs/RELEASING.md`：发版四步，一段一条命令。

### 兼容

- 未改 `lib/` 下任何文件，未改 `.github/workflows/*`，未动 `client.js`；生成器只读
  `CHANGELOG.md` 与 `package.json`，不参与运行时，`files` 白名单也没变（`scripts/`
  本来就不进 npm 包）。
- `package.json` 版本 1.8.13，scripts 增加 `release:notes`。

### 未验证

- GitHub Release 页面上真实粘贴后的排版（本地只验证了 Markdown 源与输出字节）。

## v1.8.12 — 多入口切换器（P3）

### 为什么改（2026-10-29）

多台机器各有各的 `/taskwatch`。以前换一台就要重新记地址、重新配对，而认证本身
并不是"一个账号"：它是**每个源各自的 cookie**（`tw` / `twd`），浏览器只把 cookie
发给发下它的那个源。所以客户端缺的不是令牌同步，只是一份**地址清单** ——
切换 = 跳到另一个源的 `/taskwatch`，落地时那个源自己会认你。

### 页面（`lib/page.html`）

- 抽屉「操作」区新增「入口 · 当前名」一行（地球图标），点开是整屏 `#entries`
  （与 `#devices` / `#parallel` 同一种导航深度与返回手势）。
- 每行：名称（可空，默认用 host）、「当前」标记（与 `location.origin` 比对）、
  等宽地址一行；操作是「打开 / 编辑 / 删除」。打开是 `target="_blank"` +
  `rel="noopener noreferrer"` + `referrerpolicy="no-referrer"`，不泄露 referrer。
- 名称就地编辑（不弹第二层）；编辑态只让改名字，改地址等于换源，应该删了再加。
- 底部「添加入口」：名称（≤24 字）+ 地址 + 校验错误。错误分四种：空地址、
  看不懂的地址、非 http(s)、已在列表里；满 8 条时另有上限文案。
- 当前项只做「左侧 2px 细线 + 4% 淡底」，不是实心强调块；390 宽、明暗两套令牌、
  按钮 / 输入框 44px、`prefers-reduced-motion` 下去掉 120ms 底色过渡。

### 存储与规范化（只存地址）

- `localStorage['tw:entries']` = `[{"label":"家里","url":"http://192.168.1.10:3099"}]`，
  **只有 label 与 url 两个键**；不写 token、cookie、配对码、`k=` 之类的任何东西。
- 规范化：去尾斜杠、丢路径 / `?` / `#`、协议与 host 小写、默认端口收干净
  （统一取 `URL.origin`）；没写协议时按 `http://` 补。
- 拒绝：`javascript:` / `data:` / `file:` / `ftp:` 以及其它一切非 http(s)（白名单
  只有两项，不是黑名单）；主机名缺失同样拒绝。
- 去重按 origin，同一条只留一份；最多 8 条，超出的在加载时截断、添加入口时明确报错。
- 默认项：**首次进入且存储里没有这份清单时**，用当前 `location.origin` 生成一条
  「本机」。已经存在（哪怕用户把它删成 `[]`）就不再自动添加，否则删不干净。

### 兼容与测试

- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v29`（新整屏与抽屉入口都在外壳里）；
  `docs/demo.html` 已重建。
- `scripts/check-entries.mjs` 在原有宿主路由契约之后新增 **P3 客户端验收**
  （真 Chrome + CDP，DPR2，390 宽，16 项 / 7 组）：默认项与当前标记、尾斜杠与
  同源去重、三种非 http(s) 拒绝、第 9 条上限、存储只有 label/url 且整份
  localStorage 无 token/cookie/`k=`、删除与改名同步、390 宽无横向溢出与
  44px 命中区、长地址只在行内截断。
- 新增 `scripts/shoot-entries.mjs`（`npm run shots:entries`）：`entries.png`、
  `entries-add.png`、`entries-dark.png` 三张验收图（另留一张 `entries-drawer.png`
  证明抽屉里的当前入口名），存 `_ui-review/round19/`；主图同步到
  `docs/screenshots/current/entries.png` 供 README 引用。
- 未改 `lib/index.js`、`lib/client.js`，未改 `DSH_TASKWATCH_ROOTS`；
  `package.json` 版本 1.8.12。

### 未验证

- 真机在多入口之间来回切换的体感（切过去后手动返回、再切回来的路径）。
- iOS Safari 对 `localStorage` 的持久性（长期不用之后是否被清）。

## v1.8.11 — 英文 README

### 为什么改（2026-10-29）

插件市场上非中文用户点进来只有一份中文 README。这一版加一份**英文 README**，
但不逐段翻译：只写清「这是什么、怎么装、安全边界、诚实的限制」，细节仍以中文
README 为准。代码零改动。

### 内容

- 新增 `README.en.md`：定位一段（DSH 插件，把桌面会话搬到手机浏览器；明确写不是
  云服务、不是原生 App、不上传文件到第三方）+ 安装三步（装插件 → 打开页面 →
  可选配公网入口）+ 安全说明 + 5 条诚实的限制。
- 两份 README 顶部互相切换：中文 `[English](README.en.md) · 简体中文`，英文
  `English · [简体中文](README.md)`。
- 截图只用仓库里已存在的四张：`phone-home.png`、`gui-taskwatch-entry.png`、
  `current/risk-card.png`、`current/approval-card.png`；没有新增或重拍。
- 测试：`scripts/check-bundle.mjs` 的 README 图片断言改为同时覆盖两份 README，
  并新增「两份 README 互链」与「英文版无中文残留（只允许项目名与语言切换行）」
  两条断言。
- `package.json` 的 `files` 加入 `README.en.md`，版本 1.8.11。

### 未验证

- 英文表达的地道程度（非母语审阅）。

## v1.8.10 — 并行视图（P5）

### 为什么改（2026-10-29）

首页「在跑」只放三条，开四五个会话就要一页页翻；更糟的是失败的那条会被埋在
运行中下面。这一版加一个整屏的并行视图，只回答三个问题：**谁在跑、谁卡住、
谁失败了**。核心不是多一个页面，而是排序 —— 失败的必须永远在运行中之上。

### 排序（本次交付的实质）

`需要你（待批准 / 待回答） > 失败 > 运行中 > 已完成最近`；同组按最后活动时间
倒序。实现只有一处：`lib/page.html` 的 `PAR_GROUP` 与 `parItems()`（先按
组号、再按 `lastActivity` 排），`renderParallel()` 按这个数组顺序把行
`insertBefore` 到正确位置。排序是**分组**而不是视觉强调：把红/黄都拿掉，
失败仍然排在运行中与空闲前面。

### 页面（`lib/page.html`）

- 入口：首页「在跑」右上角「全部」+ 抽屉「并行视图」，整屏路由 `#parallel`
  （与 `#devices` 同一种导航深度与返回手势）。
- 每行四个字段：标题（2 行截断）、状态徽标（需要你 / 失败 / 运行中 / 空闲）、
  一句最新动作（工具名 · 第几步）、已运行 / 结束时长；失败行多一句 ≤60 字
  原因 + 44px 的「查看」。字段就这四个，是刻意取舍：再多一行，390 宽首屏
  就放不下 3 条，这个视图又会退化成翻页。
- 子代理：`data.subagents`（宿主已有投影，不新开接口）按 `parent` 建树，
  父会话下折一行「子代理 N」，展开只切 `hidden`，不重建；反复展开不重复渲染。
- 实时：复用现有 5 秒轮询 / SSE。`renderParallel()` 按会话 id 复用 DOM，只在
  文本/状态真的变化时写，行需要换组时搬同一个节点而不是重画；页面隐藏时
  轮询与每秒时长计时一起停。
- 空态：「现在没有在跑的会话」+「开一个新会话」（复用现有 `openWsPicker`）。
- 移动端：390 宽首屏 ≥5 行、无横向溢出、标题 2 行、命中区 ≥44px、明暗两套
  全走既有令牌；`prefers-reduced-motion` 下去掉运行脉冲与箭头过渡。

### 宿主（`lib/index.js`）

只在 `/taskwatch/data` 的每个会话上补一个 `failure` 字段：读最后一条
`turn/end` 的 `reason`，`error` / `max-tokens` 给 `{at, kind, reason}`，其余
（completed / aborted / interrupted / 还在跑）给 `null`。读事件有独立缓存
（按 seq 失效、最多回看 40 条），不扩大采集面；审批、问答、票据、设备账本、
文件白名单、上传与 `DSH_TASKWATCH_ROOTS` 均未改。

### 兼容与测试

- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v28`；`docs/demo.html` 已重建
  （演示数据：1 需要你 / 1 失败 / 2 运行 / 1 空闲）。
- 新增 `scripts/check-parallel.mjs`（真 Chrome + CDP，14 项 / 6 组）：
  1. 注入 5 条会话，DOM 顺序严格为需要你 → 失败 → 运行中 → 空闲；
  2. 失败原因可见且 ≤60 字，「查看」≥44px；
  3. 子代理展开 / 收起，反复展开仍只有 2 条；
  4. 390 宽首屏 ≥3 行、无横向溢出、标题 2 行、命中区 ≥44px；
  5. 空态文案与「开一个新会话」按钮；
  6. 状态更新时其他行仍是原 DOM 节点、childList 变更数为 0。
- 新增 `scripts/shoot-parallel.mjs`（真 Chrome/CDP、DPR2、390），截图落
  `_ui-review/round18/`，并把主图同步到 `docs/screenshots/current/parallel.png`。

## v1.8.9 — 相机直发（P5）

### 为什么改（2026-10-29）

手机上最常要发的是「你过来看一眼」——屏幕上的报错码、白板、包装上的标签。打字描述
比拍一张慢一个数量级，而之前的附件流程要先点附件、再进抽屉、再选「上传图片」，
在单手拿着手机对着屏幕的时候是四步。这一版只在输入框旁加了一个相机键，其余全部
复用现有附件通道：**没有新增接口、没有新增存储、没有改后端目录**。

### 页面（`lib/page.html`）

- 相机键 `#camera`（`aria-label="拍照发送"`）背后是
  `<input id="cameraInput" type="file" accept="image/*" capture="environment">`。
  手机上进系统相机，桌面浏览器忽略 `capture`、退化成选图。**不用 `getUserMedia`**：
  那需要权限弹窗、前后摄像头切换和流的状态机，而这三种失败都不该出现在「发张照片」里。
- 客户端压缩（canvas）：长边 >1600 缩到 1600、JPEG 质量 0.82；压缩后 >2.5 MB 时
  降到 0.7 重试一次，仍超过就显示「图片太大」并不上传。方向用
  `createImageBitmap(file, { imageOrientation:'from-image' })`，EXIF Orientation 参与
  解码，竖拍照片不会横躺；`createImageBitmap` 不可用时退回 `<img>`（浏览器同样按
  `image-orientation:from-image` 解码）。
- 选中即见：chip 立刻出现（原图预览 + 大小 + ×），状态依次是「压缩中…」→「上传中…」
  →「大小 · 已就绪」；压缩期间取消不发任何请求，上传期间取消会 abort 在途请求。
  失败保留缩略图，并按失败阶段给「重试」（压缩失败从原图重压，上传失败重发同一份）。
- 上传与失败语义完全复用 `uploadAttachment()` / `runUpload()`：同一个
  `/taskwatch/chat/upload`、同样的 `sessionId/kind/name/mime` 参数与
  `content-type: application/octet-stream`。发送时可只发图、不带文字。
- 附件与相机两个键均 44×44、明暗两套走既有令牌、无新增动效（`prefers-reduced-motion`
  无需额外覆盖）；390 宽实测输入框仍有 210px，页面不横向溢出。
- 附件抽屉里原来的「上传图片」改名为「选择图片」（`aria-label="选择图片"`），
  说明里补一句「会先压到长边 1600」。
- SW `CACHE` 升到 `taskwatch-v27`；`docs/demo.html` 已重建。

### 兼容与测试

- `lib/index.js`、`lib/client.js`、文件白名单、票据、设备账本、审批 / 问答语义、
  `DSH_TASKWATCH_ROOTS` 均未改；`lib/sw.js` 只改版本号与注释。
- 新增 `scripts/check-camera.mjs`（真 Chrome + CDP，36 项）：
  1. DOM 有 `input[accept="image/*"][capture="environment"]` 与相机键；
  2. 注入 3000×2000 的图 → 从**上传体 JPEG 的 SOF** 断言长边 ≤1600、宽高比 3:2 不变；
  3. 注入 EXIF Orientation=6 的同一张图 → 输出宽 < 高（1067×1600），不横躺；
  4. 选中即见缩略图/大小/取消，压缩期间点 × → 上传请求数为 0；
  5. 宿主 500 → 保留缩略图并出现「重试」，点重试恢复；
  6. 390 宽 → 输入框 >0、无横向溢出、附件/相机两个键 ≥44px；
  7. 相机与「附件 → 选择图片」的上传请求路径、方法、Content-Type、参数集完全一致
     （图片只多一个 `mime`）。
  另外断言页面里只有一个 `fetch('/taskwatch/chat/upload')`、无 `getUserMedia`。
- `npm run check` 全绿；新增 `scripts/shoot-camera.mjs`（`npm run shots:camera`）
  出 3 张真渲染截图（亮色已就绪 / 上传中 / 暗色），高清原图在 `_ui-review/round17/`，
  仓库内放在 `docs/screenshots/current/`。

### 未验证

- 真机：iOS Safari 上 `capture` 的入口形态（是否直接进相机、返回时是否重载页面）、
  HEIC 照片的输入（Chrome 解不了 HEIC，会落到「图片处理失败：这张图读不出来」）。
- 弱网：2.5 MB 级图片从「上传中…」到可发送的实际等待体感，只在本地假宿主上测过。
- 桌面端 `capture` 被忽略后的行为只在 Chrome 上验证过，Safari 桌面未测。

## v1.8.8 — 高危动作二次确认（P4 收尾）

### 为什么改（2026-10-29）

v1.8.0 让手机能一步批准一次工具调用。对普通动作够了；对 `rm -rf`、`npm publish`、
写 `.ssh` 这类，一步放行和点一下「发布」没有区别。P4 收尾只做一件事：把最危险的那
一类单独挑出来，多加一道确认 —— 不新增能力，也不放宽任何权限。

### 判定（`lib/index.js`）

- 新增 `assessRisk({ toolName, reason, detail })` → `'high' | 'normal'`。匹配对象是
  `toolName + reason + displayReason`，**不是完整命令**（插件本来就不存命令全文）。
- 默认 19 条模式。命令类：`rm -rf`、`Remove-Item`、`del /f`、`format`、`mkfs`、
  `shutdown`、`Stop-Process`、`taskkill /F`、`DROP TABLE`、`TRUNCATE`、
  `git push --force`、`npm publish`、`git tag -d`、`git reset --hard`；路径类：
  `.ssh`、`.dsh`、`C:\Windows`、`/etc`、`.git`。路径类只在「作为被操作对象」时命中
  （前后不紧贴字母数字，所以 `.gitignore` 不算 `.git`）；大小写不敏感，反斜杠与 `/` 等价。
- 配置：`highRiskPatterns`（string[]，默认上表；给了就替换默认清单；最多 64 条、
  每条 ≤120 字符，越界裁剪并在启动时 warn）、`riskConfirm`（boolean，默认 true）。
- 命中时 pending 项带 `risk:'high'`，未命中 `'normal'`；`/taskwatch/data` 额外下发
  `riskConfirm`。页面拿不到模式表，也不参与判定。
- 审计决定行追加 `risk:'high'|'normal'`，字段名不变：
  `{at, session, toolName, outcome, by, risk, reason?}`。

### 页面（`lib/page.html`）

- 高危卡片左上角红色「高危」徽标（更短，不挤压标题），说明文案多一句
  「这条会改动文件或发布，确认前请看清」。
- 点「批准一次」不直接发请求，而在**卡片内部**展开确认层：列出工具、原因，写明
  「确认执行？此操作不可撤销」，两个按钮「取消」/「确认执行」（实心危险色）。
  只有「确认执行」才 `POST /taskwatch/approve`；展开期间卡片其余按钮 disabled；
  取消、Esc、点遮罩都只收层、不发请求。拒绝路径不加确认。
- `riskConfirm:false` 时只显示徽标与说明，点击直接提交。
- 44px 命中区、明暗两套（暗色用亮红底 + 深色字）、`prefers-reduced-motion` 下无过渡。
  SW `CACHE` 升到 `taskwatch-v26`。

### 兼容与测试

- `lib/client.js`、文件白名单、票据 v3、设备账本、审批 / 问答失败语义、
  `DSH_TASKWATCH_ROOTS` 均未改。普通动作仍走 v1.8.0 的「确认允许一次？」。
- 新增 `scripts/check-risk.mjs`（86 项）：8 条高危样例 / 6 条普通样例、19 条默认模式
  逐条命中、自定义 `docker rm`、65 条与 121 字符裁剪 + warn、宿主 pending 的 `risk`
  字段、审计 `risk` 字段，以及真 Chrome + CDP 下的确认层：未确认前 CDP 网络日志里
  没有 approve、点「确认执行」才发、取消 / Esc / 遮罩都不发。
- `npm run check` 全绿；`docs/demo.html` 已重建（含一条 high 待办）；四张真实渲染
  截图在 `_ui-review/round16/`（高危卡、确认层、普通卡、暗色确认层），仓库内
  `docs/screenshots/current/` 放了前两张。

### 未验证

- 真机误触概率：确认层与「批准一次」在同一张卡上，手指落点是否会在两步之间误触，
  只在 Chrome 模拟里点过，没有真机数据。
- 误报的实际观感：`format` 这类短词是子串匹配，`npm run format` 也可能被判成高危；
  误报只会多一次确认，但用户的烦感程度没有实测。

## v1.8.7 — 设备列表与撤销（P4）

### 为什么改（2026-10-29）

手机页一直没有「谁在用」的概念。票据是一次性的，中继入口有令牌，**局域网入口没有任何
止损手段**：手机丢了、临时借给别人，除了关掉整个入口没有别的办法。P4 给每个浏览器一个
稳定的设备身份，列出最近用过的设备，并能单独撤销其中一台 —— 不是账号体系，也不改变
「宿主不鉴权」这个前提。

### 设备身份（`lib/index.js`）

- 首次访问签发随机 `twd` cookie（`crypto.randomUUID()`）：**HttpOnly、SameSite=Lax、
  Path=/taskwatch、30 天**。页面 JS 读不到、也删不掉它。
- 老会话补绑：只带 `tw-route` 标记、没有 `twd` 的旧记录，下次成功访问时补发设备身份，
  **不要求重新配对**；票据兑换成功的记录也绑定到当前 deviceId（只记 `{at,via,kind}`）。
- 列表与 API 里的设备 id 是 `sha256('dsh-in-hand:device:' + id)` 前 12 位；原始 UUID 只
  存在于 HttpOnly cookie 里，绝不出现在 JSON、页面或审计中。

### 账本

- `Map<deviceId,{firstSeen,lastSeen,ua,via,sessions,revoked}>`，容量 50，超出时淘汰最久
  未活跃的**未撤销**设备；30 天不活跃在读时清理（注入 `now` 即可测试，不真等）。
- `ua` 是压成「系统 · 版本 · 浏览器」的摘要，**≤80 字**；不存完整 UA。`via` 只有
  `lan` / `remote`。`sessions` 只存配对事件 `{at,via,kind}`，上限 8 条。

### 撤销

- `POST /taskwatch/devices/revoke {deviceId}`：只接受 `application/json`、同源校验与审批
  一致；成功 `200` 返回 `{ok,self,revoked,sessions}`，未知设备 `404`。
- 撤销后该设备的下一次请求一律 `401`
  `{ok:false, code:'device-revoked', revoked:true, error:'此设备已被撤销，请重新配对'}`。
- 撤销**自己**同样先 `200`（`self:true`），随后本端也 401：页面翻到独立说明屏，重配对
  入口是 `/taskwatch?pair=1`（服务端清掉旧 cookie，下次访问换新身份）。
- 审计一行 `{at, kind:'device-revoke', deviceId:<摘要>, via, self}` —— 不记 IP、不记 UA、
  不记 cookie。

### 页面

- 抽屉新增「设备」入口；`#devices` 是整屏二级页，系统返回手势与返回键都回上一页。
- 每行：摘要名、相对最近活跃（刚刚 / N 分钟前 / N 小时前 / N 天前）、入口（局域网 /
  公网）、撤销；当前设备标「这台设备」。80 字摘要仍超过 390 宽，所以名字固定**一行省略**
  （`title` 保留全文），不允许换行把列表撑变形。
- 撤销当前设备走**二次确认**，文案含「撤销后这台手机需要重新配对才能继续使用」；
  空列表 / 读取失败（可重试）/ 已撤销三态都有说明。
- 轮询遇到 401 `device-revoked` 时停掉轮询与 SSE 并翻到说明屏，不再原地重试。
- 44px 命中区，明暗两套，`prefers-reduced-motion` 下无过渡。SW `CACHE` 升到
  `taskwatch-v25`。

### 兼容与测试

- 票流程不变（v3 HMAC、60 秒、一次性）；没有设备 cookie 的老客户端继续可用，只是会被
  当成一台新设备。`lib/client.js`、文件白名单根、审批 / 提问语义、票据 v3 均未改。
- 新增 `scripts/check-devices.mjs`（35 项）：cookie 属性、两台设备的 lastSeen 与当前标记、
  撤销一台 / 撤销自己、容量 51→50、30 天清理、字段集合与 IP / UA 边界，外加撤销审计的
  字段白名单。
- `npm run check` 全绿；`docs/demo.html` 已重建；四张真实渲染截图在
  `_ui-review/round15/`（亮色、二次确认、暗色、已撤销）。

### 未验证

- 真机上的设备名可读性（UA 摘要只在 Chrome 模拟中验证过；iOS Safari 的 UA 会更短）。
- iOS Safari 对 30 天 HttpOnly cookie 的持久性（含「关闭标签页后再打开」与 PWA 独立
  cookie 存储）。

## v1.8.6 — 票据受众绑定与严格一次性

### 为什么改（2026-10-29）

v1.7.2 的 v2 票据解决了「宿主签的票中继不认」，但证明确实留了两个缺口：

1. **跨入口重放**：票据用同一把 HMAC 密钥签发，中继与插件却**各自独立**校验，票里也没有
   「受众」。给局域网入口签的票，在 60 秒有效期内可以被拿去兑换公网中继（反之亦然）；
   两边不共享 nonce 记账，所以谁都不知道对方已经用过。
2. **单进程内的原子性**：校验与「标记已用」只要分成两步，同一进程内就存在极短窗口的重放。

### 票据格式：v3（`lib/ticket.js`）

- `v3.<expMs>.<nonce>.<aud>.<hmac>`，HMAC = HMAC-SHA256(secret, `'v3|' + expMs + '|' + nonce + '|' + aud`)。
- `aud ∈ { remote, lan }` 表示**校验方身份**，不是入口名字：公网中继只收 `remote`，
  插件宿主只收 `lan`。受众不符一律 401，文案不回显原因，原因只进日志。
- 受众按「谁兑现这张票」判定（端口 + 本机地址）：`publicUrl` 指向中继 → `remote`；
  局域网直连回宿主自己 → `lan`；`lanUrl` 指到中继时同样是 `remote`。

### 严格一次性

- 新增 `redeemTicket(secret, ticket, { aud, guard })`：解析 → 受众 → 验签 → 时效 → 记账，
  全在**一个同步函数**里，中间没有 `await`；`claim()` 在同一次调用里「查 Set + 写 Set」。
- 记录带过期时间：`claim` 时按需清理 + 30 秒一次的后台定时器（`unref`，不拖住进程退出）
  + 容量硬上限，Set 不会无限涨。
- 已用过的票再来 → 401，并记一行 `replay attempt`（只写受众与版本，**不含票面**）。

### 兼容：升级顺序任意，任何时刻都不锁门

- v2 票在过渡期内继续接受（没有 aud，无法绑定）。**过渡期截止 `TICKET_V2_SUNSET_AT`
  = 2027-01-01T00:00:00Z**；此后 v2 一律拒绝。插件与中继用的是同一个日期，改日期必须两边一起改。
- 插件默认**仍签 v2**，只有中继亲口声明支持 v3 才签 v3：探测
  `GET <中继>/taskwatch/lan.json` 的 `ticketVersions` 是否含 3（免鉴权、无凭据）；
  探测失败 / 字段缺失 / 超时 1.5 秒 → 回退 v2。正向缓存 10 分钟、负向 60 秒。
- 中继侧同时接受 v3（`aud=remote`）与过渡期内的 v2，并在 `/healthz` 响应头
  `x-taskwatch-ticket-versions: 3,2`、`/taskwatch/lan.json` 与 `/taskwatch/ticket` 的
  `ticketVersions` / `ticketAudience` 字段里声明能力。
- 因此：旧中继 + 新插件 → 插件签 v2，旧中继照旧认（不会把 v3 当未知格式拒掉）；
  新中继 + 旧插件 → 旧插件的 v2 照旧认；两边都新 → 自动升级到 v3。

### 未改

`lib/client.js`、文件白名单、审批/问答失败语义、`DSH_TASKWATCH_ROOTS` 均未改动。

### 自检

- 新增 `scripts/check-ticket.mjs`（七组）：签发/兑换一次、二次 401；受众错配双向 401；
  篡改 exp/nonce/aud/hmac 与过期、超长跨度全部 401；同一 nonce 并发 10 次恰好 1 次成功；
  v2 过渡票期内可用、期后 `v2-sunset`；旧中继（无 `ticketVersions`）→ 签 v2 / 新中继 → 签 v3 /
  探测失败 → v2；注入时间的过期清理与容量上限。
- `scripts/check-ticket-hmac.mjs` 扩展到 v3：真实临时端口中继实例上验证「宿主 v2 → 中继 302」、
  「中继 v3 自兑一次 + 重放 401 + 宿主 401（受众）」、「中继声明 v3 后宿主签 v3 并兑换成功」。
- `npm run check` 退出 0。

### 未验证

- 生产中继进程重启（需管理员）后 v3 真正生效；
- 真机跨入口重放（手机在局域网入口拿到票、60 秒内去公网入口兑换）。

## v1.8.5 — 中继一键部署模板与三步指南（P3）

### 为什么改（2026-10-29）

P3 的目标是「部署降到一条命令」。真正卡人的不是中继本身，而是三份必须手写、且写错就
不安全的配置：systemd 单元、nginx（SSE 关缓冲 + 不把令牌记进日志）、以及「从零到手机能连」
的顺序。这一版把这半段固化成模板 + 可复制命令；**没有改任何运行时代码**。

### 新增（`docs/deploy/`，仓库文档，不进 npm 包）

- `README.md`：前提 + 三步（服务器初始化 / 装中继 / nginx + 证书）+ 手机首次配对 +
  自检 + 三条最常见故障（502、401、SSE 被缓冲）。
- `taskwatch-relay.service`：`Restart=always`、`EnvironmentFile=-/etc/taskwatch-relay/env`、
  `NoNewPrivileges=yes`、`ProtectSystem=strict`、`ReadWritePaths=/var/lib/taskwatch-relay`、
  `User=taskwatch`；每一项都在注释里写了为什么。
- `nginx.conf.example`：80→443、certbot 落点、`/taskwatch` 与 `/taskwatch/file` 代理、
  SSE 关缓冲（`proxy_buffering off` / `proxy_read_timeout 1h` / `proxy_http_version 1.1`）、
  `client_max_body_size 60m`、安全头、`$uri` 日志（不记 `?k=` 里的令牌）。
- `install-relay.sh`：Debian/Ubuntu 幂等安装；`openssl rand -base64 32` 生成令牌，
  env 600 root:root；`systemctl enable --now`；**不碰** `/etc/nginx`。
- `check-relay.sh`：只读五项自检（`/healthz`、`/taskwatch`、`/taskwatch/data`、
  `manifest.webmanifest`、图标）；失败只给状态与建议，**绝不打印令牌**。

### 文档

- 主 README「在外网 / 手机上访问」顶部加了一行指向 `docs/deploy/README.md`：
  「想省掉手写 nginx，用这条三步部署」。

### 自检

- `bash -n install-relay.sh`、`bash -n check-relay.sh` 均通过（远端 bash）。
- `systemd-analyze verify` 通过；仅有的告警来自服务器上无关的 `cloudmonitor.service`。
- 独立最小 nginx 配置 `nginx -t` 通过（nginx 1.30.2；`listen ... http2` 有弃用告警，
  不影响加载，模板注释里写了替代写法）。
- **未验证**：真的按文档装一台新服务器、certbot 首次签发、手机首次配对（见文档末尾）。

## v1.8.4 — 断线自动重连与陈旧提示（P2）

### 为什么改（2026-10-29）

手机的真实网络是抖动的：Wi-Fi 切 4G、锁屏十分钟回来、中继重启导致换端口或一段 502。
旧页面把 `EventSource` 交给浏览器自动重连，间隔不可见也没法暂停；快照失败还按固定
5 秒轮询，断得久了首页看起来就像「没有任务」。这一版把连接生命周期收回来：断线时
保留最后一帧，恢复后自动续上。

### 页面（`lib/page.html`）

- **自管 EventSource 生命周期**（会话流 + 审批 / 提问流）：出错先 `close()`，再按
  1s → 2s → 5s → 10s → 30s（每档 ±20% 抖动、30s 封顶）退避；`document.hidden`
  时暂停排期，`visible` 时立刻恢复。
- **`/taskwatch/data` 单飞 + 同一退避**：并发调用复用同一个 promise；失败后
  `nextAt` 未到之前，5 秒 tick 也直接跳过，不会叠加成请求风暴。
- **在线状态**：`online` 立刻取快照并重开事件流；`offline` 只更新状态 UI，
  不清 `HOME_GOOD`，也不清对话 DOM。
- **可见性恢复**：`visibilitychange → visible` 立刻 `fetch('/taskwatch/data')` 一次；
  `pageshow`（`persisted`）兜 iOS bfcache 回来不触发 visibility 的情况。
- **陈旧检测**：`lastOkAt` 超过 3 × 轮询周期（15 秒）时，页脚显示
  「连接已断开 · 正在重试（N 秒前成功）」+「立即重试」；恢复后自动消失。
- **连接三档**：复用现有 `.netq` 三点组件 —— 稳定（绿）/ 重连中（黄点 + 文案）/
  离线（红点 + 文案），重连中与离线不再只靠颜色。

### 自检

- 新增 `scripts/check-reconnect.mjs`（真 Chrome + CDP）：离线提示且旧内容仍在、
  `online` 后 5 秒内提示消失与 `lastOkAt` 更新、reload 后重连计数归零且退避严格
  递增、CDP 网络日志最大并发 = 1、`document.hidden` 期间不重连与不发请求、
  `visible` 后立刻补一次；16 项全部通过。
- `npm run check` 退出 0；`lib/sw.js` 的 `CACHE` 升到 `taskwatch-v24`，
  已安装的 PWA 下次打开才能拿到新外壳。
- `docs/demo.html` 用 `npm run demo` 重新生成（契约测试逐字节比对）。

### 未验证

- 真机 Wi-Fi ↔ 4G 切换、iOS 锁屏后的定时器节流（Safari 会冻结后台定时器）；
  页面用 `visibilitychange` / `pageshow` 兜底，但还没有真机实测。

## v1.8.3 — 手机端可回答选项式提问与计划审批（P0 补齐）

### 为什么改（2026-10-29）

P0 的第一类「放不放行」在 v1.8.0 做完了，第二类「选哪一个」还空着：`user-questions/request`
到手机页只剩一张「待回答」卡和一句「去回答」，点过去仍然要在桌面上选。于是补上——
不新写一套机制，直接复用审批那套 broker / 超时 / 审计 / 在线判定。

### 宿主（`lib/index.js`）

- **认领 `user-questions/request`**：`AskUserQuestionRequestEvent` 是 waterfall，手机页在线时
  插件返回 `{answers}` 认领它，否则 `next()`。失败语义与审批逐条一致：无手机在线立刻
  `next()`；超时（同一个 `approvalTimeoutMs`）`next()` 并审计 `by:'timeout'`；`signal`
  abort 立刻交还；任何内部异常 `try/catch` 后 `next()`。
- **`pending[]` 新增 `kind:'question'`**：`title`（`header` 或问题前 40 字）、`detail`、
  `options[]`（label + description）、`multiSelect`、`intent`、`expiresAt`、`canDecide`，
  以及给多题渲染用的完整 `questions[]`（每次拷贝标量、题数 ≤12、选项数 ≤24）。
- **`POST /taskwatch/answer`**：`{id, answers:[{id, selected, custom?}]}`。必须覆盖请求里
  所有题目；`selected` 只能取该题 `options[].label`；`multiSelect:false` 时 ≤1 项；
  `custom` ≤2000 字。不合规回 `400` 且带 `field`（`answers[1].selected` 这种），
  **校验失败不消费这次认领**。未知 id `404`；重复提交 `409`；过期 / 已交还 `410`。
- **审计**：提问单独一条 `{at, session, kind:'question', title, outcome, by,
  selectedCount, custom}`；不记选了哪一项、不记自定义回答原文。

### 页面（`lib/page.html`）

- 首页待办区、任务详情抽屉、会话页输入框上方的问答条都渲染同一份 `questionCardHtml`。
- 单选是整行按钮（label 一行、description 第二行、≥44px），点选后仍需按「提交回答」；
  多选可多选；多题纵排，没答完时提交禁用并标「待回答」；`intent.kind === 'plan-review'`
  带「计划审批」徽标，`intent.approve` 对应选项用主色强调。
- 自定义回答默认收起；倒计时 `mm:ss` 与审批一致，到 0 显示「已退回桌面」；提交成功收起
  为「已提交」；宿主回 `409` / `410` 显示「已由桌面处理」；网络失败保留已选项与草稿、可重试。
- `SW` 缓存升到 `taskwatch-v23`，已安装的 PWA 下次打开就能拿到新外壳。

### 自检

- 新增 `scripts/check-answer.mjs`：校验规则（缺失 / 非法选项 / 单选多值 / custom 超长 /
  重复 label / 未知题）、闸门控制流（离线 / 50ms 超时 / abort / 内部异常）、真实 HTTP
  （200 与宿主收到的 `{answers}`、400 + `field`、409 / 404 / 410、审计形状）、以及真 Chrome
  + CDP 页面断言（选项高度、计划审批徽标、未答完禁用提交、单选替换、多选、提交载荷）。
- `scripts/check-bundle.mjs` 把 `/taskwatch/answer` 显式归进非对话写路由；`npm run check`
  串上 check-answer。

## v1.8.2 — 首页改成待办优先（P1）

### 为什么改（2026-10-29）

打开手机页第一眼是一段对话。可人离屏的时候要看的是**现在有什么事在等我**：某条会话
跑完了没有、有没有东西卡在桌面上等我点一下。对话正文放在第二层就够了，第一层应该是
「在等你 / 在跑 / 继续上次」。

### 首页（新增）

- **标题位即概览**：`在等你 N 件`（N>0 用强调色），没有待办时是「暂时没有需要你的」。
  复用 header 的标题位，不另起横幅——390×844 的首屏每一行都付了租金。
- **待办区**：`待批准` / `待回答` 徽标 + 工具名 / 问题摘要 + 一句原因 + `expiresAt`
  倒计时；可决定的审批给「批准一次 / 拒绝」，问答项给「去回答」（跳到会话）。多件时
  只展开第一件，其余折成「还有 N 件」。
- **在跑区**：最多三条，标题 + 最新动作（工具名 · 第几步 · 后台任务数）+ 已运行时长，
  点进会话。
- **其他计数**：后台任务 / 子代理 / 今日轮次与步数，压成一行。
- **入口**：「继续上次会话」（`localStorage['taskwatch.session']` → 当前 → 第一个根会话）、
  「全部会话」（现有抽屉）。
- **断网不清空**：页面侧留一份"上次读到的好快照"，`offline:true` / `errors[]` 的兜底
  快照不会覆盖它；首页照旧显示旧状态，页脚补一条「连不上电脑 · 下面是你上次看到的状态」。
  审批语义、文件白名单、`DSH_TASKWATCH_ROOTS` 一律未动。

### 路由

- 无 hash = 首页；`#session/<id>` = 某个会话；刷新按 hash 恢复；深链接直接进会话。
- 首页 → 会话用 `pushState`（返回手势 / 浏览器返回直接回首页），会话之间换用
  `replaceState`（不堆历史条目）。
- 会话页顶部有明确的「返回首页」：header 最左边那颗按钮在首页是「全部会话」，在会话页
  变成向左箭头 + `aria-label="返回首页"`。不是把返回只留给系统手势。
- `#subagents` / `#subagents/<id>` 保持原样，列表页仍盖在主对话上。

### 数据（`/taskwatch/data`）

- 会话新增 `lastTool` / `lastToolAt` / `turnStartedAt` / `stepsInTurn`，顶层新增
  `today: {since, turns, steps, sessions, partial}`。
- 只对「在跑」或「今天动过」的会话读事件；按 `seq` 缓存，seq 不变直接复用；单次最多回看
  400 条事件，读不全就置 `partial`——首页宁可不显示今日数字，也不编一个偏小的数。

### 自检

- 新增 `scripts/check-home.mjs`（真 Chrome + CDP、DPR2、390/360 宽，**12 条断言**）：
  无 hash 落在首页且标题是「在等你 N 件」、有「继续上次会话」；canDecide 待办卡首屏可见
  （`getBoundingClientRect().top < 844`）且按钮 ≥44px；`#session/<id>` 进会话视图、顶部是
  返回首页（图标走属性判断，SVG 上 `.hidden` 不管用）、点它回首页、点会话行压历史后
  `history.back()` 回首页；N=0 显示「暂时没有需要你的」且入口仍在；390/360 无横向溢出；
  审批仍 POST `/taskwatch/approve`（`decision=allow`、同一 id）、二次确认照旧、处理过不留按钮。
- `scripts/check-mobile.mjs` 改为显式 `showSession()` 再测会话页排版（演示页现在也默认首页）。
- 演示页时间戳按打开时刻整体平移，否则放几分钟再打开，待批准卡会按 `expiresAt` 过期成
  「已退回桌面」，截图与自检都会看到别人的残局。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v22`；`docs/demo.html` 重新生成；新拍
  `home-pending` / `home-pending-dark` / `home-idle` / `home-360` / `session-back`。

### 未验证

- 真机手感（iOS Safari 的边缘返回手势、Android 的返回键）没有在真实设备上跑过，只用
  headless Chrome 的 `history.back()` 与 CDP 验证了路由本身。
- 多件待办（>2）的折叠展开只在演示数据上点过；真实并发里两件同时可决定的情形没有遇到。

## v1.8.1 — 会话引用白名单（远端可看本地产出的 PDF/图片）

### 经用户授权的安全边界放宽（2026-10-29）

- **授权来源**：用户在 **2026-10-29** 明确批准方案 A —— 远端只放行「**本会话里被引用过的
  绝对路径**」。这是对 `/taskwatch/file` 只服务 `~/.dsh/attachments` / `~/.dsh/outbox`
  的一次极窄放宽；`DSH_TASKWATCH_ROOTS` 本身没有改。
- **入口**：`/taskwatch/file` 新增 `sessionId` 参数。带它时走会话引用白名单；**旧调用不带
  `sessionId` 时行为完全不变**，仍只认原来的两个根目录。
- **白名单构建**：复用 `/taskwatch/session` 那份会话读取实现（`readSessionMessages`），
  从消息正文里抓绝对路径（盘符 `[A-Za-z]:[\\/]` 或 `/...`，到空白 / 引号 / 括号 / 反引号
  为止，支持 JSON 转义的 `\\`）。按 `sessionId` 缓存，**消息条数或最后一条消息时间变化就
  整体重建**。不做事件监听：插件本来就在取文件时读得到会话消息，监听只会多一条会漂移的
  状态源。
- **六道校验**：① `resolve` 规范化后必须在白名单里（Windows 大小写不敏感），含 `..` 直接
  拒；② 路径不得含 NUL、不得为相对路径；③ `realpathSync` 后必须是普通文件（拒目录 /
  设备 / 断链）；④ realpath 与请求路径不同（符号链接）时，**真实路径也必须被引用过**；
  ⑤ 单个文件 ≤ **50 MB**（超出 `413`）；⑥ 类型仍走原 MIME / 魔数白名单，`.svg` / `.html`
  / `.js` 不放宽。
- **默认仍拒绝**：未命中白名单一律 `403 outside-roots`；跨会话取同一路径同样 403。
- **审计**：每次放行写一行 `{at, session, path(≤200 字), size, via:'session-ref'}` 到
  `~/.dsh/taskwatch-audit.log`（`DSH_HOME` 优先）；拒绝不写。
- **页面**：文件链接带上 `sessionId`；403 / 413 的提示可区分（「该文件未被本会话引用」/
  「文件超过 50 MB」），文件卡片仍可点原路径，图片失败仍是 36px 提示条、页面不留破图。

### 自检

- `scripts/check-files.mjs` 扩到 **75 项**，新增：命中白名单 200、未命中 403、跨会话 403、
  `..` 穿越 403、符号链接（Windows 无文件链接权限时退到目录 junction）逃逸 403、目录 403、
  超过 50 MB 413（`truncate` 稀疏文件，不真写 50 MB）、缺 `sessionId` 的旧调用行为不变、
  缓存随消息条数变化重建、审计字段与「拒绝不写」。
- 页面契约断言：文件 URL 含 `sessionId`、两种错误文案存在、缓存键带会话。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v21`；`docs/demo.html` 重新生成。

### 未验证

真机、真实 PDF 渲染（页面只给入口卡片）、超大文件在真机上的表现。

## v1.8.0 — 手机端可批准一次（P0）

### 手机端一次性审批（`lib/index.js` / `lib/page.html`）

- **`approval/request` 从只观测升级为可认领**：这是 waterfall 事件，不调 `next()` 就等于
  认领。插件在有手机在线时挂起请求，等手机返回 `allowed-once` / `rejected`；其余情况
  一律交还 `next()`。
- **四条失败语义**：没有手机在线 → 立刻 `next()`；超时 → `next()`；`req.signal` abort
  （桌面已处理）→ 立刻交还；任何内部异常 → `try/catch` 后 `next()`。审批链不允许被
  插件自己打断。
- **只暴露两个结论**：`allowed-once` 与 `rejected`。没有 always-allow。
- **手机决定只成功一次**：重复提交 `409`；过期或已交还 `410`；未知 id `404`；参数错 `400`。
- **在线判据只复用现成通道**：手机页的 `GET /taskwatch/data?view=phone`（桌面 GUI 不带
  `view`，故意不算）与可见时的 `/taskwatch/approvals/stream` SSE。页面隐藏 / 锁屏会关
  SSE 并停止轮询，于是审批立刻退回桌面，而不是空等满 120 秒。
- **页面**：待批准卡片在 `canDecide` 时出现「批准一次」（主）与「拒绝」（危险色描边），
  按钮 ≥44px；批准弹「确认允许一次？」二次确认，拒绝不弹；`expiresAt` 倒计时
  `mm:ss`，到 0 收起并显示「已退回桌面」；成功「已提交」、`409/410`「已由桌面处理」、
  网络失败保留按钮可重试。
- **配置**：`approveFromPhone` 默认 `true`（false 时完全退回只观测）；
  `approvalTimeoutMs` 默认 `120000`，范围 `10000–600000`，越界取边界值并 warn。
- **审计**：每次决定（含超时 / abort / 内部异常）写一行
  `~/.dsh/taskwatch-audit.log`（`DSH_HOME` 优先），JSON Lines，权限只给当前用户；
  只记 `toolName` 与 `reason` 前 120 字，不记命令全文。

### 自检

- 新增 `scripts/check-approval.mjs`：50ms 超时可注入、离线不等待、abort 交还、内部异常
  交还、400/404/409/410、审计 `by:timeout` / `phone` / `desktop` / `error`。
- `scripts/check-mobile.mjs`：真 Chrome + CDP 在 390 / 360 宽断言 `canDecide` 时两个按钮、
  高度 ≥44px、`mm:ss` 倒计时、二次确认文案、无 `canDecide` 时不渲染按钮。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v20`；`docs/demo.html` 重新生成。

### 真机未验

按钮、确认层、倒计时截图都是真 Chrome + CDP（DPR2、390 宽）与注入状态，**没有在真实
手机上点过一次**；SSE 断线但未收到 close 的边界仍可能等到超时（结果安全，只是慢）。

## [Unreleased]

### 文档与工程

- 新增 [SECURITY.md](SECURITY.md)：信任边界（插件自己的 26 条路由不做鉴权）、票据与跨站门禁
  到底挡了什么、交付文件的四条白名单边界、上传与对话驱动的真实副作用、12 条已知限制。
- 新增 `.github/workflows/ci.yml`：ubuntu + windows × node 22/24 跑 `npm run check`，
  和 `publish.yml` 用的同一套检查；`publish.yml` 的语义不变（仍然只在 `v*` tag 上发布）。
- README 顶部补 CI / npm / license 三个 badge 与一句 star 引导。
- 不改运行逻辑、不升版本。

## v1.7.9 — 补 web app manifest（Android 可独立窗口）＋ 文档截图按当前界面重拍

### Web app manifest（`lib/manifest.webmanifest`）

- **修 404**：页面从 v1.7 起就写着 `<link rel="manifest" href="/taskwatch/manifest.webmanifest">`，
  但仓库里没有这个文件、中继也没有这条静态路由，本机与公网都拿不到。现在 manifest 是
  `lib/manifest.webmanifest` 独立文件，宿主按请求读盘、以 `application/manifest+json; charset=utf-8`
  提供（`cache-control: no-cache`），中继也直接读同一份文件，不再各存一份副本。
- **Android 现在能「安装应用」**：`display: standalone` + `orientation: portrait` +
  `start_url` / `scope` 都是 `/taskwatch`，从 Chrome 菜单装到桌面后是独立窗口，不再只是
  带地址栏的快捷方式。`theme_color` / `background_color` 取页面 `theme-color` 的亮色真值
  `#f5f6f7`（暗色真值 `#151517` 仍由页面的 media 查询负责；manifest 只能写一个值）。
- **图标复用仓库里已有的两枚**：`/taskwatch/icon-192.png`（192×192）与
  `/taskwatch/icon-512.png`（512×512），`type: image/png`、`purpose: any`，没有新做图标。
  宿主这两条路由的缓存改成 `public, max-age=31536000, immutable`。
- **中继**：`taskwatch-relay/server.mjs` 的静态白名单补上 manifest 与
  `/taskwatch/icons/` 下的图标路径；中继是常驻进程，**重启后公网才生效**（本轮没有重启 3099）。

### 文档截图

- README 里的手机界面截图**整体换成 1.7.8 当前界面**：真 Chrome + CDP、DPR2、390 宽
  （另加一张 360 宽证明不横向溢出），落进 `docs/screenshots/current/`，共 7 张。
  体现工具卡折叠、状态条、长代码块横滑、子代理二级页、会话抽屉 + 字号三档、空状态。
- 旧图（`docs/screenshot-1.png`、`docs/screenshot-2.png` 以及 `v1.7.6-*` / `v1.7.7-*` /
  `v1.7.8-*` / `phone-*`）**保留在仓库里作历史留存，但 README 不再引用**；
  `docs/screenshots/README.md` 记录了每张图的界面状态、对应版本与是否演示数据。

### 自检

- `scripts/check-bundle.mjs` 新增断言：manifest 存在且 JSON 合法、字段与图标符合契约、
  页面引用的路径就是宿主注册并读盘的那一条、README 里每个 `docs/*.png` 都存在且不再引用
  `screenshot-1` / `screenshot-2`。
- `package.json` → `1.7.9`；`lib/sw.js` 的 `CACHE` 升到 `taskwatch-v19`（manifest 本身不进
  Service Worker 缓存，外壳版本升号是为了让已安装的客户端拿到这一版页面）。

## v1.7.8 — 长会话反复闪屏与附件信封

### 手机页（`lib/page.html`）

- **闪屏（真机复现并修复）**：`.md-imgwrap.loading::after` 的骨架流光用 `inset:0` 绝对定位，
  但 `.md-imgwrap` 没有定位，于是包含块一路退到**视口** —— 只要有一张懒加载图片还没进入
  视口（长会话里几十张都这样），它就永远带着 `.loading`，整屏出现一条 `1.35s` 无限循环的
  亮带，`translateX(55%)` 还会把自己的宽度算进文档宽度（390 的页面被撑到 **601**，可横向滚）。
  修复三处：`.md-imgwrap{position:relative}` 把流光关进图片盒（`border-radius:inherit`）、
  流光 `pointer-events:none` 绝不吃点击、`.loading` 只给**贴着视口**的图片挂（离屏图不再
  挂任何动画）。实测同一条会话：`scrollWidth` 601 → 390，静止 1.4s 内像素变化 2.55% → 0.1%。
- **附件信封不再显示成 XML**：DSH 给模型看的 `<path>…</path><type>image</type><content>…</content>`
  以前在手机上原样出现（某会话的第一条消息整条都是这种标签）。现在解析成真正的图片 / 文件卡，
  同样走 `imgNode` 的失败兜底；文本里不再留标签，也不会再多出重复的路径图片。
- **自检**：`scripts/check-mobile.mjs` 新增 6 条断言 —— 强制 `.loading` 后文档宽度不变、
  流光不吃点击（`pointer-events:none` 且不命中）、`.md-imgwrap` 是定位祖先；信封消息里
  不出现 `<path>`/`<type>`/`<content>` 文本，且渲染出图片位（失败时有提示条）。

### 其它

- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v18`；`docs/demo.html` 重新生成。

## v1.7.7 — 修复破图占位与图标字形乱码

### 手机页（`lib/page.html`）

- **图片加载失败不再留空框**：正文 / 附件里的 `img` 统一 `max-width:100%`、`height:auto`、
  `min-height:0`，未加载完不占位撑高；失败时（`error`、命中失败缓存、以及页面级捕获兜底）
  换成一条 **36px（≤44px）单行提示条**「图片未能加载 · 打开原图」，能打开原地址的给
  `<a target=_blank>`，`data:` / `blob:` 这类改为点一下就地重试。`error` 监听**先挂再赋
  `src`**，避免同一条坏 URL 第二次出现时收不到事件。
- **图标改内联 SVG**：会话抽屉里的「子代理 N」入口新增内联双人图标（`currentColor`、
  16px、`aria-hidden`），`＋ 开一个新会话` 与 `新建时选择 ›` / `工具轨迹 ›` 这类行尾箭头
  全部换成 12–16px 的 SVG path，彻底不依赖设备字体里有没有那个字形（真机上曾渲染成
  「廿」）。上传预览缩略图失败时换成 `IMG` 徽标，不在 32px 框里显示破图标。
- **自检**：`scripts/check-mobile.mjs` 新增两条硬断言 —— 注入两条必然失败的图片 URL 后，
  DOM 里**不存在破图 `img`**、出现 2 条高度 ≤44px 的提示条且不撑宽页面；「子代理」入口的
  首个子节点必须是 `<svg>`，入口里不许出现 `＋ › ‹ ✓ ✕` 这类字符图标。

### 其它

- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v17`；`docs/demo.html` 重新生成。
- 破图的真实来源（实测）：图片走 `/taskwatch/file`，中继白名单**有**这条路由（公网侧
  未鉴权是 401，不是 404）；404/403 出在宿主插件那侧 —— 该路由只服务
  `~/.dsh/attachments` 与 `~/.dsh/outbox` 两个根，`D:\Projects\...` 这类路径直接
  `{"error":"outside-roots"}` 403。所以本轮只做页面侧兜底，中继不需要改。

## v1.7.6 — 手机端对话排版：不横向溢出、左对齐、子代理二级页

### 手机页（`lib/page.html`）

- **不再撑宽或偷偷裁掉内容**：`main` / `.row` / 代码块 / 工具卡补 `min-width:0` 与真实
  `max-width`；助手代码块横向可滑（`overflow-x:auto`，细滚动条），长 URL / 路径 / 哈希在
  分隔符后插 `<wbr>`，表格按 GFM 渲染进 `.tablewrap` 自己横滑 —— 页面级 `scrollWidth`
  不再变化。
- **统一左基线**：助手正文、流式回复、工具调用 / 分组全部 100% 宽、`text-align:left`；
  用户消息仍靠右，保留「我 / 助手」的区分。
- **只显示当前会话**：切会话同步清空 `S.items` 与 DOM，`S.epoch` + `data-session` 戳记，
  SSE 用 `SEQ` 与 `sessionId` 双保险丢弃旧帧；用量 / 队列回包也校验 sid。
- **子代理二级页**：工具条「子代理 N」→ `#subagents` 列表 → `#subagents/<id>` 查看，
  返回回主对话；子代理会话从 `/taskwatch/data.sessions` 取（宿主 `/chat/sessions` 会过滤），
  用只读快照 `/taskwatch/session` 渲染，输入框标「只读」并禁用发送。
- **自检**：新增 `window.twSelfCheck()`，断言 390 / 360 下 `scrollWidth <= innerWidth`、
  内容块不越界、助手三处左缘一致、`data-session` 与当前会话一致、切会话无残留。

### 其它

- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v16`；`docs/demo.html` 重新生成。
- 已知边界：子代理只读快照受宿主上限约束（最多 60 条、每条 4000 字）；已结束且不在
  live 列表里的子代理会话读不到历史，列表里显示为不可点。

## 未发布 — DSH Web 端口固定为 3080

### 部署（本机配置 + 文档，无代码改动）

- **查清了端口的真实来源**：桌面版把 `--port 0` 写死在 `app.asar` 的
  `@deepseek-ai/dsh-desktop-host/lib/index.js`（OS 每次随机挑端口），而 `app.asar` 里
  **没有** `DSH_PORT` / `DSH_WEB_PORT` 之类的环境变量入口（全文搜索 0 命中），配置文件
  也没有端口字段。真正的可改点是 `@deepseek-ai/dsh-web-app/cordis.patch.yml` 的
  `webserver` 行（`port: !!js ctx.webStartup.port ?? 3080`），用户补丁层可以整段覆盖它。
- 本机已在 `~/.dsh/profiles/desktop/cordis.patch.yml` 覆盖该行、把 `port` 固定为
  **3080**，并把 `tls` / `compression` / `compressionLevel` / `compressionThresholdBytes`
  原样写回（补丁层是整段替换 config，不写回等于删掉）。保存后该 profile 是 live 生效的，
  DSH 当场在 3080 重新监听：实测 `curl http://127.0.0.1:3080/` → 401、
  `/taskwatch/data` → 200。
- **顺带找到手机页 502 的真实原因**：中继的实际上游不是用户级 `RELAY_UPSTREAM` ——
  `~/.dsh/autostart/services-watchdog.ps1` 拉起中继时把它写死成
  `http://127.0.0.1:19387`（3080 退役时的临时值），而桌面版的端口早已是随机的。
  已改为 `http://127.0.0.1:3080`，并删除用户级 `RELAY_UPSTREAM`（让默认值唯一）；
  看门狗的 `dsh-desktop-host` 探测端口同步改为 3080。
- README 新增「DSH Web 端口固定为 3080」一节，写清「改端口要三处联动」：
  `webserver` 行的 `port`、看门狗里的 `RELAY_UPSTREAM`、以及该文档。

### 升级注意

- 中继的 `UPSTREAM` 是启动时读取的模块常量，改环境变量不会热生效：**改完必须重启一次中继**
  （它由看门狗托管，杀掉后 15 秒内自动拉起）。
- 3080 被别的程序占用时桌面版会 bind 失败、Web 界面起不来；`curl http://127.0.0.1:3080/`
  先确认是谁在应答。

## v1.7.5 — 去掉入口自动跳转，修复反复刷新

**根因（代码坐标是改前的 `lib/page.html`）**：双入口脚本把「该走哪条路」的判断写进
`apply()`（L4718–4721），而 `apply()` 不只在点胶囊时调用 —— 初始加载读完
`/taskwatch/entries` 会调一次（L4812），每 12 秒的 `/taskwatch/upstream-health` 体检
回来还会调一次（L4766 / L4770）。判断结果不是 `stay` 就 `POST /taskwatch/ticket`
（L4726）然后 `location.href = j.url`（L4739）。两条路对「这条路通不通」的判断一旦
互相矛盾（远端体检 `{ok:false}` → 判「去局域网」；局域网这条请求报错 → 判「回远端」），
页面就会 A→B→A 无限往返 —— 现象正是地址栏来回变、整页反复刷新。旧的三态偏好
（`tw-route-pref`）也会在加载时按「固定入口」直接换路，属于同一条路径。

### 手机页

- **加载时绝不导航**：`apply()` 现在只渲染胶囊；入口清单的 `.then` 里不再有体检、
  定时器或签票。初始加载路径上没有一条分支会改地址。
- **切换只由用户点选触发**：胶囊点开是小菜单，列出「远端 / 局域网」两条入口
  （当前项标「当前」，另一项标「切换」）。点另一项 = 签一张票 + 跳一次。
  自动模式已删除（不再用「刚才通不通」猜）：页面不再请求 `upstream-health`，
  也没有 12 秒轮询与「固定入口」三态循环。
- **8 秒护栏**：跳转前把 `{at, to}` 写进 `sessionStorage['tw-route-jump']`；
  8 秒内再点只给静态提示「刚刚切换过，N 秒后才能再切」，**不签票、不跳**。
- **`?t=` 落地清理与锁定**：URL 带 `?t=` 时立刻 `history.replaceState` 清掉参数，
  并把入口锁成当前项（`sessionStorage['tw-route-lock']`）；地址匹配优先、锁兜底，
  锁定项不再参与任何判断。
- `lib/sw.js` 的 `CACHE` 升到 `taskwatch-v15`；`docs/demo.html` 重新生成。

### 自检

- 新增 `scripts/check-no-autonav.mjs`：静态断言换路脚本只有一处改地址（且在
  `navigateOnce` 里）、无 `reload/assign/replace`、无定时器、初始加载分支不导航不签票；
  再用 Chrome headless + CDP 真加载 `page.html`，mock 出「旧代码会立刻往返」的信号，
  断言 20 秒（虚拟时间）内主框架只导航 1 次、没签过票；另测 `?t=` 清理与锁定、
  8 秒护栏、手动切换只跳一次且不会跳回来。已接入 `npm run check`。
- 真实渲染截图（CDP、390 宽）在 `D:\Projects\_ui-review\round6\`。

### 升级注意

- `page.html` 由插件宿主 / 中继从磁盘读取，升级后**新开页面**才会拿到新外壳；
  已装成 App 的手机需要**关掉页面再打开**一次，新 service worker 才会接管。

## v1.7.4 — 刷新 service worker 缓存（修复页面改动不生效）

- CACHE 由 taskwatch-v13 升到 taskwatch-v14：此前所有页面改动都被旧 SW 缓存挡住，
  手机上看到的仍是旧 HTML/JS，点切换仍按旧逻辑报错。
- 升级后首次打开会自动换新缓存；若仍显示旧版，关闭页面再打开一次。

## v1.7.3 — 票据入口参数与 lanUrl 修正

**结论先说**：页面与服务端的票据字段**本来是一致的**（都是 `to`），本次没有改接口；
真正被修掉的是 `lanUrl` 的**静默失效**，以及"配错时没有任何提示"这件事。

### 修复

- `normalizeLanUrl` 之前直接复用 `normalizePublicUrl`（只收纯 origin），于是最自然会写的
  `http://10.0.51.18:3099/taskwatch` 被悄悄丢弃，再回落到自动探测内网 IP ——
  现象就是「配了 lanUrl 但条目还是宿主的 58996」。现在允许并只允许入口自己的
  `/taskwatch` 后缀（entries / ticket 还会再拼一次，否则会变成 `/taskwatch/taskwatch`）；
  其它路径仍然无效。
- `publicUrl` / `lanUrl` 配了却归一化成空时，启动日志打一条告警（只写键名与预期形态，
  不回显值）。以前的静默回落是这类问题最难查的地方。
- 新增 `scripts/check-contract.mjs`：静态钉住页面 `fetch('/taskwatch/ticket')` 发的是
  `{to: ...}`、服务端读的是 `body.to`；并用真实 HTTP 覆盖 `lanUrl` 带/不带 `/taskwatch`
  两种写法的入口清单与票据 URL。已接入 `npm run check`。

### 排查记录（给下一次省时间）

- `POST /taskwatch/ticket {"to":"remote"}` 在 1.7.2 宿主上实测返回 200 + `url`，
  之前记录的「空响应体」是命令行引号问题，不是契约不一致。
- 公网 `…/taskwatch?t=v2.…` 返回 401 的根因**不在插件**：3099 上的中继进程是 10/19
  启动的旧版，只认自己 Map 里的随机票（它自己签出的 `t` 是 24 字符随机串，不是 `v2.`）。
  中继不会热更新，重启后才加载 v2 校验。

## v1.7.2 — 票据 HMAC 互认

**根因**：宿主签的换路票打到公网（域名后面是中继）→ 中继只认自己进程内 Map 里的
随机串 → 401。两个进程不可能共享内存，所以票必须**自己能证明自己**。

### 票据格式（两边一致，`lib/ticket.js` / 中继 `server.mjs`）

```text
t = 'v2.' + <expMs 十进制> + '.' + <nonce base64url> + '.' + <hmac base64url>
HMAC = HMAC-SHA256(secret, 'v2|' + expMs + '|' + nonce)
nonce = crypto.randomBytes(16)
```

校验：格式 `^v2\.\d{13}\.[A-Za-z0-9_-]{16,}\.[A-Za-z0-9_-]{20,}$` → `timingSafeEqual`
比 HMAC → `expMs > now` → `expMs - now <= 180000`（60 秒 TTL + 时钟偏差）。
签名不对 / 过期 / 格式不符一律当作「不是本票」；只有非 `v2.` 形状才回落到原来的
进程内 Map，所以老页面、老票仍然能用。

### 跨进程互认的边界

- 短时效（60 秒）+ HMAC 签名 + **各自进程内**的已用 nonce Set（带 TTL 清理）。
- **不是严格一次性**：跨进程没有共享的「已用」状态，一张从未被这两个进程见过的票
  在窗口内理论上可重放一次。要严格一次性得引入共享存储（Redis / SQLite），
  当前换路场景不划算。README「安全边界」已如实写明。

### 密钥文件与权限

- 解析顺序（宿主与中继完全一致）：`TASKWATCH_TICKET_SECRET`（≥32 字符）→
  `<用户主目录>/.dsh/taskwatch-ticket.key`（UTF-8、`trim`、≥32 字符）→ 都没有时
  由**先用到的一方**生成 `crypto.randomBytes(32).toString('base64url')` 并写入该文件。
- Windows 下生成后用 `icacls <file> /inheritance:r /grant:r <当前用户>:F` 只留当前用户；
  Linux/macOS 用 `chmod 600`。
- 该文件**绝不能被任何 git 仓库跟踪**：插件 `.gitignore` 增加 `taskwatch-ticket.key`
  与 `*.key`（只写模式，不含真实路径）；README 说明文件位置与权限。
- 密钥按需初始化：只读监控不换路时不需要它，也不在启动时写用户主目录。

### `lanUrl`（可选）

- 新配置项 `lanUrl`（也支持 `DSH_TASKWATCH_LAN_URL`）：配了就把 `entries` 的局域网
  条目换成它，不再自动探测内网 IP；`ticket {to:'lan'}` 也返回 `lanUrl/taskwatch?t=…`。
- 典型用法是指向中继的局域网入口，这样宿主签的 v2 票由中继验签兑换。
- **插件自己的路由没有令牌门**（授权在中继那层），README 明确建议把 `lanUrl` 指到有
  鉴权的中继，而不是指回插件宿主自身。

### 测试与发布

- 新增 `scripts/check-ticket-hmac.mjs`（真实 handler + 临时端口）：
  宿主签 → 中继实例验、中继签 → 宿主验、篡改签名拒绝、过期 / 超长跨度拒绝、
  老格式随机票仍走 Map、密钥文件自动生成（只断言存在 + 长度，不打印内容）。
  中继那一侧在本机存在时**真的 spawn 临时端口实例**（不碰 3099），测完杀掉；
  中继目录不在本机时两条跨实例断言明确 SKIP。
- `package.json` 的 `check` 串上这份测试；`npm run demo` → `npm run check` 退出码 0。

## v1.7.1 — 修复「去远端」不停报错

**根因（已实测确认）**：手机页的入口切换会调 `POST /taskwatch/ticket`（`lib/page.html`）
与 `GET /taskwatch/entries`，而这两条接口**只有中继（`taskwatch-relay`）实现**，插件宿主
里没有。于是从宿主页面（例如 `http://127.0.0.1:52676/taskwatch`）点「去远端」拿到的是
405 / 404，没有 `j.url`，探测循环每 12 秒再重试一次 —— 用户看到的就是「点了去远端，
一直报错」。实测：宿主 `POST /taskwatch/ticket` → 405，`GET /taskwatch/entries` → 404；
中继两者 → 401（存在，只是要令牌）。

### 宿主侧（`lib/index.js`）

- 新增 `GET /taskwatch/entries`：`{ok:true, entries:[{kind:'remote'|'lan', label, url, current}]}`。
  公网地址只来自插件配置项 **`publicUrl`**（也支持环境变量 `DSH_TASKWATCH_PUBLIC_URL`），
  代码里不写死任何域名；**没配就只报局域网一条**。同时保留中继的 `remote` / `lan` / `current`
  字段，同一份页面在两种外壳下都能读。
- 新增 `POST /taskwatch/ticket`：签发 **60 秒有效、一次性** 的票据，返回
  `{ok:true, url:'<publicUrl>/taskwatch?t=<ticket>'}`；`{to:'lan'}` 也支持（同网段优先）。
  没配 `publicUrl` 时远端请求明确回 **409 `no-public-entry`** + 中文错误。
- `GET /taskwatch?t=`：命中票据 → **302 到 `/taskwatch` 并 Set-Cookie**（与中继同形），
  兑换即删、重放无效；未知 / 过期票据 → **401**（与中继的选择一致）。
- 写路由门禁沿用现有写法：`POST` + `application/json`，另加 `Origin` / `Sec-Fetch-Site`
  同源校验；宿主仍不做令牌校验（401 由中继负责）。
- 契约测试新增 `scripts/check-entries.mjs`（真实 `node:http` + 真实 handler，临时端口），
  `scripts/check-bundle.mjs` 的路由白名单同步：只读组加 `/taskwatch/entries`，新增
  「非对话写」组放 `/taskwatch/ticket`，对话路由仍固定 14 条，并新增强制归类的断言。

### 手机页（`lib/page.html`）

- `ticket` / `entries` 返回 **404 或 405** → **不重试**，进入**静态降级**：胶囊按
  「只有一个入口」隐藏，**不报错、不弹提示**，轮询定时器一并清掉。
- 降级态在会话设置 / 任务详情里给一行静态说明：「当前页面由插件宿主提供，远端切换需要
  中继接口」，并附上手动「去远端」链接。
- 上次成功切换的远端地址记进 `localStorage['tw-remote-url']`（只认 `http(s)`），
  降级态里有记忆才显示那个链接。
- 其它错误（500 / 502 / 网络错误）同一句 **30 秒内只提示一次**，换路失败后冷却 30 秒
  再试，不进入重试风暴；`upstream-health` 的 404 按「未知」处理并停掉探测，**不**误判成
  「这条路断了」。
- 44px 命中区、无横向滚动、明暗两套保持不变（真实渲染截图验证：390 宽、CDP、真 Chrome）。

### 未覆盖 / 边界

- 插件宿主不实现 `GET /taskwatch/upstream-health`（仍只在中继侧），所以宿主页面不做自动
  体检切换，只能手动换路。
- `publicUrl` 需要指向**宿主自己的公网入口**；若指向中继，中继不认宿主签发的票据。
- 升级后需要重启 DSH 才生效；发布时线上宿主仍是旧进程（`/taskwatch/ticket` 仍 405）。

## v1.7.0 — 注入/代码信息折叠、两行头栏、消息队列与「立即发送」

### 手机端

- **工具卡默认折叠成一行**（44–46px）：`状态 · 名称 · 时间 · 完成 · 展开`，摘要里不含命令正文；
  正文用 `display:none` 真隐藏，展开/收起选择在 `pending → ok` 更新时保留，复制仍取完整原文。
- **注入类内容压成一行**：`系统注入`、`会话摘要`、system-reminder、技能清单、运行上下文都折成
  一行可展开的摘要，**不删原文**；用户气泡里超过 3 行的代码默认折 3 行。
- **头栏从 3–4 行压到 2 行**：工作区·模型降级为 12.5px 次要文字，入口胶囊移进标题行（不再压住内容）。
- **状态卡**：去掉无信息量的虚线段，整卡可点并带箭头。
- **连接质量三点**：绿（15s 内有帧）/ 黄（无帧但请求仍 200）/ 红（失败），tooltip 显示重连次数。
- **发送键在跑时变方形停止键**（调 `/taskwatch/chat/cancel`），按下 1px 位移，失败有中文提示。
- **字号三档**（小/中/大，`:root` 缩放，记忆在本地）；**草稿按会话自动保存与恢复**。
- **消息队列 UI**：`排队 N 条 · 展开` → 逐条上下箭头重排（乐观更新，`409 queue-changed` 按 `current`
  回滚）、`steering` 标"已插队"不可重排、长按发送键弹「打断并发送」。**宿主未提供队列接口时整块不渲染**。
- 视觉：消息按发送者分组（组首才显示时间）、Markdown 标题降一档字重、底部指标主次分明（在跑/上下文/
  缓存命中加粗，点击展开真实字段）、新消息 120ms 淡入，`prefers-reduced-motion` 下关闭全部动效。
- 参考 reactbits 的状态条渐变描边 + 玻璃内高光、卡片按压、运行呼吸环、选中行高亮；未引入任何依赖。

### 宿主侧

宿主侧（本次只改宿主，`lib/page.html` 由另一路改动接手）

- 新增 `GET /taskwatch/chat/queue?sessionId=`：读宿主 `Agent.inbox` 里未领取的
  `nextTurn`（下一轮队列，可排序）与 `nextStep`（已插到本回合下一步的 steering）
- 新增 `POST /taskwatch/chat/queue/reorder`：`{sessionId, ids:[...]}`，按完整 id
  列表整体重排 `nextTurn`；集合不符时 409 并要求刷新，避免把已领取的消息插回去
- `/taskwatch/chat/send` 新增 `now:true`：走宿主原生 `mode:'steer'` 插队，不中止
  正在跑的工具/模型调用；`interrupt:true` 则先 cancel（保留队列）、等 idle 再
  steer，2 秒停不下来就 409 且不发消息
- 错误可分辨：400 参数 / 404 会话不存在 / 409 队列不可用或已变化 /
  501 宿主缺服务 / 502 宿主拒绝。新路由与 `send` 共用同一套 POST + JSON 入口
- 契约测试新增 `scripts/check-queue.mjs`，`npm run check` 已接入

边界

- 宿主的 Remote `sessionController.updateQueue` 只有 edit/remove/steer，**没有换位**；
  重排走的是 dsh-agent 文档化的 `Agent.inbox.splice`，因此只对 live agent 有效
- 宿主不鉴权（只监听回环），401 由中继负责；本次没有新增任何令牌校验

## 1.6.0 — 2026-10-12（双入口切换按钮 + SW 不再缓存 502 + 局域网直连）

手机页右上角多了一个能换路的胶囊，离线外壳不再可能吃出旧 502 页，配套中继新增了
局域网直连这条路。

双入口（手机页）
- 右上角胶囊显示当前走的是哪条路（远端 / 局域网），点一下在 **自动 → 固定局域网 →
  固定远端** 之间循环，选择记在 `localStorage`（键 `tw-route-pref`）
- 自动规则只依据两个信号 —— 这条路刚才通不通、你上次选了哪条：远端路上
  `GET /taskwatch/upstream-health` 体检失败就切局域网（若可用）；局域网路上请求失败
  就切回远端。能用的那条路不会被主动换掉
- 换路**不需要重输 6 位配对码**：先向中继要一张 60 秒有效、一次性、兑换即作废的凭据，
  跳过去时换成那条路的 cookie
- 为什么不做主动探测：浏览器按混合内容拦掉 https 页面探测 `http://` 内网地址，而中继
  经隧道看到的来源永远是 `127.0.0.1`
- 整段是独立 IIFE，只在经中继访问时出现；任何异常只让它自己不显示，不影响页面其它功能

Service Worker（`lib/sw.js`）
- 不再"拿到什么就存什么"：只有 `res.ok` 的响应才写进外壳缓存，非 2xx 时用缓存里的外壳
  兜底。此前中继或上游抖一下的那次 502 会被存成外壳，之后手机离线导航就吃出那张旧 502
  页 —— 看着像"又断了"，其实服务端早就好了，而且从服务端完全查不出来
- `CACHE` 升到 `taskwatch-v13`：activate 里删掉非当前版本的缓存，把已经存进去的 502 清掉

配套中继（另一仓库 `dsh-in-hand-relay`，代码不在本仓库）
- 新增三个需要中继令牌的接口：`GET /taskwatch/entries`（入口清单与当前入口）、
  `POST /taskwatch/ticket`（换路凭据，60 秒一次性）、`GET /taskwatch/upstream-health`
  （上游体检）
- 新增**局域网模式**：中继目录出现 `.lan` 标记文件（或 `RELAY_LAN=1`）时，从只监听
  `127.0.0.1` 改为绑定 `0.0.0.0`（启动时读，改完需重启中继）；手机在同一 Wi-Fi 下直连
  `http://<内网IP>:3099/taskwatch`，复用同一套 6 位配对码。`/taskwatch/lan` 是
  **不含任何凭据**的说明页，`/taskwatch/lan.json` 是同一份数据的 JSON
- 中继自己发的那条 502 带 `x-taskwatch-hop: relay`，用来和服务器 nginx 发的 502 区分

兼容性
- `lib/page.html` 与 `lib/sw.js` 都是每次请求重读，所以这两处改动**不需要重启宿主**
- 双入口胶囊依赖中继侧那三个接口；中继没升级时按钮不出现，页面其余功能不受影响
- 局域网直连走 `http://`，不是安全上下文：没有 PWA / service worker / 摄像头 / 剪贴板

未验证
- 本文所述均为仓库内代码可核对的行为；换路与局域网直连在真实手机 + 路由器组合上的
  端到端表现未由本次发布复核（**未验证**）
