# 📘 中文 Hacker News (Next.js Project)

## 🚀 项目简介

这是一个仿 **Hacker News** 的中文化项目。
主要特点：

* 使用 **Next.js (App Router)** 构建前后端一体化应用
* **PostgreSQL** 存储数据（推荐 Supabase/Neon 托管）
* 部署在 **Vercel**
* 使用 **Hacker News API** 拉取内容
* 使用 **OpenAI GPT-4o-mini** 翻译成中文
* UI 基于 **shadcn/ui**
* 图标使用 **lucide-react**
* 定时更新内容，保持数据新鲜

---

## 🛠️ 技术栈

* **前端框架**: Next.js (TypeScript)
* **UI 组件**: shadcn/ui
* **图标库**: lucide-react
* **数据库**: PostgreSQL (Supabase / Neon 推荐)
* **部署平台**: Vercel
* **API 来源**: [Hacker News API](https://github.com/HackerNews/API)
* **翻译**: OpenAI GPT-4o-mini

---

## 📂 项目结构 (建议)

```
.
├── app/                # Next.js App Router 页面
│   ├── page.tsx        # 首页（热门故事列表）
│   ├── story/[id]/     # 单个故事详情 + 评论
│   ├── api/            # API 路由（数据抓取/翻译）
├── components/         # UI 组件 (shadcn/ui)
├── lib/                # 工具函数（API 调用、翻译等）
├── scripts/            # 定时任务脚本（拉取 + 翻译）
├── prisma/             # 数据库 schema (Prisma ORM 可选)
├── .env.local          # 环境变量
└── package.json
```

---

## ⚙️ 环境变量配置

在 `.env.local` 添加以下配置：

```bash
# 数据库连接 (Postgres / Supabase / Neon)
DATABASE_URL="postgresql://user:password@host:port/dbname"

# OpenAI API Key
OPENAI_API_KEY="your_openai_api_key"

# Hacker News API Base URL
HN_API_BASE="https://hacker-news.firebaseio.com/v0"
```

---

## 🗄️ 数据库 Schema (PostgreSQL)

建议使用 **Prisma ORM**，定义 `prisma/schema.prisma`：

```prisma
model Story {
  id        Int      @id
  title     String
  url       String?
  text      String?
  score     Int
  by        String
  time      DateTime
  translatedTitle String?
  translatedText  String?
  comments  Comment[]
}

model Comment {
  id        Int      @id
  by        String
  text      String?
  parentId  Int
  time      DateTime
  story     Story?   @relation(fields: [storyId], references: [id])
  storyId   Int?
  translatedText String?
}

model User {
  id        String   @id
  created   DateTime
  karma     Int
  about     String?
}
```

---

## 📥 安装步骤

```bash
# 1. 克隆项目
git clone <your-repo-url>
cd chinese-hn

# 2. 安装依赖
npm install

# 3. 初始化数据库
npx prisma migrate dev --name init

# 4. 启动开发环境
npm run dev
```

---

## 🔄 数据抓取与翻译流程

1. 从 **Hacker News API** 获取热门故事列表：

   ```ts
   fetch(`${process.env.HN_API_BASE}/topstories.json`)
   ```
2. 遍历 ID 获取详情：`/item/{id}.json`
3. 判断数据库是否已有，不存在则：

   * 存储原文
   * 调用 **OpenAI GPT-4o-mini** 翻译成中文
   * 存入 `translatedTitle` / `translatedText` 字段
4. 评论（comments）递归拉取，翻译后入库

建议写一个 `scripts/fetchStories.ts`，再用 **Vercel Cron Jobs** 定时触发。

---

## 🎨 UI & 交互

* 使用 **shadcn/ui** 构建基础组件（Button, Card, Table, Dialog）
* 使用 **lucide-react** 提供图标（👍 点赞、💬 评论、👤 用户）

---

## 🚀 部署到 Vercel

1. 推送到 GitHub
2. Vercel 导入仓库，一键部署
3. 在 Vercel **环境变量**中配置：

   * `DATABASE_URL`
   * `OPENAI_API_KEY`
   * `HN_API_BASE`

---

## ✅ 下一步可扩展功能

* 用户登录/注册（Supabase Auth）
* 中文用户发帖功能（不仅限于翻译内容）
* 周榜 / 月榜
* 评论懒加载 / 分页
* 搜索（Meilisearch / Algolia）

---

