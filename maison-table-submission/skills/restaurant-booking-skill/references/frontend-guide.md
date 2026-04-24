# 前端构建指南

## 概述

本文档覆盖餐厅预约网站全部 9 个前端区块的实现规范，重点是预约核心功能区的交互逻辑。
组件开发请严格遵循 PROMPT.md 中的布局规则、品牌色彩和字体规范。

---

## 核心交互 Hook

### useAvailability — 席位实时查询

```typescript
// src/hooks/useAvailability.ts
import { useState, useEffect, useCallback } from 'react';
import axios from 'axios';
import type { Availability } from '@/types';

export function useAvailability(date: string, session: string) {
  const [data, setData] = useState<Availability | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const fetchAvailability = useCallback(async () => {
    if (!date || !session) return;
    setLoading(true);
    setError(null);
    try {
      const res = await axios.get('/api/availability', {
        params: { date, session }
      });
      setData(res.data);
    } catch {
      setError('查询席位失败，请重试');
    } finally {
      setLoading(false);
    }
  }, [date, session]);

  useEffect(() => { fetchAvailability(); }, [fetchAvailability]);

  return { data, loading, error, refetch: fetchAvailability };
}
```

### useWaitlistWS — WebSocket 候位

```typescript
// src/hooks/useWaitlistWS.ts
import { useEffect, useRef, useState } from 'react';
import type { WaitlistEntry } from '@/types';

export function useWaitlistWS(waitCode: string | null) {
  const [status, setStatus] = useState<WaitlistEntry | null>(null);
  const [connected, setConnected] = useState(false);
  const wsRef = useRef<WebSocket | null>(null);

  useEffect(() => {
    if (!waitCode) return;

    const protocol = window.location.protocol === 'https:' ? 'wss:' : 'ws:';
    const host = window.location.host;
    const ws = new WebSocket(`${protocol}//${host}/api/waitlist/ws`);
    wsRef.current = ws;

    ws.addEventListener('open', () => {
      setConnected(true);
      ws.send(JSON.stringify({ type: 'subscribe', code: waitCode }));
    });

    ws.addEventListener('message', (event) => {
      try {
        const data = JSON.parse(event.data);
        if (data.type === 'waitlist_update' && data.code === waitCode) {
          setStatus(data);
        }
      } catch {}
    });

    ws.addEventListener('close', () => setConnected(false));
    ws.addEventListener('error', () => setConnected(false));

    return () => ws.close();
  }, [waitCode]);

  return { status, connected };
}
```

---

## 预约核心区块实现

### ReservationSection — 预约表单

```tsx
// src/components/ReservationSection/index.tsx
import { useState } from 'react';
import axios from 'axios';
import { DatePicker } from './DatePicker';
import { SessionSelector } from './SessionSelector';
import { GuestStepper } from './GuestStepper';
import { ConfirmationCard } from './ConfirmationCard';
import { useAvailability } from '@/hooks/useAvailability';
import { useWaitlistWS } from '@/hooks/useWaitlistWS';
import type { ReservationPayload, ReservationConfirmation, WaitlistEntry } from '@/types';

export function ReservationSection() {
  const [name, setName] = useState('');
  const [phone, setPhone] = useState('');
  const [date, setDate] = useState('');
  const [session, setSession] = useState('');
  const [guests, setGuests] = useState(2);
  const [notes, setNotes] = useState('');
  const [submitting, setSubmitting] = useState(false);
  const [confirmed, setConfirmed] = useState<ReservationConfirmation | null>(null);
  const [waitlist, setWaitlist] = useState<WaitlistEntry | null>(null);
  const [error, setError] = useState('');

  const { data: avail, loading: availLoading } = useAvailability(date, session);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!name || !phone || !date || !session) {
      setError('请填写所有必填项');
      return;
    }
    if (!/^1[3-9]\d{9}$/.test(phone)) {
      setError('请输入有效的手机号码');
      return;
    }

    setSubmitting(true);
    setError('');

    try {
      const payload: ReservationPayload = { name, phone, date, session, guests, notes };
      const res = await axios.post('/api/reservations', payload);
      if (res.data.status === 'confirmed') setConfirmed(res.data);
      else if (res.data.status === 'waitlisted') setWaitlist(res.data);
    } catch (err: any) {
      setError(err?.response?.data?.message ?? '预约失败，请重试');
    } finally {
      setSubmitting(false);
    }
  };

  useWaitlistWS(waitlist?.code ?? null);

  if (confirmed) return <ConfirmationCard reservation={confirmed} />;

  return (
    <section id="reservation" className="py-20 md:py-28">
      <div className="max-w-[1200px] mx-auto px-5 md:px-10 lg:px-20">
        <div className="grid md:grid-cols-5 gap-10">
          {/* 左侧信息 */}
          <div className="md:col-span-2">
            <h2 className="font-serif text-3xl md:text-4xl text-[hsl(var(--foreground))] mb-4">
              预约一桌属于你的晚餐
            </h2>
            <p className="text-[hsl(var(--muted-foreground))] mb-6">
              周四至周日，18:30 / 21:00 两场
            </p>
            <ul className="space-y-2 text-sm">
              {[
                '每桌最多 8 位',
                '需支付 ¥200/位定金（到店抵扣）',
                '取消请提前 48 小时'
              ].map((item) => (
                <li key={item} className="flex items-start gap-2">
                  <span className="mt-1 w-1.5 h-1.5 rounded-full bg-[hsl(var(--accent))] flex-shrink-0" />
                  <span>{item}</span>
                </li>
              ))}
            </ul>
            {avail && (
              <div className="mt-6 p-4 bg-[hsl(var(--card))] rounded-sm border border-white/10">
                <p className="text-sm text-[hsl(var(--muted-foreground))]">
                  {date} {session} 场
                </p>
                <p className="text-2xl font-serif text-[hsl(var(--primary))]">
                  {avail.remaining} 席 / 14 席空余
                </p>
                {avail.remaining === 0 && (
                  <p className="text-sm text-[hsl(var(--accent))] mt-1">
                    本场已满，建议加入候位队列
                  </p>
                )}
              </div>
            )}
          </div>

          {/* 右侧表单 */}
          <form onSubmit={handleSubmit} className="md:col-span-3 space-y-5">
            <div className="grid sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-sm mb-1 text-[hsl(var(--muted-foreground))]">姓名 *</label>
                <input
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  placeholder="您的姓名"
                  className="w-full px-4 py-3 bg-[hsl(var(--card))] border border-white/10 rounded-sm text-[hsl(var(--foreground))] focus:outline-none focus:ring-1 focus:ring-[hsl(var(--primary))] transition-colors"
                />
              </div>
              <div>
                <label className="block text-sm mb-1 text-[hsl(var(--muted-foreground))]">手机号 *</label>
                <input
                  value={phone}
                  onChange={(e) => setPhone(e.target.value)}
                  placeholder="138****8888"
                  className="w-full px-4 py-3 bg-[hsl(var(--card))] border border-white/10 rounded-sm text-[hsl(var(--foreground))] focus:outline-none focus:ring-1 focus:ring-[hsl(var(--primary))] transition-colors"
                />
              </div>
            </div>

            <div className="grid sm:grid-cols-2 gap-4">
              <div>
                <label className="block text-sm mb-1 text-[hsl(var(--muted-foreground))]">用餐日期 *</label>
                <DatePicker
                  value={date}
                  onChange={(d) => { setDate(d); setSession(''); }}
                  disabledDays={[{ dayOfWeek: [0, 1, 2, 3] }]}
                />
              </div>
              <div>
                <label className="block text-sm mb-1 text-[hsl(var(--muted-foreground))]">用餐人数 *</label>
                <GuestStepper value={guests} onChange={setGuests} max={8} />
              </div>
            </div>

            <div>
              <label className="block text-sm mb-2 text-[hsl(var(--muted-foreground))]">用餐场次 *</label>
              <SessionSelector
                date={date}
                value={session}
                onChange={setSession}
                loading={availLoading}
              />
            </div>

            <div>
              <label className="block text-sm mb-1 text-[hsl(var(--muted-foreground))]">特殊需求</label>
              <textarea
                value={notes}
                onChange={(e) => setNotes(e.target.value)}
                placeholder="如过敏原、纪念日布置、忌口等"
                rows={3}
                className="w-full px-4 py-3 bg-[hsl(var(--card))] border border-white/10 rounded-sm text-[hsl(var(--foreground))] focus:outline-none focus:ring-1 focus:ring-[hsl(var(--primary))] transition-colors resize-none"
              />
            </div>

            {error && <p className="text-sm text-[hsl(var(--accent))]">{error}</p>}

            <button
              type="submit"
              disabled={submitting}
              className="w-full py-4 border border-[hsl(var(--primary))] text-[hsl(var(--primary))] rounded-sm font-medium tracking-wider uppercase text-sm hover:bg-[hsl(var(--primary))] hover:text-[hsl(var(--primary-foreground))] transition-colors disabled:opacity-50 disabled:cursor-not-allowed"
            >
              {submitting ? '提交中…' : '确认预约'}
            </button>

            {waitlist && (
              <div className="p-4 bg-[hsl(var(--card))] border border-white/10 rounded-sm">
                <p className="text-[hsl(var(--primary))] font-serif text-lg">
                  候位第 {waitlist.position} 位
                </p>
                <p className="text-sm text-[hsl(var(--muted-foreground))] mt-1">
                  {waitlist.message} · {waitlist.estimatedWait}
                </p>
              </div>
            )}
          </form>
        </div>
      </div>
    </section>
  );
}
```

---

## 其余区块快速规范

| 区块 | 关键实现点 |
|------|-----------|
| **Navbar** | 滚动 80px 后背景渐变；移动端 hamburger 菜单 |
| **HeroSection** | `min-h-screen`；背景视频/图片 + gradient 叠加；双 CTA |
| **StatsBar** | 4 列 Grid；数字 primary 色，说明 muted-foreground |
| **ChefStorySection** | 左图右文；图片 `aspect-[3/4]` 带 ring 边框 |
| **SeasonalMenuSection** | 竖向时间轴；数据从 `/api/menu` 动态获取 |
| **AmbianceGallery** | CSS Grid Masonry；hover 显示文字遮罩；Lightbox |
| **TestimonialsCarousel** | `overflow-x-auto snap-x`；无过渡动画，仅 snap |
| **FooterCTA** | `/api/availability` 动态显示剩余席位数 |

---

## 响应式断点检查

| 断点 | 宽度 | 检查重点 |
|------|------|---------|
| Mobile | 390px | 单列布局、触摸交互、CTA 按钮大小 |
| Tablet | 768px | 2 列网格切换、表单字段布局 |
| Laptop | 1024px | 完整 9 区块布局 |
| Desktop | 1440px | 最大宽度 1200px，内容居中 |

---

## API 数据绑定规则

| 区块 | API 端点 | 方式 |
|------|---------|------|
| 本季菜单 | `/api/menu` | GET |
| 席位查询 | `/api/availability` | GET |
| 预约提交 | `/api/reservations` | POST |
| 候位加入 | `/api/waitlist` | POST |
| 候位实时 | `/api/waitlist/ws` | WebSocket |
| 用户评价 | `/api/testimonials` | GET |

**禁止在组件内硬编码动态内容。**
