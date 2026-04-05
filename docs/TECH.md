# 技术方案

## 架构

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│   iOS App   │  │   Web PWA   │  │  微信小程序  │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
                   REST API
                        │
               ┌────────┴────────┐
               │    Backend      │
               │                 │
               │  - Auth         │
               │  - Items CRUD   │
               │  - 冷静期定时器  │
               │  - AI 分析      │
               │  - 统计         │
               └────────┬────────┘
                        │
                ┌───────┼───────┐
                │       │       │
               DB    LLM API  推送服务
```

## 技术栈

| 层 | 选型 | 理由 |
|---|------|------|
| 语言 | TypeScript | 全栈统一 |
| Web 前端 | Next.js | SSR + API Routes 一体化 |
| 移动端 | React Native（后期） | 复用 TS 生态 |
| 数据库 | Supabase (Postgres) | Auth + Realtime + 免运维 |
| AI | OpenAI API | GPT 做反思分析 |
| 部署 | Vercel | 与 Next.js 无缝集成 |
| 推送 | Supabase Edge Functions + Web Push（后期） | |

## 核心 API

```
POST   /api/items              — 添加想买的东西
GET    /api/items              — 列表（待冷静/待决定/已决定）
GET    /api/items/:id          — 商品详情
POST   /api/items/:id/decide   — 买了/不买
GET    /api/items/:id/analysis  — AI 分析
GET    /api/stats              — 统计数据
```

## 数据模型

```sql
-- 商品表
items (
  id          uuid primary key,
  user_id     uuid references auth.users,
  name        text not null,
  price       decimal not null,
  url         text,
  reason      text,              -- 想买的理由
  emotion     text,              -- 情绪标签
  category    text,
  status      text default 'cooling',  -- cooling / decided_buy / decided_skip / forgotten
  cooling_until  timestamptz,     -- 冷静期截止时间
  decided_at  timestamptz,
  created_at  timestamptz default now()
)

-- AI 分析结果
analyses (
  id          uuid primary key,
  item_id     uuid references items,
  result      text,              -- red / yellow / green
  content     text,              -- AI 生成的分析文本
  created_at  timestamptz default now()
)
```

## AI Prompt 设计要点

- 输入：商品信息 + 理由 + 情绪 + 用户历史数据（同类商品、放弃率、情绪模式）
- 输出：结论（红/黄/绿）+ 分析文本
- 语气：损友风格，扎心但幽默，不是冷冰冰的"建议不购买"
- 要有具体的、个性化的吐槽，不能是模板话
```

## 开发顺序

1. Supabase 建表 + Auth
2. Next.js 项目 + API Routes
3. 添加/列表/决定 基础 CRUD
4. AI 分析接入
5. 统计页面
6. PWA 支持
7. React Native 移动端
