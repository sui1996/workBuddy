# 项目脚手架搭建指南

## 概述

本文档覆盖从零创建餐厅预约网站项目骨架的完整步骤，
包括：Vite + React 初始化、Tailwind 配置、EdgeOne 目录结构、依赖安装。

---

## 第一步：创建 Vite 项目

```bash
npm create vite@latest my-restaurant -- --template react-ts
cd my-restaurant
npm install
```

> 将 `my-restaurant` 替换为用户提供的项目名，或使用品牌英文名的小写连字符格式，如 `maison-table`。

---

## 第二步：安装核心依赖

```bash
# Tailwind CSS（Vite 插件方式）
npm install tailwindcss @tailwindcss/vite

# shadcn/ui 基础（Radix UI 原语）
npm install @radix-ui/react-dialog @radix-ui/react-select @radix-ui/react-slot
npm install @radix-ui/react-separator @radix-ui/react-scroll-area

# 工具类
npm install class-variance-authority clsx tailwind-merge lucide-react

# 日期处理（日历选择器）
npm install date-fns react-day-picker

# HTTP 请求（前端调用 API）
npm install axios

# WebSocket（候位实时通知）
# 使用浏览器原生 WebSocket API，无需额外安装

# Cloud Functions 依赖（nanoid 生成预约码）
npm install nanoid
```

---

## 第三步：配置 Tailwind CSS

**`vite.config.ts`**：
```typescript
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: { '@': '/src' }
  }
});
```

**`src/index.css`**（替换全部内容）：
```css
@import "tailwindcss";

@layer base {
  :root {
    --background: 24 15% 7%;
    --foreground: 35 22% 91%;
    --primary: 28 55% 52%;
    --primary-foreground: 24 15% 7%;
    --accent: 355 35% 42%;
    --muted: 24 10% 14%;
    --muted-foreground: 35 12% 60%;
    --border: 35 20% 80%;
    --card: 24 12% 11%;
    --radius: 2px;
  }

  * { border-color: hsl(var(--border) / 0.12); }

  body {
    background-color: hsl(var(--background));
    color: hsl(var(--foreground));
    font-family: 'Noto Sans SC', 'Cormorant Garamond', serif;
    /* 纸纹颗粒感 */
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  }
}

/* 字体加载 */
@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&family=Cormorant+Garamond:ital,wght@0,400;0,500;1,400&family=Noto+Sans+SC:wght@300;400&display=swap');
```

---

## 第四步：创建 EdgeOne 目录结构

```bash
# Edge Functions（V8 运行时，轻量 API + KV）
mkdir -p edge-functions/api

# Cloud Functions（Node.js，预约写入 + WebSocket）
mkdir -p cloud-functions/api/reservations
mkdir -p cloud-functions/api/waitlist

# Middleware（管理员鉴权，放在项目根目录）
touch _middleware.js
```

**最终目录结构**：
```
my-restaurant/
├── src/
│   ├── components/
│   │   ├── Navbar.tsx
│   │   ├── HeroSection.tsx
│   │   ├── StatsBar.tsx
│   │   ├── ChefStorySection.tsx
│   │   ├── SeasonalMenuSection.tsx
│   │   ├── ReservationSection.tsx
│   │   │   ├── DatePicker.tsx
│   │   │   ├── SessionSelector.tsx
│   │   │   ├── GuestStepper.tsx
│   │   │   └── ConfirmationCard.tsx
│   │   ├── AmbianceGallery.tsx
│   │   ├── TestimonialsCarousel.tsx
│   │   ├── FooterCTA.tsx
│   │   └── Footer.tsx
│   ├── hooks/
│   │   ├── useAvailability.ts    # 席位实时查询
│   │   └── useWaitlistWS.ts      # WebSocket 候位 hook
│   ├── lib/
│   │   └── utils.ts              # cn() 工具函数
│   ├── types/
│   │   └── index.ts              # 共享 TypeScript 类型
│   ├── App.tsx
│   └── main.tsx
│
├── edge-functions/
│   └── api/
│       ├── health.js
│       ├── menu.js
│       ├── availability.js
│       └── testimonials.js
│
├── cloud-functions/
│   └── api/
│       ├── reservations.js
│       ├── reservations/
│       │   └── [code].js
│       ├── waitlist.js
│       └── waitlist/
│           └── ws.js
│
├── _middleware.js               # 管理员路由鉴权
├── package.json
├── vite.config.ts
├── tsconfig.json
└── edgeone.json                 # EdgeOne 项目配置（link 后自动生成）
```

---

## 第五步：共享 TypeScript 类型

**`src/types/index.ts`**：
```typescript
export interface MenuItem {
  course: '前菜' | '主菜' | '甜品';
  nameCN: string;
  nameEN: string;
  tags: string[];
  description: string;
}

export interface Availability {
  date: string;
  session: string;
  remaining: number;
  booked: number;
  available: boolean;
  geo: { country: string; greeting: string };
}

export interface ReservationPayload {
  name: string;
  phone: string;
  date: string;         // YYYY-MM-DD
  session: string;      // HH:MM
  guests: number;
  notes?: string;
}

export interface ReservationConfirmation {
  code: string;         // MT-YYYYMMDD-XXXX
  status: 'confirmed' | 'waitlisted';
  date: string;
  session: string;
  guests: number;
  depositAmount: number;
}

export interface WaitlistEntry {
  code: string;
  position: number;
  message: string;
  estimatedWait: string;
}

export interface Testimonial {
  id: number;
  content: string;
  author: string;
  date: string;
  stars: number;
}
```

---

## 第六步：工具函数

**`src/lib/utils.ts`**：
```typescript
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// 格式化日期显示
export function formatDate(dateStr: string): string {
  const date = new Date(dateStr);
  return date.toLocaleDateString('zh-CN', { year: 'numeric', month: 'long', day: 'numeric', weekday: 'long' });
}

// 手机号脱敏
export function maskPhone(phone: string): string {
  return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
}
```

---

## 本地开发启动

```bash
# 方式 1：纯前端开发（无 Edge Functions）
npm run dev       # http://localhost:5173

# 方式 2：完整 EdgeOne 运行时（含 Edge Functions + Cloud Functions + Middleware）
edgeone pages link   # 关联远程项目（首次执行）
edgeone pages dev    # http://localhost:8088
```

> ⚠️ 注意：`edgeone pages dev` 不能配置为 `package.json` 的 `devCommand`，
> 否则会导致无限递归。前端 HMR 开发用 `npm run dev`，完整 API 测试用 `edgeone pages dev`。
