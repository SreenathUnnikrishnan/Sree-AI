# Sree AI

**Sree AI** is a multi-feature AI assistant web application that brings model-powered conversations, code assistance, data analysis, image generation, web search, file handling, and email workflows into a single responsive interface.

> This README describes the implementation found in the supplied source archive. It does not assume that every integration has been deployed or that external services are configured.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [AI Providers and Integrations](#ai-providers-and-integrations)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Application Structure](#application-structure)
- [State and Data Persistence](#state-and-data-persistence)
- [Implementation Notes](#implementation-notes)
- [Limitations and Recommended Improvements](#limitations-and-recommended-improvements)

## Overview

Sree AI is designed as a unified workspace for interacting with different AI models and task-specific tools. Users can select an AI model, maintain conversations, switch between assistant modes, and work with uploaded files or web content.

The application uses a React and TypeScript frontend, Zustand for client-side state management, and the `@devvai/devv-code-backend` SDK for authentication and several AI-related services. OpenRouter is used as an additional model access layer.

## Features

### Multi-model AI chat

- Chat completion requests with streamed response rendering.
- Model selection across DevvAI and OpenRouter-backed models.
- Conversation templates for common tasks such as general chat, code review, creative writing, data analysis, business strategy, and research.
- Conversation history and model metadata stored with messages.

Models declared in the application include:

| Model label | Provider configured in source |
|---|---|
| Sree AI Default | DevvAI |
| Kimi K2 Advanced | DevvAI |
| GPT-4o | OpenRouter |
| Claude 3.5 Sonnet | OpenRouter |
| Llama 3.1 405B | OpenRouter |

Actual model availability depends on the backend/provider configuration and account access.

### Task-specific assistant modes

The unified feature panel exposes six modes:

- **Chat** — general-purpose AI conversations.
- **Code** — code generation, review, debugging, and improvement prompts.
- **Analysis** — data/document analysis and insight generation.
- **Image** — image generation and image transformation workflows.
- **Email** — AI-assisted professional email drafting.
- **Web Search** — search-assisted responses with source information.

### Image generation and transformation

The chat store calls the image-generation service with the `google/gemini-2.5-flash-image` model for text-to-image generation. It also supports passing uploaded image URLs into the generation request for image transformation.

### Web search and URL reading

- Search queries are sent through the backend SDK's web-search integration.
- Search results are attached to assistant messages and can be displayed with source links.
- URL content can be retrieved through the SDK web-reader integration.

### File handling

- File upload through the backend SDK.
- URL-based file import workflow.
- Uploaded-file metadata is associated with conversation messages.
- File-aware prompts can be sent to the assistant for analysis.

The exact set of supported file formats and the extent to which file contents are parsed are determined by the connected backend services. The frontend's upload support should not be interpreted as a guarantee that every file type is semantically readable by every model.

### Conversation management

- Create and switch between conversations.
- Search conversations by title and message content.
- Export conversations as TXT or JSON.
- Share conversation content through email.
- React to and bookmark messages.
- Virtualized message-list component for long conversations.
- Lazy image loading and responsive layouts.

### Authentication

The authentication store implements an email OTP flow through the Devv backend SDK. Protected chat functionality checks the persisted authentication state.

## Technology Stack

| Area | Technologies |
|---|---|
| Frontend | React 18, TypeScript |
| Build tool | Vite 6 |
| Routing | React Router DOM 6 |
| Styling | Tailwind CSS 3 |
| UI components | Radix UI primitives and shadcn/ui-style components |
| State management | Zustand with persistence middleware |
| AI model access | DevvAI SDK, OpenRouter |
| Image generation | Devv image-generation integration using Gemini 2.5 Flash Image |
| Web capabilities | Devv web search and web reader integrations |
| File upload | Devv backend upload integration |
| Icons | Lucide React |
| Data visualization | Recharts |
| Lists | react-window |

## Architecture

The codebase follows a component-based frontend architecture:

1. **Pages** provide the landing page and chat workspace.
2. **Components** implement the chat interface, feature panel, model selector, file upload, message rendering, and conversation controls.
3. **Zustand stores** manage authentication, conversations, messages, model selection, streaming state, and feature workflows.
4. **Backend SDK integrations** provide authentication, AI completions, image generation, web search, URL reading, uploads, and email delivery.

### Main application flow

```text
User
 |
 v
React UI (Pages and Components)
 |
 +--> Authentication Store
 |
 +--> Chat Store (Zustand)
        |
        +--> DevvAI completions
        |
        +--> OpenRouter completions
        |
        +--> Image generation
        |
        +--> Web search / URL reader
        |
        +--> File upload
        |
        +--> Email service
 |
 v
Conversation state persisted in browser storage
```

## AI Providers and Integrations

The source imports the following services from `@devvai/devv-code-backend`:

- `auth` — email OTP authentication and logout.
- `DevvAI` — chat completion access for Devv-hosted models.
- `OpenRouterAI` — chat completion access for configured OpenRouter models.
- `imageGen` — image generation and transformation.
- `webSearch` — search result retrieval.
- `upload` — file upload.
- `email` — email delivery for conversation sharing.
- `webReader` — URL content extraction, loaded when required.

These integrations require valid provider/backend configuration. No standalone `.env.example` file or complete environment-variable specification was present in the supplied archive. Use the configuration process supplied by the Devv backend environment and OpenRouter account; do not commit API keys, session identifiers, or other credentials to source control.

## Getting Started

### Prerequisites

- Node.js compatible with the installed Vite version.
- npm (or another compatible package manager).
- Access to the required Devv backend services.
- OpenRouter access for the models configured through OpenRouter.
- Required backend permissions and service configuration for authentication, uploads, email, web search, and image generation.

### Installation

Clone the repository and install dependencies:

```bash
git clone <your-repository-url>
cd <repository-directory>
npm install
```

### Run the development server

```bash
npm run dev
```

Vite normally serves the application at:

```text
http://localhost:5173
```

### Create a production build

```bash
npm run build
```

### Preview the production build

```bash
npm run preview
```

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run TypeScript project build checks and create the production bundle |
| `npm run lint` | Run ESLint |
| `npm run preview` | Preview the production build locally |

## Application Structure

```text
src/
├── components/
│   ├── ui/                       # Reusable UI primitives
│   ├── AdvancedFileUpload.tsx    # File upload and URL import UI
│   ├── AuthDialog.tsx            # Email OTP sign-in interface
│   ├── ChatInterface.tsx         # Chat interface implementation
│   ├── EnhancedChatInterface.tsx # Main enhanced chat workspace
│   ├── EnhancedMessageBubble.tsx # Message rendering and actions
│   ├── ModelSelector.tsx         # AI model selection
│   ├── UnifiedFeaturePanel.tsx   # Chat, code, analysis, image, email, search modes
│   ├── Sidebar.tsx               # Conversation navigation
│   ├── ShareConversation.tsx      # Conversation sharing UI
│   ├── ImageGenerator.tsx        # Image generation UI
│   ├── EmailSender.tsx           # Email workflow UI
│   ├── ConversationTemplates.tsx # Conversation starter templates
│   ├── VirtualizedMessageList.tsx# Virtualized message rendering
│   └── LazyImage.tsx             # Lazy-loaded images
├── hooks/                        # Responsive, debounce, throttle, and UI hooks
├── lib/
│   └── utils.ts                  # Shared utilities
├── pages/
│   ├── HomePage.tsx              # Landing page
│   ├── ChatPage.tsx              # Chat workspace page
│   └── NotFoundPage.tsx          # 404 page
├── store/
│   ├── auth-store.ts             # Authentication state
│   └── chat-store.ts             # Conversations and AI workflows
├── App.tsx                       # Application routes and providers
├── main.tsx                      # React entry point
└── index.css                     # Global styles and design tokens
```

## State and Data Persistence

Zustand stores the main client-side application state.

- Authentication state is persisted under `devv-auth-storage`.
- Conversation state, selected model, current conversation ID, and web-search preference are persisted under `devv-chat-storage`.
- Persistence uses browser `localStorage`.

This means the current implementation relies substantially on browser-local persistence. The source archive also contains a project-structure note describing a backend conversations table, but the inspected chat store uses Zustand persistence for the conversation data. A production deployment should verify whether server-side conversation synchronization is implemented and active.

## Implementation Notes

The following observations are based on the supplied source code:

1. `ChatPage.tsx` implements the chat workspace and checks authentication before rendering.
2. `App.tsx` currently registers the home route (`/`) and a wildcard 404 route, but does **not** register `/chat` or import `ChatPage`. The landing page navigates to `/chat`, so the route needs to be added for the intended chat navigation to work.
3. The package manifest uses `react-router-dom` version `6.22.1`; documentation should therefore refer to React Router DOM 6 rather than version 7.
4. The chat store persists conversations in browser storage. Do not describe this as verified server-side database persistence without implementing or confirming that synchronization.
5. The project contains several overlapping chat-interface components. Confirm which variants are actively used before removing or consolidating them.

## Limitations and Recommended Improvements

Before presenting the application as production-ready, consider the following work:

- **Routing:** Register `/chat` and connect it to `ChatPage`; add route-level protection where appropriate.
- **Credential management:** Verify provider credentials and backend configuration. Keep secrets out of client-side source code and public repositories.
- **Conversation persistence:** Decide whether conversations should remain browser-local or be synchronized to an authenticated backend database.
- **File understanding:** Verify which uploaded formats are actually parsed and passed to AI models. The current chat flow can add file metadata to prompts; this alone does not prove that the model receives the original file contents.
- **Cross-provider compatibility:** Test conversation-history handoff when switching between providers, including token limits and provider-specific message formats.
- **Error handling:** Add user-facing retry and recovery paths for failed model, upload, search, and email requests.
- **Security:** Review HTML generation for shared emails, validate imported URLs and uploaded files, and ensure authorization is enforced by backend services.
- **Quality assurance:** Add tests for authentication, model switching, streaming, uploads, exports, and the six feature modes.
- **Production checks:** Run the build and lint scripts, verify all external integrations in the deployment environment, and test the complete user journey.

## Project Status

The archive contains a substantial implementation of a multi-feature AI assistant frontend and its backend SDK integrations. However, the route-registration issue and the external-service configuration requirements should be resolved or verified before describing the application as deployment-ready.

---

**Sree AI** — One workspace for AI conversations, coding assistance, analysis, image generation, and research.
