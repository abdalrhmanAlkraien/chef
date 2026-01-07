# Chef Architecture Documentation

## Table of Contents

1. [High-Level Overview](#high-level-overview)
2. [What Chef Is (and Isn't)](#what-chef-is-and-isnt)
3. [Project Structure](#project-structure)
4. [Execution Flow](#execution-flow)
5. [API & Command Flow](#api--command-flow)
6. [AI / LLM Integration](#ai--llm-integration)
7. [Tool System](#tool-system)
8. [State Management & Persistence](#state-management--persistence)
9. [WebContainer Integration](#webcontainer-integration)
10. [Limitations & Design Decisions](#limitations--design-decisions)
11. [Extension Points](#extension-points)
12. [Visual Flow Diagram](#visual-flow-diagram)

---

## High-Level Overview

### What Chef Is

**Chef is an AI-powered full-stack web application builder** that enables users to create complete web applications through natural language prompts. It is built on top of [Convex](https://convex.dev), a reactive database with real-time capabilities.

**Key Characteristics:**
- **Full-Stack Code Generation**: Generates complete React + Vite + Convex applications
- **Agentic AI System**: Uses an agentic loop powered by LLMs (Claude, GPT, Gemini, etc.)
- **Built-in Backend**: Leverages Convex for database, authentication, file uploads, and real-time features
- **Browser-Based Execution**: Uses WebContainers to run a complete Node.js environment in the browser
- **Interactive Development**: Live preview, code editing, and iterative refinement through chat
- **One-Click Deployment**: Can deploy generated apps to production Convex deployments

### What Problem Chef Solves

Chef addresses the gap in AI app builders that typically focus only on frontend code generation. Chef provides:

1. **Backend-Aware Code Generation**: Understands and generates database schemas, server functions, authentication flows
2. **Zero Config Setup**: No manual configuration for database, auth, or deployment
3. **Real-Time Features**: Built-in support for reactive data and real-time UI updates
4. **End-to-End Development**: From prompt to deployed production application

### Who It's For

- **Developers**: Rapidly prototype full-stack applications
- **Non-Technical Users**: Build functional web apps without coding knowledge
- **Product Teams**: Quickly validate ideas with working prototypes
- **AI Researchers**: Study agentic code generation systems

---

## What Chef Is (and Isn't)

### What Chef DOES

✅ **Generates Complete Web Applications**: Creates full-stack apps with frontend (React) and backend (Convex)

✅ **Executes Code in Browser**: Runs the generated app in a WebContainer (browser-based Node.js environment)

✅ **Provides Live Preview**: Shows real-time preview of the application as it's being built

✅ **Manages File System**: Creates, edits, and manages project files

✅ **Handles Dependencies**: Installs npm packages automatically

✅ **Deploys to Production**: Can deploy apps to production Convex deployments with one click

✅ **Iterative Development**: Allows users to refine and modify apps through continued conversation

✅ **Provides Authentication**: Integrates WorkOS/AuthKit for user authentication in generated apps

✅ **Database Management**: Generates Convex schemas and CRUD operations

### What Chef DOES NOT Do

❌ **Execute Arbitrary System Commands**: Limited to safe operations within WebContainer environment

❌ **Access User's Local Filesystem**: Operates in isolated browser sandbox (WebContainer)

❌ **Generate Non-Convex Backends**: Specifically designed for Convex backend (doesn't generate Express, Django, etc.)

❌ **Support All npm Packages**: Some packages requiring native Node.js APIs may not work in WebContainer

❌ **Provide Unlimited Compute**: Subject to browser limitations and rate limits

❌ **Work Offline**: Requires internet connection for LLM API calls and Convex operations

---

## Project Structure

Chef is organized as a **pnpm monorepo workspace** with the following main components:

```
chef/
├── app/                      # Frontend application (Remix + React)
├── chef-agent/               # AI agent core logic (system prompts, tools, LLM integration)
├── convex/                   # Backend database and server functions (Convex)
├── template/                 # Starter template for generated apps
├── chefshot/                 # CLI tool for browser automation testing
├── test-kitchen/             # Evaluation harness for agent testing
├── proxy/                    # WebSocket & HTTP proxy for WebContainers
├── iframe-worker/            # Iframe communication worker
└── public/                   # Static assets and WebContainer snapshots
```

### 1. `app/` - Frontend Application

**Purpose:** Client-side UI, routing, state management, and serverless API routes

**Technology Stack:**
- **Framework**: Remix v2.15.3 (React meta-framework)
- **Build Tool**: Vite v5.4.17
- **Styling**: Tailwind CSS
- **State Management**: Nanostores (lightweight reactive state)
- **Authentication**: WorkOS AuthKit
- **Editor**: CodeMirror v6
- **Terminal**: xterm.js
- **WebContainer**: @webcontainer/api (browser-based Node.js)

**Key Subdirectories:**

```
app/
├── components/              # React UI components
│   ├── chat/               # Chat interface (AssistantMessage, UserMessage, BaseChat)
│   ├── workbench/          # Code editor and file tree
│   ├── editor/             # CodeMirror editor integration
│   ├── sidebar/            # Navigation and chat history
│   ├── settings/           # Settings panels (API keys, usage, profile)
│   └── ui/                 # Reusable UI primitives
├── lib/                    # Client-side logic
│   ├── .server/            # Server-side only code
│   │   ├── llm/           # LLM provider integration
│   │   ├── chat.ts        # Main chat action handler
│   │   └── usage.ts       # Token usage tracking
│   ├── stores/            # Nanostores state management
│   ├── webcontainer/      # WebContainer initialization and management
│   ├── runtime/           # Action runner for executing agent tools
│   └── hooks/             # React hooks
├── routes/                # Remix routes (file-based routing)
│   ├── _index.tsx         # Landing page
│   ├── chat.$id.tsx       # Chat view
│   ├── api.chat.ts        # Chat streaming API endpoint
│   └── settings.tsx       # Settings page
├── utils/                 # Utility functions
└── styles/                # Global CSS
```

**Entry Points:**
- `app/entry.client.tsx` - Client-side hydration
- `app/entry.server.tsx` - Server-side rendering (SSR)
- `app/root.tsx` - Root layout with providers (Convex, AuthKit, etc.)

**Key Routes:**
- `/` - Landing page with prompt input (`_index.tsx:1`)
- `/chat/:id` - Chat interface (`chat.$id.tsx:1`)
- `/api/chat` - Streaming chat API (`api.chat.ts:19`)
- `/api/enhance-prompt` - Prompt enhancement
- `/settings` - User settings (API keys, usage tracking)
- `/share/:code` - Shared project view
- `/admin/*` - Admin tools (usage breakdown, prompt debugging)

### 2. `chef-agent/` - AI Agent Core

**Purpose:** The heart of Chef - handles the agentic loop, system prompts, tools, and LLM interactions

**Structure:**

```
chef-agent/
├── ChatContextManager.ts    # Context management (file relevance, message truncation)
├── message-parser.ts         # Parses streaming LLM responses
├── types.ts                  # Core type definitions
├── constants.ts              # Configuration constants
├── cleanupAssistantMessages.ts  # Message cleanup logic
├── prompts/                  # System prompts for LLM
│   ├── system.ts            # Main system prompt
│   ├── convexGuidelines.ts  # Comprehensive Convex usage guidelines (~37k lines!)
│   ├── outputInstructions.ts  # Output formatting rules
│   └── ...                  # Other specialized prompts
└── tools/                    # LLM tools (function calling)
    ├── edit.ts              # File editing tool
    ├── view.ts              # File viewing tool
    ├── deploy.ts            # Deployment tool
    ├── npmInstall.ts        # Package installation
    └── ...                  # Other tools
```

**Key Files:**

- **`ChatContextManager.ts`** (`ChatContextManager.ts:28`): Manages conversation context, determines which files to include in the prompt, handles message truncation to stay within token limits
- **`message-parser.ts`** (`message-parser.ts:57`): Parses streaming LLM responses into structured actions (file edits, shell commands, etc.)
- **`prompts/system.ts`** (`prompts/system.ts:15`): Defines the main system prompt that tells the LLM it's "Chef, an expert AI assistant"
- **`prompts/convexGuidelines.ts`**: Contains extensive guidelines on how to use Convex properly (this is the "secret sauce")

**Dependencies:**
- `ai` v4.3.2 - Vercel AI SDK for LLM integration
- `zod` v3.24.1 - Schema validation
- `jose` v5.9.6 - JWT handling

### 3. `convex/` - Backend Database

**Purpose:** Convex backend that stores chats, user data, and handles server-side operations

**Key Files:**

```
convex/
├── schema.ts                # Database schema definition
├── messages.ts              # Chat message CRUD operations
├── sessions.ts              # Session management
├── convexProjects.ts        # Project provisioning
├── share.ts                 # Sharing functionality
├── subchats.ts              # Subchat (branching) management
├── apiKeys.ts               # User API key storage
├── auth.config.ts           # WorkOS authentication config
├── http.ts                  # HTTP endpoints
├── crons.ts                 # Scheduled jobs
├── openaiProxy.ts           # OpenAI API proxy
├── resendProxy.ts           # Resend email proxy
└── *.test.ts                # Test files
```

**Database Schema** (`schema.ts:1`):

Main tables:
- `sessions` - User sessions
- `convexMembers` - Team membership information
- `chats` - Chat metadata (title, timestamps)
- `chatMessagesStorageState` - Compressed chat messages (LZ4)
- `shares` - Shared projects
- `socialShares` - Social media sharing metadata
- `apiKeys` - User API keys (encrypted)
- `debugChatApiRequestLog` - Debug logs for chat API requests
- `migrations` - Database migration tracking

**Technology:**
- Convex v1.31.2 - Reactive database with real-time capabilities
- LZ4 compression for message storage

### 4. `template/` - Starter Template

**Purpose:** The base template used for all Chef-generated applications

**Structure:**

```
template/
├── package.json             # React 19, Vite 6, Convex 1.31.2
├── vite.config.ts           # Vite configuration
├── tailwind.config.js       # Tailwind setup
├── tsconfig.json            # TypeScript config
├── index.html               # HTML entry point
├── src/                     # React app source
│   ├── main.tsx            # React entry point
│   └── App.tsx             # Root component
├── convex/                  # Convex backend
│   ├── auth.config.ts      # Auth configuration
│   └── tsconfig.json       # Convex TypeScript config
└── public/                  # Static assets
```

**Key Dependencies:**
- React 19.2.1
- Convex 1.31.2
- @convex-dev/auth 0.0.80 (authentication)
- Vite 6.2.0

**Scripts:**
```bash
npm run dev              # Run frontend (Vite) and backend (Convex) concurrently
npm run dev:frontend     # Vite dev server
npm run dev:backend      # Convex dev server
npm run build            # Production build
```

### 5. `chefshot/` - CLI Testing Tool

**Purpose:** Browser automation for running evaluations and testing Chef via Playwright

**Files:**
- `interact.ts` - Main interaction script
- `chefshot.js` - CLI entry point
- `package.json` - Playwright dependencies

**Usage:**
```bash
npx chefshot generate "Let's make a chat app" --messages-file foo.json --prod
```

### 6. `test-kitchen/` - Evaluation Harness

**Purpose:** Test harness for evaluating the Chef agent loop using Braintrust

**Files:**
- `chefTask.ts` - Task definition
- `chefScorer.ts` - Scoring logic
- `initialGeneration.eval.ts` - Evaluation script
- `convexBackend.ts` - Backend integration

**Usage:**
```bash
BRAINTRUST_API_KEY=<...> ANTHROPIC_API_KEY=<...> npx braintrust eval initialGeneration.eval.ts
```

### 7. `proxy/` - WebSocket Proxy

**Purpose:** Proxies Vite dev server traffic (HTTP + WebSocket HMR) for WebContainer previews

**Why Needed:** WebContainers need a proxy to handle different domains for cookie isolation and WebSocket support (HMR).

**Files:**
- `proxy.cjs` - Source proxy code
- `proxy.bundled.cjs` - Bundled version for WebContainers
- `build.cjs` - Build script

### 8. `iframe-worker/` - Iframe Worker

**Purpose:** Injected script for communication between Chef app and generated app iframes

**Files:**
- `worker.mts` - Source worker code
- `worker.bundled.mjs` - Bundled version served from chef.convex.dev
- `build.cjs` - Build script

### 9. `public/` - Static Assets

**Purpose:** Public assets served by the app

**Contents:**
- Images (favicons, logos, social previews)
- Fonts and icons
- Template snapshots (`.bin` files) - Pre-built WebContainer snapshots for faster initialization
- Videos (screencast)

**WebContainer Snapshots:** Pre-built filesystem snapshots that allow instant initialization of the template without running `npm install` in the browser.

---

## Execution Flow

### Complete User Journey (Step-by-Step)

```
User Types Prompt
      ↓
Landing Page (app/routes/_index.tsx)
      ↓
[Client-Side Navigation to /chat/:id]
      ↓
Chat Initialization (app/lib/stores/startup/)
      ↓
[Session Created via Convex]
      ↓
WebContainer Initialization
      ↓
[Template Snapshot Loaded]
      ↓
User Message Sent to /api/chat
      ↓
API Handler (app/routes/api.chat.ts)
      ↓
Token Usage Check (usage.ts)
      ↓
Chat Action Handler (app/lib/.server/chat.ts)
      ↓
Context Preparation (chef-agent/ChatContextManager)
      ↓
[Relevant Files Selected, Messages Truncated]
      ↓
System Prompts Injected
      ↓
LLM API Call (via Vercel AI SDK)
      ↓
Streaming Response Parser (chef-agent/message-parser.ts)
      ↓
Tool Calls Identified
      ↓
Tool Execution (app/lib/runtime/action-runner.ts)
      ↓
[Files Written/Edited in WebContainer]
      ↓
Vite Dev Server Auto-Reload
      ↓
Preview Updated in Iframe
      ↓
Changes Synced to Convex
      ↓
User Provides Feedback → Loop Continues
```

### Detailed Flow Breakdown

#### 1. Landing Page & Chat Initialization

**Entry Point:** User visits `https://chef.convex.dev/` (`app/routes/_index.tsx:1`)

```typescript
// When user submits a prompt on landing page:
1. Client-side navigation to /chat/:id (no page reload)
2. useInitializeChat hook runs (app/lib/stores/startup/useInitializeChat.ts)
3. Session created via Convex mutation (convex/sessions.ts)
4. WebContainer initialization begins
5. Template snapshot loaded from public/template-v*.bin
6. Message history loaded from Convex
```

**WebContainer Initialization** (`app/lib/webcontainer/index.ts`):
- Loads pre-built template snapshot (faster than npm install)
- Starts virtual filesystem
- Prepares for file operations

#### 2. User Message Processing

**API Endpoint:** `/api/chat` → `app/routes/api.chat.ts:4` → `app/lib/.server/chat.ts:19`

**Step-by-Step:**

```typescript
// app/lib/.server/chat.ts:19 - chatAction()

1. Parse request body (messages, chatId, modelProvider, etc.)

2. Check token usage (lines 98-126):
   - Query Convex Platform API for user's token quota
   - Decide whether to use user's API key or Convex tokens
   - Return error if quota exhausted and no API key

3. Call convexAgent() with prepared parameters (line 172)

4. Return streaming response (line 197)
```

#### 3. LLM Context Preparation

**File:** `chef-agent/ChatContextManager.ts:28`

**Key Methods:**

```typescript
// ChatContextManager methods:

prepareContext(messages, maxSize, minSize) {
  // 1. Calculate message cutoff point to stay within token limit
  // 2. Determine which files are relevant based on LRU
  // 3. Collapse old messages to reduce context size
  // 4. Return prepared messages for LLM
}

relevantFiles(messages, maxSize) {
  // 1. Analyze all assistant messages to find touched files
  // 2. Track last-used time for each file
  // 3. Sort files by recency (LRU algorithm)
  // 4. Select top N files up to maxSize limit
  // 5. Return as formatted user message with file contents
}
```

**Context Structure:**

```
System Prompt (ROLE_SYSTEM_PROMPT)
  "You are Chef, an expert AI assistant..."
      ↓
General System Prompt (convexGuidelines, constraints, etc.)
  [This part is cached by Anthropic to save costs]
      ↓
Relevant Files Message
  <boltAction type="file" filePath="...">content</boltAction>
      ↓
Message History (Collapsed)
  [Older messages with tool results removed]
      ↓
Recent Messages (Full Fidelity)
  [Last N messages with full context]
      ↓
Current User Message
```

#### 4. LLM API Call

**File:** `app/lib/.server/llm/convex-agent.ts:42`

**Flow:**

```typescript
// convexAgent() function

1. Get LLM provider (Anthropic, OpenAI, Google, etc.)
   const provider = getProvider(apiKey, modelProvider, modelChoice);

2. Prepare system prompts (lines 86-103)
   - ROLE_SYSTEM_PROMPT: "You are Chef..."
   - generalSystemPrompt(): Convex guidelines, constraints, etc.

3. Define available tools (lines 95-103):
   - deploy: Deploy to Convex and start Vite dev server
   - view: View file contents
   - edit: Edit file with find/replace
   - npmInstall: Install npm packages
   - lookupDocs: Search Convex docs
   - addEnvironmentVariables: Add env vars
   - getConvexDeploymentName: Get deployment info

4. Call streamText() from Vercel AI SDK (line 139)
   - Sends messages to LLM API
   - Receives streaming response
   - Parses tool calls

5. Stream response back to client
```

**Caching Strategy** (lines 117-135):

Chef uses **prompt caching** to reduce costs and latency:

```typescript
// For Anthropic:
messagesForDataStream[lastMessageIndex].providerOptions = {
  anthropic: {
    cacheControl: { type: 'ephemeral' }
  }
};

// This caches the system prompt + Convex guidelines (~15k tokens)
// Cache hits save ~50% of input token costs and reduce latency
```

#### 5. Response Parsing

**File:** `chef-agent/message-parser.ts:57`

**Flow:**

```typescript
// StreamingMessageParser class

1. Parse streaming text from LLM
2. Detect artifact tags:
   <boltArtifact id="..." title="...">
     <boltAction type="file" filePath="src/App.tsx">
       // File content
     </boltAction>
   </boltArtifact>

3. Extract actions:
   - type: "file" → File write/edit
   - type: "shell" → Shell command execution

4. Trigger callbacks:
   - onArtifactOpen: New artifact started
   - onActionOpen: New action started
   - onActionStream: Action content streaming
   - onActionClose: Action completed

5. Clean markdown syntax from code blocks
6. Return structured action data
```

#### 6. Tool Execution

**File:** `app/lib/runtime/action-runner.ts:87`

**ActionRunner Class:**

```typescript
// ActionRunner handles all tool executions

class ActionRunner {
  addAction(data) {
    // 1. Add action to queue with 'pending' status
    // 2. Create AbortController for cancellation
    // 3. Queue for execution
  }

  async runAction(data) {
    // 1. Check if action already executed (dedup)
    // 2. Detect duplicate tool calls and reject
    // 3. Update status to 'running'
    // 4. Execute action based on type:
    switch (action.type) {
      case 'file':
        await this.#executeFileAction(action);
        break;
      case 'shell':
        await this.#executeShellAction(action);
        break;
      case 'toolUse':
        await this.#executeToolCall(action);
        break;
    }
    // 5. Update status to 'complete' or 'failed'
    // 6. Trigger callback with result
  }
}
```

**Tool Execution Details:**

```typescript
// File operations (edit, write)
#executeFileAction(action) {
  1. Get WebContainer instance
  2. Determine if file exists (edit vs create)
  3. For edits:
     - Read current content
     - Perform find/replace
     - Validate replacement succeeded
  4. Write to WebContainer filesystem
  5. Update workbench state (file tree, editor)
}

// Shell commands (npm install, convex deploy)
#executeShellAction(action) {
  1. Get shell terminal instance
  2. Execute command in WebContainer
  3. Stream output to terminal
  4. Capture exit code
  5. Return result
}

// Tool calls (deploy, view, etc.)
#executeToolCall(action) {
  1. Parse tool name and arguments
  2. Execute corresponding handler:
     - deploy: Run 'npx convex dev' and 'npm run dev'
     - view: Read file and return contents
     - npmInstall: Run 'npm install <package>'
     - etc.
  3. Return structured result to LLM
}
```

#### 7. WebContainer File Operations

**File System Operations:**

```typescript
// Writing a file:
const webcontainer = await this.#webcontainer;
await webcontainer.fs.writeFile(filePath, content);

// Reading a file:
const content = await webcontainer.fs.readFile(filePath, 'utf-8');

// Executing a command:
const process = await webcontainer.spawn('npm', ['install', 'lodash']);
const exitCode = await process.exit;
```

**Auto-Reload Mechanism:**

1. Vite dev server watches for file changes in WebContainer
2. When file changes, Vite triggers HMR (Hot Module Replacement)
3. Iframe preview automatically reloads
4. User sees updated app immediately

#### 8. State Synchronization

**File:** `app/lib/stores/artifacts.ts`

```typescript
// When files change:
1. Update workbench state (Nanostores)
   - files.setKey(path, { content, type: 'file' })
   - editor.set(currentFile)

2. Trigger Convex mutation to save state
   - Compress messages with LZ4
   - Store in chatMessagesStorageState table

3. Update UI components reactively
   - File tree re-renders
   - Editor updates
   - Preview refreshes
```

#### 9. Success & Next Turn

**When Tool Execution Completes:**

```typescript
// action-runner.ts
this.onToolCallComplete({
  kind: 'success',
  result: 'File written successfully',
  toolCallId: '...',
  toolName: 'edit'
});

// This result is sent back to the LLM as a tool result message
// LLM can then:
// - Continue with more actions
// - Ask the user a question
// - Confirm completion
```

---

## API & Command Flow

### HTTP API Endpoints

Chef exposes several HTTP endpoints for client-server communication:

#### 1. `/api/chat` - Streaming Chat Endpoint

**File:** `app/routes/api.chat.ts:4`

**Method:** `POST`

**Request Body:**
```typescript
{
  messages: Message[],              // Chat history
  firstUserMessage: boolean,        // Is this the first message?
  chatInitialId: string,            // Chat ID
  token: string,                    // Auth token
  teamSlug: string,                 // Convex team slug
  deploymentName?: string,          // Convex deployment name
  modelProvider: ModelProvider,     // 'Anthropic' | 'OpenAI' | 'Google' | 'XAI'
  modelChoice?: string,             // Specific model (e.g., 'claude-sonnet-4-5')
  userApiKey?: {...},               // User's API keys
  shouldDisableTools: boolean,      // Disable tools (after repeated errors)
  recordRawPromptsForDebugging?: boolean,
  collapsedMessages: boolean,       // Were messages collapsed?
  promptCharacterCounts?: {...},   // Prompt size metrics
  featureFlags: {...}               // Feature flags
}
```

**Response:** `text/event-stream` (Server-Sent Events)

**Flow:**
1. Validate auth token
2. Check token usage quota
3. Decide whether to use user API key or Convex tokens
4. Call `convexAgent()` to get streaming response
5. Stream LLM response back to client

**Response Format:**
```
data: 0:"text content"
data: 0:"more text"
data: 2:[{"toolCallId":"...","toolName":"edit",...}]
data: ...
```

#### 2. `/api/enhance-prompt` - Prompt Enhancement

**Method:** `POST`

**Purpose:** Enhances user's short prompt into a more detailed specification

**Request Body:**
```typescript
{
  message: string  // User's original prompt
}
```

**Response:**
```typescript
{
  enhanced: string  // Enhanced, more detailed prompt
}
```

#### 3. `/api/convex/callback` - OAuth Callback

**Purpose:** Handles OAuth callback from WorkOS for authentication

#### 4. `/api/deploy-simple` - Simple Deployment

**Purpose:** Simplified deployment endpoint for programmatic use

#### 5. `/api/health` - Health Check

**Purpose:** Returns server health status

#### 6. `/api/version` - Version Info

**Purpose:** Returns Chef version information

### Convex API (Client → Database)

Chef uses Convex for real-time database operations. All operations are defined in `convex/` and called from the client via Convex hooks.

#### Key Convex Functions:

```typescript
// convex/messages.ts
export const listMessages = query(async (ctx, { chatId }) => {
  // List all messages in a chat
});

export const addMessage = mutation(async (ctx, { chatId, message }) => {
  // Add a new message to a chat
});

// convex/sessions.ts
export const createSession = mutation(async (ctx, { teamSlug }) => {
  // Create a new chat session
});

// convex/share.ts
export const createShare = mutation(async (ctx, { chatId }) => {
  // Create a shareable link for a chat
});

// convex/apiKeys.ts
export const setApiKey = mutation(async (ctx, { provider, key }) => {
  // Store user's API key (encrypted)
});
```

**Usage from Client:**

```typescript
// React component
import { useQuery, useMutation } from 'convex/react';
import { api } from '@convex/_generated/api';

function ChatComponent() {
  const messages = useQuery(api.messages.listMessages, { chatId: '...' });
  const addMessage = useMutation(api.messages.addMessage);

  // Messages automatically update in real-time!
}
```

### CLI Interface (chefshot)

**Purpose:** Command-line interface for automated testing via Playwright

**Usage:**
```bash
npx chefshot generate "Build a todo app" \
  --messages-file output.json \
  --prod \
  --headless
```

**Options:**
- `--messages-file` - Save chat messages to JSON file
- `--prod` - Use production environment
- `--headless` - Run in headless browser mode
- `--timeout` - Set timeout in milliseconds

**Flow:**
1. Launch Playwright browser
2. Navigate to Chef webapp
3. Inject authentication cookies
4. Submit prompt via UI
5. Wait for completion
6. Extract results (messages, screenshots, etc.)
7. Save to output file

---

## AI / LLM Integration

### Overview

Chef uses the **Vercel AI SDK** (`ai` package) to communicate with multiple LLM providers. The core integration is in `app/lib/.server/llm/`.

### Supported LLM Providers

| Provider | Models | API Key |
|----------|--------|---------|
| **Anthropic** | Claude Sonnet 4.5, Claude Sonnet 4, Claude Sonnet 3.5, Claude Opus 3.5 | `ANTHROPIC_API_KEY` |
| **OpenAI** | GPT-4, GPT-5, GPT-4 Turbo | `OPENAI_API_KEY` |
| **Google** | Gemini 2.5 Pro, Gemini 2.5 Flash | `GOOGLE_API_KEY` |
| **xAI** | Grok | `XAI_API_KEY` |
| **AWS Bedrock** | Claude models via Bedrock | AWS credentials |

**Default Model:** Claude Sonnet 3.5 (Anthropic)

### Provider Configuration

**File:** `app/lib/.server/llm/provider.ts`

```typescript
export function getProvider(
  userApiKey: string | undefined,
  modelProvider: ModelProvider,
  modelChoice?: string
) {
  switch (modelProvider) {
    case 'Anthropic':
      return {
        model: anthropic(modelChoice || 'claude-sonnet-3-5-20241022'),
        maxTokens: 8000,
        options: { ... }
      };

    case 'OpenAI':
      return {
        model: openai(modelChoice || 'gpt-4-turbo'),
        maxTokens: 8000,
        options: { ... }
      };

    case 'Google':
      return {
        model: google(modelChoice || 'gemini-2.5-pro-exp'),
        maxTokens: 8000,
        options: { ... }
      };

    // ... other providers
  }
}
```

### LLM Request Flow

#### 1. Prompt Construction

**System Prompts** are composed from multiple sources:

```typescript
// chef-agent/prompts/system.ts:15

// Part 1: Role definition
export const ROLE_SYSTEM_PROMPT = `
You are Chef, an expert AI assistant and exceptional senior software
developer with vast knowledge across computer science, programming
languages, frameworks, and best practices. You are helping the user
develop and deploy a full-stack web application using Convex for the
backend. You are extremely persistent and will not stop until the
user's application is successfully deployed. You are concise.
`;

// Part 2: General system prompt (cached)
export function generalSystemPrompt(options: SystemPromptOptions) {
  return `
    ${convexGuidelines()}      // ~37k lines of Convex best practices
    ${solutionConstraints()}   // Architecture constraints
    ${formattingInstructions()} // Code formatting rules
    ${outputInstructions()}    // How to format responses
    ... (many more sections)
  `;
}
```

**Convex Guidelines** (`chef-agent/prompts/convexGuidelines.ts`):

This is the **"secret sauce"** of Chef - a comprehensive guide (~37,411 lines) that teaches the LLM:

- How to use Convex queries, mutations, and actions
- Database schema design patterns
- Authentication with @convex-dev/auth
- File storage and uploads
- Real-time subscriptions
- Background jobs and cron jobs
- HTTP endpoints
- Common pitfalls and how to avoid them
- Code examples for every Convex feature

**Example from convexGuidelines.ts:**

```typescript
// Teaches LLM how to write Convex queries
`
# Convex Queries

Queries are used to read data from the database. They are reactive -
when data changes, all queries that depend on that data automatically
re-run on the client.

Example:
\`\`\`typescript
import { query } from './_generated/server';

export const listTodos = query(async (ctx) => {
  return await ctx.db.query('todos').collect();
});
\`\`\`

IMPORTANT: Queries cannot modify data. Use mutations for writes.
`
```

#### 2. Context Window Management

**Challenge:** LLM context windows are limited (e.g., 200k tokens for Claude Sonnet 3.5)

**Solution:** `ChatContextManager` (`chef-agent/ChatContextManager.ts:28`) intelligently manages context:

```typescript
// Context budget allocation:
const MAX_CONTEXT_SIZE = 180000; // characters (~45k tokens)

1. System prompts: ~60k chars (cached by Anthropic)
2. Relevant files: Up to 40k chars (top 16 most recently used files)
3. Message history: Up to 80k chars (collapsed old messages)
```

**File Selection Algorithm (LRU):**

```typescript
// ChatContextManager.relevantFiles()

1. Track when each file was last touched by assistant
2. Track when user manually edited files
3. Always include currently open file in editor
4. Sort files by recency (most recent first)
5. Select top N files until size budget exhausted
6. Return as formatted <boltAction> tags
```

**Message Truncation:**

```typescript
// ChatContextManager.prepareContext()

1. Calculate total message history size
2. If exceeds maxCollapsedMessagesSize:
   a. Find cutoff point (message index + part index)
   b. Remove tool results from old messages (keep only final output)
   c. Keep recent messages with full fidelity
3. Return truncated message list
```

**Caching Strategy:**

Chef leverages **Anthropic's prompt caching** to reduce costs:

```typescript
// Mark the last message for caching
message.providerOptions = {
  anthropic: {
    cacheControl: { type: 'ephemeral' }
  }
};

// This caches everything up to this point (system prompts + context)
// Cache hits: Save ~50% of input token costs
// Cache lifetime: 5 minutes (refreshed on each use)
```

#### 3. Tool Definition

**File:** `chef-agent/tools/`

Tools are defined using the AI SDK's tool format:

```typescript
// chef-agent/tools/edit.ts:21

export const editTool: Tool = {
  description: `
    Replace a string of text that appears exactly once in a file with
    a new string of text. Use this tool when fixing a bug or making
    a small tweak to a file.

    You MUST know a file's current contents before using this tool.
    The old and new parameters must be less than 1024 characters each.
  `,
  parameters: z.object({
    path: z.string().describe('The absolute path to the file to edit.'),
    old: z.string().describe('The fragment of text to replace.'),
    new: z.string().describe('The new fragment of text to replace it with.'),
  }),
};
```

**Available Tools:**

| Tool Name | Purpose | Parameters |
|-----------|---------|------------|
| `edit` | Edit file (find & replace) | `path`, `old`, `new` |
| `view` | View file contents | `path` |
| `deploy` | Deploy to Convex & start dev server | (none) |
| `npmInstall` | Install npm package | `packages: string[]` |
| `lookupDocs` | Search Convex documentation | `query` |
| `addEnvironmentVariables` | Add environment variables | `variables: Record<string, string>` |
| `getConvexDeploymentName` | Get deployment name | (none) |

#### 4. Streaming Response

**File:** `app/lib/.server/llm/convex-agent.ts:139`

```typescript
const result = streamText({
  model: provider.model,
  maxTokens: provider.maxTokens,
  messages: messagesForDataStream,
  tools: tools,
  toolChoice: shouldDisableTools ? 'none' : 'auto',
  onFinish: (result) => {
    // Called when LLM finishes generating
    // Record usage, log metrics, etc.
  },
  experimental_telemetry: {
    isEnabled: true,
    metadata: { chatInitialId, provider, ... }
  }
});

// Stream text to client
for await (const chunk of result.textStream) {
  dataStream.write(chunk);
}
```

**Streaming Format:**

The LLM streams text and tool calls as Server-Sent Events:

```
data: 0:"Let me create that for you.\n\n"
data: 2:[{"toolCallId":"call_123","toolName":"edit","args":{"path":"...","old":"...","new":"..."}}]
data: 0:"I've updated the file."
```

Types:
- `0:` - Text content
- `2:` - Tool calls
- `3:` - Tool results (sent back from client)

#### 5. Tool Execution & Results

**Client-Side Tool Execution:**

```typescript
// When LLM calls a tool:

1. Client receives tool call from stream
2. ActionRunner queues the action
3. Action executed in WebContainer
4. Result sent back to LLM as tool result message

// Example tool result:
{
  role: 'tool',
  content: 'File edited successfully',
  toolCallId: 'call_123'
}

// LLM receives this and can:
// - Continue with next action
// - Ask user for clarification
// - Confirm task completion
```

### Does Chef Execute Code or Only Generate It?

**Answer: Chef BOTH generates AND executes code.**

1. **Code Generation:**
   - LLM generates file contents (React components, Convex functions, etc.)
   - Files are written to WebContainer filesystem

2. **Code Execution:**
   - Vite dev server runs in WebContainer (browser)
   - Convex backend functions run on Convex servers
   - Generated app runs in preview iframe

**Execution Environment:**

```
┌─────────────────────────────────────┐
│  Browser (WebContainer)             │
│  ├─ Node.js runtime                 │
│  ├─ Vite dev server (port 5173)     │
│  ├─ Generated React app             │
│  └─ npm packages                    │
└─────────────────────────────────────┘
          ↕
┌─────────────────────────────────────┐
│  Convex Cloud                       │
│  ├─ Database                        │
│  ├─ Convex functions (queries,      │
│  │   mutations, actions)            │
│  ├─ Authentication                  │
│  └─ File storage                    │
└─────────────────────────────────────┘
```

### Does Chef Require Its Own Infrastructure?

**Answer: Hybrid - Local execution + Cloud services**

**Can be run locally:**
- ✅ Chef frontend (Remix app)
- ✅ WebContainer (runs in browser)
- ✅ Generated app preview

**Requires cloud services:**
- ❌ Convex database (hosted by Convex)
- ❌ LLM API calls (Anthropic, OpenAI, etc.)
- ❌ Authentication (WorkOS)

**Production Deployment:**

When Chef deploys a generated app to production:
- App is deployed to Convex cloud (convex.site)
- No Chef infrastructure required to run the deployed app
- Deployed app is standalone and fully functional

---

## Tool System

### Overview

Chef's **tool system** enables the LLM to perform actions beyond generating text. Tools are implemented as **function calls** using the Vercel AI SDK's tool format.

### How Tools Work

```
LLM decides to use a tool
      ↓
LLM returns tool call in structured format
      ↓
Client receives tool call from stream
      ↓
ActionRunner queues tool execution
      ↓
Tool executed in WebContainer or via API
      ↓
Result returned to LLM as tool result message
      ↓
LLM continues (next action or user response)
```

### Available Tools

#### 1. `edit` - File Editing Tool

**File:** `chef-agent/tools/edit.ts:21`

**Purpose:** Edit files using find & replace

**Parameters:**
- `path` (string): Absolute file path
- `old` (string): Text to find (max 1024 chars)
- `new` (string): Replacement text (max 1024 chars)

**Constraints:**
- The `old` text must appear **exactly once** in the file
- LLM must know the file's current contents (via `view` tool or context)
- Used for small, targeted edits

**Example:**
```typescript
// LLM calls:
{
  toolName: 'edit',
  args: {
    path: '/src/App.tsx',
    old: 'const [count, setCount] = useState(0)',
    new: 'const [count, setCount] = useState(10)'
  }
}

// Result:
"File edited successfully"
```

**Implementation** (`app/lib/runtime/action-runner.ts`):

```typescript
async #executeFileAction(action: FileAction) {
  const webcontainer = await this.#webcontainer;

  if (action.type === 'edit') {
    // Read current content
    const currentContent = await webcontainer.fs.readFile(action.path, 'utf-8');

    // Perform replacement
    const newContent = currentContent.replace(action.old, action.new);

    // Validate replacement occurred exactly once
    if (newContent === currentContent) {
      throw new Error('Text to replace not found');
    }
    if ((currentContent.match(action.old) || []).length > 1) {
      throw new Error('Text to replace appears multiple times');
    }

    // Write updated content
    await webcontainer.fs.writeFile(action.path, newContent);
  }
}
```

#### 2. `view` - File Viewing Tool

**File:** `chef-agent/tools/view.ts:8`

**Purpose:** Read file or directory contents

**Parameters:**
- `path` (string): Absolute path to file or directory

**Returns:**
- For files: File contents as string
- For directories: List of files and subdirectories

**Example:**
```typescript
// LLM calls:
{ toolName: 'view', args: { path: '/src/App.tsx' } }

// Result:
`
import { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);
  ...
}
`
```

**Use Cases:**
- LLM needs to see file contents before editing
- Debugging (check what was actually written)
- Directory exploration

#### 3. `deploy` - Deployment Tool

**File:** `chef-agent/tools/deploy.ts:19`

**Purpose:** Deploy app to Convex and start Vite dev server

**Parameters:** None

**What it does:**

1. **Start Convex dev server:** `npx convex dev`
   - Pushes Convex functions to cloud
   - Sets up database schema
   - Enables real-time sync

2. **Start Vite dev server:** `npm run dev:frontend`
   - Starts dev server on port 5173
   - Enables HMR (Hot Module Replacement)

3. **Return preview URL**

**Example:**
```typescript
// LLM calls:
{ toolName: 'deploy', args: {} }

// Execution:
$ npx convex dev
✓ Deployed functions to https://happy-animal-123.convex.cloud

$ npm run dev:frontend
  VITE v6.2.0  ready in 234 ms
  ➜  Local:   http://localhost:5173/

// Result:
"App deployed successfully. Preview: http://localhost:5173/"
```

**Error Handling:**

If esbuild errors occur (e.g., using Node.js-only packages):

```typescript
// deploy tool includes guidance:
`
If this tool call fails with esbuild bundler errors, a library that
requires Node.js APIs may be being used. Isolating those dependencies
into a Convex file of only actions with "use node" at the top is the
only way to fix this.
`

// LLM will automatically create a separate file with "use node"
```

#### 4. `npmInstall` - Package Installation Tool

**File:** `chef-agent/tools/npmInstall.ts:7`

**Purpose:** Install npm packages

**Parameters:**
- `packages` (string[]): Array of package names

**Example:**
```typescript
// LLM calls:
{ toolName: 'npmInstall', args: { packages: ['lodash', 'date-fns'] } }

// Execution:
$ npm install lodash date-fns
added 2 packages, and audited 123 packages in 4s

// Result:
"Packages installed successfully"
```

**Implementation:**

```typescript
async #executeShellAction(action: ShellAction) {
  const shell = this.#shellTerminal;
  const result = await shell.run(`npm install ${packages.join(' ')}`);

  if (result.exitCode !== 0) {
    throw new ActionCommandError('npm install failed', result.output);
  }

  return 'Packages installed successfully';
}
```

#### 5. `lookupDocs` - Documentation Lookup Tool

**File:** `chef-agent/tools/lookupDocs.ts`

**Purpose:** Search Convex documentation for specific topics

**Parameters:**
- `query` (string): Documentation topic to look up

**Available Topics:**
- Authentication patterns
- Database queries
- File storage
- HTTP endpoints
- Scheduled functions
- And many more...

**Example:**
```typescript
// LLM calls:
{ toolName: 'lookupDocs', args: { query: 'authentication' } }

// Result:
`
# Convex Authentication

Convex provides authentication via @convex-dev/auth...

[Returns relevant documentation excerpt]
`
```

**Why this tool exists:**

Even though the system prompt includes Convex guidelines, this tool allows:
- Refreshing LLM's memory on specific topics
- Handling edge cases not in initial guidelines
- Reducing context window usage (fetch docs on-demand)

#### 6. `addEnvironmentVariables` - Environment Variables Tool

**File:** `chef-agent/tools/addEnvironmentVariables.ts`

**Purpose:** Add environment variables to generated app

**Parameters:**
- `variables` (object): Key-value pairs of environment variables

**Example:**
```typescript
// LLM calls:
{
  toolName: 'addEnvironmentVariables',
  args: {
    variables: {
      OPENAI_API_KEY: 'sk-...',
      DATABASE_URL: 'postgres://...'
    }
  }
}

// Creates/updates .env.local file
```

#### 7. `getConvexDeploymentName` - Deployment Info Tool

**File:** `chef-agent/tools/getConvexDeploymentName.ts`

**Purpose:** Get the Convex deployment name for the current project

**Parameters:** None

**Returns:** `"happy-animal-123"` (deployment name)

**Use Case:** LLM needs deployment URL for documentation or user communication

### Tool Execution Flow (Detailed)

```typescript
// 1. LLM decides to use a tool
// Stream from LLM includes:
{
  type: 'tool-call',
  toolCallId: 'call_abc123',
  toolName: 'edit',
  args: { path: '/src/App.tsx', old: '...', new: '...' }
}

// 2. Client receives tool call
// app/components/chat/BaseChat.client.tsx
const handleToolCall = (toolCall) => {
  actionRunner.addAction({
    actionId: generateId(),
    action: {
      type: 'toolUse',
      parsedContent: {
        state: 'call',
        toolName: toolCall.toolName,
        args: toolCall.args,
        toolCallId: toolCall.toolCallId
      }
    }
  });
};

// 3. ActionRunner queues and executes
// app/lib/runtime/action-runner.ts
async runAction(data) {
  // Mark as running
  this.updateAction(actionId, { status: 'running' });

  // Execute based on tool name
  let result;
  try {
    result = await this.#executeToolCall(data.action);
    this.updateAction(actionId, { status: 'complete' });
  } catch (error) {
    this.updateAction(actionId, {
      status: 'failed',
      error: error.message
    });
    result = error.message;
  }

  // Send result back to LLM
  this.onToolCallComplete({
    kind: result instanceof Error ? 'error' : 'success',
    result: result,
    toolCallId: data.toolCallId,
    toolName: data.toolName
  });
}

// 4. Tool result sent to LLM
// Client sends tool result message:
{
  role: 'tool',
  content: 'File edited successfully',
  toolCallId: 'call_abc123'
}

// 5. LLM receives result and continues
// LLM can now:
// - Call another tool
// - Generate text response
// - Ask user a question
```

### Tool Result Handling

**Success:**
```typescript
{
  kind: 'success',
  result: 'File edited successfully',
  toolCallId: 'call_123',
  toolName: 'edit'
}

// LLM continues normally
```

**Error:**
```typescript
{
  kind: 'error',
  result: 'Error: Text to replace not found in file',
  toolCallId: 'call_123',
  toolName: 'edit'
}

// LLM receives error and can:
// 1. Try a different approach
// 2. Use 'view' tool to check file contents
// 3. Ask user for help
```

**Repeated Errors → Disable Tools:**

```typescript
// If LLM makes 3+ failed attempts:
if (errorCount >= 3) {
  shouldDisableTools = true;
  // Future LLM calls have toolChoice: 'none'
  // LLM can only generate text, not use tools
  // User must manually intervene
}
```

---

## State Management & Persistence

### Overview

Chef uses a **multi-layered state management** approach:

1. **Client State** (Nanostores) - Fast, reactive, client-side state
2. **WebContainer State** - Filesystem, processes, terminal output
3. **Convex Database** - Persistent storage, chat history, user data
4. **URL State** - Current chat ID, routing

### 1. Client State (Nanostores)

**Library:** Nanostores (lightweight reactive state, ~300 bytes)

**Key Stores:**

```typescript
// app/lib/stores/

// Chat state
chatId: WritableAtom<string | undefined>
sessionId: WritableAtom<string | undefined>
messages: WritableAtom<UIMessage[]>

// Workbench state (files, editor)
workbench: {
  files: MapStore<FileMap>,           // All files in project
  currentDocument: Atom<EditorDocument | undefined>,
  selectedFile: Atom<string | undefined>,
  unsavedFiles: MapStore<Set<string>>,
  modifiedFiles: MapStore<Set<string>>
}

// User state
profile: Atom<UserProfile | undefined>
usage: Atom<UsageInfo | undefined>

// UI state
theme: Atom<'light' | 'dark'>
sidebarOpen: Atom<boolean>
```

**Usage in Components:**

```typescript
import { useStore } from '@nanostores/react';
import { chatId, messages } from '~/lib/stores/chatId';

function ChatComponent() {
  const currentChatId = useStore(chatId);
  const currentMessages = useStore(messages);

  // Automatically re-renders when state changes
}
```

**Why Nanostores?**

- Very small bundle size
- Simple API
- Fast performance
- No Provider wrapper needed
- Works great with Remix/React

### 2. WebContainer State

**File:** `app/lib/webcontainer/index.ts`

WebContainer maintains its own internal state:

```typescript
interface WebContainerState {
  // Filesystem
  files: Map<string, FileNode>

  // Running processes
  processes: Map<string, WebContainerProcess>

  // Terminal output
  terminalOutput: string[]

  // Environment variables
  env: Record<string, string>

  // Current working directory
  cwd: string
}
```

**Filesystem Operations:**

```typescript
const webcontainer = await WebContainer.boot();

// Write file
await webcontainer.fs.writeFile('/src/App.tsx', content);

// Read file
const content = await webcontainer.fs.readFile('/src/App.tsx', 'utf-8');

// Read directory
const entries = await webcontainer.fs.readdir('/src');

// Watch for changes
webcontainer.fs.watch('/src', (event, filename) => {
  console.log(`${filename} changed`);
});
```

**Process Management:**

```typescript
// Start a process
const process = await webcontainer.spawn('npm', ['run', 'dev']);

// Read stdout
process.output.pipeTo(new WritableStream({
  write(chunk) {
    console.log(chunk);
  }
}));

// Wait for exit
const exitCode = await process.exit;
```

### 3. Convex Database Persistence

**Schema:** `convex/schema.ts`

**Key Tables:**

```typescript
// Sessions (chat sessions)
defineTable({
  teamSlug: v.string(),
  convexDeploymentName: v.optional(v.string()),
  title: v.string(),
  initialId: v.string(),  // Used as chat ID
  // ...
}).index("by_team", ["teamSlug"])

// Chat messages (compressed)
defineTable({
  sessionId: v.id("sessions"),
  compressed: v.bytes(),  // LZ4 compressed messages
  uncompressedSize: v.number(),
  // ...
}).index("by_session", ["sessionId"])

// User API keys (encrypted)
defineTable({
  userId: v.string(),
  provider: v.union(
    v.literal("anthropic"),
    v.literal("openai"),
    v.literal("google"),
    v.literal("xai")
  ),
  encryptedKey: v.string(),
  // ...
})

// Shared projects
defineTable({
  code: v.string(),  // Short sharing code
  sessionId: v.id("sessions"),
  createdBy: v.string(),
  // ...
}).index("by_code", ["code"])
```

**Message Compression:**

```typescript
// convex/compressMessages.ts

// Compress messages with LZ4
export async function compressMessages(
  messages: UIMessage[]
): Promise<ArrayBuffer> {
  const json = JSON.stringify(messages);
  const compressed = await lz4Compress(json);
  return compressed;
}

// Decompress messages
export async function decompressMessages(
  compressed: ArrayBuffer
): Promise<UIMessage[]> {
  const json = await lz4Decompress(compressed);
  return JSON.parse(json);
}

// Why LZ4?
// - Fast compression/decompression
// - Good compression ratio for text
// - Reduces Convex storage costs
// - Messages can be 100k+ characters
```

**Message Persistence Flow:**

```typescript
// 1. User sends message
const newMessage = { role: 'user', content: '...' };

// 2. Update client state (instant)
messages.set([...messages.get(), newMessage]);

// 3. Persist to Convex (async, in background)
const compressed = await compressMessages(messages.get());
await ctx.db.insert("chatMessagesStorageState", {
  sessionId: session._id,
  compressed: compressed,
  uncompressedSize: JSON.stringify(messages.get()).length
});

// 4. When loading chat history:
const stored = await ctx.db
  .query("chatMessagesStorageState")
  .withIndex("by_session", q => q.eq("sessionId", sessionId))
  .first();

const messages = await decompressMessages(stored.compressed);
```

### 4. URL State & Routing

**Routing:** File-based routing via Remix

```typescript
// Routes:
/                        → Landing page (_index.tsx)
/chat/:id                → Chat view (chat.$id.tsx)
/share/:code             → Shared project (share.$code.tsx)
/settings                → Settings (settings.tsx)
```

**Chat ID in URL:**

```typescript
// When creating a new chat:
const chatId = generateId();
navigate(`/chat/${chatId}`);

// When loading existing chat:
const { id } = useParams(); // From URL
const messages = useQuery(api.messages.listMessages, { chatId: id });
```

### State Synchronization Flow

```
User Action (e.g., send message)
      ↓
Update Client State (Nanostores)
      [UI updates immediately - optimistic update]
      ↓
Send to Server (/api/chat)
      ↓
LLM generates response (streaming)
      ↓
Update Client State (new messages)
      [UI updates as tokens arrive]
      ↓
Execute Tools (WebContainer operations)
      ↓
Update WebContainer State (files, processes)
      [Vite auto-reload]
      ↓
Persist to Convex (background)
      [Compressed messages saved to DB]
      ↓
Convex real-time sync
      [Other tabs/devices receive updates]
```

### Data Persistence Guarantees

**What is persisted:**
✅ Chat messages (compressed)
✅ File contents (snapshots)
✅ User settings (API keys, preferences)
✅ Sharing links
✅ Usage metrics

**What is NOT persisted:**
❌ WebContainer processes (ephemeral)
❌ Terminal output (ephemeral)
❌ Editor cursor position
❌ UI state (sidebar open/closed, etc.)

**Persistence Timing:**

- **Messages:** Persisted after each LLM turn completes
- **Files:** Persisted when tools execute successfully
- **Settings:** Persisted immediately on change
- **Usage:** Persisted after each LLM API call

---

## WebContainer Integration

### What is WebContainer?

**WebContainer** is a browser-based Node.js runtime created by StackBlitz. It enables running a complete Node.js environment (including npm, filesystem, and processes) entirely in the browser using WebAssembly.

**Key Features:**
- Full Node.js API compatibility
- Real filesystem operations
- npm package installation
- Process spawning (multiple concurrent processes)
- Network access (HTTP, WebSockets)
- Terminal emulation

**Limitations:**
- Some native Node.js modules don't work
- Performance slower than native Node.js
- Limited to browser security sandbox

### Why Chef Uses WebContainer

1. **No Server Required:** Code executes client-side (reduces infrastructure costs)
2. **Instant Preview:** Changes reflected immediately in browser
3. **Isolation:** Each user's code runs in isolated environment
4. **Security:** Sandboxed execution prevents malicious code from accessing user's system

### WebContainer Initialization

**File:** `app/lib/webcontainer/index.ts`

```typescript
// Initialize WebContainer
export async function getWebContainer(): Promise<WebContainer> {
  if (webcontainerInstance) {
    return webcontainerInstance;
  }

  webcontainerInstance = await WebContainer.boot({
    workdirName: 'project',
    coep: 'credentialless'  // Required for SharedArrayBuffer
  });

  return webcontainerInstance;
}
```

**Initialization Flow:**

```typescript
// 1. Load WebContainer snapshot (pre-built template)
// File: public/template-v123.bin
const snapshotUrl = '/template-v123.bin';
const snapshot = await fetch(snapshotUrl).then(r => r.arrayBuffer());

// 2. Boot WebContainer with snapshot
const webcontainer = await WebContainer.boot();
await webcontainer.loadSnapshot(snapshot);

// 3. Start processes
const viteProcess = await webcontainer.spawn('npm', ['run', 'dev:frontend']);
const convexProcess = await webcontainer.spawn('npx', ['convex', 'dev']);

// 4. Get preview URL
const viteUrl = await webcontainer.getServerUrl(5173);
// => https://<random>.webcontainer.io
```

**Why Use Snapshots?**

Instead of:
```typescript
// Slow: Run npm install in browser (~30-60 seconds)
await webcontainer.spawn('npm', ['install']);
```

Chef uses:
```typescript
// Fast: Load pre-built snapshot (~2 seconds)
await webcontainer.loadSnapshot(snapshot);
```

**Snapshot Creation:**

```bash
# On developer machine:
cd template/
npm install
npx @webcontainer/snapshot create . > ../public/template-v123.bin

# Result: template-v123.bin contains entire node_modules/
```

### File Operations in WebContainer

**Writing Files:**

```typescript
// From LLM tool execution:
const webcontainer = await getWebContainer();

// Single file
await webcontainer.fs.writeFile(
  '/src/App.tsx',
  'import React from "react";\n\n...',
  'utf-8'
);

// Multiple files (directory structure)
await webcontainer.mount({
  'src': {
    directory: {
      'App.tsx': { file: { contents: '...' } },
      'main.tsx': { file: { contents: '...' } },
      'components': {
        directory: {
          'Button.tsx': { file: { contents: '...' } }
        }
      }
    }
  }
});
```

**Reading Files:**

```typescript
// Single file
const content = await webcontainer.fs.readFile('/src/App.tsx', 'utf-8');

// Directory listing
const entries = await webcontainer.fs.readdir('/src', { withFileTypes: true });
for (const entry of entries) {
  if (entry.isFile()) {
    console.log('File:', entry.name);
  } else if (entry.isDirectory()) {
    console.log('Dir:', entry.name);
  }
}
```

**Watching Files:**

```typescript
// Watch for changes
const watcher = webcontainer.fs.watch('/src', { recursive: true });

watcher.addEventListener('change', (event) => {
  console.log('File changed:', event.filename);
  // Update file tree UI
});
```

### Process Management

**Starting Processes:**

```typescript
// Start Vite dev server
const viteProcess = await webcontainer.spawn('npm', ['run', 'dev:frontend'], {
  cwd: '/project',
  env: {
    NODE_ENV: 'development',
    PORT: '5173'
  }
});

// Stream stdout
viteProcess.output.pipeTo(new WritableStream({
  write(chunk) {
    terminal.write(chunk);  // Display in terminal UI
  }
}));

// Wait for completion
const exitCode = await viteProcess.exit;
console.log('Process exited with code:', exitCode);
```

**Multiple Concurrent Processes:**

```typescript
// Chef runs two processes simultaneously:

// 1. Convex dev server (backend)
const convexProcess = webcontainer.spawn('npx', ['convex', 'dev']);

// 2. Vite dev server (frontend)
const viteProcess = webcontainer.spawn('npm', ['run', 'dev:frontend']);

// Both run concurrently, communicating over network
```

**Process Communication:**

```typescript
// Convex and Vite communicate over HTTP:
// - Vite makes requests to Convex backend
// - Convex URL: https://<deployment>.convex.cloud
// - Vite uses Convex React hooks to fetch data

// Example:
// src/App.tsx (running in Vite)
const data = useQuery(api.myQuery);  // Calls Convex API
```

### Preview & Iframe Rendering

**Preview URL:**

```typescript
// Get WebContainer preview URL
const viteUrl = await webcontainer.getServerUrl(5173);
// => "https://webcontainer-abc123.stackblitz.io"

// Render in iframe
<iframe src={viteUrl} />
```

**Iframe Communication:**

**File:** `iframe-worker/worker.mts`

Chef injects a communication script into the iframe:

```typescript
// Injected into generated app's iframe
window.addEventListener('message', (event) => {
  if (event.data.type === 'NAVIGATE') {
    window.location.href = event.data.url;
  }

  if (event.data.type === 'RELOAD') {
    window.location.reload();
  }
});

// Chef can control iframe:
iframe.contentWindow.postMessage({ type: 'RELOAD' }, '*');
```

### Proxy for WebSocket Support

**Problem:** WebContainers need special proxy for WebSocket HMR (Hot Module Replacement)

**Solution:** `proxy/` package

```typescript
// proxy/proxy.cjs

// Proxies WebSocket connections from Chef domain to WebContainer domain
// This enables Vite HMR to work across different origins

const proxy = createProxyServer({
  target: webcontainerUrl,
  ws: true,  // Enable WebSocket proxying
  changeOrigin: true
});

proxy.listen(3000);
```

**Why Needed:**

- WebContainers serve from `*.webcontainer.io` domain
- Chef serves from `chef.convex.dev` domain
- Vite HMR WebSocket requires same-origin
- Proxy bridges the two domains

### WebContainer Limitations & Workarounds

**Limitations:**

1. **Native Modules Don't Work:**
   - Packages with native bindings (e.g., `sharp`, `sqlite3`) fail
   - **Workaround:** Use WASM alternatives or pure JS implementations

2. **Performance:**
   - Slower than native Node.js (running in WASM)
   - **Workaround:** Use template snapshots to skip npm install

3. **Memory:**
   - Browser memory limits (varies by browser)
   - **Workaround:** Limit project size, clean up unused files

4. **Network:**
   - CORS restrictions apply
   - **Workaround:** Use Convex proxies for third-party APIs

**Example Workaround (Node.js APIs):**

```typescript
// Problem: Library uses Node.js 'fs' module
import fs from 'fs'; // ❌ Fails in WebContainer

// Solution: Move to Convex action with "use node"
// convex/myAction.ts
"use node";  // ✅ Runs on Convex servers with full Node.js

import fs from 'fs';

export default action(async (ctx) => {
  const data = fs.readFileSync('file.txt', 'utf-8');
  return data;
});
```

---

## Limitations & Design Decisions

### Architectural Constraints

#### 1. Convex-Only Backend

**Decision:** Chef only generates Convex backends (not Express, Django, etc.)

**Reasoning:**
- Convex's declarative API is ideal for LLM code generation
- Type-safe query/mutation definitions
- No server configuration needed (zero-config)
- Real-time features built-in
- Simplifies system prompts (focused guidelines)

**Implication:**
- Cannot generate non-Convex backends
- Users must use Convex for database and server functions
- Trade-off: Less flexibility, more reliability

#### 2. WebContainer Execution Environment

**Decision:** Run code in browser via WebContainer (not server-side)

**Reasoning:**
- No server infrastructure needed (cost savings)
- Instant preview (no deployment step)
- Better security (sandboxed execution)
- Scales infinitely (client-side compute)

**Limitations:**
- Native Node.js modules don't work
- Slower performance than native
- Browser memory limits
- No access to local filesystem

**Workarounds:**
- Use WASM-compatible packages
- Move heavy compute to Convex actions with "use node"
- Pre-build template snapshots

#### 3. LLM Context Window Management

**Decision:** Aggressively truncate message history and selectively include files

**Reasoning:**
- LLM context windows are limited (200k tokens)
- Full project history quickly exceeds limits
- Need to balance: history + files + system prompts

**Strategy:**
- Cache system prompts (Anthropic prompt caching)
- Use LRU algorithm for file selection (last 16 files)
- Collapse old messages (remove tool results, keep summaries)
- Keep recent messages with full fidelity

**Implication:**
- LLM may "forget" old changes
- User may need to remind LLM about earlier decisions
- Trade-off: Cost/latency vs. memory

#### 4. Tool Limitations (Small Edits Only)

**Decision:** `edit` tool limited to 1024 character find/replace

**Reasoning:**
- Large replacements are error-prone (LLM may hallucinate)
- Small edits are more precise
- Forces LLM to make targeted changes

**Implication:**
- LLM cannot rewrite entire files in one edit
- Must break large changes into multiple edits
- Or write full file content in artifact

**Alternative Approach:**

```typescript
// If large rewrite needed, LLM uses artifact instead:
<boltArtifact id="..." title="Update App.tsx">
  <boltAction type="file" filePath="/src/App.tsx">
    [Full new file contents]
  </boltAction>
</boltArtifact>
```

#### 5. Single Model Provider Per Turn

**Decision:** Cannot switch LLM mid-conversation

**Reasoning:**
- Different models have different prompt formats
- Maintaining consistency is simpler
- Each model has different strengths/weaknesses

**Implication:**
- User must stick with chosen model for entire chat
- To switch models, must start new chat (or use subchat branching)

### Design Decisions

#### 1. Agentic Loop (Not One-Shot)

**Decision:** Use iterative agentic loop instead of one-shot generation

**Benefit:**
- Can recover from errors (retry failed actions)
- Can validate changes (run tests, check deployment)
- More robust than single-pass generation
- Better handling of complex requirements

**How it works:**

```
User Prompt → LLM generates plan → Execute actions → Check results
                    ↑_______________|
                   [Loop if errors]
```

#### 2. Streaming Responses

**Decision:** Stream LLM responses token-by-token

**Benefit:**
- User sees progress immediately (better UX)
- Can start executing actions before full response arrives
- Lower perceived latency

**Implementation:**
- Server-Sent Events (SSE) for streaming
- Client parses stream incrementally
- Actions executed as soon as complete

#### 3. Artifact-Based Output Format

**Decision:** LLM wraps code in custom XML tags (`<boltArtifact>`, `<boltAction>`)

**Benefit:**
- Clear separation of explanation vs. code
- Structured format easy to parse
- Supports multiple files in one response
- Compatible with streaming

**Format:**

```xml
<boltArtifact id="project-setup" title="Project Setup">
  <boltAction type="file" filePath="/src/App.tsx">
    [File contents]
  </boltAction>
  <boltAction type="file" filePath="/src/main.tsx">
    [File contents]
  </boltAction>
</boltArtifact>
```

#### 4. WorkOS Authentication (Not Custom Auth)

**Decision:** Use WorkOS for authentication

**Benefit:**
- Enterprise-grade auth out of the box
- Supports multiple providers (Google, GitHub, etc.)
- Managed service (no auth code to maintain)
- Easy integration with Convex

**Implication:**
- Requires WorkOS account for production deployment
- Limited customization of auth flows

#### 5. Compression for Message Storage

**Decision:** Use LZ4 compression for chat messages in Convex

**Benefit:**
- Chat messages can be 100k+ characters
- Convex charges per GB stored
- LZ4 is fast (low latency on decompress)
- ~10x compression ratio for text

**Trade-off:**
- Extra CPU for compress/decompress
- More complex code
- Worth it: Saves storage costs

#### 6. Prompt Caching

**Decision:** Use Anthropic's prompt caching for system prompts

**Benefit:**
- System prompts are ~60k characters (~15k tokens)
- Sent with every request
- Caching saves ~50% of input token costs
- Reduces latency (cached prompts process faster)

**How it works:**

```typescript
// Mark the last system message for caching
systemMessage.providerOptions = {
  anthropic: {
    cacheControl: { type: 'ephemeral' }
  }
};

// On subsequent requests:
// - Cache hit: Only pay for cache read (~10% of cost)
// - Cache miss: Pay full price + cache write
// - Cache lifetime: 5 minutes (refreshed on use)
```

**Cost Savings Example:**

```
Without caching:
- Input tokens: 15,000 (system) + 5,000 (context) = 20,000 tokens
- Cost: 20,000 * $0.003 / 1,000 = $0.06 per request

With caching (cache hit):
- Input tokens: 1,500 (cache read) + 5,000 (context) = 6,500 tokens
- Cost: 6,500 * $0.003 / 1,000 = $0.02 per request

Savings: 67% reduction in input token costs
```

### Known Limitations

#### 1. Cannot Generate Non-Convex Apps

Chef is **purpose-built for Convex**. It cannot generate:
- Express.js servers
- Django/Flask backends
- PostgreSQL/MySQL schemas
- Firebase/Supabase apps

**Workaround:** None. Use a different tool (e.g., v0.dev, bolt.new)

#### 2. WebContainer Package Compatibility

Some npm packages don't work in WebContainers:
- Native modules (e.g., `sharp`, `bcrypt`)
- Packages requiring full Node.js APIs
- Large WASM binaries

**Workaround:** Move to Convex actions with "use node"

#### 3. Context Window Forgetting

Due to context truncation:
- LLM may forget old changes
- May ask user to repeat information
- May recreate previously deleted code

**Workaround:**
- User can remind LLM ("remember we decided to use X")
- Use subchat branching to explore alternatives
- Start new chat if context becomes too polluted

#### 4. No Multi-File Refactoring

LLM cannot perform large-scale refactoring across many files:
- Rename symbol across 20 files: ❌
- Extract shared logic to new module: ❌

**Workaround:**
- Break refactoring into small steps
- User manually edits some files
- Use IDE refactoring tools, then tell Chef what changed

#### 5. Limited Error Recovery

If deployment fails multiple times:
- Tools get disabled (safety mechanism)
- LLM can only generate text (no actions)
- User must manually fix issue

**Workaround:**
- User can manually edit code in workbench
- Re-enable tools by asking Chef to try again
- Start new chat if stuck

---

## Extension Points

### Where to Add New Features

This section guides developers who want to extend Chef's capabilities.

#### 1. Adding New LLM Tools

**File:** `chef-agent/tools/`

**Steps:**

1. Create new tool definition:

```typescript
// chef-agent/tools/myNewTool.ts

import type { Tool } from 'ai';
import { z } from 'zod';

export const myNewToolParameters = z.object({
  param1: z.string().describe('Description of parameter'),
  param2: z.number().optional().describe('Optional parameter')
});

export const myNewTool: Tool = {
  description: `
    Detailed description of what this tool does.

    Include usage guidelines, constraints, and examples.
  `,
  parameters: myNewToolParameters,
};
```

2. Register tool in convex-agent:

```typescript
// app/lib/.server/llm/convex-agent.ts

import { myNewTool } from 'chef-agent/tools/myNewTool';

const tools: ConvexToolSet = {
  // ... existing tools
  myNewTool: myNewTool,
};
```

3. Implement tool execution:

```typescript
// app/lib/runtime/action-runner.ts

async #executeToolCall(action) {
  switch (action.parsedContent.toolName) {
    // ... existing cases

    case 'myNewTool':
      return await this.#executeMyNewTool(action.parsedContent.args);
  }
}

async #executeMyNewTool(args: { param1: string; param2?: number }) {
  // Implement tool logic here
  const result = await doSomething(args.param1, args.param2);
  return `Tool executed successfully: ${result}`;
}
```

4. Add types:

```typescript
// chef-agent/types.ts

export type ConvexToolName =
  | 'edit'
  | 'view'
  | 'deploy'
  | 'npmInstall'
  | 'myNewTool';  // Add here
```

#### 2. Adding New System Prompt Sections

**File:** `chef-agent/prompts/`

**Steps:**

1. Create new prompt file:

```typescript
// chef-agent/prompts/myGuidelines.ts

import { stripIndents } from '../utils/stripIndent';

export function myGuidelines(options: SystemPromptOptions) {
  if (!options.enableMyFeature) {
    return '';
  }

  return stripIndents`
    # My Feature Guidelines

    Here are best practices for using my feature:

    1. Always do X
    2. Never do Y
    3. Example:

    \`\`\`typescript
    // Code example
    \`\`\`
  `;
}
```

2. Add to system prompt:

```typescript
// chef-agent/prompts/system.ts

import { myGuidelines } from './myGuidelines';

export function generalSystemPrompt(options: SystemPromptOptions) {
  return stripIndents`
    ${GENERAL_SYSTEM_PROMPT_PRELUDE}
    ${convexGuidelines()}
    ${myGuidelines(options)}  // Add here
    ${solutionConstraints(options)}
    ...
  `;
}
```

3. Add option type:

```typescript
// chef-agent/types.ts

export type SystemPromptOptions = {
  enableBulkEdits: boolean;
  includeTemplate: boolean;
  enableMyFeature: boolean;  // Add here
  // ...
};
```

#### 3. Adding New Convex Functions

**File:** `convex/`

**Steps:**

1. Define schema (if needed):

```typescript
// convex/schema.ts

export default defineSchema({
  // ... existing tables

  myNewTable: defineTable({
    field1: v.string(),
    field2: v.number(),
    createdAt: v.number(),
  }).index("by_field1", ["field1"]),
});
```

2. Implement function:

```typescript
// convex/myNewFunction.ts

import { query, mutation } from './_generated/server';
import { v } from 'convex/values';

export const myQuery = query({
  args: { field1: v.string() },
  handler: async (ctx, args) => {
    return await ctx.db
      .query('myNewTable')
      .withIndex('by_field1', q => q.eq('field1', args.field1))
      .collect();
  }
});

export const myMutation = mutation({
  args: { field1: v.string(), field2: v.number() },
  handler: async (ctx, args) => {
    await ctx.db.insert('myNewTable', {
      field1: args.field1,
      field2: args.field2,
      createdAt: Date.now()
    });
  }
});
```

3. Use from client:

```typescript
// app/components/MyComponent.tsx

import { useQuery, useMutation } from 'convex/react';
import { api } from '@convex/_generated/api';

function MyComponent() {
  const data = useQuery(api.myNewFunction.myQuery, { field1: 'test' });
  const myMutation = useMutation(api.myNewFunction.myMutation);

  return (
    <button onClick={() => myMutation({ field1: 'test', field2: 42 })}>
      Execute
    </button>
  );
}
```

#### 4. Adding New UI Components

**File:** `app/components/`

**Steps:**

1. Create component:

```typescript
// app/components/MyComponent.tsx

import { useState } from 'react';

export function MyComponent({ prop1, prop2 }: MyComponentProps) {
  const [state, setState] = useState(initialState);

  return (
    <div className="my-component">
      {/* Component JSX */}
    </div>
  );
}

interface MyComponentProps {
  prop1: string;
  prop2: number;
}
```

2. Add to route:

```typescript
// app/routes/myRoute.tsx

import { MyComponent } from '~/components/MyComponent';

export default function MyRoute() {
  return (
    <div>
      <MyComponent prop1="test" prop2={42} />
    </div>
  );
}
```

#### 5. Adding New Model Providers

**File:** `app/lib/.server/llm/provider.ts`

**Steps:**

1. Add provider type:

```typescript
// app/lib/.server/llm/provider.ts

export type ModelProvider =
  | 'Anthropic'
  | 'OpenAI'
  | 'Google'
  | 'XAI'
  | 'MyNewProvider';  // Add here
```

2. Implement provider:

```typescript
// app/lib/.server/llm/provider.ts

import { createMyNewProvider } from 'my-provider-sdk';

export function getProvider(
  userApiKey: string | undefined,
  modelProvider: ModelProvider,
  modelChoice?: string
) {
  // ... existing providers

  if (modelProvider === 'MyNewProvider') {
    const apiKey = userApiKey || getEnv('MY_NEW_PROVIDER_API_KEY');
    if (!apiKey) {
      throw new Error('MY_NEW_PROVIDER_API_KEY not set');
    }

    return {
      model: createMyNewProvider(modelChoice || 'default-model'),
      maxTokens: 8000,
      options: {
        // Provider-specific options
      }
    };
  }

  // ...
}
```

3. Add to UI:

```typescript
// app/components/settings/ModelSettings.tsx

<select value={modelProvider} onChange={handleChange}>
  <option value="Anthropic">Anthropic (Claude)</option>
  <option value="OpenAI">OpenAI (GPT)</option>
  <option value="Google">Google (Gemini)</option>
  <option value="MyNewProvider">My New Provider</option>
</select>
```

#### 6. Adding New API Endpoints

**File:** `app/routes/`

**Steps:**

1. Create route file:

```typescript
// app/routes/api.myEndpoint.ts

import type { ActionFunctionArgs } from '@vercel/remix';

export async function action({ request }: ActionFunctionArgs) {
  const body = await request.json();

  // Process request
  const result = await processRequest(body);

  return new Response(JSON.stringify(result), {
    status: 200,
    headers: { 'Content-Type': 'application/json' }
  });
}
```

2. Call from client:

```typescript
// app/lib/api/myApi.ts

export async function callMyEndpoint(data: any) {
  const response = await fetch('/api/myEndpoint', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
  });

  return await response.json();
}
```

### Safe Extension Points

**Safe to modify (low risk of breaking Chef):**

✅ Add new tools (isolated changes)
✅ Add new Convex functions (backward compatible)
✅ Add new UI components (no impact on core logic)
✅ Extend system prompts (additive only)
✅ Add new model providers (isolated)

**Risky to modify (high risk of breaking Chef):**

⚠️ Change ChatContextManager logic (affects all chats)
⚠️ Modify message-parser (breaks streaming)
⚠️ Change ActionRunner execution flow (breaks tool execution)
⚠️ Modify Convex schema (requires migration)
⚠️ Change authentication flow (breaks login)

**Recommended Workflow for Extensions:**

1. Create feature branch
2. Add extension in isolated module
3. Test thoroughly (use test-kitchen)
4. Deploy to staging environment
5. Run evaluations (chefshot)
6. Merge to main

---

## Visual Flow Diagram

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                              USER                                   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ├─── Types prompt on landing page
                                │
                                ↓
┌─────────────────────────────────────────────────────────────────────┐
│                    CHEF WEB APP (Remix + React)                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Chat Interface                                              │   │
│  │  - Message history                                           │   │
│  │  - Input field                                               │   │
│  │  - Model settings                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  Workbench                                                   │   │
│  │  - File tree                                                 │   │
│  │  - Code editor (CodeMirror)                                  │   │
│  │  - Terminal (xterm.js)                                       │   │
│  │  - Preview iframe                                            │   │
│  └─────────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  State Management (Nanostores)                               │   │
│  │  - messages, files, currentDocument, usage                   │   │
│  └─────────────────────────────────────────────────────────────┘   │
└──────────────┬───────────────────────────┬──────────────────────────┘
               │                           │
               │ POST /api/chat            │ Real-time subscriptions
               │ (Streaming SSE)           │ (Convex hooks)
               │                           │
               ↓                           ↓
┌─────────────────────────────┐  ┌─────────────────────────────────┐
│   SERVER-SIDE API ROUTES    │  │      CONVEX DATABASE            │
│                             │  │                                 │
│  /api/chat                  │  │  ┌───────────────────────────┐ │
│  - Token usage check        │  │  │ Tables:                   │ │
│  - Call convexAgent()       │  │  │ - sessions                │ │
│  - Stream LLM response      │  │  │ - chatMessagesStorage     │ │
│                             │  │  │ - shares                  │ │
│  /api/enhance-prompt        │  │  │ - apiKeys                 │ │
│  /api/deploy-simple         │  │  │ - debugChatApiRequestLog  │ │
│  /api/convex/callback       │  │  └───────────────────────────┘ │
└───────────┬─────────────────┘  │  ┌───────────────────────────┐ │
            │                    │  │ Functions:                │ │
            │                    │  │ - messages.ts             │ │
            │                    │  │ - sessions.ts             │ │
            │                    │  │ - share.ts                │ │
            ↓                    │  │ - openaiProxy.ts          │ │
┌──────────────────────────────┐ │  └───────────────────────────┘ │
│  CHEF AGENT                  │ └─────────────────────────────────┘
│  (chef-agent/)               │
│                              │
│  ┌────────────────────────┐  │
│  │ ChatContextManager     │  │
│  │ - Select relevant files│  │
│  │ - Truncate messages    │  │
│  │ - Calculate token usage│  │
│  └────────────────────────┘  │
│                              │
│  ┌────────────────────────┐  │
│  │ System Prompts         │  │
│  │ - Role definition      │  │
│  │ - Convex guidelines    │  │
│  │ - Constraints          │  │
│  │ - Output format        │  │
│  └────────────────────────┘  │
│                              │
│  ┌────────────────────────┐  │
│  │ Tools                  │  │
│  │ - edit                 │  │
│  │ - view                 │  │
│  │ - deploy               │  │
│  │ - npmInstall           │  │
│  │ - lookupDocs           │  │
│  └────────────────────────┘  │
└───────────┬──────────────────┘
            │
            │ Vercel AI SDK
            │ (streamText)
            ↓
┌──────────────────────────────────────────────┐
│          LLM PROVIDER                        │
│  (Anthropic, OpenAI, Google, xAI, Bedrock)   │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Model:                                 │ │
│  │ - Claude Sonnet 4.5 (default)          │ │
│  │ - GPT-4, Gemini 2.5 Pro, etc.          │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Prompt Caching:                        │ │
│  │ - System prompts cached (~15k tokens)  │ │
│  │ - Cache lifetime: 5 minutes            │ │
│  │ - Saves ~50% input token costs         │ │
│  └────────────────────────────────────────┘ │
└───────────────┬──────────────────────────────┘
                │
                │ Streaming response
                │ (text + tool calls)
                ↓
┌──────────────────────────────────────────────┐
│      MESSAGE PARSER                          │
│  (chef-agent/message-parser.ts)              │
│                                              │
│  Parses streaming LLM output:                │
│  - Extract <boltArtifact> tags               │
│  - Extract <boltAction> tags                 │
│  - Parse tool calls                          │
│  - Clean markdown syntax                     │
└───────────────┬──────────────────────────────┘
                │
                │ Structured actions
                ↓
┌──────────────────────────────────────────────┐
│      ACTION RUNNER                           │
│  (app/lib/runtime/action-runner.ts)          │
│                                              │
│  Executes actions:                           │
│  - File writes/edits                         │
│  - Shell commands                            │
│  - Tool calls                                │
│                                              │
│  Queue management:                           │
│  - pending → running → complete/failed       │
└───────────────┬──────────────────────────────┘
                │
                │ File operations
                │ Shell commands
                ↓
┌──────────────────────────────────────────────┐
│      WEBCONTAINER                            │
│  (Browser-based Node.js runtime)             │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Filesystem                             │ │
│  │ - /src/                                │ │
│  │ - /convex/                             │ │
│  │ - /public/                             │ │
│  │ - /node_modules/ (from snapshot)       │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Processes                              │ │
│  │ - Vite dev server (port 5173)          │ │
│  │ - Convex dev server                    │ │
│  │ - npm install (when needed)            │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Terminal                               │ │
│  │ - stdout/stderr streams                │ │
│  │ - Exit codes                           │ │
│  └────────────────────────────────────────┘ │
└───────────────┬──────────────────────────────┘
                │
                │ HTTP (preview URL)
                ↓
┌──────────────────────────────────────────────┐
│      PREVIEW IFRAME                          │
│  (Generated app running in browser)          │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ React App                              │ │
│  │ - Components                           │ │
│  │ - Hooks (useQuery, useMutation)        │ │
│  │ - Real-time updates                    │ │
│  └────────────────────────────────────────┘ │
│                                              │
│  ┌────────────────────────────────────────┐ │
│  │ Convex Client                          │ │
│  │ - Queries/mutations                    │ │
│  │ - Real-time subscriptions              │ │
│  │ - Authentication                       │ │
│  └────────────────────────────────────────┘ │
└──────────────────────────────────────────────┘
```

### Request Flow (Detailed)

```
User: "Build a todo app"
       │
       │ 1. Client-side navigation to /chat/:id
       ↓
┌─────────────────────────┐
│ useInitializeChat()     │
│ - Create session        │
│ - Load WebContainer     │
│ - Load template snapshot│
└──────────┬──────────────┘
           │
           │ 2. POST /api/chat
           ↓
┌─────────────────────────┐
│ chatAction()            │
│ - Check token usage     │
│ - Decide API key        │
└──────────┬──────────────┘
           │
           │ 3. Call convexAgent()
           ↓
┌─────────────────────────┐
│ ChatContextManager      │
│ - Select relevant files │
│ - Truncate messages     │
└──────────┬──────────────┘
           │
           │ 4. Prepare prompt
           ↓
┌─────────────────────────────────────────┐
│ System Prompt:                          │
│ "You are Chef, an expert AI assistant…" │
│                                         │
│ Convex Guidelines (cached):             │
│ [37k lines of Convex best practices]    │
│                                         │
│ Relevant Files:                         │
│ <boltAction type="file" …>              │
│   [File contents]                       │
│ </boltAction>                           │
│                                         │
│ Message History (collapsed):            │
│ User: "Add authentication"              │
│ Assistant: "I've added auth…"           │
│                                         │
│ Current User Message:                   │
│ "Build a todo app"                      │
└──────────┬──────────────────────────────┘
           │
           │ 5. streamText()
           ↓
┌─────────────────────────┐
│ Anthropic API           │
│ (Claude Sonnet 4.5)     │
└──────────┬──────────────┘
           │
           │ 6. Streaming response
           ↓
┌──────────────────────────────────────────────────────┐
│ LLM Response (streaming):                            │
│                                                      │
│ "I'll create a todo app with Convex backend…"       │
│                                                      │
│ <boltArtifact id="todo-app" title="Todo App">       │
│   <boltAction type="file" filePath="/src/App.tsx">  │
│     import { useState } from 'react';               │
│     import { useQuery, useMutation } …              │
│     [Full React component]                          │
│   </boltAction>                                     │
│                                                      │
│   <boltAction type="file" filePath="/convex/…">     │
│     [Convex schema and functions]                   │
│   </boltAction>                                     │
│ </boltArtifact>                                     │
│                                                      │
│ Tool Call: { toolName: 'deploy', args: {} }         │
└──────────┬───────────────────────────────────────────┘
           │
           │ 7. Parse stream
           ↓
┌─────────────────────────┐
│ StreamingMessageParser  │
│ - Extract artifacts     │
│ - Extract actions       │
│ - Parse tool calls      │
└──────────┬──────────────┘
           │
           │ 8. Execute actions
           ↓
┌─────────────────────────┐
│ ActionRunner            │
│ - Write /src/App.tsx    │
│ - Write /convex/…       │
│ - Execute 'deploy' tool │
└──────────┬──────────────┘
           │
           │ 9. WebContainer operations
           ↓
┌──────────────────────────────────────┐
│ WebContainer                         │
│ $ npx convex dev                     │
│ ✓ Deployed functions to Convex       │
│                                      │
│ $ npm run dev:frontend               │
│ ✓ Vite server started on port 5173  │
└──────────┬───────────────────────────┘
           │
           │ 10. Preview ready
           ↓
┌─────────────────────────┐
│ Preview Iframe          │
│ [Todo app running]      │
│                         │
│ ┌───────────────────┐   │
│ │ Add todo: ____    │   │
│ │ [✓] Buy milk      │   │
│ │ [ ] Write docs    │   │
│ └───────────────────┘   │
└─────────────────────────┘
           │
           │ 11. Tool result to LLM
           ↓
┌─────────────────────────────────────┐
│ Tool Result:                        │
│ "App deployed successfully.         │
│  Preview: https://…webcontainer.io" │
└──────────┬──────────────────────────┘
           │
           │ 12. LLM confirms
           ↓
┌─────────────────────────────────────────────────┐
│ "I've created a todo app with:                  │
│ - Add/remove todos                              │
│ - Mark todos as complete                        │
│ - Convex backend with real-time sync            │
│                                                 │
│ The app is running in the preview. Try it out!" │
└─────────────────────────────────────────────────┘
           │
           │ 13. User sees result
           ↓
       USER
```

### Tool Execution Flow

```
LLM calls tool: { toolName: 'edit', args: {…} }
       │
       │ 1. Client receives tool call
       ↓
┌──────────────────────────┐
│ ActionRunner.addAction() │
│ - Create action state    │
│ - Status: 'pending'      │
└──────────┬───────────────┘
           │
           │ 2. Queue for execution
           ↓
┌─────────────────────────────┐
│ ActionRunner.runAction()    │
│ - Status: 'running'         │
│ - Check for duplicate calls │
└──────────┬──────────────────┘
           │
           │ 3. Execute based on type
           ↓
     ┌─────┴─────┐
     │ File edit │
     └─────┬─────┘
           │
           ↓
┌──────────────────────────────┐
│ #executeFileAction()         │
│ 1. Get WebContainer          │
│ 2. Read current file         │
│ 3. Perform find & replace    │
│ 4. Validate replacement      │
│ 5. Write updated file        │
└──────────┬───────────────────┘
           │
           │ 4. WebContainer operation
           ↓
┌──────────────────────────────┐
│ webcontainer.fs.writeFile()  │
│ - Update virtual filesystem  │
│ - Trigger Vite HMR           │
└──────────┬───────────────────┘
           │
           │ 5. Update UI state
           ↓
┌──────────────────────────────┐
│ workbenchStore.files.setKey()│
│ - Update file tree           │
│ - Update editor              │
│ - Mark as modified           │
└──────────┬───────────────────┘
           │
           │ 6. Mark complete
           ↓
┌──────────────────────────────┐
│ ActionRunner.updateAction()  │
│ - Status: 'complete'         │
└──────────┬───────────────────┘
           │
           │ 7. Return result to LLM
           ↓
┌──────────────────────────────┐
│ onToolCallComplete()         │
│ {                            │
│   kind: 'success',           │
│   result: 'File edited',     │
│   toolCallId: '...',         │
│   toolName: 'edit'           │
│ }                            │
└──────────────────────────────┘
```

---

## Conclusion

Chef is a sophisticated **full-stack AI app builder** that combines:

- **Powerful LLMs** (Claude, GPT, Gemini) for code generation
- **Convex backend** for zero-config database and real-time features
- **WebContainers** for browser-based code execution
- **Agentic loop** for iterative development and error recovery
- **Comprehensive system prompts** that teach LLMs best practices

The architecture is designed for:
- **Reliability:** Iterative agent loop, error recovery, validation
- **Performance:** Prompt caching, compression, WebContainer snapshots
- **Scalability:** Client-side execution, Convex's reactive backend
- **Extensibility:** Modular tools, pluggable LLM providers, clear extension points

**Key Takeaways:**

1. Chef BOTH generates AND executes code (not just generation)
2. Execution happens in browser (WebContainer) + Convex cloud
3. LLMs are guided by extensive system prompts (~37k lines for Convex)
4. Context management is critical (LRU file selection, message truncation)
5. Tools enable LLMs to perform actions (edit, deploy, etc.)
6. State is managed across multiple layers (client, WebContainer, Convex)
7. The system is designed to be extended (new tools, prompts, providers)

This documentation should provide a complete understanding of Chef's architecture and enable developers to effectively work with, extend, and build upon the Chef codebase.
