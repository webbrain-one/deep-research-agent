

# Deep Research AI Agent

一个基于 Next.js 构建的深度研究助手。用户输入研究主题后，系统会自动生成澄清问题、规划搜索路径、检索外部资料、提取关键信息，并以流式方式输出研究活动和最终报告。

## 项目亮点

- 多轮研究流程：从问题生成、搜索、提取、分析到报告生成形成完整闭环
- 实时流式反馈：前端可实时看到研究活动、来源信息和报告内容更新
- 结构化状态管理：使用 Zustand 管理问题、活动、来源、报告和流连接状态
- 面向研究场景的 UI：支持问答输入、活动追踪、报告展示和调试视图

## 技术栈

### 前端

- Next.js 15（App Router）
- React 19
- TypeScript
- Tailwind CSS 4
- shadcn/ui + Radix UI
- Zustand

### 后端与 AI

- Next.js Route Handlers
- OpenRouter API
- Exa Search API
- Zod 用于请求校验
- SSE/ReadableStream 用于流式研究结果返回

## API 集成说明

### OpenRouter

项目通过 OpenRouter 调用大模型完成不同研究阶段的任务：

- 研究问题生成
- 搜索查询规划
- 信息提取
- 研究分析
- 最终报告生成

当前默认使用的模型配置位于 `app/api/lib/constants.ts`，例如：

- `google/gemini-2.0-flash-001`
- `google/gemini-2.0-flash-lite-001`

### Exa Search

项目通过 Exa 进行外部搜索与网页内容提取：

- `search`：检索与主题相关的高质量结果
- `extract`：抓取页面正文，供后续提取与分析使用

相关实现位于 `app/api/lib/exa-search.ts`。

## 核心目录结构

```text
app/
  api/
    deep-research/        # 深度研究主接口与流式响应
    generate-questions/   # 初始研究问题生成接口
  page.tsx                # 首页
components/
  core/                   # 业务组件
  ui/                     # 通用 UI 组件（shadcn/ui）
lib/
  store/                  # Zustand 状态管理
  types/                  # 类型定义
  utils/                  # 工具函数与环境变量校验
docs/                     # 项目实现说明与拆解文档
public/                   # 静态资源
```

## 本地开发

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

在项目根目录创建 `.env.local`：

```bash
OPENROUTER_API_KEY=your_openrouter_api_key
EXA_SEARCH_API_KEY=your_exa_api_key
```

项目启动时会在服务端检查这两个变量，相关逻辑位于 `lib/utils/env-validator.ts`。

### 3. 启动开发环境

```bash
npm run dev
```

默认访问：`http://localhost:3000`

## 常用命令

```bash
npm run dev     # 启动本地开发环境
npm run build   # 生产构建
npm run start   # 启动生产构建产物
npm run lint    # 代码检查
```

## 核心流程概览

1. 用户输入研究主题
2. 后端生成澄清问题或研究问题
3. 系统规划搜索查询
4. 调用 Exa 搜索并提取内容
5. 调用模型提取和分析关键信息
6. 以流式方式返回研究活动、来源和报告
7. 前端实时更新研究进度与最终结果

## 相关接口

- `POST /api/generate-questions`
  - 输入研究主题
  - 返回建议的研究问题列表

- `POST /api/deep-research`
  - 输入主题与澄清问题
  - 返回 SSE 风格的流式事件，包括：
    - `activity`
    - `source`
    - `report`
    - `complete`
    - `error`

## 文档补充

如果你想按模块了解实现过程，可以查看 `docs/` 目录中的分步说明文档，包括：

- 项目初始化
- 前端结构与状态管理
- 后端 API 设计
- 研究引擎实现
- 流式响应
- 部署与性能优化

## 适用场景

- 行业/市场调研
- 新技术快速调研
- 趋势分析与资料汇总
- 需要自动生成结构化研究报告的场景
