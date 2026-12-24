<p align="center">
  <img src="app-icon.png" alt="Pocket serve icon" width="128">
</p>

<h1 align="center">Pocket serve</h1>

<p align="center">
  <a href="https://github.com/Syntaxerr101/pocket-serve"><img src="https://img.shields.io/github/downloads/Syntaxerr101/pocket-serve/total" alt="Downloads"></a>
  <a href="https://github.com/Syntaxerr101/pocket-serve"><img src="https://img.shields.io/github/stars/Syntaxerr101/pocket-serve" alt="GitHub Stars"></a>
  <a href="https://t.me/pocketserve"><img src="https://img.shields.io/badge/Telegram-Channel-blue.svg?logo=telegram" alt="Telegram"></a>
</p>

<p align="center">Non official Native Android client for <code>opencode serve</code>.</p>

Pocket serve connects directly to your own opencode server over HTTP, so you can manage sessions and projects, chat with agents, inspect tools, configure MCP servers, and edit permissions from a phone or tablet.

**First public release · v1.0.1**

## Screenshots

| Main activity | Multiple tabs |
| :---: | :---: |
| <img src="screenshots/main-activity.png" width="90%"> | <img src="screenshots/multi-tabs1.png" width="90%"> |

| Multiple tabs split view |
| :---: |
| <img src="screenshots/multi-tabs2.png" width="90%"> |

| Chat and tools | Settings |
| :---: | :---: |
| <img src="screenshots/chat.png" width="90%"> | <img src="screenshots/settings.png" width="90%"> |

| Floating chat |
| :---: |
| <img src="screenshots/floating-chat.png" width="90%"> |

## Run `opencode serve`


Install opencode on the machine that hosts your project ([install guide](https://opencode.ai/docs)), then start the server:

```sh
opencode serve
```

The command works on Linux, macOS, and Windows. Keep the terminal open because the server prints the URL and password.

- On the same device: `http://127.0.0.1:4096`
- On another device: `http://<host-lan-ip>:4096`

### Connect Pocket serve

1. Open Pocket serve.
2. Enter the server URL and password.
3. Optionally choose a project directory, or leave **Server default**.
4. Tap **Test connection**, then **Save**.

## Features

- **Sessions and projects** — dashboard, search, create, rename, fork, delete, project directory picker, and server folder browser.
- **Chat and agents** — streaming Markdown, model and agent pickers, slash commands, file attachments, reasoning, tool cards, diffs, todos, questions, and inline permission prompts.
- **Tabs, panes, and floating chat** — keep multiple sessions open in tabs, a split view, or a floating window.
- **Subagent conversations** — read-only child sessions with running status and restored parent scroll position.
- **Server tools** — manage MCP servers and browse MCP resources, providers, models, agents, skills, commands, and saved permissions.
- **Permissions and rules** — per-tool Allow/Ask/Block, local permission rules, and global rules saved in the server's global `AGENTS.md` so every session reads them first.
- **Appearance** — dark, light, green, red, and system themes; English, French, Arabic, Hindi, and Chinese with RTL support and text-size presets.

## Requirements

- Android 4.4 (API 19) or later
- A running `opencode serve` instance (v2.6.x tested)
- Notification permission on Android 13+ for session notifications
- Overlay permission for floating chat

---

Developer: **Simo**
