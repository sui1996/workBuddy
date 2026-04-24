---
name: restaurant-booking-skill
description: >-
  Scaffolds and launches a full-stack restaurant reservation website on
  EdgeOne Pages. Triggers when user wants to build a restaurant, café, private
  dining, or local-service booking site — especially with phrases like
  "餐厅预约", "咖啡馆网站", "在线订座", "私厨网站", "本地服务预约",
  "build a restaurant site", "make a booking website", "reservation system".
  Not for: pure static menus, food delivery apps, or adding a single API to
  an existing site.
author: maison-table
version: "1.0.0"
---

# Restaurant Booking Skill — EdgeOne Pages

这是一个面向 **餐厅 / 咖啡馆 / 私厨 / 本地预约服务** 的全栈建站 Skill。
它覆盖从用户意图收集、网站搭建、后端 API 编写、实时功能集成，到部署上线的完整流程。

---

## 何时使用此 Skill

✅ **适用**：
- 用户想新建餐厅 / 咖啡馆 / 私房菜 / 本地服务预约网站
- 项目需要在线预约表单 + 实时座位状态
- 需要管理后台鉴权（查看 / 修改预约）
- 需要候位队列 + 实时通知（WebSocket）
- 需要部署到 EdgeOne Pages 获得 CDN 加速

❌ **不适用**：
- 只需更新现有网站的一个 API 端点
- 纯静态菜单展示（无预约逻辑）
- 外卖平台 / 点餐小程序
- 非 EdgeOne Pages 环境的部署需求

---

## 关键规则（⛔ 不可跳过）

1. **必须先收集品牌 Spec**——禁止凭空捏造餐厅名、风格、菜单。如果用户提供了 PROMPT.md，直接解析；否则执行 Step 1 问卷。
2. **前端数据必须通过 API 获取**——禁止在 React 组件中硬编码动态内容（菜单、席位、评价）。
3. **KV Storage 仅在 Edge Functions 中可用**——席位状态缓存、菜单缓存必须写在 `edge-functions/`，不能写在 `cloud-functions/`。
4. **KV 是全局变量**——使用 `await MY_KV.get(key)` 而非 `context.env.MY_KV.get(key)`。
5. **Edge Functions 运行在 V8，不是 Node.js**——禁止 `require()`，禁止使用 `Response.json()`（必须手动 `JSON.stringify`）。
6. **WebSocket 仅在 Cloud Functions Node.js 中可用**——候位推送端点必须写在 `cloud-functions/`。
7. **Middleware 只做轻量鉴权**——管理员路由（`/api/admin/*`）在 `_middleware.js` 中拦截，不要在 Cloud Functions 里重复鉴权。
8. **部署前询问站点选择**——不可自行假设中国站或全球站，必须让用户选择。
9. **不在本 Skill 内执行部署**——Step 6 完成后交接给 `edgeone-pages-deploy` Skill。
10. **破坏性操作前必须确认**——删除文件、覆盖配置前显式询问用户。

---

## 主流程

### Step 1 — 品牌 Spec 收集

读取 `references/brand-intake.md`，执行双分支：

```
用户是否提供了 PROMPT.md 或详细描述？
├─ 是 → 解析文档，提取品牌 Spec（见下方结构）
└─ 否 → 依次提问（见 references/brand-intake.md），收集后生成 Spec
```

**输出 Spec 对象**（所有后续步骤依赖此对象）：
```json
{
  "brandName": "Maison Table",
  "chineseName": "留席",
  "tagline": "每一桌，都是只为你的舞台。",
  "style": "dark-oriental",
  "primaryColor": "28 55% 52%",
  "accentColor": "355 35% 42%",
  "sessions": ["18:30", "21:00"],
  "maxGuests": 8,
  "depositPerPerson": 200,
  "menuItems": [...],
  "features": ["kv-seats", "websocket-waitlist", "admin-middleware", "geo-greeting"]
}
```

---

### Step 2 — 项目脚手架

读取 `references/project-scaffold.md`，执行：

```bash
# 1. 创建 Vite + React + TypeScript 项目
npm create vite@latest my-restaurant -- --template react-ts
cd my-restaurant

# 2. 安装核心依赖
npm install tailwindcss @tailwindcss/vite
npm install @radix-ui/react-dialog @radix-ui/react-select
npm install class-variance-authority clsx tailwind-merge lucide-react
npm install date-fns

# 3. 创建 EdgeOne 目录结构
mkdir -p edge-functions/api
mkdir -p cloud-functions/api
```

**输出**：可运行的空白项目骨架 + Tailwind 配置完成

---

### Step 3 — 前端页面构建

读取 `references/frontend-guide.md`，按 Spec 实现：

```
按 PROMPT.md 的 9 个区块顺序构建组件
├─ Navbar（毛玻璃 + 滚动变色）
├─ HeroSection（全屏背景 + 双 CTA）
├─ StatsBar（4 列数字）
├─ ChefStorySection（左图右文）
├─ SeasonalMenuSection（竖向时间轴）
├─ ReservationSection（★ 核心功能）
│   ├─ DatePicker（禁选逻辑）
│   ├─ SessionSelector（调用 /api/availability）
│   ├─ 表单提交（POST /api/reservations）
│   └─ ConfirmationCard + WaitlistCard（WebSocket hook）
├─ AmbianceGallery（Masonry + Lightbox）
├─ TestimonialsCarousel（横向滚动）
└─ FooterCTA + Footer
```

---

### Step 4 — 后端 API 实现

读取 `references/api-guide.md`，按运行时选型实现：

#### 4-A. Edge Functions（V8）— 席位查询 + 菜单 + 评价

```
edge-functions/api/
├─ menu.js           → GET /api/menu（读 KV menu:current）
├─ availability.js   → GET /api/availability（读 KV seats:{date}:{session}，附带 GEO 信息）
├─ testimonials.js   → GET /api/testimonials（读 KV testimonials）
└─ health.js         → GET /api/health
```

#### 4-B. Cloud Functions Node.js — 预约写入 + WebSocket

```
cloud-functions/api/
├─ reservations.js   → POST /api/reservations（写预约，更新 KV 席位计数）
├─ reservations/
│  └─ [code].js      → GET /api/reservations/:code（查询预约）
├─ waitlist.js       → POST /api/waitlist（加入候位队列）
└─ waitlist/
   └─ ws.js          → WS /api/waitlist/ws（候位实时推送）
```

#### 4-C. Middleware — 管理员鉴权

```
_middleware.js       → 拦截 /api/admin/* 路径，验证 Bearer Token
```

---

### Step 5 — KV Storage 配置指引

读取 `references/kv-setup.md`，引导用户：

```
1. 登录 EdgeOne Pages 控制台 → KV Storage → 点击「立即申请」
2. 创建命名空间，建议命名：RESTAURANT_KV
3. 将命名空间绑定到项目，变量名设置为：RESTAURANT_KV
4. 本地开发：执行 edgeone pages link 关联项目
5. 拉取环境变量：edgeone pages env pull
```

**KV Key 规范**（所有代码必须遵循）：

| Key | 类型 | 说明 |
|-----|------|------|
| `menu:current` | JSON string | 当季菜单数组 |
| `seats:{date}:{session}` | 数字字符串 | 已预约席位数，如 `seats:2025-05-09:18:30` |
| `testimonials` | JSON string | 评价数组 |
| `waitlist:{date}:{session}` | JSON string | 候位队列数组 |

---

### Step 6 — 本地验证

```bash
# 启动本地开发（EdgeOne 运行时）
edgeone pages link   # 关联项目（KV 访问必需）
edgeone pages dev    # 服务在 http://localhost:8088/

# 验证清单
curl http://localhost:8088/api/health          # → {"ok":true}
curl http://localhost:8088/api/menu            # → 菜单数组
curl "http://localhost:8088/api/availability?date=2025-05-09&session=18:30"
# 测试预约提交
curl -X POST http://localhost:8088/api/reservations \
  -H "Content-Type: application/json" \
  -d '{"name":"测试","phone":"13800000000","date":"2025-05-09","session":"18:30","guests":2}'
# 测试 Middleware 鉴权
curl http://localhost:8088/api/admin/seats     # → 401 Unauthorized
curl -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8088/api/admin/seats  # → 200
# 测试 WebSocket（需安装 wscat）
wscat -c ws://localhost:8088/api/waitlist/ws
```

验证通过后，进入 Step 7。

---

### Step 7 — 交接部署

```
检查 edgeone-pages-deploy Skill 是否已安装
├─ 已安装 → 告知用户："前端和 API 均已就绪，现在交接给部署流程"
│           → 触发语："deploy my restaurant site to EdgeOne Pages"
└─ 未安装 → 提示三个选项：
    A. 安装 deploy skill：npx skills add TencentEdgeOne/edgeone-pages-skills
    B. 手动部署：edgeone pages deploy（引导用户自行执行）
    C. 暂缓部署：保存进度，稍后处理
```

---

## 参考文件路由表

| Step | 读取文件 |
|------|---------|
| 1 — 品牌收集 | `references/brand-intake.md` |
| 2 — 脚手架 | `references/project-scaffold.md` |
| 3 — 前端构建 | `references/frontend-guide.md` |
| 4 — 后端 API | `references/api-guide.md` |
| 5 — KV 配置 | `references/kv-setup.md` |

---

## 快速参考

| 项目 | 值 |
|------|-----|
| 本地开发命令 | `edgeone pages dev` |
| 开发端口 | `http://localhost:8088` |
| Edge Functions 目录 | `edge-functions/api/` |
| Cloud Functions 目录 | `cloud-functions/api/` |
| Middleware 文件 | `_middleware.js`（项目根目录） |
| KV 变量名 | `RESTAURANT_KV`（控制台绑定） |
| 部署交接触发语 | `"deploy my restaurant site to EdgeOne Pages"` |
