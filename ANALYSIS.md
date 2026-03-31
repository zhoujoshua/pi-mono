# Pi Monorepo - Project Analysis

## Overview

Pi is a full-stack AI Agent toolkit maintained by `@mariozechner`, currently at version **v0.64.0**. It provides everything from low-level LLM API abstractions to terminal/web interactive interfaces for building and deploying AI agents.

Licensed under MIT. Requires Node.js >= 20.0.0.

## Architecture

```
pi-ai (Unified LLM API)
  |
  v
pi-agent-core (Agent Runtime)
  |
  +---> pi-coding-agent (Terminal Coding Agent) <--- pi-tui (Terminal UI)
  |         |
  |         v
  |     pi-mom (Slack Bot)
  |
  +---> pi-web-ui (Web Chat UI)
  +---> pi-pods (GPU Deployment CLI)
```

## Package Details

### @mariozechner/pi-ai (~44 source files)

Unified multi-provider LLM API supporting:
- Anthropic, OpenAI, Google GenAI, Mistral, AWS Bedrock, Azure OpenAI
- Automatic model discovery and provider configuration
- Token/cost tracking and context persistence
- Tool calling for agentic workflows

Key dependencies: `@anthropic-ai/sdk`, `openai`, `@google/genai`, `@mistralai/mistralai`, `@aws-sdk/client-bedrock-runtime`, `@sinclair/typebox`, `ajv`

### @mariozechner/pi-agent-core (~5 source files)

Lightweight agent framework providing:
- Stateful agent with message history
- Tool execution and event-based streaming
- Transport abstraction and state management

Key dependency: `@mariozechner/pi-ai`

### @mariozechner/pi-coding-agent (~130+ source files) - Core Product

Full-featured interactive terminal coding agent (similar to Claude Code):
- File read/write/edit, Bash execution
- Session management with compaction
- Extension and Skills system
- Prompt templates and themes
- HTML export

Key dependencies: `@mariozechner/pi-ai`, `@mariozechner/pi-agent-core`, `@mariozechner/pi-tui`, `glob`, `marked`, `diff`

### @mariozechner/pi-tui (~25 source files)

Terminal UI framework featuring:
- Differential rendering for flicker-free output
- Component-based architecture (Text, Input, Editor, Markdown, SelectList, Image, Box, etc.)
- Theme support and autocomplete
- Kitty/iTerm2 inline image rendering
- CSI 2026 for atomic screen updates

Key dependencies: `chalk`, `marked`, `get-east-asian-width`

### @mariozechner/pi-web-ui (~75+ source files)

Web chat UI components built with mini-lit web components and Tailwind CSS v4:
- Message history and streaming
- Tool execution visualization
- Artifact support (HTML/SVG/Markdown/PDF/Excel)
- Local model support (Ollama, LM Studio, vLLM)

Key dependencies: `@mariozechner/pi-ai`, `pdfjs-dist`, `xlsx`, `lucide`

### @mariozechner/pi-mom (~16 source files)

Self-managing Slack bot that:
- Autonomously installs tools and configures credentials
- Executes bash commands, reads/writes files
- Maintains persistent workspace
- Supports Docker sandbox execution

Key dependencies: `@slack/socket-mode`, `@slack/web-api`, `@anthropic-ai/sandbox-runtime`, `croner`

### @mariozechner/pi-pods (~9 source files)

CLI for GPU pod deployment:
- Auto-configures vLLM for agentic workloads
- Smart GPU allocation for multiple models
- OpenAI-compatible API endpoints

Key dependencies: `@mariozechner/pi-agent-core`, `chalk`

## Tech Stack

| Category | Technology |
|----------|-----------|
| Language | TypeScript (ESM) |
| Runtime | Node.js >= 20 |
| Compiler | tsgo (TypeScript Go compiler preview) + tsx |
| Lint/Format | Biome 2.3.5 |
| Package Management | npm workspaces |
| Git Hooks | Husky |
| Web Components | mini-lit + Tailwind CSS v4 |

## Build & Development

```bash
npm install          # Install all dependencies
npm run build        # Build all packages (sequential: tui -> ai -> agent -> coding-agent -> mom -> web-ui -> pods)
npm run dev          # Watch mode for all packages (concurrent)
npm run check        # Biome lint + tsgo type check + browser smoke test
./test.sh            # Run tests (skips LLM-dependent tests without API keys)
./pi-test.sh         # Run pi from sources
```

## Key Design Decisions

1. **Layered architecture**: Clean separation between LLM API, agent runtime, and UI layers
2. **Provider agnostic**: `pi-ai` abstracts away provider differences, allowing the agent to work with any supported LLM
3. **Monorepo with npm workspaces**: All packages versioned together (0.64.0), ensuring compatibility
4. **Dual UI targets**: Both terminal (pi-tui) and web (pi-web-ui) interfaces share the same agent core
5. **Extension system**: The coding agent supports plugins via extensions and skills for customizability
