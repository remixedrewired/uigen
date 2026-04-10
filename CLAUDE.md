# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack, Node.js compat shim required)
npm run dev

# Build
npm run build

# Lint
npm run lint

# Run all tests
npm test

# Run a single test file
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx

# Reset database (destructive)
npm run db:reset
```

The `NODE_OPTIONS='--require ./node-compat.cjs'` shim is injected automatically by all npm scripts — do not remove it, it is required for Next.js 15 + Node.js compatibility.

## Architecture

### Overview
UIGen is a Next.js 15 App Router application where users describe React components in a chat, Claude generates them via tool calls, and the result is rendered live in an iframe — all without writing any files to disk.

### Core data flow
1. **Chat** (`src/app/api/chat/route.ts`) — receives messages + serialized VFS state, streams Claude's response using Vercel AI SDK. Claude uses two tools: `str_replace_editor` (create/edit files) and `file_manager` (rename/delete).
2. **Virtual File System** (`src/lib/file-system.ts`) — in-memory tree of `FileNode` objects. The single source of truth for all generated files. Serializes to a plain `Record<string, FileNode>` for API transport and Prisma storage.
3. **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) — wraps the VFS for React. Also owns `handleToolCall`, which applies AI tool calls (str_replace_editor / file_manager) directly to the VFS and triggers re-renders via `refreshTrigger`.
4. **ChatContext** (`src/lib/contexts/chat-context.tsx`) — thin wrapper around Vercel AI SDK's `useChat`. Passes the serialized VFS as part of every request body so the API always has the current file state. Hooks `onToolCall` into `handleToolCall`.
5. **Preview** (`src/components/preview/PreviewFrame.tsx`) — on every `refreshTrigger`, reads all files from the VFS, runs them through Babel (via `jsx-transformer.ts`), creates blob URLs, builds an ES module import map, and sets `iframe.srcdoc` with the resulting HTML. Third-party package imports are resolved via `https://esm.sh/`. Tailwind CSS is loaded from CDN inside the iframe.
6. **JSX Transformer** (`src/lib/transform/jsx-transformer.ts`) — uses `@babel/standalone` to compile JSX/TSX in the browser. Handles missing local imports with placeholder modules so partial file trees don't crash the preview.

### Authentication & persistence
- JWT sessions stored in httpOnly cookies (`src/lib/auth.ts`). Secret defaults to `"development-secret-key"` — set `JWT_SECRET` env var in production.
- Prisma + SQLite (`prisma/schema.prisma`). Generated client outputs to `src/generated/prisma/`.
- Projects store messages and VFS state as JSON strings in the `messages` / `data` columns.
- Anonymous users can work without signing in; work is tracked in `src/lib/anon-work-tracker.ts` (localStorage). On sign-in/sign-up, anon work can be imported into a project.

### AI generation rules (system prompt)
- Every project must have `/App.jsx` as the entry point with a default export.
- Style with Tailwind, not inline styles.
- Import local files using the `@/` alias (e.g., `@/components/Button`).
- No HTML files — the virtual FS only needs JS/JSX/TSX and CSS.

### Key paths
| Path | Purpose |
|------|---------|
| `src/app/api/chat/route.ts` | Streaming AI endpoint |
| `src/lib/file-system.ts` | VirtualFileSystem class |
| `src/lib/contexts/file-system-context.tsx` | VFS React context + tool call handler |
| `src/lib/contexts/chat-context.tsx` | Chat state via Vercel AI SDK |
| `src/lib/transform/jsx-transformer.ts` | In-browser Babel transform + import map |
| `src/components/preview/PreviewFrame.tsx` | Live preview iframe |
| `src/lib/prompts/generation.tsx` | System prompt for Claude |
| `src/lib/tools/` | Tool definitions passed to Claude |
| `src/lib/auth.ts` | JWT session helpers (server-only) |
| `prisma/schema.prisma` | DB schema (User, Project) |

### Without an API key
Set no `ANTHROPIC_API_KEY` and the app uses a mock provider (`src/lib/provider.ts`) that returns static code. `maxSteps` is reduced to 4 in mock mode to prevent repetition.
