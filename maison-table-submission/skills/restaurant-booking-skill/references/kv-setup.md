# KV Storage 配置指南

## 概述

EdgeOne Pages KV Storage 是一个边缘键值数据库，**仅在 Edge Functions 中可用**。
本餐厅预约系统使用 KV 缓存以下数据：
- 当季菜单（`menu:current`）
- 席位占用数（`seats:{date}:{session}`）
- 用户评价（`testimonials`）
- 候位队列（`waitlist:{date}:{session}`）

---

## 控制台配置步骤

### 1. 申请开通 KV Storage

```
登录 EdgeOne Pages 控制台
→ 左侧菜单：KV Storage
→ 点击「立即申请」
→ 免费版：1 GB 存储空间，10 个命名空间
```

### 2. 创建命名空间

```
控制台 → KV Storage → 「创建命名空间」
命名空间名称：RESTAURANT_KV（建议使用此名称与示例代码保持一致）
```

### 3. 绑定到项目

```
控制台 → 你的项目 → 设置 → KV Storage
→ 点击「绑定命名空间」
→ 选择 RESTAURANT_KV
→ 变量名（重要！）：RESTAURANT_KV
   （这个变量名就是代码中使用的全局变量名）
→ 保存
```

### 4. 本地开发关联

```bash
# 关联远程项目（必须执行，否则本地无法访问 KV）
edgeone pages link

# 拉取远程环境变量到本地
edgeone pages env pull
```

---

## 代码使用规范

### ✅ 正确用法

```javascript
// KV 是全局变量，直接使用绑定时设置的变量名
const menu = await RESTAURANT_KV.get('menu:current', 'json');
await RESTAURANT_KV.put('seats:2025-05-09:18:30', '3');
```

### ❌ 错误用法

```javascript
// 错误：KV 不在 context.env 中
const kv = context.env.RESTAURANT_KV;  // undefined！

// 错误：需要加 await
const menu = RESTAURANT_KV.get('menu:current');  // 返回 Promise，不是值
```

---

## Key 命名规范

| Key 格式 | 示例 | 说明 |
|---------|------|------|
| `menu:current` | `menu:current` | 当季菜单（JSON 数组） |
| `seats:{date}:{session}` | `seats:2025-05-09:18:30` | 已预约人数（数字字符串） |
| `testimonials` | `testimonials` | 评价列表（JSON 数组） |
| `waitlist:{date}:{session}` | `waitlist:2025-05-09:18:30` | 候位队列（JSON 数组） |

---

## 初始化数据（上线前手动写入）

部署后，在控制台 KV Storage 页面手动写入初始数据：

**Key**: `menu:current`  
**Value**:
```json
[{"course":"前菜","nameCN":"碳烤时蔬配手制白松露酱","nameEN":"Charred Seasonal Vegetables with White Truffle Cream","tags":["时蔬","白松露","炭烤"],"description":"大地的苦，被奶油轻轻驯服。"},{"course":"主菜","nameCN":"和牛短肋配发酵黑蒜汁","nameEN":"Wagyu Short Rib with Fermented Black Garlic Jus","tags":["和牛","黑蒜","慢煮"],"description":"72小时的等待，换来入口即化的一刻。"},{"course":"甜品","nameCN":"山楂玫瑰冻配手工米麻薯","nameEN":"Hawthorn Rose Jelly with Handmade Mochi","tags":["山楂","玫瑰","无麸质可选"],"description":"记忆里外婆院子里的酸甜。"}]
```

**Key**: `testimonials`  
**Value**:
```json
[{"id":1,"content":"每一道菜都是惊喜，主厨居然在开席前问了我们的口味偏好，太用心了。","author":"张女士","date":"2025-03-15","stars":5},{"id":2,"content":"整个空间很安静，两个人的晚餐，像包场了整个夜晚。","author":"李先生","date":"2025-04-02","stars":5},{"id":3,"content":"The wagyu was extraordinary. Best private dining experience in Shanghai.","author":"Sarah M.","date":"2025-04-18","stars":5},{"id":4,"content":"纪念日来这里，主厨特意准备了一道我们家乡的风味作为惊喜，感动到哭。","author":"王女士","date":"2025-04-20","stars":5}]
```

---

## 使用限制

| 资源 | 限制 |
|------|------|
| 存储空间（免费版） | 1 GB |
| 键长度 | ≤ 512 字节 |
| 值大小 | ≤ 25 MB |
| 命名空间数量 | 10 个/账户 |
| 一致性模型 | 最终一致性（≤ 60s 全球同步） |
| 支持运行时 | **仅 Edge Functions** |

---

## 常见问题排查

| 问题 | 原因 | 解决方法 |
|------|------|---------|
| `ReferenceError: RESTAURANT_KV is not defined` | KV 未绑定到项目 | 控制台 → 项目设置 → 绑定 KV 命名空间 |
| 本地 `edgeone pages dev` 无法访问 KV | 未关联项目 | 执行 `edgeone pages link` |
| Cloud Function 中 KV 报错 | KV 不支持 Node.js 运行时 | 将 KV 操作移至 Edge Functions |
| 写入后读取不到最新值 | KV 最终一致性，最长 60s 同步 | 等待同步，或在同一边缘节点读写 |
