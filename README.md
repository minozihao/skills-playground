# skills-playground

Personal agent skills for Claude Code.

## Installation

```bash
npx skills add minozihao/skills-playground@frontend-development-pipeline -g -y
```

## Available Skills

## 前端项目自动化 Pipeline

| 阶段 | Skill / 工具 | 作用 |
|------|-------------|------|
| 1. UI 设计 | `frontend-design` | 高保真页面设计 |
| 2. 构建框架 | `nextjs-react-typescript` | 项目脚手架 |
| 3. 样式主题 | `tailwind-theme-builder` + `shadcn` | Tailwind + 组件库初始化 |
| 4. 表单/组件 | `shadcn` + `nextjs-react-typescript` | 表单设计与组件开发 |
| 5. Best practices 走查 | `vercel-react-best-practices` | 性能、代码质量审查 |
| 6. UI 走查 | `web-design-guidelines` | Web 界面规范审查 |
| 7. 浏览器测试 | **Playwright MCP** `browser_navigate` + `browser_click` 等 | 打开浏览器交互测试 |
| 8. Console/API 检查 | **Playwright MCP** `browser_console_messages` + `browser_network_requests` | 错误日志与 API 检查 |
| (可选) 性能分析 | **Chrome DevTools MCP** `Performance.getMetrics` | 性能 profiling |

**Usage**: `/frontend-development-pipeline <project requirements>`

---

## Required Skills and MCPs

Install all prerequisite skills before running the pipeline:

claude mcp add playwright npx @playwright/mcp@latest

```bash
# Playwright MCP (for browser testing)
npm init playwright@latest
# Note: May need proxy setup. After init, MCP can install browser engines automatically.

# UI audit
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -g -y

# Project scaffold
npx skills add mindrally/skills@nextjs-react-typescript -g -y

# React performance
npx skills add dimillian/skills@react-component-performance -g -y

# Chrome DevTools (optional, for performance profiling)
npx skills add chromedevtools/chrome-devtools-mcp@chrome-devtools -g -y
npx chrome-devtools-mcp@latest --version 2>&1

# UI design
npx skills add anthropics/skills@frontend-design -g -y

# Component library
npx skills add shadcn/ui@shadcn -g -y

# Theme setup
npx skills add jezweb/claude-skills@tailwind-theme-builder -g -y
```

## Skill Descriptions

### chrome-devtools
通过 MCP 使用 Chrome DevTools 进行高效的网页调试、故障排查和浏览器自动化。适用于调试网页、自动化浏览器交互、分析性能或检查网络请求。用来查看控制台报错网络请求api报错等bugfix

### frontend-design
创建具有高品质设计的独特、生产级前端界面。用于构建 web 组件、页面、海报或应用（如网站、落地页、仪表盘、React 组件、HTML/CSS 布局等）。生成有创意、精致的代码和 UI 设计，避免通用的 AI 审美。作为初始设计骨架

### nextjs-react-typescript
TypeScript、Node.js、Next.js App Router、React、Shadcn UI、Radix UI 和 Tailwind 的专家。提供代码风格、命名规范、TypeScript 用法、语法格式、UI 样式、性能优化等方面的指导。用于起步框架代码实现，搭建app router+ts+components+hooks+api基础结构。

### react-component-performance
分析和优化 React 组件性能问题（如慢渲染、重复渲染抖动、卡顿列表、昂贵计算）。用于对 React 组件进行性能分析、减少重渲染或加速 UI 更新。

### shadcn
管理 shadcn 组件和项目——包括添加、搜索、修复、调试、样式化和组合 UI。提供项目上下文、组件文档和使用示例。适用于使用 shadcn/ui、组件注册表、presets 或任何带有 components.json 文件的项目。主要用于表单页form table sheet dialog实现

### vercel-react-best-practices
来自 Vercel Engineering 的 React 和 Next.js 性能优化指南。在编写、审查或重构 React/Next.js 代码时使用，确保最佳性能模式。包含 8 个类别的 70 条规则。会做性能优化，取数优化，渲染优化。

### web-design-guidelines
审查 UI 代码是否符合 Web 界面指南。用于"审查我的 UI"、"检查可访问性"、"审计设计"、"审查 UX"或"根据最佳实践检查我的网站"等场景。用于写完页面后走查

### tailwind-theme-builder
设置 Tailwind v4 与 shadcn/ui 主题化 UI。工作流程：安装依赖、使用 `@theme inline` 配置 CSS 变量、设置暗黑模式、验证。用于初始化带 Tailwind v4 的 React 项目、配置 shadcn/ui 主题，或修复颜色失效、`tw-animate-css` 错误、`@theme inline` 暗黑模式冲突、`@apply` 失效、v3 迁移等问题。

---

## Adding More Skills

Add skills from this repo:
```bash
npx skills add minozihao/skills-playground@<skill-name> -g -y
```

Add skills from other registries:
```bash
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -g -y
npx skills add anthropics/skills@frontend-design -g -y
npx skills add shadcn/ui@shadcn -g -y
```
