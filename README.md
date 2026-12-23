# AI Assistant

![Version](https://img.shields.io/badge/version-7.3.1-blue)
![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![License](https://img.shields.io/badge/license-ISC-green)

A full-stack AI chat application powered by Google Gemini. It streams responses in real time, manages multiple conversations, and renders Markdown with syntax-highlighted code, using Express and vanilla JavaScript with no frontend framework or build step.

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [How It Works](#how-it-works)
- [Project Structure](#project-structure)
- [Project Status](#project-status)
- [Documentation](#documentation)
- [License](#license)

## Features

### AI chat

- **Streaming responses:** replies appear as Gemini generates them.
- **Conversation memory:** previous messages are sent as context, so follow-up questions work.
- **Stop generating:** interrupt a reply at any time and keep the partial text.
- **Regenerate:** replace the latest completed reply with a new one.
- **Copy response:** copy a completed reply to the clipboard, with visual confirmation.
- **Markdown and code:** formatted text and syntax-highlighted code blocks, sanitized before display.

### Chat management

- **Multiple chats:** create conversations and switch between them from the sidebar.
- **AI-generated titles:** new chats are named automatically after the first exchange.
- **Rename:** edit titles in a dialog with inline validation.
- **Delete:** remove chats through a confirmation dialog, with automatic selection of the next chat.
- **Search:** filter chats by title as you type, with a result count, clear button, and empty state.
- **Saved history:** chats and the active conversation are restored after a page reload using versioned `localStorage` data.

### Interface

- **Responsive dark theme:** desktop and mobile layouts with a collapsible mobile sidebar.
- **Smart input:** the message box grows as you type.
- **Typing indicator:** an animated indicator shows while waiting for the first words of a reply.
- **Auto-scroll:** the conversation follows new content as it streams.
- **Accessibility support:** ARIA labels on key controls, dialog roles, and live status announcements.

| Shortcut | Action |
|---|---|
| `Enter` | Send message |
| `Shift` + `Enter` | Insert a new line |
| `Esc` | Close a dialog, or clear the search while it is focused |

### Backend

- **Request validation:** message structure, roles, and content are checked before calling Gemini.
- **Server-side API keys:** provider keys are never sent to the browser.
- **Startup database check:** the server exits with an error if PostgreSQL is unreachable.
- **Database foundation:** a pooled connection layer, SQL schema, and parameterized chat repository. See [Project Status](#project-status).
- **Request logging:** HTTP requests are logged with Morgan.
- **OpenAI and OpenRouter examples:** two demo endpoints with fixed prompts, separate from the chat interface.

## Tech Stack

| Area | Technologies |
|---|---|
| Backend | [Node.js](https://nodejs.org/), [Express 5](https://expressjs.com/) |
| Frontend | HTML, CSS, vanilla JavaScript, [EJS](https://ejs.co/) |
| AI | [Google Gemini SDK](https://www.npmjs.com/package/@google/generative-ai), [OpenAI SDK](https://www.npmjs.com/package/openai) |
| Database | [PostgreSQL](https://www.postgresql.org/), [node-postgres](https://node-postgres.com/) |
| Rendering | [Marked](https://marked.js.org/), [highlight.js](https://highlightjs.org/), [DOMPurify](https://github.com/cure53/DOMPurify), [Lucide](https://lucide.dev/) |

## Getting Started

### Prerequisites

- Node.js 18 or later
- A [Google Gemini API key](https://aistudio.google.com/apikey)
- A PostgreSQL database that accepts SSL connections, such as a hosted Supabase database

### Installation

1. Clone the repository and install dependencies:

   ```bash
   git clone https://github.com/1996-Subhrato/ai-learning-lab.git
   cd ai-learning-lab
   npm install
   ```

2. Create a `.env` file in the project root using the values in [Configuration](#configuration).

3. Create the database tables with the [`psql`](https://www.postgresql.org/docs/current/app-psql.html) client, or run the contents of `database/schema.sql` in your provider's SQL editor:

   ```bash
   psql "your_database_url" -f database/schema.sql
   ```

4. Start the server:

   ```bash
   npm run dev
   ```

5. Open [http://localhost:5000](http://localhost:5000).

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start with Nodemon and restart on file changes |
| `npm start` | Start with Node.js |

## Configuration

```env
PORT=5000
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash
DATABASE_URL=postgresql://user:password@host:5432/database

# Optional: only used by the demo endpoints
OPENAI_API_KEY=your_openai_api_key
OPENROUTER_API_KEY=your_openrouter_api_key
```

| Variable | Required | Description |
|---|---|---|
| `GEMINI_API_KEY` | Yes | Authenticates requests to Gemini |
| `GEMINI_MODEL` | Yes | Gemini model used for replies and titles |
| `DATABASE_URL` | Yes | PostgreSQL connection string, checked at startup |
| `PORT` | No | Server port; defaults to `5000` |
| `OPENAI_API_KEY` | No | Used by `GET /openai` |
| `OPENROUTER_API_KEY` | No | Used by `GET /openai/open-router-ai` |

Never commit your `.env` file. It is already excluded by `.gitignore`.

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Chat interface |
| `POST` | `/google/chat` | Stream a reply as plain text |
| `POST` | `/google/title` | Generate a short chat title as JSON |
| `GET` | `/openai` | OpenAI demo with a fixed prompt |
| `GET` | `/openai/open-router-ai` | OpenRouter demo with a fixed prompt |

### `POST /google/chat`

Accepts the conversation in order. Each `role` must be `user` or `assistant`, and `content` must be a non-empty string.

```json
{
  "messages": [
    { "role": "user", "content": "What is Node.js?" },
    { "role": "assistant", "content": "Node.js is a JavaScript runtime." },
    { "role": "user", "content": "When should I use it?" }
  ]
}
```

### `POST /google/title`

Request:

```json
{ "message": "How do I center a div in CSS?" }
```

Example response:

```json
{ "title": "Centering a Div in CSS" }
```

## How It Works

```text
Browser (state + localStorage)
   │  POST /google/chat with conversation history
   ▼
Express (validate and convert messages)
   │  generateContentStream
   ▼
Google Gemini
   │  text chunks
   ▼
Express ──► Browser (render Markdown live, then save the reply)
```

After the first completed exchange, the browser calls `/google/title` to name the chat.

## Project Structure

```text
.
├── config/db.js                      # PostgreSQL connection pool and query helpers
├── database/schema.sql               # Chats and messages tables
├── docs/                             # Project documentation
├── prompts/
│   └── generateChatTitlePrompt.js    # Prompt for chat titles
├── public/
│   ├── css/style.css                 # Styles and responsive layout
│   └── js/
│       ├── script.js                 # Chat state, storage, streaming, and rendering
│       └── ui.js                     # Input behavior and mobile sidebar
├── repositories/chatRepository.js    # Chat database operations
├── routes/
│   ├── google-gemini.js              # Chat and title endpoints
│   ├── open-ai.js                    # OpenAI and OpenRouter demos
│   └── page.js                       # Chat page
├── utils/sanitizeChatTitle.js        # Generated title cleanup
├── views/index.ejs                   # Page template
└── server.js                         # Application entry point
```

## Project Status

This project is under active development and is not yet ready for public deployment.

- **Chat storage:** conversations are currently saved only in the browser. The PostgreSQL layer is in place, but it is not yet connected to the chat interface.
- **Security:** AI replies are sanitized before display, but user authentication has not been added yet.

See the [Feature Tracker](./docs/TRACKER.md) for current progress and planned work.

## Documentation

- [Architecture](./docs/ARCHITECTURE.md)
- [Changelog](./docs/CHANGELOG.md)
- [Project History](./docs/PROJECT_HISTORY.md)
- [Feature Tracker](./docs/TRACKER.md)
- [Roadmap](./docs/ROADMAP.md)
- [Learnings](./docs/LEARNINGS.md)

## License

Licensed under the ISC License, as declared in [`package.json`](./package.json).
