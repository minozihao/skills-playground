# skills-playground

Personal agent skills for Claude Code.

## Installation

```bash
npx skills add minozihao/skills-playground@frontend-development-pipeline -g -y
```

## Available Skills

### frontend-development-pipeline

Execute a complete frontend project pipeline with 9 sequential phases:

| Phase | Skill / Tool | Purpose |
|-------|-------------|---------|
| 1. UI Design | `frontend-design` | High-fidelity UI design |
| 2. Project Scaffold | `nextjs-react-typescript` | Next.js + React + TS setup |
| 3. Style & Theme | `tailwind-theme-builder` + `shadcn` | Tailwind v4 + component library |
| 4. Form/Components | `shadcn` + `nextjs-react-typescript` | Form design & component dev |
| 5. Best Practices | `vercel-react-best-practices` + `simplify` | Code quality & performance audit |
| 6. UI Audit | `web-design-guidelines` | Web interface guidelines review |
| 7. Browser Test | Playwright MCP | Interactive browser testing |
| 8. Console/API Check | Playwright MCP | Error logs & API request check |
| (Optional) Perf | Chrome DevTools MCP | Performance profiling |

**Usage**: `/frontend-development-pipeline <project requirements>`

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
