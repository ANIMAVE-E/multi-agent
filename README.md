# Multi Agent Android

Native Kotlin / Jetpack Compose Android app for the Multi Agent workspace:
one **Main Agent (Leader)** plus **Employee** agents, each with its own
provider, API key, model, effort, role/persona and chatbot link. Fully
native — no WebView. Keys stay on your device, masked, never logged.

**Web version (Multi Agent Web):** https://github.com/ANIMAVE-E/multi-agent-prototype

This repository is the **Android** app only. The web version lives in its
own repository above.
**Live web demo:** https://multi-agent-prototype.vercel.app/

Current version: **v1.9.0** (versionCode 54).

## Architecture

![Multi Agent Architecture](docs/architecture.svg)

Full backend Architecture: Main Leader → DAG Dealer & Splitter → Guard &
Smart Router → Employee tiers (Fast / Power / Specialist) → Checker &
Merger → Main Final → Final Result, with Shared Context & Semantic Cache,
Scoped Workspace & Tool Sandbox, Closed-Loop Monitor & Rebalancer and a
Targeted Retry-Fix Loop. Interactive version: `docs/architecture.html`.

## Features

- Chat with the Main Agent; it creates and coordinates Employees per task.
- Model picker per agent (pinned models), real effort levels, model testing
  inside Employee cards with saved results.
- Monitor: tokens (cached vs uncached), API calls, delegation, Detailed Log.
- VM section: connect your own workspace server, live SSE run streaming,
  bridge ping, metrics and full log.
- Universal MCP: connect any MCP server for Main and Employees.
- In-chat diagram/chart/code/preview cards, voice call with the Main Agent,
  GitHub connect/clone/push from the app.
- In-app OTA updates.

## Screenshots

| Chat | Agents |
|---|---|
| ![Multi Agent Android chat](docs/screenshots/app-chat.png) | ![Agents](docs/screenshots/app-agents.png) |

## Build

Open in Android Studio (or Google AI Studio) and run the `app` module.
Release signing reads passwords from environment variables
(`MULTI_AGENT_STORE_PASSWORD`, `MULTI_AGENT_KEY_PASSWORD`) — no secrets in
the repo. Bring your own provider API key in the app's Add API flow.

## Contributing

Issues and PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).
Web and app are maintained as two repos: this one for Android,
[multi-agent-prototype](https://github.com/ANIMAVE-E/multi-agent-prototype)
for web.
