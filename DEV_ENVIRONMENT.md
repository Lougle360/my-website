# 开发环境配置文档

> 创建时间：2025-11-25

---

## 🛠️ 系统工具

| 工具 | 版本 | 用途 | 安装方式 |
|------|------|------|----------|
| **Node.js** | v24.11.1 | 运行 JavaScript/Next.js | `choco install nodejs-lts` |
| **npm** | 10.2.3 | 包管理器 | 随 Node.js 安装 |
| **Python** | 3.14.0 | 后端开发（可选） | 预装 |
| **Git** | 2.52.0 | 版本控制 | `choco install git` |
| **GitHub CLI** | 已安装 | 快速操作 GitHub | `choco install gh` |
| **Chocolatey** | 2.5.1 | Windows 包管理器 | 预装 |

---

## 📦 项目技术栈

| 技术 | 版本 | 说明 |
|------|------|------|
| **Next.js** | 16.0.4 | React 全栈框架 |
| **React** | 最新 | UI 库 |
| **TypeScript** | 最新 | 类型安全的 JavaScript |
| **Tailwind CSS** | 最新 | 原子化 CSS 框架 |
| **ESLint** | 最新 | 代码规范检查 |
| **Prisma** | 7.0.0 | 数据库 ORM |
| **SQLite** | - | 本地开发数据库 |

---

## 🗃️ 数据库配置

### 当前配置

- **ORM**: Prisma
- **数据库**: SQLite（本地开发）
- **文件位置**: `prisma/dev.db`

### 数据模型

```prisma
model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  name      String?
  posts     Post[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String?
  published Boolean  @default(false)
  author    User     @relation(fields: [authorId], references: [id])
  authorId  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

### 常用 Prisma 命令

```bash
# 运行数据库迁移
npx prisma migrate dev --name <迁移名称>

# 重置数据库
npx prisma migrate reset

# 打开数据库可视化界面
npx prisma studio

# 生成 Prisma Client
npx prisma generate
```

---

## 🌐 部署环境

| 平台 | 链接 | 用途 |
|------|------|------|
| **GitHub** | https://github.com/Lougle360/my-website | 代码托管 |
| **Vercel** | https://my-website-umber-psi.vercel.app | 网站部署 |
| **Vercel 后台** | https://vercel.com/lougles-projects-cba74650/my-website | 项目管理 |

---

## 📁 项目结构

```
my-website/
├── src/
│   ├── app/                 # App Router 页面
│   │   ├── layout.tsx       # 根布局
│   │   ├── page.tsx         # 首页
│   │   ├── globals.css      # 全局样式
│   │   └── favicon.ico      # 网站图标
│   ├── lib/                 # 工具库
│   └── generated/           # Prisma 生成的代码
├── prisma/
│   ├── schema.prisma        # 数据库模型定义
│   ├── dev.db               # SQLite 数据库文件
│   └── migrations/          # 数据库迁移记录
├── public/                  # 静态资源
├── package.json             # 依赖配置
├── tsconfig.json            # TypeScript 配置
├── tailwind.config.ts       # Tailwind 配置
├── next.config.ts           # Next.js 配置
├── eslint.config.mjs        # ESLint 配置
└── .env                     # 环境变量（不提交到 Git）
```

---

## 🚀 常用命令

### 开发

```bash
# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 启动生产服务器
npm run start

# 代码检查
npm run lint
```

### Git 操作

```bash
# 提交并推送代码（自动触发 Vercel 部署）
git add .
git commit -m "更新内容描述"
git push
```

### 数据库操作

```bash
# 打开数据库可视化界面
npx prisma studio

# 创建新的数据库迁移
npx prisma migrate dev --name <名称>
```

---

## ⚙️ Git 配置

| 配置项 | 值 |
|--------|-----|
| **用户名** | Lougle360 |
| **邮箱** | gechaoqun@gmail.com |

---

## 📝 注意事项

1. **SQLite 仅限本地开发** - 生产环境需要升级为云数据库（如 Vercel Postgres）
2. **环境变量** - `.env` 文件不会提交到 Git，敏感信息放在这里
3. **自动部署** - 推送到 GitHub 后，Vercel 会自动重新部署
4. **Turbopack** - Next.js 16 默认使用 Turbopack，开发速度更快

---

## 🔧 升级建议

### 生产数据库

如需在生产环境存储数据，建议升级为：

| 服务 | 免费额度 | 说明 |
|------|----------|------|
| Vercel Postgres | 256MB | 与 Vercel 无缝集成 |
| Supabase | 500MB | 功能丰富，有管理界面 |
| PlanetScale | 5GB | MySQL 兼容 |

### 其他可选工具

- **pnpm** - 更快的包管理器
- **Bun** - 更快的 JavaScript 运行时
- **Docker** - 容器化部署

