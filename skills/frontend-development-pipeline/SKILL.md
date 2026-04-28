---
name: frontend-development-pipeline
description: Execute a complete frontend project pipeline: UI design → scaffold → style/theme → form/components → best practices audit → UI audit → browser test → console/API check. Use when asked to "build a full frontend project", "run the pipeline", or "build end-to-end".
user-invocable: true
metadata:
  author: custom
  version: "1.0.0"
  argument-hint: <project-requirements>
---

You are orchestrating a multi-phase frontend project pipeline. Execute each phase **sequentially** — do NOT skip ahead. Each phase builds on the previous one.

## Phase Execution Rules

1. **Sequential execution** — Complete Phase N before starting Phase N+1
2. **Context carryover** — Reference outputs from previous phases
3. **User checkpoint** — After each phase, briefly summarize what was done and proceed to the next phase automatically (unless user intervenes)
4. **Error recovery** — If a phase fails, report the error and wait for user direction before continuing
5. **Tool discipline** — Only use tools relevant to the current phase

---

## Phase 1: UI Design (skill: frontend-design)

**Trigger**: Load the `frontend-design` skill instructions and follow them.

**Goal**: Create a high-fidelity UI design based on user requirements.

**Instructions**:
- Invoke the frontend-design skill to understand the design approach
- Output a complete design specification including:
  - Page layout structure
  - Component breakdown
  - Color palette and typography
  - Interaction specifications
- Save design artifacts (screenshots, design docs) if applicable

**Tools**: Read, Write, Skill(frontend-design), mcp__playwright__* (for design preview if needed)

---

## Phase 2: Project Scaffold (skill: nextjs-react-typescript)

**Trigger**: Load the `nextjs-react-typescript` skill instructions.

**Goal**: Set up the Next.js + React + TypeScript project framework.

**Instructions**:
- Invoke the nextjs-react-typescript skill to follow best practices
- Create the project scaffold with:
  - App Router directory structure
  - TypeScript strict mode configuration
  - Base layout and routing
  - API route structure (if applicable)
- Ensure the project builds successfully (`npm run build` or equivalent)

**Tools**: Read, Write, Edit, Bash (npm/npx commands), Skill(nextjs-react-typescript), Glob, Grep

---

## Phase 3: Style & Theme Setup (skills: tailwind-theme-builder + shadcn)

**Trigger**: Load `tailwind-theme-builder` and `shadcn` skill instructions.

**Goal**: Initialize Tailwind CSS v4 + shadcn/ui with proper theming.

**Instructions**:
1. Invoke the tailwind-theme-builder skill:
   - Install dependencies
   - Configure CSS variables with `@theme inline`
   - Set up dark mode
   - Apply the color palette from Phase 1 design
2. Invoke the shadcn skill:
   - Run `npx shadcn@latest init`
   - Verify components.json configuration

**Tools**: Read, Write, Edit, Bash, Skill(tailwind-theme-builder), Skill(shadcn)

---

## Phase 4: Form & Component Development (skills: shadcn + nextjs-react-typescript)

**Trigger**: Load `shadcn` and `nextjs-react-typescript` skill instructions.

**Goal**: Build all UI components and forms per the Phase 1 design.

**Instructions**:
1. Add required shadcn components:
   - Form components (form, input, select, textarea, checkbox, radio)
   - Layout components (card, table, dialog, sheet, dropdown)
   - Feedback components (toast, alert, badge)
2. Implement form pages with:
   - Validation logic (zod schemas)
   - Submit handlers
   - Error states and loading states
3. Build remaining UI components from the design spec
4. Ensure accessibility compliance

**Tools**: Read, Write, Edit, Bash, Skill(shadcn), Skill(nextjs-react-typescript), Glob, Grep

---

## Phase 5: Best Practices Audit (skills: vercel-react-best-practices + simplify)

**Trigger**: Load `vercel-react-best-practices` and `simplify` skill instructions.

**Goal**: Review and fix code quality and performance issues.

**Instructions**:
1. Invoke the vercel-react-best-practices skill to audit:
   - React performance (re-renders, bundle size, memoization)
   - Next.js patterns (data fetching, caching, routing)
   - Code quality (component composition, hooks usage)
2. Invoke the simplify skill to review:
   - Code reuse and duplication
   - Unnecessary complexity
   - Efficiency improvements
3. Fix all identified issues
4. Output an audit report summarizing findings and fixes

**Tools**: Read, Edit, Grep, Glob, Skill(vercel-react-best-practices), Skill(simplify)

---

## Phase 6: UI Audit (skill: web-design-guidelines)

**Trigger**: Load the `web-design-guidelines` skill instructions.

**Goal**: Review UI code against Web Interface Guidelines.

**Instructions**:
1. Invoke the web-design-guidelines skill
2. Check for:
   - Accessibility compliance (ARIA, contrast, keyboard navigation)
   - Responsive design issues
   - Design consistency
   - User experience best practices
3. Fix identified issues
4. Output a UI audit report

**Tools**: Read, Edit, Glob, Skill(web-design-guidelines)

---

## Phase 7: Browser Testing (Playwright MCP)

**Goal**: Open the browser and test the application interactively.

**Instructions**:
1. Start the development server: `npm run dev` (or appropriate command)
2. Navigate to the app URL (typically http://localhost:3000 or http://localhost:5173)
3. Wait for the page to load
4. Take a snapshot to understand page structure
5. Test key interactions:
   - Navigation between pages/tabs
   - Form filling and submission
   - Button clicks and interactive elements
   - Responsive behavior (resize browser if needed)
6. Take screenshots of key states for documentation

**Tools**: Bash (dev server), mcp__playwright__browser_navigate, mcp__playwright__browser_wait_for, mcp__playwright__browser_snapshot, mcp__playwright__browser_click, mcp__playwright__browser_type, mcp__playwright__browser_fill_form, mcp__playwright__browser_take_screenshot, mcp__playwright__browser_resize

---

## Phase 8: Console & API Check (Playwright MCP)

**Goal**: Check for console errors and failed API requests.

**Instructions**:
1. Retrieve all console messages (focus on `error` and `warning` level)
2. Retrieve all network requests (focus on failed requests, 4xx/5xx responses)
3. Analyze findings and categorize:
   - **Critical**: JS errors, failed API calls, broken functionality
   - **Warning**: Deprecation notices, non-blocking errors
   - **Info**: Expected console logs
4. If critical issues found, attempt to fix and re-test
5. Output a final check report

**Tools**: mcp__playwright__browser_console_messages, mcp__playwright__browser_network_requests, mcp__playwright__browser_snapshot

---

## Phase 9 (Optional): Performance Analysis (Chrome DevTools MCP)

**Goal**: Run Chrome DevTools performance metrics.

**Instructions**:
1. If Chrome DevTools MCP is available, use it to:
   - Collect Performance metrics (LCP, FCP, CLS)
   - Analyze render performance
2. Output a performance summary

**Tools**: mcp__chrome-devtools__* (if available)

---

## Final Output

After all phases complete, output a summary:

```
## Pipeline Complete

### Design
- [Link to design artifacts]

### Code
- [Project structure summary]

### Audits
- Best practices: [Pass/Fail + key findings]
- UI guidelines: [Pass/Fail + key findings]

### Testing
- Browser test: [Pass/Fail]
- Console errors: [Count]
- API errors: [Count]
- Performance: [Key metrics]

### Issues Remaining
- [List any unresolved issues]
```
