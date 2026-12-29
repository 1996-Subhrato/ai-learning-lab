# Feature Tracker

Where the app is today, and what it needs to become a full assistant like ChatGPT or Claude.

**App version:** v7.3.2 · **Last updated:** 2026-12-29

## How to use this tracker

- Categories are in **build order**, and so are the items inside each one. Work from top to bottom.
- Finish the **Must** items in a category before moving to the next. **Should** and **Could** items can wait.
- When an item changes, update its status and the progress table.

| Status | Meaning | | Priority | Meaning |
|---|---|---|---|---|
| ✅ | Done | | Must | The next categories depend on it, or it is unsafe to skip |
| 🟡 | Started | | Should | Users of ChatGPT or Claude expect it |
| ⬜ | Not started | | Could | Valuable, but not essential |

## Where the app is now

**Current stage:** a working single-user chat app that saves conversations in the browser.

- **Works today:** Gemini streaming, stop, regenerate, Markdown, multiple chats, automatic titles, rename, delete, and title search.
- **Half built:** PostgreSQL connects and has a schema and chat queries, but the app does not save chats to it.
- **Missing:** user accounts, file uploads, model choice, web search, tools, automated tests, and deployment.

**Do next:** 1.2 → 1.8, then 2.4.

## Progress

| Category | Done | Started | To do | Total |
|---|---|---|---|---|
| [1. Stability and Security Fixes](#1-stability-and-security-fixes) | 2 | 0 | 12 | 14 |
| [2. Database-Backed Chats](#2-database-backed-chats) | 3 | 0 | 7 | 10 |
| [3. Accounts and Access](#3-accounts-and-access) | 0 | 0 | 9 | 9 |
| [4. Core Chat Experience](#4-core-chat-experience) | 7 | 0 | 8 | 15 |
| [5. Chat Organization](#5-chat-organization) | 4 | 0 | 7 | 11 |
| [6. Quality and First Release](#6-quality-and-first-release) | 0 | 1 | 10 | 11 |
| [7. Models and Personalization](#7-models-and-personalization) | 1 | 1 | 8 | 10 |
| [8. Files and Images](#8-files-and-images) | 0 | 0 | 6 | 6 |
| [9. Knowledge and Tools](#9-knowledge-and-tools) | 0 | 0 | 9 | 9 |
| [10. Voice and Growth](#10-voice-and-growth) | 0 | 0 | 8 | 8 |
| **Total** | **17** | **2** | **84** | **103** |

## 1. Stability and Security Fixes

*Goal: make the existing app safe and reliable before building on it.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 1.1 | Sanitize AI Markdown and chat titles | ✅ | Must | Done in v7.3.1 with DOMPurify and plain-text titles |
| 1.2 | Make Stop cancel the Gemini request | ⬜ | Must | The server listens for `close` on `req`; it should use `res` |
| 1.3 | Keep replies visible when a title arrives | ⬜ | Must | `refreshUI()` clears a reply that is still streaming |
| 1.4 | Support long messages and long chats | ⬜ | Must | Requests over 100 KB fail; also needs a context limit strategy |
| 1.5 | Report failures in the middle of a reply | ⬜ | Must | Cut-off replies are currently saved as complete |
| 1.6 | Restore the user's text when sending fails | ⬜ | Must | The message is currently lost |
| 1.7 | Move `morgan` to production dependencies | ⬜ | Must | `npm install --omit=dev` breaks startup |
| 1.8 | Verify database SSL certificates | ⬜ | Must | `rejectUnauthorized` is `false` |
| 1.9 | Fix Regenerate button placement | ⬜ | Should | Missing after a stopped reply is reopened; stays on older replies |
| 1.10 | Return 400 for malformed messages | ⬜ | Should | A `null` message returns 500 |
| 1.11 | Close the mobile sidebar after choosing a chat | ⬜ | Should | |
| 1.12 | Preserve line breaks in user messages | ⬜ | Should | They are saved but collapse on screen |
| 1.13 | Remove or protect the OpenAI demo endpoints | ⬜ | Should | Anyone who can reach the server can spend API credit |
| 1.14 | Block public access to the database tables | ✅ | Must | Done in v7.3.2 with Row-Level Security |

## 2. Database-Backed Chats

*Goal: move conversations from the browser to PostgreSQL.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 2.1 | PostgreSQL connection and startup check | ✅ | Must | `config/db.js` |
| 2.2 | Chats and messages schema | ✅ | Must | `database/schema.sql` |
| 2.3 | Chat repository | ✅ | Must | Create, list, find, rename, delete |
| 2.4 | Message repository | ⬜ | Must | Create, list by chat, and replace on regenerate |
| 2.5 | Database migrations | ⬜ | Must | Later categories all change the schema |
| 2.6 | Chat and message API routes | ⬜ | Must | Needs 2.4 |
| 2.7 | Save messages while chatting | ⬜ | Must | Needs 2.6; include stopped replies |
| 2.8 | Load chats from the API in the frontend | ⬜ | Must | Browser IDs use `chat-<uuid>`; the database needs a plain UUID |
| 2.9 | Import existing `localStorage` chats | ⬜ | Should | Prevents losing current history |
| 2.10 | Load long chat lists and histories in pages | ⬜ | Should | |

## 3. Accounts and Access

*Goal: give each user private chats. Required before any public release.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 3.1 | Users table and chat ownership | ⬜ | Must | Needs 2.5 |
| 3.2 | Sign up, log in, and log out | ⬜ | Must | Prefer a proven authentication library or service |
| 3.3 | Secure sessions and protected routes | ⬜ | Must | Every chat query must check the owner |
| 3.4 | Rate limits and per-user usage limits | ⬜ | Must | Controls abuse and API cost |
| 3.5 | Security headers and CSRF protection | ⬜ | Must | |
| 3.6 | Email verification and password reset | ⬜ | Must | Not needed if 3.2 uses only social login |
| 3.7 | Google or GitHub login | ⬜ | Should | |
| 3.8 | Profile and settings page | ⬜ | Should | The name, "Pro Plan" label, and settings icon are placeholders |
| 3.9 | Export data and delete account | ⬜ | Should | |

## 4. Core Chat Experience

*Goal: make everyday chatting feel as good as ChatGPT or Claude.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 4.1 | Streaming replies | ✅ | Must | |
| 4.2 | Conversation context | ✅ | Must | |
| 4.3 | Markdown and code highlighting | ✅ | Must | |
| 4.4 | Stop generating | ✅ | Must | Server-side fix tracked in 1.2 |
| 4.5 | Regenerate a reply | ✅ | Must | Button fixes tracked in 1.9 |
| 4.6 | Copy a reply | ✅ | Must | |
| 4.7 | Typing indicator | ✅ | Should | |
| 4.8 | Retry button and clear error messages | ⬜ | Must | All failures currently show the same message |
| 4.9 | Copy button and language label on code blocks | ⬜ | Must | |
| 4.10 | Edit and resend a user message | ⬜ | Must | |
| 4.11 | Smart scrolling | ⬜ | Should | Stop forcing the page down when the user scrolls up |
| 4.12 | Welcome screen with suggested prompts | ⬜ | Should | New chats are blank |
| 4.13 | Versions of edited and regenerated replies | ⬜ | Should | Needs 4.10; Regenerate currently discards the old reply |
| 4.14 | Math and diagram rendering | ⬜ | Should | For example, KaTeX and Mermaid |
| 4.15 | Thumbs up and down feedback | ⬜ | Could | |

## 5. Chat Organization

*Goal: keep a large chat history easy to manage.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 5.1 | Multiple chats in a sidebar | ✅ | Must | |
| 5.2 | AI-generated titles | ✅ | Must | |
| 5.3 | Rename and delete chats | ✅ | Must | |
| 5.4 | Search by title | ✅ | Must | |
| 5.5 | Newest chats first, grouped by date | ⬜ | Must | Oldest chats are currently at the top |
| 5.6 | A URL for each chat | ⬜ | Should | Supports bookmarks and the browser's back button |
| 5.7 | Search inside messages | ⬜ | Should | PostgreSQL full-text search |
| 5.8 | Pin and archive chats | ⬜ | Should | |
| 5.9 | Share a read-only chat link | ⬜ | Should | |
| 5.10 | Export a chat | ⬜ | Could | Markdown or PDF |
| 5.11 | Temporary chats | ⬜ | Could | Not saved to history |

## 6. Quality and First Release

*Goal: put a tested version online, then keep improving it.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 6.1 | Split `script.js` into modules | ⬜ | Must | One file of about 950 lines holds most of the frontend |
| 6.2 | API and database tests | ⬜ | Must | There are no automated tests |
| 6.3 | Browser tests for the main chat flow | ⬜ | Must | |
| 6.4 | Linting and automated checks on GitHub | ⬜ | Must | Needs 6.2 |
| 6.5 | Health check and error monitoring | ⬜ | Must | |
| 6.6 | Hosting, HTTPS, and database backups | ⬜ | Must | **First public release** |
| 6.7 | Pin and self-host frontend libraries | ⬜ | Should | Marked and Lucide load the latest version from a CDN |
| 6.8 | Docker setup | ⬜ | Should | |
| 6.9 | Keyboard and screen reader review | 🟡 | Should | ARIA labels exist; dialogs do not trap focus |
| 6.10 | Light theme | ⬜ | Could | |
| 6.11 | Installable mobile app (PWA) | ⬜ | Could | |

## 7. Models and Personalization

*Goal: let users choose how the assistant thinks and responds.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 7.1 | Gemini integration | ✅ | Must | |
| 7.2 | Move to the current Gemini SDK | ⬜ | Must | Replace `@google/generative-ai` with `@google/genai` |
| 7.3 | One shared interface for AI providers | ⬜ | Must | Needed before adding more models |
| 7.4 | Default system prompt | ⬜ | Must | Sets the assistant's behavior |
| 7.5 | OpenAI, Claude, and OpenRouter in chat | 🟡 | Should | OpenAI and OpenRouter exist only as demo endpoints |
| 7.6 | Model picker | ⬜ | Should | Needs 7.3 |
| 7.7 | Custom instructions | ⬜ | Should | Needs 7.4 |
| 7.8 | Token and cost tracking | ⬜ | Should | Improves the limits from 3.4 |
| 7.9 | Extended thinking mode | ⬜ | Could | |
| 7.10 | Memory across chats | ⬜ | Could | Users must be able to view and delete memories |

## 8. Files and Images

*Goal: let users ask about their own content.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 8.1 | Secure file storage | ⬜ | Must | Type and size checks, with private access per user |
| 8.2 | Upload button, drag and drop, and paste | ⬜ | Must | |
| 8.3 | Image understanding | ⬜ | Must | |
| 8.4 | PDF and document chat | ⬜ | Must | |
| 8.5 | Spreadsheet and code file support | ⬜ | Should | |
| 8.6 | Image generation | ⬜ | Could | |

## 9. Knowledge and Tools

*Goal: let the assistant find information and take action.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 9.1 | Tool calling framework | ⬜ | Must | Base for most of this category |
| 9.2 | Web search with sources | ⬜ | Must | |
| 9.3 | Projects with shared files and instructions | ⬜ | Should | Needs 8.1 and 7.7 |
| 9.4 | Search across uploaded files (RAG) | ⬜ | Should | Embeddings can stay in PostgreSQL with `pgvector` |
| 9.5 | Artifacts or canvas panel | ⬜ | Should | Edit and preview code or documents beside the chat |
| 9.6 | Safe code execution and data analysis | ⬜ | Could | Must run in an isolated sandbox |
| 9.7 | Connectors through MCP | ⬜ | Could | For example, Google Drive or GitHub |
| 9.8 | Deep research | ⬜ | Could | Needs 9.2 |
| 9.9 | Agents for multi-step tasks | ⬜ | Could | Ask the user before important actions |

## 10. Voice and Growth

*Goal: add advanced features once people are using the app.*

| # | Item | Status | Priority | Notes |
|---|---|---|---|---|
| 10.1 | Voice input | ⬜ | Should | |
| 10.2 | Read replies aloud | ⬜ | Should | |
| 10.3 | Live voice conversation | ⬜ | Could | |
| 10.4 | Custom assistants | ⬜ | Could | Similar to custom GPTs |
| 10.5 | Scheduled tasks | ⬜ | Could | |
| 10.6 | Admin dashboard | ⬜ | Could | |
| 10.7 | Paid plans and billing | ⬜ | Could | Needs 7.8 |
| 10.8 | Team workspaces | ⬜ | Could | |
