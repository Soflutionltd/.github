<div align="center">

<img src="https://avatars.githubusercontent.com/Soflutionltd?s=160" width="80" alt="Soflution" />

# Soflution

**Local-first tools for AI coding agents, and native apps for macOS.**
Single binaries, no telemetry, your data stays on your machine.

[Website](https://soflution.com) · [X](https://x.com/soflution) · [Contact](mailto:contact@soflution.com)

</div>

## MCP tools for AI agents

Built for Claude Code, Cursor, VS Code and any client that speaks the
[Model Context Protocol](https://modelcontextprotocol.io).

| Project | What it does | Stack | License |
|---|---|---|---|
| [McpHub](https://github.com/Soflutionltd/McpHub) | Secure MCP gateway: every server behind 3 tools, started once for all your apps, sandboxed, secrets in the Keychain, tool pinning, audit log, code mode | Rust | MIT |
| [MemoryPilot](https://github.com/Soflutionltd/MemoryPilot) | Long-term memory for coding agents: hybrid search (BM25 + embeddings + rerank), temporal knowledge graph, finds a past Cursor or Claude Code conversation. One binary, one SQLite file | Rust | Source available |
| [Rocketwright](https://github.com/Soflutionltd/rocketwright) | Browser automation for agents: drive a real Chromium live, record a task once and replay it without an LLM | TypeScript | MIT |
| [BrandCheck](https://github.com/Soflutionltd/BrandCheck) | First look at whether a name is taken: domains, social networks, app stores, npm, GitHub | TypeScript | MIT |

## Apps

| Project | What it does |
|---|---|
| [Slate](https://github.com/Soflutionltd/Slate) | PDF reader and editor for macOS, built with Rust, Tauri and PDFium (AGPL-3.0) |
| [Courly](https://github.com/Soflutionltd/courly) | Mail, calendar and contacts for macOS in Rust: Microsoft 365, Outlook.com, IMAP, JMAP |
| [Glintmotion](https://github.com/Soflutionltd/glintmotion) | AI motion design studio for macOS: describe a video, polish it on a timeline |
| [LightFrame](https://github.com/Soflutionltd/LightFrame) | Open CMS and page builder that runs on your own Cloudflare account |

## Principles

- **Local first.** Tools run on your machine; nothing is sent to us.
- **One binary.** No runtime to install, no account to create.
- **Secure by default.** Sandboxed servers, secrets in the system keychain, explicit confirmations for risky actions.

Issues and pull requests are welcome on every public repository.
