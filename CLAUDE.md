# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, Claude generates React/Tailwind code, and a sandboxed preview renders results in real-time. Components are persisted via Prisma/SQLite.

## Development Commands

```bash
# Development
npm run dev            # Start dev server with Turbopack
npm run lint           # Run ESLint

# Testing
npm run test           # Run Vitest tests
npx vitest run <file>  # Run a single test file

# Database
npm run setup          # Install deps + generate Prisma + run migrations
npm run db:reset       # Reset database (destructive)
npx prisma generate    # Regenerate Prisma client after schema changes
npx prisma studio      # Open Prisma database GUI

# Build
npm run build          # Production build
npm run start          # Start production server
```

## Architecture

### Core Flow
1. User enters component description in chat interface
2. Chat API (`/api/chat`) sends request to Claude with system prompt and tools
3. Claude generates code using `str_replace_editor` and `file_manager` tools
4. Virtual file system (in-memory) stores generated files
5. Preview iframe transforms JSX via Babel and renders components
6. Projects are saved to SQLite database via Prisma

### Key Directories
- `src/app/` - Next.js App Router pages and API routes
- `src/actions/` - Server actions for auth and project CRUD
- `src/components/chat/` - Chat interface (MessageList, MessageInput, ChatInterface)
- `src/components/editor/` - Monaco code editor and file tree
- `src/components/preview/` - Sandboxed iframe preview renderer
- `src/lib/contexts/` - React contexts (FileSystemContext, ChatContext)
- `src/lib/tools/` - AI tools (str_replace_editor, file_manager)
- `src/lib/prompts/` - System prompts for component generation
- `src/lib/transform/` - Babel JSX transformation for preview

### State Management
- **FileSystemContext**: Virtual file tree state, file CRUD operations
- **ChatContext**: Wraps Vercel AI SDK's useChat, handles tool calls and project persistence

### AI Integration
- Model: Claude Haiku 4.5 via `@ai-sdk/anthropic`
- Falls back to MockLanguageModel when `ANTHROPIC_API_KEY` is not set
- Tools enable Claude to create/edit files directly in the virtual file system
- Entry point must be `/App.jsx` - this is what the preview renders

### Virtual File System
The app uses an in-memory file system (`src/lib/file-system.ts`) rather than disk storage. Files are serialized to JSON and stored in the database. Key operations: `createFile`, `updateFile`, `deleteFile`, `renameFile`, `getFileContent`.

### Preview Rendering
`PreviewFrame.tsx` creates a sandboxed iframe that:
1. Receives file system content via postMessage
2. Transforms JSX to JS using Babel standalone
3. Resolves imports via esm.sh CDN import maps
4. Renders the App component with error boundaries

## Database Schema

The database schema is defined in `prisma/schema.prisma`. Reference it anytime you need to understand the structure of data stored in the database.

## Environment Variables

- `ANTHROPIC_API_KEY` - Required for real AI (falls back to mock without it)
- `JWT_SECRET` - Optional, defaults to dev key

## Testing

Tests use Vitest + Testing Library. Test files are colocated in `__tests__` directories next to source files. Run `npm test` or target specific files with `npx vitest run src/lib/__tests__/file-system.test.ts`.
