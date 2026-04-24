# Maison Table「留席」— WorkBuddy × Tencent EdgeOne AI Prompts × Skills 挑战赛参赛作品

## 作品概述

| 项目 | 内容 |
|------|------|
| **参赛赛道** | Prompt + Skill 双赛道 |
| **品牌名** | Maison Table（留席） |
| **类型** | 沉浸式私厨预约餐厅全栈网站 |
| **技术栈** | React + Vite + TypeScript + Tailwind CSS + shadcn/ui |
| **平台能力** | Edge Functions · KV Storage · Cloud Functions (Node.js) · WebSocket · Middleware · EdgeOne CDN 部署 |

---

## 文件结构

```
maison-table-submission/
├── README.md

├── prompts/                               # 【Prompt 赛道】
│   └── maison-table-restaurant/
│       └── PROMPT.md                      # 建站提示词（完整规格文档）

└── skills/                                # 【Skill 赛道】
    └── restaurant-booking-skill/
        ├── SKILL.md                       # Skill 入口（决策树 + 流程路由）
        └── references/                     # 按需加载的详细参考文档
            ├── brand-intake.md             # 品牌信息收集问卷
            ├── project-scaffold.md        # 脚手架搭建 + 目录结构
            ├── frontend-guide.md          # React 组件规范 + 预约表单逻辑
            ├── api-guide.md               # Edge/Cloud Functions 完整实现
            └── kv-setup.md               # KV Storage 控制台配置 + Key 规范
```

---

## 创意说明

### 为什么选这个方向

餐厅预约是一个**足够真实、足够复杂**的场景：
- 有静态内容（菜单、品牌故事）→ 对应 Edge Functions + KV
- 有动态预约逻辑（表单验证、冲突检测）→ 对应 Cloud Functions Node.js
- 有实时需求（候位队列状态）→ 对应 WebSocket
- 有安全需求（管理后台）→ 对应 Middleware

用 EdgeOne Pages 全套能力覆盖一个垂直场景，既能充分展示平台能力，又有实用价值。

### 设计理念

**"东方克制美学"**：
- 墨炭黑底 + 琥珀金主色 + 朱砂红点缀
- 宣纸质感背景、手写虚线、方正小圆角
- 零霓虹、零渐变色块、零现代 SaaS 风格
- 每一屏只传递 1~2 个核心信息——仪式感优先于信息密度

### 技术亮点

| 亮点 | 实现方式 |
|------|---------|
| 席位实时查询 | Edge Functions + KV Storage，`/api/availability` 返回剩余席位数 |
| GEO 自适应文案 | Edge Functions 读取 `context.request.eo.geo`，大陆/海外返回不同提示 |
| 候位实时通知 | Cloud Functions Node.js + WebSocket，30s 心跳推送队列状态 |
| 预约防冲突 | POST `/api/reservations` 时写入 KV，更新 `seats:{date}:{session}` |
| 管理后台鉴权 | `_middleware.js` 拦截 `/api/admin/*`，验证 Bearer Token |
| 无缝交接 | Skill 完成后自动交接 `edgeone-pages-deploy`，无需用户手动操作 |

---

## 使用方式

### 使用 Prompt（Prompt 赛道）

将 `prompts/maison-table-restaurant/PROMPT.md` 的内容粘贴给 AI 编程工具，
AI 将根据 Prompt 生成完整的 Maison Table 网站（含前端页面 + 后端 API）。

### 使用 Skill（Skill 赛道）

安装到 WorkBuddy 后，触发词包括：
> "餐厅预约"、"咖啡馆网站"、"私厨网站"、"在线订座"、
> "build a restaurant site"、"make a booking website"、"reservation system"

AI 将执行完整的 7 步流程：品牌收集 → 脚手架 → 前端 → 后端 → KV 配置 → 本地验证 → 交接部署。

---

## 参考来源

- 建站 Prompt 格式参考：[TencentEdgeOne/awesome-website-prompts-and-skills](https://github.com/TencentEdgeOne/awesome-website-prompts-and-skills) — `prompts/luxury-jewelry-ecommerce-website.md`
- Skill 格式参考：[TencentEdgeOne/awesome-website-prompts-and-skills](https://github.com/TencentEdgeOne/awesome-website-prompts-and-skills) — `skills/ai-saas-skill/`
- EdgeOne Pages 平台文档：[TencentEdgeOne/edgeone-pages-skills](https://github.com/TencentEdgeOne/edgeone-pages-skills)

---

## 部署地址（待填）

部署后在此记录预览 URL 和控制台链接：

- **预览 URL**：`https://_______________`
- **控制台**：`https://_______________`
- **部署时间**：____年____月____日

---

*Submitted to WorkBuddy × Tencent EdgeOne AI Prompts × Skills 挑战赛*
