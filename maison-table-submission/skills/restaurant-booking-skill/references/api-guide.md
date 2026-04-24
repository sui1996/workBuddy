# 后端 API 编写指南

## 概述

本文档覆盖餐厅预约网站所需的所有后端接口实现，
按 EdgeOne Pages 运行时选型分为三层：
- **Layer A**：Edge Functions（V8）— 高频读取、席位查询、GEO
- **Layer B**：Cloud Functions Node.js — 预约写入、WebSocket 候位
- **Layer C**：Middleware — 管理员路由鉴权

---

## ⛔ 运行时硬性规则（必须遵守）

| 规则 | 说明 |
|------|------|
| Edge Functions 是 V8，不是 Node.js | 禁止 `require()`、禁止 `fs`/`path`/`http` 等 Node 内置模块 |
| 禁止 `Response.json()` | V8 运行时不支持，必须手动 `JSON.stringify` |
| KV 是全局变量 | `await RESTAURANT_KV.get(key)` ✅ / `context.env.RESTAURANT_KV` ❌ |
| KV 仅在 Edge Functions 可用 | Cloud Functions 中不可访问 KV |
| WebSocket 仅在 Cloud Functions Node.js | Edge Functions 不支持 WebSocket |

---

## Layer A — Edge Functions（V8 运行时）

### A-1. `/api/health`

```javascript
// edge-functions/api/health.js
export async function onRequest(context) {
  return new Response(
    JSON.stringify({ ok: true, ts: Date.now() }),
    { headers: { 'Content-Type': 'application/json' } }
  );
}
```

---

### A-2. `/api/menu` — 读取当季菜单（含 KV 缓存）

```javascript
// edge-functions/api/menu.js
export async function onRequest(context) {
  try {
    // KV 是全局变量，变量名 = 控制台绑定时设置的名称
    const cached = await RESTAURANT_KV.get('menu:current', 'json');

    const menu = cached ?? [
      {
        course: '前菜',
        nameCN: '碳烤时蔬配手制白松露酱',
        nameEN: 'Charred Seasonal Vegetables with White Truffle Cream',
        tags: ['时蔬', '白松露', '炭烤'],
        description: '大地的苦，被奶油轻轻驯服。'
      },
      {
        course: '主菜',
        nameCN: '和牛短肋配发酵黑蒜汁',
        nameEN: 'Wagyu Short Rib with Fermented Black Garlic Jus',
        tags: ['和牛', '黑蒜', '慢煮'],
        description: '72 小时的等待，换来入口即化的一刻。'
      },
      {
        course: '甜品',
        nameCN: '山楂玫瑰冻配手工米麻薯',
        nameEN: 'Hawthorn Rose Jelly with Handmade Mochi',
        tags: ['山楂', '玫瑰', '无麸质可选'],
        description: '记忆里外婆院子里的酸甜。'
      }
    ];

    return new Response(JSON.stringify({ menu }), {
      headers: { 'Content-Type': 'application/json', 'Cache-Control': 'public, max-age=3600' }
    });
  } catch (e) {
    return new Response(JSON.stringify({ error: 'Failed to fetch menu' }), {
      status: 500,
      headers: { 'Content-Type': 'application/json' }
    });
  }
}
```

---

### A-3. `/api/availability` — 席位查询 + GEO 信息

```javascript
// edge-functions/api/availability.js
export async function onRequest(context) {
  const url = new URL(context.request.url);
  const date = url.searchParams.get('date');      // 格式：2025-05-09
  const session = url.searchParams.get('session'); // 格式：18:30

  if (!date || !session) {
    return new Response(JSON.stringify({ error: 'date and session are required' }), {
      status: 400,
      headers: { 'Content-Type': 'application/json' }
    });
  }

  const MAX_SEATS = 14; // 每场最大席位数
  const kvKey = `seats:${date}:${session}`;

  // 读取已预约人数
  const bookedRaw = await RESTAURANT_KV.get(kvKey);
  const booked = bookedRaw ? parseInt(bookedRaw, 10) : 0;
  const remaining = Math.max(0, MAX_SEATS - booked);

  // 读取 GEO 信息（EdgeOne 特有能力）
  const geo = context.request.eo?.geo ?? {};
  const country = geo.country ?? 'Unknown';

  // 根据地区返回不同提示文案
  const geoGreeting = country === 'CN'
    ? '欢迎从中国大陆访问，预约确认短信将发送至您的手机。'
    : 'Welcome! Confirmation will be sent to your email.';

  return new Response(
    JSON.stringify({
      date,
      session,
      remaining,
      booked,
      available: remaining > 0,
      geo: { country, greeting: geoGreeting }
    }),
    { headers: { 'Content-Type': 'application/json' } }
  );
}
```

---

### A-4. `/api/testimonials` — 读取评价

```javascript
// edge-functions/api/testimonials.js
export async function onRequest(context) {
  const cached = await RESTAURANT_KV.get('testimonials', 'json');

  const testimonials = cached ?? [
    { id: 1, content: '每一道菜都是惊喜，主厨居然在开席前问了我们的口味偏好，太用心了。', author: '张女士', date: '2025-03-15', stars: 5 },
    { id: 2, content: '整个空间很安静，两个人的晚餐，像包场了整个夜晚。', author: '李先生', date: '2025-04-02', stars: 5 },
    { id: 3, content: 'The wagyu was extraordinary. Best private dining experience in Shanghai.', author: 'Sarah M.', date: '2025-04-18', stars: 5 },
    { id: 4, content: '纪念日来这里，主厨特意准备了一道我们家乡的风味作为惊喜，感动到哭。', author: '王女士', date: '2025-04-20', stars: 5 }
  ];

  return new Response(JSON.stringify({ testimonials }), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

---

## Layer B — Cloud Functions Node.js

### B-1. `/api/reservations` — 预约提交

```javascript
// cloud-functions/api/reservations.js
import { nanoid } from 'nanoid';

function generateCode(date) {
  const d = date.replace(/-/g, '');
  return `MT-${d}-${nanoid(4).toUpperCase()}`;
}

export async function onRequestPost(context) {
  const body = await context.request.json();
  const { name, phone, date, session, guests, notes } = body;

  // 基础校验
  if (!name || !phone || !date || !session || !guests) {
    return Response.json({ error: '缺少必填字段' }, { status: 400 });
  }
  if (guests < 1 || guests > 8) {
    return Response.json({ error: '用餐人数须在 1-8 之间' }, { status: 400 });
  }

  const code = generateCode(date);
  const depositAmount = guests * 200;

  const reservation = {
    code,
    name,
    phone: phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2'), // 脱敏
    date,
    session,
    guests,
    notes: notes ?? '',
    depositAmount,
    status: 'confirmed',
    createdAt: new Date().toISOString()
  };

  // 实际生产应写入数据库；示例使用内存存储（仅演示）
  // 更新席位计数的逻辑应通过调用 Edge Function 内部端点实现，
  // 或在部署后在控制台手动初始化 KV 数据。
  console.log('[Reservation Created]', reservation);

  return Response.json({ ...reservation }, { status: 201 });
}
```

---

### B-2. `/api/waitlist` — 加入候位队列

```javascript
// cloud-functions/api/waitlist.js
import { nanoid } from 'nanoid';

export async function onRequestPost(context) {
  const body = await context.request.json();
  const { name, phone, date, session, guests } = body;

  if (!name || !phone || !date || !session || !guests) {
    return Response.json({ error: '缺少必填字段' }, { status: 400 });
  }

  const waitCode = `MT-${date.replace(/-/g, '')}-W${nanoid(3).toUpperCase()}`;
  // 实际场景应读写持久化队列（如数据库或 Redis）
  const position = Math.floor(Math.random() * 3) + 1; // 演示用随机位置

  return Response.json({
    code: waitCode,
    position,
    message: `已加入候位队列，当前第 ${position} 位`,
    estimatedWait: `约 ${position * 45} 分钟`
  }, { status: 202 });
}
```

---

### B-3. `/api/waitlist/ws` — WebSocket 候位推送

```javascript
// cloud-functions/api/waitlist/ws.js
export function onRequestGet(context) {
  const { request } = context;

  if (request.headers.get('Upgrade') !== 'websocket') {
    return new Response('Expected WebSocket upgrade', { status: 426 });
  }

  const { socket, response } = new WebSocketPair();

  socket.addEventListener('open', () => {
    // 立即发送欢迎消息
    socket.send(JSON.stringify({
      type: 'connected',
      message: '候位系统已连接，实时更新中...'
    }));
  });

  socket.addEventListener('message', (event) => {
    try {
      const data = JSON.parse(event.data);
      // 客户端发送候位码，服务端返回当前位置
      if (data.type === 'subscribe' && data.code) {
        socket.send(JSON.stringify({
          type: 'waitlist_update',
          code: data.code,
          position: 1, // 实际应查询队列
          estimatedWait: '约 45 分钟'
        }));
      }
    } catch {
      socket.send(JSON.stringify({ type: 'error', message: '无效消息格式' }));
    }
  });

  // 每 30 秒广播队列状态
  const interval = setInterval(() => {
    if (socket.readyState === WebSocket.OPEN) {
      socket.send(JSON.stringify({
        type: 'heartbeat',
        ts: Date.now()
      }));
    } else {
      clearInterval(interval);
    }
  }, 30000);

  socket.addEventListener('close', () => clearInterval(interval));

  return response;
}
```

---

## Layer C — Middleware（管理员鉴权）

```javascript
// _middleware.js（项目根目录）
export async function onRequest(context) {
  const { request, next, env } = context;
  const url = new URL(request.url);

  // 只拦截 /api/admin/* 路径
  if (!url.pathname.startsWith('/api/admin/')) {
    return next();
  }

  const authHeader = request.headers.get('Authorization') ?? '';
  const token = authHeader.replace('Bearer ', '').trim();
  const adminToken = env.ADMIN_TOKEN;

  if (!adminToken || token !== adminToken) {
    return new Response(
      JSON.stringify({ error: 'Unauthorized', message: '需要管理员权限' }),
      {
        status: 401,
        headers: { 'Content-Type': 'application/json' }
      }
    );
  }

  return next();
}
```

**环境变量配置**：
在 EdgeOne Pages 控制台 → 项目设置 → 环境变量，添加：
```
ADMIN_TOKEN = <your-secret-token>
```

---

## API 错误处理规范

所有接口统一错误格式：
```json
{
  "error": "错误类型（英文）",
  "message": "用户可读的错误描述（中文）"
}
```

| HTTP 状态码 | 含义 |
|------------|------|
| 200 | 成功 |
| 201 | 创建成功（预约 / 候位） |
| 202 | 已接受（进入候位队列） |
| 400 | 请求参数错误 |
| 401 | 未授权（管理员接口） |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |
