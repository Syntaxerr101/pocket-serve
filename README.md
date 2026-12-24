<p align="center">
  <img src="app-icon.png" alt="Pocket serve icon" width="128">
</p>

<h1 align="center">Pocket serve</h1>

<p align="center">Native Android client for <code>opencode serve</code>.</p>

Pocket serve connects directly to your own opencode server over HTTP, so you can manage sessions and projects, chat with agents, inspect tools, configure MCP servers, and edit permissions from a phone or tablet.

**First public release · v1.0.1**

## Screenshots

<!-- Save screenshots in docs/screenshots/ using these file names. -->

| Main activity | Multiple tabs |
| --- | --- |
| ![Main activity](screenshots/main-activity.png) | ![Multiple tabs and split view](screenshots/multi-tabs.png) |

| Chat and tools | Settings |
| --- | --- |
| ![Chat and tools](screenshots/chat.png) | ![Settings](screenshots/settings.png) |

| Permissions and rules | Floating chat |
| --- | --- |
| ![Permissions and rules](screenshots/permissions.png) | ![Floating chat](screenshots/floating-chat.png) |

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
