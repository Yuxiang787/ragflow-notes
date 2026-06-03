# 06 — Frontend (React/TypeScript)

## Stack

| Tool | Role |
|------|------|
| React 18 | UI framework |
| TypeScript | Type safety |
| Vite | Dev server + bundler |
| Tailwind CSS | Utility-first styling |
| shadcn/ui | Component library (Radix UI primitives) |
| Zustand | Global state management |
| React Query / SWR | Server state & data fetching |
| React Flow | Canvas/workflow graph editor |

---

## Source Layout (`web/src/`)

```
web/src/
├── app.tsx             # Root component, router
├── routes.tsx          # Route definitions
├── pages/              # One folder per major UI section
│   ├── knowledge/      # Knowledge base management
│   ├── chat/           # Conversation UI
│   ├── flow/           # Agent canvas editor
│   ├── document/       # Document detail/viewer
│   └── home/           # Dashboard
├── components/         # Shared UI components
├── hooks/              # Custom React hooks (data fetching, SSE, etc.)
├── services/           # API client functions (fetch wrappers)
├── interfaces/         # TypeScript type definitions
├── locales/            # i18n strings
├── utils/              # Pure utility functions
└── constants/          # App-wide constants
```

---

## Data Fetching Pattern

API calls live in `web/src/services/`. Each file maps to a backend domain:

```typescript
// services/knowledgeService.ts
export async function listKnowledgeBases(): Promise<KnowledgeBase[]> { ... }
export async function createKnowledgeBase(data): Promise<KnowledgeBase> { ... }
```

These are called from hooks in `web/src/hooks/` which wrap them with React Query for caching, loading states, and error handling.

---

## SSE / Streaming

The chat UI receives streamed answers via SSE. The relevant hook listens to an `/events` endpoint and appends tokens to a local state variable as they arrive. Look in `web/src/hooks/` for hooks with names like `useSSE`, `useChat`, or `useCompletion`.

---

## Canvas (Agent Workflow Editor)

`web/src/pages/flow/` contains the visual canvas editor built on **React Flow**. Each component type in `agent/component/` has a corresponding frontend node:

- Node appearance: a React component in `web/src/pages/flow/nodes/`
- Node config panel: a form that opens when you click a node
- Edge rules: what connections are valid

When the user saves a canvas, the React Flow graph JSON is sent to the backend and stored in MySQL.

---

## State Management

- **Zustand stores** handle global UI state (current knowledge base, user info, theme)
- **React Query** handles server state (API data with caching)
- Local component state (`useState`) for ephemeral UI state

---

## i18n

Strings are in `web/src/locales/`. The app supports multiple languages. When adding UI text, use the `t()` hook from react-i18next rather than hardcoding English.

---

## Running Locally

```bash
cd web
npm install
npm run dev    # Vite dev server on :5173, proxies API to backend
```

The Vite config proxies `/v1/` requests to the backend. You need the backend running for real data.

---

## Things to Explore

- Trace one feature end-to-end: knowledge base creation from button click → API call → backend → response → UI update.
- Look at how the chat page handles SSE streaming tokens.
- Read a single node component in `pages/flow/nodes/` to understand the canvas node pattern.
