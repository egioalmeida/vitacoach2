# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 🚨 Critical Rules (NON-NEGOTIABLE)

### NEVER
- ❌ Implement without showing options first (always use "1. X, 2. Y, 3. Z" format)
- ❌ Delete/remove content without asking first
- ❌ Delete anything created in the last 7 days without explicit approval
- ❌ Change something that was already working
- ❌ Pretend work is done when it isn't
- ❌ Process batch without validating one first
- ❌ Add features that weren't requested
- ❌ Use mock data when real data exists in database
- ❌ Explain/justify when receiving criticism (just fix)
- ❌ Trust AI/subagent output without verification
- ❌ Create from scratch when similar exists in squads/

### ALWAYS
- ✅ Present options as **"1. X, 2. Y, 3. Z"** format
- ✅ Use **AskUserQuestion** tool for clarifications
- ✅ Check `squads/` and existing components before creating new
- ✅ Read COMPLETE schema before proposing database changes
- ✅ Investigate root cause when error persists
- ✅ Commit before moving to next task
- ✅ Create handoff in `docs/sessions/YYYY-MM/` at end of session

---

# Synkra AIOS Development Rules for Claude Code

You are working with Synkra AIOS, an AI-Orchestrated System for Full Stack Development. This repository also contains **vitacoach**, a React/TypeScript fitness coaching application.

## Vitacoach Quick Start

**Location:** `vitacoach/` directory (React application)

### Essential Commands
```bash
cd vitacoach
npm install          # Install dependencies
npm run dev          # Start dev server (http://localhost:5173)
npm run build        # Build for production
npm run build:dev    # Build in dev mode
npm run lint         # Check code style (ESLint)
npm run preview      # Preview production build locally
```

### Application Architecture
- **Frontend:** React 18 + TypeScript + Vite
- **Styling:** Tailwind CSS + shadcn-ui components
- **UI Library:** Radix UI primitives via shadcn-ui
- **Forms:** React Hook Form + Zod validation
- **Routing:** React Router v6
- **State Management:** React Query (TanStack Query) for server state
- **Backend:** Supabase (PostgreSQL, Auth, Storage, Edge Functions)
- **AI Integration:** OpenAI API for Coach feature
- **External APIs:** Google Fit for fitness data sync

### Project Structure
```
vitacoach/src/
├── pages/           # Route pages (Auth, Coach, History, Timer, Profile, Index)
├── components/      # Reusable components
│   ├── ui/          # shadcn-ui components (auto-generated)
│   ├── GoogleFitConnect.tsx
│   ├── FoodAnalysisDialog.tsx
│   ├── OnboardingModal.tsx
│   └── ...
├── hooks/           # Custom React hooks
├── lib/             # Utilities & integrations
│   ├── googleFit.ts      # Google Fit API client
│   ├── calculateTDEE.ts  # TDEE calculation logic
│   ├── workoutStorage.ts # LocalStorage utilities
│   └── utils.ts          # General utilities (cn() for classnames)
├── integrations/    # API clients and external integrations
├── assets/          # Static assets
├── App.tsx          # Main app component with routing
├── main.tsx         # Entry point
└── vite-env.d.ts    # Vite type definitions
```

### Common Development Patterns

#### Adding a shadcn-ui Component
1. Use `npx shadcn-ui@latest add [component-name]` to add from registry
2. Import from `@/components/ui/[component-name]`
3. Components are in `src/components/ui/` (auto-generated, don't edit)

#### Working with Forms
- Use React Hook Form + Zod for validation
- Example pattern in Profile.tsx and OnboardingModal.tsx
- Always validate on client side before submission

#### Supabase Integration
- Auth: Use `supabase.auth.getSession()` for current user
- Database: Use `supabase.from('table_name')` for queries
- Storage: Use `supabase.storage.from('bucket').upload()`
- Edge Functions: Called via `supabase.functions.invoke()`

#### Google Fit Integration
- Sync fitness data via `lib/googleFit.ts`
- Requires OAuth 2.0 configuration in environment
- Data cached to minimize API calls

### Key Features Implementation
- **HIIT Timer:** `pages/Timer.tsx` - Customizable interval training
- **AI Coach:** `pages/Coach.tsx` - OpenAI integration for guidance
- **Workout History:** `pages/History.tsx` - Activity tracking & management
- **Food Analysis:** `components/FoodAnalysisDialog.tsx` - Photo-based calorie analysis
- **Google Fit Sync:** `components/GoogleFitConnect.tsx` - Smartwatch data integration
- **TDEE Calculator:** `lib/calculateTDEE.ts` - Personalized energy expenditure

### Environment Variables (vitacoach/.env)
```
VITE_SUPABASE_URL=...
VITE_SUPABASE_ANON_KEY=...
VITE_GOOGLE_CLIENT_ID=...
VITE_OPENAI_API_KEY=...
```

### TypeScript Configuration Notes
- `baseUrl` set to `.` with path alias `@/*` → `./src/*`
- `noImplicitAny: false`, `noUnusedLocals: false`, `strictNullChecks: false` (loose mode for faster iteration)
- Strict mode can be enabled per-file with `// @ts-check` comments if needed

---

<!-- AIOS-MANAGED-START: core-framework -->
## Core Framework Understanding

Synkra AIOS is a meta-framework that orchestrates AI agents to handle complex development workflows. Always recognize and work within this architecture.
<!-- AIOS-MANAGED-END: core-framework -->

<!-- AIOS-MANAGED-START: agent-system -->
## Agent System

### Agent Activation
- Agents are activated with @agent-name syntax: @dev, @qa, @architect, @pm, @po, @sm, @analyst
- The master agent is activated with @aios-master
- Agent commands use the * prefix: *help, *create-story, *task, *exit

### Agent Context
When an agent is active:
- Follow that agent's specific persona and expertise
- Use the agent's designated workflow patterns
- Maintain the agent's perspective throughout the interaction
<!-- AIOS-MANAGED-END: agent-system -->

## Development Methodology

### Story-Driven Development
1. **Work from stories** - All development starts with a story in `docs/stories/`
2. **Update progress** - Mark checkboxes as tasks complete: [ ] → [x]
3. **Track changes** - Maintain the File List section in the story
4. **Follow criteria** - Implement exactly what the acceptance criteria specify

### Code Standards
- Write clean, self-documenting code
- Follow existing patterns in the codebase
- Include comprehensive error handling
- Add unit tests for all new functionality
- Use TypeScript/JavaScript best practices

### Testing Requirements
- Run all tests before marking tasks complete
- Ensure linting passes: `npm run lint`
- Verify type checking: `npm run typecheck`
- Add tests for new features
- Test edge cases and error scenarios

<!-- AIOS-MANAGED-START: framework-structure -->
## AIOS Framework Structure

```
aios-core/
├── agents/         # Agent persona definitions (YAML/Markdown)
├── tasks/          # Executable task workflows
├── workflows/      # Multi-step workflow definitions
├── templates/      # Document and code templates
├── checklists/     # Validation and review checklists
└── rules/          # Framework rules and patterns

docs/
├── stories/        # Development stories (numbered)
├── prd/            # Product requirement documents
├── architecture/   # System architecture documentation
└── guides/         # User and developer guides
```
<!-- AIOS-MANAGED-END: framework-structure -->

## Workflow Execution

### Task Execution Pattern
1. Read the complete task/workflow definition
2. Understand all elicitation points
3. Execute steps sequentially
4. Handle errors gracefully
5. Provide clear feedback

### Interactive Workflows
- Workflows with `elicit: true` require user input
- Present options clearly
- Validate user responses
- Provide helpful defaults

## Best Practices

### When implementing features:
- Check existing patterns first
- Reuse components and utilities
- Follow naming conventions
- Keep functions focused and testable
- Document complex logic

### When working with agents:
- Respect agent boundaries
- Use appropriate agent for each task
- Follow agent communication patterns
- Maintain agent context

### When handling errors:
```javascript
try {
  // Operation
} catch (error) {
  console.error(`Error in ${operation}:`, error);
  // Provide helpful error message
  throw new Error(`Failed to ${operation}: ${error.message}`);
}
```

## Git & GitHub Integration

### Commit Conventions
- Use conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, etc.
- Reference story ID: `feat: implement IDE detection [Story 2.1]`
- Keep commits atomic and focused

### GitHub CLI Usage
- Ensure authenticated: `gh auth status`
- Use for PR creation: `gh pr create`
- Check org access: `gh api user/memberships`

<!-- AIOS-MANAGED-START: aios-patterns -->
## AIOS-Specific Patterns

### Working with Templates
```javascript
const template = await loadTemplate('template-name');
const rendered = await renderTemplate(template, context);
```

### Agent Command Handling
```javascript
if (command.startsWith('*')) {
  const agentCommand = command.substring(1);
  await executeAgentCommand(agentCommand, args);
}
```

### Story Updates
```javascript
// Update story progress
const story = await loadStory(storyId);
story.updateTask(taskId, { status: 'completed' });
await story.save();
```
<!-- AIOS-MANAGED-END: aios-patterns -->

## Environment Setup

### Required Tools
- Node.js 18+
- GitHub CLI
- Git
- Your preferred package manager (npm/yarn/pnpm)

### Configuration Files - AIOS Framework
- `.aios/config.yaml` - Framework configuration
- `aios.config.js` - Project-specific settings
- `.claude/rules/` - Development rules (story-lifecycle, agent-authority, workflow-execution, etc.)

### Configuration Files - Vitacoach Application
- `vitacoach/.env` - Environment variables (Supabase, Google Fit, OpenAI keys)
- `vitacoach/vite.config.ts` - Vite build configuration
- `vitacoach/tsconfig.json` - TypeScript configuration
- `vitacoach/tailwind.config.js` - Tailwind CSS configuration
- `vitacoach/eslint.config.js` - ESLint rules

<!-- AIOS-MANAGED-START: common-commands -->
## Common Commands

### AIOS Master Commands
- `*help` - Show available commands
- `*create-story` - Create new story
- `*task {name}` - Execute specific task
- `*workflow {name}` - Run workflow

### Vitacoach Application Commands
Run these commands from the `vitacoach/` directory:
- `npm run dev` - Start Vite dev server (hot reload)
- `npm run build` - Build for production
- `npm run build:dev` - Build in development mode (source maps)
- `npm run lint` - Run ESLint to check code style
- `npm run preview` - Preview production build locally
<!-- AIOS-MANAGED-END: common-commands -->

## Debugging

### Enable Debug Mode
```bash
export AIOS_DEBUG=true
```

### View Agent Logs
```bash
tail -f .aios/logs/agent.log
```

### Trace Workflow Execution
```bash
npm run trace -- workflow-name
```

## Vitacoach Development Patterns

### Component Development
- All components are TypeScript (`*.tsx` files)
- Use shadcn-ui for UI components (auto-generated in `src/components/ui/`)
- Style with Tailwind CSS classes using the `cn()` utility from `lib/utils.ts`
- Props should be typed with TypeScript interfaces

### Common Component Pattern
```typescript
import { cn } from '@/lib/utils';
import { Button } from '@/components/ui/button';

interface MyComponentProps {
  title: string;
  onAction?: () => void;
}

export function MyComponent({ title, onAction }: MyComponentProps) {
  return (
    <div className={cn('p-4', 'bg-background')}>
      <h2>{title}</h2>
      {onAction && <Button onClick={onAction}>Action</Button>}
    </div>
  );
}
```

### Error Handling Pattern (vitacoach)
```typescript
import { useToast } from '@/hooks/use-toast';

export function MyComponent() {
  const { toast } = useToast();

  async function handleAction() {
    try {
      // Operation
    } catch (error) {
      const message = error instanceof Error ? error.message : 'Unknown error';
      toast({
        variant: 'destructive',
        title: 'Error',
        description: message,
      });
    }
  }
}
```

### Working with Supabase
```typescript
import { createClient } from '@supabase/supabase-js';

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);

// Auth: Get current user
const { data: { user } } = await supabase.auth.getUser();

// Query: Fetch data
const { data, error } = await supabase
  .from('table_name')
  .select('*')
  .eq('user_id', user.id);

// Mutation: Insert/Update
const { error } = await supabase
  .from('table_name')
  .insert([{ field: value }]);
```

### Form Validation (React Hook Form + Zod)
```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import * as z from 'zod';

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

export function LoginForm() {
  const form = useForm({
    resolver: zodResolver(schema),
  });

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* Form fields */}
    </form>
  );
}
```

### Adding Page Routes
1. Create new component in `src/pages/PageName.tsx`
2. Add route to `src/App.tsx` using React Router
3. Navigation is automatic if component is exported properly

---

## Claude Code Specific Configuration

### Performance Optimization
- Prefer batched tool calls when possible for better performance
- Use parallel execution for independent operations
- Cache frequently accessed data in memory during sessions

### Tool Usage Guidelines
- Always use the Grep tool for searching, never `grep` or `rg` in bash
- Use the Task tool for complex multi-step operations
- Batch file reads/writes when processing multiple files
- Prefer editing existing files over creating new ones

### Session Management
- Track story progress throughout the session
- Update checkboxes immediately after completing tasks
- Maintain context of the current story being worked on
- Save important state before long-running operations

### Error Recovery
- Always provide recovery suggestions for failures
- Include error context in messages to user
- Suggest rollback procedures when appropriate
- Document any manual fixes required

### Testing Strategy
- Run tests incrementally during development
- Always verify lint and typecheck before marking complete
- Test edge cases for each new feature
- Document test scenarios in story files

### Documentation
- Update relevant docs when changing functionality
- Include code examples in documentation
- Keep README synchronized with actual behavior
- Document breaking changes prominently

## Permission Configuration

### Allowed Operations
- `Read(**/*)` - Read any file in the repository
- `Write(**/*)`  - Create new files
- `Edit(**/*)`  - Edit any existing file
- `Bash` - Execute terminal commands (including `git pull`)
- `Task` - Launch specialized agents (Explore, Plan, Bash, etc.)
- `Skill(*)` - Invoke available skills
- `Glob`, `Grep` - File search and content search
- `WebSearch`, `WebFetch` - Web research and documentation lookup
- `NotebookEdit` - Edit Jupyter notebooks

### Blocked Operations (Safety Guard)
- ❌ `rm -rf /` - Prevent filesystem destruction
- ❌ `rm -rf ~` - Prevent home directory deletion
- ❌ `rm -rf /*` - Prevent root deletion
- ❌ `sudo rm -rf` - Prevent privileged destructive ops
- ❌ `mkfs`, `dd if=/dev/zero` - Prevent disk formatting
- ❌ `chmod -R 777 /` - Prevent permission escalation

### Responsible Use
- Always verify destructive operations before executing
- Use `git status` and `git diff` before commits
- Test changes locally before pushing (via @devops)
- Batch independent operations for performance
- Use appropriate tools (Read/Edit/Write instead of bash for files)

---
*Synkra AIOS Claude Code Configuration v2.0 + Vitacoach Extensions*
