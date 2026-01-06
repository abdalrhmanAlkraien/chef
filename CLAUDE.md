# CLAUDE.md - AI Assistant Guide for Chef

## Project Overview

**Chef** is an AI-powered full-stack web application builder developed by Convex. It enables users to build complete web applications with a built-in database (Convex), authentication, file uploads, real-time UIs, and background workflows through natural language prompts.

- **Live App**: https://chef.convex.dev
- **Staging**: https://chef-staging.convex.dev
- **Documentation**: https://docs.convex.dev/chef
- **Repository**: https://github.com/get-convex/chef
- **Fork Origin**: bolt.diy (stackblitz-labs)

## Tech Stack

### Frontend
- **Framework**: Remix 2.15.3 with Vite
- **UI Library**: React 18.3.1
- **State Management**: Nanostores, Tanstack Query
- **Styling**: Tailwind CSS 3.4.17 with custom configuration
- **Component Libraries**:
  - Radix UI (Dialog, Dropdown, Popover, Context Menu)
  - @convex-dev/design-system
- **Code Editor**: CodeMirror 6 with multiple language support
- **Terminal**: xterm.js
- **Container**: WebContainer API (for running code in-browser)

### Backend
- **Database**: Convex 1.31.2 (reactive database)
- **Authentication**: WorkOS AuthKit + Convex OAuth
- **Deployment**: Vercel (serverless functions)
- **Runtime**: Node.js 18+ (dev uses 20, prod uses 22)

### AI/ML
- **AI SDK**: Vercel AI SDK 4.3.2
- **Model Providers**:
  - Anthropic (Claude)
  - OpenAI
  - Google (Gemini)
  - xAI
  - AWS Bedrock
  - Google Vertex AI
- **Agent System**: Custom agent loop in `chef-agent/`

### Development Tools
- **Package Manager**: pnpm 9.5.0
- **TypeScript**: 5.7.3
- **Linting**: ESLint 9.20.1 with @blitz/eslint-plugin
- **Formatting**: Prettier 3.4.1
- **Testing**: Vitest 2.1.9
- **Monorepo**: pnpm workspaces

## Codebase Structure

```
chef/
├── app/                          # Frontend application (Remix)
│   ├── components/              # UI components
│   │   ├── chat/               # Chat interface components
│   │   ├── editor/             # Code editor components
│   │   ├── workbench/          # Main IDE-like interface
│   │   ├── sidebar/            # Project sidebar
│   │   ├── header/             # App header/navigation
│   │   └── ui/                 # Shared UI components
│   ├── lib/                    # Client-side libraries
│   │   ├── .server/            # Server-only code
│   │   ├── common/             # Shared utilities
│   │   ├── hooks/              # React hooks
│   │   ├── runtime/            # WebContainer runtime logic
│   │   ├── stores/             # Nanostores state management
│   │   └── webcontainer/       # WebContainer integration
│   ├── routes/                 # Remix routes
│   ├── styles/                 # Global styles
│   └── types/                  # TypeScript types
│
├── chef-agent/                  # AI agent system
│   ├── prompts/                # System prompts for AI
│   │   ├── convexGuidelines.ts # Convex-specific instructions
│   │   ├── outputInstructions.ts
│   │   ├── solutionConstraints.ts
│   │   └── components/         # Component-specific prompts
│   ├── tools/                  # Agent tools
│   │   ├── deploy.ts          # Deploy to Convex
│   │   ├── edit.ts            # Edit files
│   │   ├── npmInstall.ts      # Install dependencies
│   │   └── view.ts            # View files
│   ├── ChatContextManager.ts   # Manages conversation context
│   └── message-parser.ts       # Parses AI responses
│
├── convex/                      # Convex backend
│   ├── schema.ts               # Database schema
│   ├── messages.ts             # Message storage/retrieval
│   ├── sessions.ts             # User session management
│   ├── convexProjects.ts       # Convex project provisioning
│   ├── share.ts                # Project sharing
│   ├── cleanup.ts              # Data cleanup jobs
│   └── http.ts                 # HTTP endpoints
│
├── template/                    # Template for new Chef projects
│   ├── convex/                 # Convex backend template
│   ├── src/                    # React app template
│   └── package.json            # Template dependencies
│
├── chefshot/                    # CLI interface
├── test-kitchen/                # Agent testing harness
├── proxy/                       # Proxy server
├── iframe-worker/               # Worker for iframe execution
│
└── Configuration Files
    ├── package.json
    ├── pnpm-workspace.yaml     # Monorepo configuration
    ├── tsconfig.json
    ├── vite.config.ts
    ├── tailwind.config.ts
    ├── eslint.config.mjs
    ├── .prettierrc
    └── .cursor/rules/          # Cursor AI rules
```

## Key Architecture Patterns

### 1. AI Agent Loop
Located in `chef-agent/`, the agent system:
- Receives user messages
- Maintains conversation context via `ChatContextManager`
- Injects system prompts with Convex guidelines
- Calls AI models with tool definitions
- Parses responses and executes tool calls
- Manages file editing, deployments, and npm operations

### 2. Reactive Database (Convex)
- All data stored in Convex tables (see `convex/schema.ts`)
- Real-time subscriptions for live updates
- Queries, mutations, and actions for data operations
- New function syntax with explicit args/returns validation

### 3. WebContainer Runtime
- Runs Node.js in the browser
- Executes npm install, dev servers, and builds
- Provides isolated filesystem for each project
- Communicates via terminal interface

### 4. Message Storage
- Messages compressed and stored in Convex
- Split into parts for large conversations
- Debug logs stored separately in `debugChatApiRequestLog`
- Supports subchats and conversation rewinding

### 5. Project Provisioning
- Creates Convex deployments on-the-fly
- Manages credentials and deploy keys
- Connects user projects to their Convex teams
- Handles deployment status tracking

## Development Workflows

### Initial Setup
```bash
nvm install && nvm use
npm install -g pnpm
pnpm i
echo 'VITE_CONVEX_URL=placeholder' >> .env.local
npx convex dev --once  # Create Convex project
```

### Running Locally
```bash
# Terminal 1: Frontend
pnpm run dev

# Terminal 2: Convex backend
npx convex dev
```

Access at: http://127.0.0.1:5173 (must use 127.0.0.1, not localhost)

### Code Quality
```bash
pnpm run lint          # Check linting and formatting
pnpm run lint:fix      # Auto-fix issues
pnpm run typecheck     # TypeScript checking
pnpm run test          # Run tests
```

### Building
```bash
pnpm run build         # Production build
pnpm run preview       # Preview production build
```

### Template Development
```bash
npm run rebuild-template  # Rebuild project template
```

## Key Conventions & Patterns

### TypeScript
- **Strict mode enabled** - all code must be type-safe
- **Path aliases**:
  - `~/` → `./app/`
  - `@convex/` → `./convex/`
  - `@ui/` → `@convex-dev/design-system`
- **No relative imports** - Use `~/` instead of `../` (enforced by ESLint)
- **Type imports** - Use `import type { }` for types (enforced)
- **Consistent type imports** - `prefer-type-imports` rule enabled

### React
- **React 18** with JSX runtime (no need to import React)
- **Hooks-based** - functional components preferred
- **Arrow callbacks preferred** (with allowNamedFunctions)
- **React version auto-detected** by ESLint

### Styling
- **Tailwind CSS** - utility-first styling
- **No custom classnames** except whitelisted (e.g., 'sentry-mask')
- **Classnames order** - not enforced (turned off)
- **Custom workaround** - Use `.bottom-four` instead of `.bottom-4` (blocked by ad blockers)

### Code Style
- **Prettier config**:
  - Print width: 120 characters (80 for template/)
  - Single quotes (except in convex/ and template/)
- **ESLint rules**:
  - Semi-colons required
  - Unix line endings
  - Curly braces required
  - No eval
  - Consistent returns
  - Arrow spacing
  - Array bracket spacing: never
  - Unused vars must start with `_`

### Environment Variables
- **NEVER use `process.env` directly** - Use `globalThis.process.env` instead (enforced by custom ESLint rule)
- **Client vars**: Prefix with `VITE_`
- **Server vars**: No prefix needed

### Convex-Specific Patterns

#### Function Definitions (New Syntax)
```typescript
import { query } from "./_generated/server";
import { v } from "convex/values";

export const myQuery = query({
  args: { name: v.string() },
  returns: v.object({ greeting: v.string() }),
  handler: async (ctx, args) => {
    return { greeting: `Hello ${args.name}` };
  },
});
```

#### Database Operations
```typescript
// Query
const doc = await ctx.db.get(docId);
const docs = await ctx.db.query("tableName").collect();

// Insert
const id = await ctx.db.insert("tableName", { field: value });

// Update
await ctx.db.patch(docId, { field: newValue });

// Delete
await ctx.db.delete(docId);
```

#### Validators
- `v.id(tableName)` - Document IDs
- `v.null()` - Null values (use instead of undefined)
- `v.union()` - Discriminated unions
- `v.array()` - Arrays (max 8192 items)
- `v.object()` - Objects (max 1024 entries)
- `v.record()` - Dynamic keys
- `v.literal()` - Literal values

### File Organization
- **Client-only code**: `.client.ts` suffix
- **Server-only code**: `.server.ts` suffix or `lib/.server/`
- **Shared code**: No suffix
- **Tests**: `.test.ts` or `.spec.ts`

### Import Patterns
```typescript
// ✅ Good
import { something } from '~/lib/utils';
import type { SomeType } from '~/types';

// ❌ Bad
import { something } from '../lib/utils';
import { SomeType } from '~/types'; // should be 'import type'
```

### Component Patterns
- **Client components**: Use `.client.tsx` for browser-only code
- **Island architecture**: Use `remix-island` for partial hydration
- **Error boundaries**: Wrap components in ErrorComponent
- **Loading states**: Use Loading component

## Testing

### Test Frameworks
- **Vitest** for unit tests
- **convex-test** for Convex function testing
- **@fast-check/vitest** for property-based testing
- **jsdom** for DOM testing

### Test Conventions
- Co-locate tests with source files
- Use descriptive test names
- Test files: `*.test.ts` or `*.spec.ts`
- Snapshots in `__snapshots__/`

### Running Tests
```bash
pnpm run test          # Run all tests
pnpm run test:watch    # Watch mode
```

## Git Workflow

### Branch Strategy
- **main** - Default branch, make PRs against this
- **staging** - Deployed to chef-staging.convex.dev
- **release** - Deployed to chef.convex.dev (production)

### Commit Process
1. Run linting: `pnpm run lint:fix`
2. Run typecheck: `pnpm run typecheck`
3. Commit with clear message
4. Use "Merge when ready" on PR (commit queue)
5. Test on deploy previews (Vercel)

### Deploy Process
```bash
# Deploy to staging
git checkout main && git pull
git push origin main:staging

# Deploy to production (after testing)
git checkout staging && git pull
git push origin staging:release
```

**Important**: Run evals on staging→release PR before merging (should be 100% success rate)

## Security & Best Practices

### Security
- **No secrets in code** - Use environment variables
- **Sentry masking** - Use `sentry-mask` class for sensitive data
- **Source maps enabled** - Careful with backend code exposure
- **API key management** - Stored encrypted in Convex
- **Rate limiting** - Implemented via @convex-dev/rate-limiter

### Performance
- **Code splitting** - Vite handles automatically
- **Lazy routes** - v3_lazyRouteDiscovery enabled
- **Optimized deps** - Pre-bundled common dependencies
- **CSS optimization** - vite-plugin-optimize-css-modules
- **Source maps** - Enabled for production debugging

### Debugging
Global debug variables available in browser console:
- `chefWebContainer` - Unix-like container instance
- `chefMessages` - Raw message data
- `chefParsedMessages` - Parsed messages
- `chefSentryEnabled` - Sentry status
- `chefSetLogLevel(level)` - Set log level ('debug', 'info', 'tracing')
- `chefAssertAdmin()` - Enable admin features (Convex team only)

## AI Assistant Guidelines

### When Contributing Code

1. **Read before modifying** - Always read files before editing
2. **Follow existing patterns** - Match the codebase style
3. **Use path aliases** - Never use relative imports (`../`)
4. **Type everything** - No implicit any types
5. **Use new Convex syntax** - Function definitions with args/returns
6. **Test your changes** - Run lint, typecheck, and tests
7. **Update documentation** - Keep README and docs in sync

### Code Generation Tips

1. **Convex functions**: Use new syntax with explicit validators
2. **React components**: Functional components with TypeScript
3. **Styling**: Use Tailwind utilities, avoid custom CSS
4. **Forms**: Use Radix UI primitives
5. **State**: Use nanostores for global state, React state for local
6. **Data fetching**: Use Convex queries/mutations (reactive)
7. **File structure**: Follow existing organization patterns

### Common Pitfalls to Avoid

1. ❌ Using `process.env` → Use `globalThis.process.env`
2. ❌ Relative imports (`../`) → Use `~/` alias
3. ❌ Returning `undefined` from Convex functions → Return `null`
4. ❌ Custom classnames → Use only whitelisted or Tailwind
5. ❌ Using `localhost` → Use `127.0.0.1` for local dev
6. ❌ Mixing quote styles → Single quotes (double in convex/)
7. ❌ Large files in template/ → Keep template minimal
8. ❌ Hardcoded secrets → Use environment variables

### Prompt Engineering for Chef

When building with Chef as a user:
- **Be specific** about requirements
- **Reference Convex docs** for backend features
- **Request real-time features** - Convex excels at this
- **Ask for authentication** - WorkOS integration available
- **Request file uploads** - Convex storage available
- **Use background jobs** - Convex actions and crons

### Working with the Agent System

The `chef-agent/` system:
- Injects Convex-specific guidelines automatically
- Understands file structure and templates
- Can deploy to Convex with single command
- Manages npm dependencies
- Handles file edits with context awareness

Key files to understand:
- `ChatContextManager.ts` - Context window management
- `message-parser.ts` - Parsing AI responses
- `prompts/convexGuidelines.ts` - Convex best practices
- `tools/` - Available agent actions

## Useful Resources

### Documentation
- [Chef Docs](https://docs.convex.dev/chef)
- [Convex Docs](https://docs.convex.dev)
- [Chef Cookbook (Tips)](https://stack.convex.dev/chef-cookbook-tips-working-with-ai-app-builders)
- [Remix Docs](https://remix.run/docs)
- [Cursor Rules](.cursor/rules/convex_rules.mdc)

### Internal Resources (Convex Team)
- Slack: #project-chef
- Vercel: convex-dev/chef
- Convex Dashboard: dashboard.convex.dev
- Release Process: go/chef-release

### Community
- [Discord Community](https://convex.dev/community)
- [GitHub Issues](https://github.com/get-convex/chef/issues)

## License

MIT License - See LICENSE file for details

---

**Last Updated**: January 2026
**Maintained By**: Convex Team
**For Questions**: See CONTRIBUTING.md or join Discord
