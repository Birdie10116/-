# 在场 ZAICHANG · 本地票务监控台

> 等一张票，也等一场在场。

一个开箱即用的本地 Web 控制台 + FastAPI 后端：粘贴活动链接，查看场次与票档库存，
勾选想看的票档，让每个票档各自跑一个 `asyncio.Task` 守候回流；一旦可购，就按你选择的
**API 直连**或 **Playwright 浏览器**策略自动提交订单，并实时回传每一个任务的状态。

默认是**演示模式**：内置 3 个虚拟演出、动态放票剧本与本地收银台，不访问真实票务平台、
不产生真实订单，所有链路都可以在本机被完整验证。把 `.env` 里的 `TICKET_PROVIDER` 改成
`bilibili` 后切换为 **Bilibili 会员购真实接入**：加载真实活动/票档/库存、扫码登录、
Cookie 持久化，并通过 HTTP API 预下单 + 创建订单（支付需自行在官方 App 完成）。

![控制台桌面端](docs/screenshots/02-console-desktop.png)

更多截图：[访问门](docs/screenshots/01-access-gate.png) ·
[监控成交](docs/screenshots/03-monitor-success.png) ·
[浏览器下单成交](docs/screenshots/03b-browser-success.png) ·
[实名制观演人](docs/screenshots/04-real-name.png) ·
[移动端 375px](docs/screenshots/05-mobile.png) ·
[演示收银台](docs/screenshots/06-checkout.png)。
独立 QA 截图与逐项证据见 [docs/qa/](docs/qa/) 与 [docs/QA_REPORT.md](docs/QA_REPORT.md)。

---

## 1. 功能一览

- **顶部**：活动链接输入 + 解析按钮、演示/真实模式标签、登录态、访问密码入口、扫码登录。
- **活动信息卡**：原创主题海报 / 真实封面、实名制/非实名制标识、场次与票档统计、须知。
- **场次 / 票档卡**：`可购`、`预售中`、`已售罄`、`暂不可售` 四种状态；整卡点击或键盘选中；
  售罄与预售票档同样可以加入监控，等待回流/开售。
- **监控表单**：0.5–60s 检测频率（可快捷选 0.5/1/2/5s）、购买数量、API 直连 / 浏览器下单、
  联系人姓名/手机号（仅非实名）、已绑定观演人选择（仅实名）、预计合计、开始 / 清空。
- **每票档独立任务**：独立 `task_id`、独立 asyncio Task 与停止事件；可单任务停止、按场次停止、
  全部停止、清空记录、演示重置；实时轮询任务状态、轮询次数、最近事件、日志、订单号。
- **两种下单执行器**：`ApiOrderExecutor`（HTTP 直连）与 `BrowserOrderExecutor`（Playwright
  打开本地收银台填写并提交）；通过 `OrderExecutor` 抽象隔离，按任务选择策略。
- **实名 / 非实名分支**：非实名必须填联系人姓名 + 手机号、不发送购票人卡片；实名隐藏/忽略
  联系人，只发送所选观演人的 `buyer_info`。两条分支在数据模型、UI、校验、下单请求四层贯通。
- **扫码登录 & Cookie**：Bilibili 扫码接口生成二维码并轮询；`SESSDATA`、`bili_jct`、
  `DedeUserID` 等 Cookie 写入 `data/cookies/bilibili_cookies.json`，启动自动加载并校验；
  演示模式提供「模拟扫码并确认」。登出/失效会停止轮询中的任务并提示重新扫码。
- **稳定性**：轮询间隔 ±15% 随机抖动、库存接口异常指数退避重试、可重试下单错误上限重试、
  下单结果不明或风控时立即停止自动重试（避免重复下单）、库存不足继续守候。
- **安全**：访问密码门 + HMAC 签名令牌 + 失败限流；API 全部 `no-store`；静态页 CSP；
  HTML 动态内容全量转义；收银台使用 5 分钟一次性签名令牌；不绕过验证码、风控或限购；
  不自动支付。

---

## 2. 快速开始（Windows / 本机）

环境要求：Python 3.11+（本项目在 Windows / Python 3.12、Microsoft Edge 159 上验证）、
Microsoft Edge 或 Chrome（浏览器下单会自动探测；也可 `playwright install chromium`）。
**不需要 Node.js、不需要构建步骤**，前端是 `/assets` 下的原生 HTML/CSS/JS。

```powershell
cd D:\Script

# 可选：创建虚拟环境
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 安装运行依赖
python -m pip install -r requirements.txt
# 测试依赖（跑 pytest 才需要）
python -m pip install -r requirements-dev.txt

# 自检：依赖、配置、无头浏览器
python scripts/check_env.py --browser

# 启动
python run.py
```

打开 **http://127.0.0.1:8000**。

- 演示默认访问密码：**`ticket-demo`**（在 `.env` 的 `ACCESS_PASSWORD` 修改；真实模式务必修改）。
- 首次启动会自动种入演示账号「星海测试员」，可以直接开始监控，无需先扫码。
- 也可以直接打开 `http://127.0.0.1:8000/demo/detail.html?id=1001`，后端会重定向到
  `/?demo=1001` 并自动加载首个演示项目。
- 国内网络安装慢时，可加镜像：`python -m pip install -i https://mirrors.aliyun.com/pypi/simple/ -r requirements.txt`。
- 想观察浏览器下单过程：在 `.env` 设置 `BROWSER_HEADLESS=false` 后重启。

> 浏览器下单默认优先尝试 Playwright 自带 Chromium，其次本机 Edge，再次 Chrome。
> 如果三者都没有：`python -m playwright install chromium`，或在 `.env` 设置
> `BROWSER_CHANNEL=msedge`（已有 Edge 时最省事）。

### 第一次演示建议这样走

1. 选择演示项目 **《雾中灯塔》**，点击「解析链接」。
2. 点击「迷雾场 · 沉浸席 B 区」（已售罄，演示约第 2 次轮询后回流 2 张）。
3. 填写联系人姓名（如 `林小满`）与手机号（如 `13800138000`），保持频率 `1s`、数量 `1`，
   下单方式选「API 直连」，点击「开始监控」。
4. 任务面板会出现一个独立任务：第 1 次轮询售罄 → 第 2 次轮询检测到回流 → 自动下单成功，
   展示订单号与「演示订单创建成功，未发生真实支付」。
5. 再试一次「浏览器下单」：Playwright 会打开本地收银台，自动填写联系人、点击提交，
   随后任务变为已成交并展示订单号（默认无头模式，想看过程设 `BROWSER_HEADLESS=false`）。
6. 试「实名制」项目 **林间音乐会**：联系人栏自动禁用并提示留空；在「观演人」中勾选与
   购买数量一致的已绑定观演人（默认会自动选好前 N 位），再开始监控。
7. 想验证独立停止：在同一场次选两个票档（例如 1001 首日「内场 VIP 票」+「看台 B 区」），
   或选一个持续售罄的「看台 B 区 · 终章场」，点击单个任务或场次头上的「停止本场」。
8. 右上角登录态 → 退出登录，再点「扫码登录」→「模拟扫码并确认」可重新登录。
9. 演示数据被买掉后，可点任务区的「重置演示」（会清空任务并恢复初始库存）。

### 演示项目与放票剧本

演示的放票按「场次轮询次数」触发；同一个场次同时监控多个票档时，轮询会累加，因此实际
比说明略早达到。文案均已标注「演示：约第 N 次轮询后」。

| 项目 | 类型 | 场次 × 票档 | 看点 |
| --- | --- | --- | --- |
| `1001` 2027 星海音乐节 · 上海站 | 非实名 / 音乐节 | 3 × 3 | 首日看台 B 区第 3 次轮询回流 2 张；周六 VIP 第 4 次回流 1 张；周六看台 B 区第 6 次开售 4 张；周日看台 B 区持续售罄（适合测持续监控与独立停止）；其余 5 档初始可购 |
| `1002` 沉浸式悬疑话剧《雾中灯塔》 | 非实名 / 话剧 | 2 × 3 | 首场沉浸席 B 区第 2 次轮询回流（最快看到成交）；次场 A 区第 5 次回流；其余初始可购 |
| `1003` 2027 世界巡演 · 林间音乐会 | **实名制** / 音乐会 | 2 × 3 | 联系人禁用 / 留空；从已绑定的 2 位观演人（林小满 A1、周屿 A2）中选择；数量最多 2；首场林冠区第 3 次回流 2 张；其余初始可购 / 预售 |

演示链接格式：`http://127.0.0.1:8000/demo/detail.html?id=1001`，也支持
`/demo/project/1001`、任意 `http(s)` 链接 + `id=1001`（Bilibili 域名除外）。
真实模式只接受 `bilibili.com` 域名链接。

---

## 3. 切换真实 Bilibili 会员购接入

> **重要且诚实的前提**：真实模式的公开只读接口（活动信息/场次/票档/库存）与扫码登录
> 二维码生成已在编写时通过线上接口探活；**真实下单链路没有用真实账号与真实演出票验证过**
> （本项目没有也不应附带任何人的登录凭据），只通过离线 fixture、请求体分支单测与错误分类
> 单测覆盖。平台接口与风控策略可能随时变化，请先在低价/可退项目上自行评估，并自行承担
> 使用风险。

### 步骤

1. 复制 `.env.example` 为 `.env`，修改：

   ```dotenv
   TICKET_PROVIDER=bilibili
   ACCESS_PASSWORD=换成你自己的强密码
   # APP_SECRET=可留空（自动生成到 data/.app_secret）
   ```

2. 重启 `python run.py`。顶部标签会变为「Bilibili 会员购 · 真实接入」。
3. 点「扫码登录」→ 用 Bilibili 手机客户端扫码并确认。成功后：
   - 后端调用会员购购票人列表，读取该账号已绑定的观演人（实名项目需要）；
   - Cookie（`SESSDATA`、`bili_jct`、`DedeUserID` 及其他 `Set-Cookie` 字段）保存到
     `data/cookies/bilibili_cookies.json`（本机文件，请勿提交/分享；`.gitignore` 已忽略 `data/`）；
   - 重启后自动加载 Cookie 并通过 `nav` 接口校验；失效会在界面提示重新扫码。
4. 粘贴形如 `https://show.bilibili.com/platform/detail.html?id=1004542` 的链接并解析。
   支持带额外参数、分享文案、参数顺序不同、不带协议等常见格式（详见
   [docs/API_CONTRACT.md](docs/API_CONTRACT.md) 与测试）。
5. 选择票档。Bilibili 的 `预售中` 若平台标记为可点击，会被视为 `purchasable=true`，
   卡片上会标注「平台显示预售中，当前可提交订单」；`已售罄` / `不可售` 视平台标记而定。
6. 填写/选择身份信息并开始监控。下单方式在真实模式只开放 **API 直连**：
   `order/prepare` 预下单 → `order/createV2` 创建订单。创建成功后任务立即结束并展示订单号，
   请在官方 App / 网页订单中心于 15 分钟内完成支付（**本工具不自动支付**）。

### 真实模式的安全边界

- **不实现**验证码识别、滑块/人机验证绕过、`v_voucher` / `gaia_vtoken` 绕过、代理轮换、
  多账号并发、请求签名伪造或限购绕过；`ignoreRequestLimit` 不发送 `true`。
- 预下单/创建订单返回风控或安全验证（如 HTTP 412、`v_voucher`、风控文案）时，任务进入
  `failed` + `error_code=ORDER_ACTION_REQUIRED`，停止并提示手动去官方页面处理。
- `order/createV2` 一旦发出，遇到超时、5xx、非 JSON、缺少订单号等情况不会盲目重试：
  标记 `ORDER_ACTION_REQUIRED` 并提示立即到官方订单中心核对，避免重复下单。
- 库存不足/售罄会继续轮询；登录失效会停止并提示重新扫码；未知业务拒绝默认停止重试。
- 实名项目只发送所选观演人的 `buyer_info`，不填联系人；非实名项目只发送联系人字段，
  `buyer_info` 为空。
- 数量受票档 `static_limit` 与本项目 `MAX_QUANTITY=6` 的双重截断；默认单账号单任务，
  不做批量/代拍/多账号。
- **浏览器下单策略仅在演示模式开放**：真实 Bilibili 页面依赖动态 DOM / 登录 / 风控交互，
  没有稳定可靠的通用选择器；为了不交付一个“看起来能用但会误点”的真实浏览器执行器，
  真实模式仅开放经过请求体单测覆盖的 API 直连。`BrowserOrderExecutor` 本身完整实现，
  演示模式下有真实 Playwright 端到端测试。

如平台接口变更，适配层集中在 `app/providers/bilibili.py`（映射 `map_project`、
`get_inventory`、`api_place_order`）；执行器与监控调度不需要改。

---

## 4. 架构与代码地图

```text
浏览器 / 控制台 (web/)
   │ 访问密码 -> Bearer token
   ├─ POST /api/project/load ──────────► URL 解析 (urllib.parse) ─► Provider.load_project
   │                                                               │  demo: 本地剧本
   │                                                               └─ bilibili: getV2 映射
   ├─ POST /api/monitor/start ─────────► 校验身份/数量/重复任务 ─► MonitorManager.start
   │                                                               └─ 每个 (场次,票档) 一个 asyncio.Task
   │                                                                    │
   │                 ┌──────────────────────────────────────────────────┘
   │                 ▼
   │          Provider.get_inventory（HTTP 库存接口） ─► 不可购? 抖动等待，继续轮询
   │                 │ 可购且库存足
   │                 ▼
   │          OrderExecutor.create_order（策略隔离）
   │            ├─ ApiOrderExecutor ─► Provider.api_place_order（demo / Bilibili prepare+create）
   │            └─ BrowserOrderExecutor ─► Playwright 打开一次性收银台，填写/勾选/提交
   │                 │
   │                 ▼
   │          结果分类 success / not_available / retryable / login_required / action_required / failed
   │                 │
   └─ GET /api/monitor/status ◄──── Task 快照（轮询次数、last_event、logs、result…）
```

```text
D:\Script
├─ app/
│  ├─ main.py                FastAPI 路由、异常处理、CSP/安全头、静态托管
│  ├─ container.py           依赖装配（Provider / 项目缓存 / Manager / Access / Cookie）
│  ├─ config.py              环境配置与 Settings 数据类
│  ├─ models.py              Pydantic 模型：Project / Session / TicketTier / 请求体等
│  ├─ url_parser.py          urllib.parse 抽 id、链接格式、provider 域名边界
│  ├─ validation.py          联系人/手机号/观演人校验
│  ├─ order_payload.py       非实名/实名身份分支（纯函数）
│  ├─ monitor.py             MonitorManager：独立任务、抖动、退避、停止、清空、日志
│  ├─ security.py            访问密码、HMAC 令牌、失败限流、一次性收银台令牌
│  ├─ cookie_store.py        Cookie 持久化（原子写入）
│  ├─ qr.py                  二维码 PNG data URI
│  ├─ providers/
│  │  ├─ base.py             TicketingProvider 抽象与 OrderRequest / OrderOutcome
│  │  ├─ demo.py             演示 Provider（活动、动态库存、登录、API/收银台下单）
│  │  ├─ demo_data.py        演示活动与剧本
│  │  └─ bilibili.py         Bilibili 真实适配（映射、扫码、Cookie、下单、风控分类）
│  └─ executors/
│     ├─ base.py             OrderExecutor 接口
│     ├─ api.py              ApiOrderExecutor
│     ├─ browser.py          BrowserOrderExecutor（Playwright）
│     └─ __init__.py         执行器工厂
├─ web/                      原生前端（index / styles / app + 独立收银台 checkout）
├─ tests/                    单元、API、离线映射、浏览器 E2E 与 QA 独立测试
├─ docs/                     API 契约、QA 报告、截图
├─ scripts/                  check_env.py、live_bilibili_probe.py
├─ run.py / run.ps1 / run.bat
├─ requirements.txt / requirements-dev.txt / pytest.ini / .env.example
└─ data/                     运行时 Cookie、密钥、演示登出标记（gitignore）
```

### 任务状态机

`running`（监控中）→ `ordering`（下单中）→ `success` / `failed`；任意轮询阶段都可被
`stopped`。终态不会再被覆盖。关键语义：

| 情况 | 行为 |
| --- | --- |
| 售罄 / 预售中不可购 / 余票小于购买数量 | 继续轮询，`last_event` 更新 |
| 检测到 `purchasable` 且库存足够 | 进入 `ordering`，调用所选执行器 |
| 下单成功 | `success`，`result` 写入订单号/金额/方式/文案；任务结束 |
| `not_available`（库存竞争失败） | 回到 `running`，继续守候；不会累加失败次数 |
| `retryable`（如预下单超时） | 退避后重试，最多 `MAX_ORDER_ATTEMPTS`（默认 3）次；超限 `failed` |
| `login_required` | 立即 `failed` + `error_code=LOGIN_REQUIRED`，界面提示重新扫码 |
| `action_required`（风控/结果未知） | 立即停止，不自动重试；提示先核对官方订单 |
| 用户停止 | `running` 任务立即取消并 `stopped`；`ordering` 任务不强制取消，等待本次结果 |
| 登出 | 所有 `running` 任务立即 `failed(LOGIN_REQUIRED)`；`ordering` 以实际结果为准 |
| 清空（`include_running=false`） | 仅移除终态任务 |
| 清空（`include_running=true`） | 先停止并移除进行中任务；若存在 `ordering` 则整体 409 `ORDER_IN_FLIGHT` |

每个任务独立保存 `poll_count`、`order_attempts`、`last_check`、`last_ticket`、`last_event`、
最近 30 条 `logs`、`result`、`error_code`、`stop_requested`。任务只存在内存中，服务重启后
清空；演示订单记录与库存同样在内存中（Cookie 与密钥会持久化）。

### 轮询节奏

- 正常间隔：`interval_seconds × (1 ± MONITOR_JITTER)`（默认 ±15%）。
- 库存接口异常：指数退避 `max(interval,1s) × 2^(n-1)`，上限 30s，再加抖动；不设最大次数
  （平台长时间不可用时持续退避，用户可随时停止）。
- 下单可重试错误：退避后重新轮询并尝试；`MAX_ORDER_ATTEMPTS` 次后 `failed`。
- 停止响应：等待使用 `asyncio.wait_for(stop_event.wait(), timeout=delay)`，停止时立即取消
  轮询任务，不必等当前间隔结束。

### 身份分支（下单参数构造）

- 非实名（`real_name=false`，`need_contact=true`）：
  - 前端：联系人姓名、手机号必填；`attendee_ids` 不参与。
  - 后端 `normalize_contact` 校验（姓名 2–30 字；手机支持空格/连字符/`+86`，规范为 11 位）。
  - `build_order_identity` 产出 `mode="contact"`、`contact={name,mobile}`、`attendees=[]`。
  - Bilibili `createV2`：`buyer`、`tel`、`buyer_info="[]"`；`prepare` 的 `buyer_info=[]`。
  - 演示订单记录只审计 `identity_mode / contact_present / attendee_ids`，不落库明文联系人或
    Cookie；API 快照也不包含联系人/手机号。
- 实名（`real_name=true`，`need_contact=false`）：
  - 前端：联系人输入禁用留空；从 `login.user.attendees` 里选择与数量一致的观演人。
  - 后端：忽略任何联系人字段；校验观演人数量、去重、归属当前账号。
  - `build_order_identity` 产出 `mode="real_name"`、`contact=None`、`attendees=[...]`。
  - Bilibili `createV2`：`buyer_info` 为所选观演人 JSON 字符串（真实姓名字段来自
    `buyer/list`）；**不会**出现 `buyer`/`tel`。
  - 演示订单记录 `identity_mode="real_name"`、`contact_present=false`、`attendee_ids=[...]`。

### 登录与 Cookie

- 演示：首次启动自动种入 `SESSDATA=demo_sess_…`、`bili_jct=demo_csrf_…`、`DedeUserID=demo-001`；
  `POST /api/login/logout` 清 Cookie 并写 `data/demo_logged_out`，重启不会自动复活，
  重新模拟扫码才会清除标记。二维码为真实 PNG，内容为演示 URL；`simulate` 一步完成扫码确认。
- 真实：`passport-login/web/qrcode/generate` → 轮询 `.../poll`（86101 待扫码 / 86090 已扫码 /
  86038 已过期 / 0 成功），成功后合并 `Set-Cookie`、必要时跟随 crossDomain 票据 URL、
  保存 Cookie，再用 `x/web-interface/nav` 校验并获取用户信息，`buyer/list` 获取观演人。
  启动/调用 `/api/login/status` 自动读文件校验；登出清文件；`login_required` 时清缓存。
- 所有日志与 API 响应不输出 Cookie、访问令牌、收银台 token 或完整联系人信息。

### 安全设计

- 默认绑定 `127.0.0.1`；访问密码门（默认 `ticket-demo`，可用 `ACCESS_PASSWORD` 修改），
  常量时间比较，5 次失败/60s 限流（返回 429 + `Retry-After`）。
- 访问令牌：HMAC-SHA256 签名、12h 过期、`kind=access`；`Authorization: Bearer`。
  任何 401 都让前端回到访问门。非 ASCII/篡改/过期令牌统一 401/400，不产生 500。
- 收银台令牌：`kind=checkout`、5 分钟、一次性 nonce、绑定项目/场次/票档/数量/联系人/
  观演人/演示数据 generation；篡改、过期、复用、重置后旧令牌、联系人/观演人篡改都会被拒绝。
- 浏览器/API 下单都要求登录；收银台 `confirm` 再次校验库存并扣减（并发只成功一次）、
  确认前再次校验登录态。
- API 响应 `Cache-Control: no-store`；`X-Content-Type-Options: nosniff`、`X-Frame-Options: DENY`、
  `Referrer-Policy: no-referrer`；页面 CSP 禁止内联脚本与 `unsafe-eval`，仅允许同源脚本、
  内联样式、`data:`/`https:` 图片（封面与二维码）、同源连接。
- 前端所有 API 文本使用转义/`textContent`，不把用户输入拼进未消毒 HTML；链接只用于解析，
  不作为可点击 `href`。
- `.env`、`data/` 已 `.gitignore`；Cookie 文件采用原子写入；`data/.app_secret` 自动生成。

---

## 5. 主要 API

完整字段、状态码、错误结构见 **[docs/API_CONTRACT.md](docs/API_CONTRACT.md)**。

| 方法 | 路径 | 说明 |
| --- | --- | --- |
| POST | `/api/auth/password` | 校验访问密码，返回 Bearer token |
| GET | `/api/auth/session` | 校验访问令牌 |
| GET | `/api/meta` | 模式、provider、支持的下单方式、限制、演示项目 |
| GET | `/api/login/status` | 登录态、用户、观演人 |
| POST | `/api/login/qrcode` | 创建登录二维码 |
| GET | `/api/login/qrcode/{qr_id}` | 轮询扫码状态 |
| POST | `/api/login/qrcode/{qr_id}/simulate` | 演示：模拟扫码/确认 |
| POST | `/api/login/logout` | 退出登录（并终止运行中任务） |
| POST | `/api/project/load` | 解析 URL 并加载活动/场次/票档 |
| POST | `/api/monitor/start` | 为每个所选票档创建独立任务 |
| POST | `/api/monitor/stop` | 按 `task_id` / `session_id` / `all` 停止 |
| GET | `/api/monitor/status` | 实时任务列表、summary、最近事件/日志/结果 |
| POST | `/api/monitor/clear` | 清空终态任务，或停止并清空 |
| POST | `/api/demo/reset` | 仅演示：清任务并恢复库存/订单序/放票计数 |
| GET | `/api/demo/checkout/context` | 演示收银台上下文（签名 token） |
| POST | `/api/demo/checkout/confirm` | 演示收银台提交订单（签名 token） |

所有受保护接口需要 `Authorization: Bearer <token>`；错误统一为
`{"error": {"code": "...", "message": "中文提示", "details": ...}}`。

> 说明：`POST /api/monitor/start` 的 `targets` 每个元素是一个 `(session_id, tier_id)`；
> 每个票档创建一个独立任务（`task_id`），`session_id` 可一次停止该场所有任务。
> 契约中「每场次独立任务」在实现中细化为「每场次 × 票档 独立任务」，更便于多票档同时守候、
> 独立停止与避免重复下单。

---

## 6. 配置

复制 `.env.example` 为 `.env`；环境变量优先于 `.env`。

| 变量 | 默认 | 说明 |
| --- | --- | --- |
| `TICKET_PROVIDER` | `demo` | `demo` 演示 / `bilibili` 真实会员购 |
| `ACCESS_PASSWORD` | `ticket-demo` | 控制台访问密码；真实模式请改强密码 |
| `HOST` / `PORT` | `127.0.0.1` / `8000` | 本地监听；不建议暴露公网 |
| `PUBLIC_BASE_URL` | 自动 | 浏览器收银台/示例链接使用的本机地址；端口或反代时配置 |
| `APP_SECRET` | 自动生成 | 令牌签名密钥；留空写 `data/.app_secret` |
| `DEMO_AUTO_LOGIN` | `true` | 首次启动是否自动种入演示登录 |
| `MONITOR_JITTER` | `0.15` | 轮询抖动比例（0–0.5） |
| `MONITOR_MIN_INTERVAL` / `MONITOR_MAX_INTERVAL` | `0.5` / `60` | 频率范围（秒） |
| `MAX_QUANTITY` | `6` | 单笔数量硬上限 |
| `MAX_ORDER_ATTEMPTS` | `3` | 可重试下单错误上限 |
| `BROWSER_HEADLESS` | `true` | 浏览器下单是否无头；false 可看过程 |
| `BROWSER_CHANNEL` | 自动探测 | `msedge` / `chrome` 或留空；也可安装 Playwright Chromium |
| `BROWSER_TIMEOUT_MS` | `20000` | 浏览器页面操作超时 |
| `BILIBILI_TIMEOUT_SECONDS` | `15` | 真实接口超时 |
| `CHECKOUT_TTL_SECONDS` | `300` | 演示收银台一次性令牌有效期 |
| `QR_TTL_SECONDS` | `180` | 二维码有效期（真实平台通常约 180s） |
| `TOKEN_TTL_SECONDS` | `43200` | 访问令牌有效期（12h） |
| `DATA_DIR` / `WEB_DIR` | `data` / `web` | 可选路径覆盖 |

---

## 7. 测试与验证

```powershell
# 快速：单元 + API + 离线适配器 + 监控调度 + URL/安全（不启动浏览器）
python -m pytest -q -m "not e2e"

# 全量：额外包含真实 uvicorn + Playwright(Edge) 的 API/浏览器下单 E2E
python -m pytest -q

# 只跑 QA 独立后端验收（PowerShell 不会展开 *.py 通配符，用 -k 过滤）
python -m pytest -q tests -m "not e2e" -k "qa_"

# QA 浏览器端到端
python -m pytest -q tests/test_qa_e2e.py tests/test_qa_e2e_checkout.py

# 真实 Bilibili 只读探测（不登录、不下单）
python scripts/live_bilibili_probe.py 1004542
```

测试使用 `tmp_path` 数据目录、随机本地端口与独立访问密码，不会污染根目录 `data/`；
默认 `MONITOR_JITTER=0` 以便断言稳定。真实 Bilibili 下单/扫码确认不纳入自动化（无凭据）。

<!-- TEST_RESULTS_START -->
### 7.1 最终验证结果（2026-12-19，本机 Windows / Python 3.12 / Edge 159）

| 检查 | 命令 | 结果 |
| --- | --- | --- |
| 全量自动化（单元 + API + 离线 Bilibili + QA 独立验收 + 真实 uvicorn/Edge 的 API/浏览器/UI E2E） | `python -m pytest -q` | **418 passed, 1 skipped, 0 failed**，73.52s（日志：[final_full_pytest.log](docs/qa/final_full_pytest.log)） |
| 快速（不含需浏览器的 `e2e`） | `python -m pytest -q -m "not e2e"` | **406 passed, 1 skipped, 12 deselected**，16.42s |
| QA 独立后端验收 | `python -m pytest -q tests -m "not e2e" -k "qa_"` | **344 passed**，12.07s（[QA_REPORT.md](docs/QA_REPORT.md)） |
| QA 浏览器端到端（真实 uvicorn + Edge headless） | `python -m pytest -q tests/test_qa_e2e.py tests/test_qa_e2e_checkout.py` | **10 passed**，46.63s；§8 验收点 **11/11 PASS**（截图 [docs/qa/](docs/qa/)） |
| 浏览器下单 E2E（本仓库测试） | `python -m pytest -q tests/test_browser_e2e.py` | **2 passed**（非实名 + 实名 2 张；均拿到订单号；4.79s） |
| 真实 Bilibili 只读探测（不登录、不下单） | `python scripts/live_bilibili_probe.py 1004542` | PASS：真实活动/1 场次/4 票档映射成功；扫码二维码生成与 pending 轮询已线上探活；**真实登录确认/下单未用真账号验证** |
| 环境自检 | `python scripts/check_env.py --browser` | PASS：依赖齐全，Edge headless 启动成功 |

> 跳过项为 `tests/test_bilibili_offline.py::test_live_public_project_readonly`（默认需 `RUN_LIVE=1` 才访问真实平台）。
> `pytest.ini` 过滤了 httpx 0.29 在 MockTransport 测试中「每次请求传 cookies」的弃用提示；`requirements.txt` 锁定
> `httpx<1.0`，升级主版本时需按提示迁移 Cookie 传递方式。

### 7.2 覆盖范围

- **URL/Provider**：分享文本、中文标点、参数顺序/别名、无协议、路径形式、冲突 id、非法 scheme、凭据 URL、
  仿冒域名、provider 边界、超长输入；演示 3 项目载荷 9/5、6/4、6/4 与状态映射。
- **监控**：未登录/32 类启动校验原子性、每票档独立 task、按 task/session/all 停止、清空两种模式、
  `ORDER_IN_FLIGHT`、`DUPLICATE_TASK`、售罄回流（第 3 次）→ 成交且只下一单、预售第 6 次开售 qty 4、
  库存不足持续轮询、可重试错误 3 次上限、`action_required` 不重试、库存异常退避恢复、登出→
  `LOGIN_REQUIRED`、运行中/下单中登出的安全语义、日志 30 条上限、演示重置。
- **身份分支**：非实名联系人/手机号校验与规范化；实名观演人 1/1→2/2 自动选择、手动调整、恢复自动、
  数量约束；下单请求体离线断言（非实名含 `buyer`/`tel` 且 `buyer_info=[]`；实名无联系人字段、
  `buyer_info` 仅含所选观演人）。
- **收银台**：令牌签名/过期/用途/代际/篡改/复用/并发 5 次仅 1 单、联系人/数量/票档/观演人绑定、
  库存竞态不超卖、真实浏览器点击（非实名 & 实名）、失败/过期页。
- **安全**：访问门、限流、常量时间比较、非 ASCII/坏 token、无敏感信息泄露、Cookie 文件字段、
  CSP 无 `unsafe-eval`、路径遍历、XSS 四类端到端、统一错误结构、61 条畸形输入模糊测试、受控 500。
- **前端 §8**：11/11 验收点；1440/1024/768/375 无横向溢出；键盘选中票档、QR 弹窗 focus trap/Esc；
  0 未预期 console error / pageerror / CSP 违规 / 外部请求；真实模式浏览器选项禁用与演示入口隐藏。

### 7.3 验收过程中发现并修复的问题（回归测试已固化）

| 问题 | 修复 |
| --- | --- |
| Windows 注册表把 `.js` 映射为 `text/plain`，CSP 下脚本被拒、页面停在 boot | `app/main.py` 在挂载静态目录前显式注册 `.js/.mjs/.css/.svg/.woff2/.json/.html` MIME；浏览器 E2E 通过 |
| 收银台自定义 checkbox 的原生 input 被装饰层拦截，Playwright `check()` 超时 | `BrowserOrderExecutor` 像真实用户一样点击 `label.co-attendee` 并校验 `checked`；实名浏览器下单通过 |
| QA-01：非 ASCII 令牌让 `verify_token` 抛异常并返回 500 | 拒绝非 ASCII 并捕获 base64/编码异常；统一 401 `AUTH_REQUIRED` / 400 `INVALID_CHECKOUT_TOKEN` |
| QA-02：演示模式运行中登出后任务仍能下单成功 | 登出立即将 `running` 任务置 `failed(LOGIN_REQUIRED)` 并取消轮询；`ordering` 任务以真实结果为准；Demo 下单/收银台再次校验登录态 |
| QA 观察项：Bilibili 的 venue/city/address/sale_start 与兜底 description 未统一清洗 | 全部走 `_clean_text`；`v_voucher` 无论是否有 token 一律 `action_required`，不触达 createV2 |
| QA 观察项：ASCII 尾部 `)`/`]`/`}` 被并入 URL、裸 `http://` 错误码；`/api` 404 与 500 响应头不一致 | 扩展尾随标点裁剪与裸 scheme 映射；`/api` 与未知路径统一中文 `NOT_FOUND`；中间件兜底 500 带安全头/no-store |
| 真实模式场次地点重复、刷新后任务在但活动卡消失 | 前端对相同 venue 去重；成功加载写入 `zc_last_url`，进入控制台静默恢复；显式锁定会清除 |

完整缺陷复现、PASS/FAIL 证据与残余风险见 [docs/QA_REPORT.md](docs/QA_REPORT.md)。
前端实现方的自检记录与 40 张过程截图索引见 [docs/FRONTEND_SELFTEST.md](docs/FRONTEND_SELFTEST.md)
（过程截图已不随交付目录保留，正式验收截图在 [docs/screenshots/](docs/screenshots/) 与 [docs/qa/](docs/qa/)）。
<!-- TEST_RESULTS_END -->

---

## 8. 已知限制

- **真实 Bilibili 下单未做真账号真票验证**；公开接口只读探活成功，请求体、身份分支和错误
  分类有离线测试。平台可能调整接口/风控/字段；请自行评估并在必要时更新
  `app/providers/bilibili.py`。
- 真实模式**不开放浏览器下单**（原因见 §3）；浏览器策略在演示模式完整可用并已 E2E 验证。
- 任务、演示库存与演示订单只在内存中；重启服务后清空任务与演示状态，Cookie 与访问密钥保留。
  暂无断点恢复、订单中心、支付自动化、通知推送（微信/邮件/Webhook）。
- 同一个票档同一时间只允许一个 active 任务；不同票档可以并发（后端不做跨任务库存锁仓，
  真实场景以平台库存竞争为准）。
- 不解析短链（如 `b23.tv`），不跟随未知跳转；请粘贴最终详情页链接。
- 访问密码门 + 本机绑定是单人本地工具级防护，不是多用户/公网级认证系统；不要把服务暴露公网。
- 真实浏览器的 DOM 交互可能被平台判定为自动化行为；本项目不做任何隐藏自动化特征或绕过。

---

## 9. 常见问题

- **打不开 / 端口占用**：改 `.env` 的 `PORT`；确认 `python run.py` 窗口在运行；用
  `python scripts/check_env.py` 自检。
- **忘记访问密码**：看 `.env` 的 `ACCESS_PASSWORD`；删除/修改后重启。默认 `ticket-demo`。
- **浏览器下单失败**：先 `python scripts/check_env.py --browser`；按提示
  `playwright install chromium`，或设 `BROWSER_CHANNEL=msedge`；看后端日志与任务 `last_error`。
  无头模式失败时用 `BROWSER_HEADLESS=false` 看页面卡在哪里。
- **真实模式加载失败/返回 412/429**：平台限流或风控；稍后再试，不要高频刷新。出现
  `ORDER_ACTION_REQUIRED` 时**先到 Bilibili 订单中心核对是否已有订单**，不要立即重新开始监控。
- **扫码提示过期**：关掉弹窗重新点扫码；真实模式请确保手机与电脑网络可访问 Bilibili。
- **实名项目没有观演人**：先在 Bilibili 会员购添加观演人；退出后重新扫码/刷新登录态。
- **买了票后演示库存没恢复**：点「重置演示」；或重启服务。
- **想清空所有内容**：表单「清空」只清当前选择和联系人输入；任务区「清空记录」会先停止运行中
  的任务再清除；「重置演示」还会恢复库存。

---

## 10. 合规使用声明

本项目用于**个人学习、本地自动化与自用购票辅助**。使用真实接入时请：

- 遵守 Bilibili 用户协议、会员购购票规则与当地法律法规；仅用于本人/同行人的正常购票；
- **不得用于黄牛倒票、代拍、囤票、多账号批量抢购或任何绕过实名/限购/风控的行为**；
- 保持合理频率，不要对平台施压；因使用本工具导致的账号限制、订单问题或损失由使用者自负；
- 不自动支付；所有支付与验证码/安全验证均由本人在官方渠道完成；
- 不公开分享 Cookie、`.env`、`data/` 或访问密码。

本项目不包含、也不会添加验证码求解、风控绕过、代理池、多账号并发等能力。

---

## 参考

- Bilibili 会员购公开接口的字段语义与 `prepare → createV2` 流程，参考了公开社区项目
  [abertnl/Bili-ticket-get](https://github.com/abertnl/Bili-ticket-get) 的 `app/bili/ticket.py` / `client.py`；
  本项目按自身契约重写了适配层与映射，并移除了 `ignoreRequestLimit`、风控凭据绕过等不安全做法，
  不包含任何验证码/风控绕过或批量账号逻辑。
- Bilibili 会员购网页与公开接口：`https://show.bilibili.com`、`https://passport.bilibili.com`；
  接口字段可能随平台更新而变化，请以实际响应为准。
