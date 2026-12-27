<img src="./assets/profile-cover.webp" alt="TecnoManu - AI, automation and development" width="100%" />

# Hi, I'm Manu (TecnoManu)

**Tech Lead at Bytetravel / Globely. Backend-first full-stack developer building AI tooling, MCP servers, ChatGPT Apps, and open-source utilities.**

I work mostly with **PHP, Laravel, TypeScript, JavaScript, Python, NestJS, FastAPI, Docker, MCP, and AI agents**.

My biggest project is **[APX](https://apxagent.app/)**: your own team of AI agents, open source and on your machine. Everything I build is at **[tecnomanu.com](https://tecnomanu.com/)**.

Right now I care most about:

- shared project context for AI-assisted teams
- agent workflows that stay practical and controllable
- MCP servers and ChatGPT Apps
- Laravel/backend systems, APIs, queues and integrations
- video automation for docs and social publishing
- local-first AI tools

[![Website](https://img.shields.io/badge/Web-tecnomanu.com-11383b)](https://tecnomanu.com/)
[![GitHub](https://img.shields.io/badge/GitHub-tecnomanu-181717?logo=github&logoColor=white)](https://github.com/tecnomanu)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Manuel%20Bru%C3%B1a-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manuelbrunia/)
[![Instagram](https://img.shields.io/badge/Instagram-@tecno.manu-E4405F?logo=instagram&logoColor=white)](https://www.instagram.com/tecno.manu/)
[![TikTok](https://img.shields.io/badge/TikTok-@tecno.manu-000000?logo=tiktok&logoColor=white)](https://www.tiktok.com/@tecno.manu)

---

<div align="center">
  <a href="https://apxagent.app/">
    <img src="./assets/apx-banner.webp" width="100%" alt="APX - Meet your crew. Your own team of AI agents, open source and on your machine." />
  </a>
  <h2>⚡ Now: APX, meet your crew</h2>
  <p>
    Your own team of AI agents, open source and on your machine. A super-agent that answers you anywhere, and a crew per project that works with your tools.
  </p>

```bash
curl -fsSL https://apxagent.app/install.sh | bash
```

  <p>
    <a href="https://github.com/agentprojectcontext/apx"><img alt="Repo" src="https://img.shields.io/badge/REPO-agentprojectcontext%2Fapx-4ade2f?style=for-the-badge&logo=github&logoColor=white&labelColor=050a12" /></a>
    <a href="https://apxagent.app/"><img alt="Website" src="https://img.shields.io/badge/WEB-apxagent.app-4ade2f?style=for-the-badge&logoColor=white&labelColor=050a12" /></a>
  </p>
</div>

---

## Now building

### APX

**APX** is an open-source home for your own team of AI agents, running on your machine.

- **One super-agent, everywhere.** It answers in the app, on your phone, and on Telegram, WhatsApp, Discord, Slack or iMessage.
- **A crew per project.** Agents with a role and their own notes. They hand work to each other and you follow every step.
- **Your tools and your models.** Skills, MCP servers and a browser you can watch them use, with ChatGPT, Claude, Gemini or local models. Claude Code and Codex sessions sit beside your chats.

It runs on macOS, Windows and Linux, with an Android app and your own server if you want one.

- Web and downloads: https://apxagent.app/
- Repo: https://github.com/agentprojectcontext/apx
- Install on macOS or Linux: `curl -fsSL https://apxagent.app/install.sh | bash`
- Install on Windows: `irm https://apxagent.app/install.ps1 | iex`

### APC - Agent Project Context

**APC (Agent Project Context)** is a separate thing from APX: an open convention, not an app, for storing durable AI project context in a shared `.apc/` folder.

The idea is simple:

> one project, one shared context layer.

APC helps teams avoid duplicating context across `.claude/`, `.cursor/`, `.codex/`, `.opencode/`, and other agent-specific folders.

- Web: https://agentprojectcontext.com/
- Repo: https://github.com/agentprojectcontext/agentprojectcontext

APC does not replace MCP. **APC organizes project context. MCP connects external tools.**

---

## Featured projects

### FrameVox

**FrameVox** is a video automation tool for creating publish-ready social videos with voice.

It is related to Video Docs Builder, but aimed more directly at producing short videos for social platforms: script, voice, visuals and export flow.

- Repo: https://github.com/tecnomanu/framevox

### Video Docs Builder

**Video Docs Builder** is an agent skill for generating narrated videos from web app flows.

It combines Playwright, TTS and FFmpeg to record browser interactions, narrate them and assemble synchronized `.mp4` videos. Useful for demos, onboarding, QA and living documentation.

- Repo: https://github.com/tecnomanu/video-docs-builder

### MCP Telegram Agent

**MCP Telegram Agent** is a TypeScript MCP server for sending Telegram notifications from AI agents.

It supports guided onboarding, config verification, `npx` execution and direct notification delivery from MCP-compatible clients.

- Repo: https://github.com/tecnomanu/mcp-telegram-agent

### Remove Background Local

Recent local-first AI utility for removing image backgrounds without uploading files to external servers.

It runs locally, has no API key requirement, supports batch processing, persistent sessions, multiple output formats, Electron desktop support and models like ISNet/BiRefNet.

- Repo: https://github.com/tecnomanu/remove-background-local
- npm: https://www.npmjs.com/package/remove-background-local

```bash
npx -y remove-background-local
npx -y remove-background-local@latest desktop install
```

### Work note: Bytetravel ChatGPT App

I worked on the **Bytetravel ChatGPT App**, published in the ChatGPT Apps directory.

- App: https://chatgpt.com/apps/bytetravel/asdk_app_69cbfe8a08cc819189985005d12166e1
- Current work: **Tech Lead at Globely**, a Bytetravel project.

---

## MCP and agent tooling

- [Agent Rules Kit](https://github.com/tecnomanu/agent-rules-kit) - CLI for scaffolding agent rules and MCP-ready guidance.
- [Agent Rules Kit MCP](https://github.com/tecnomanu/agent-rules-kit-mcp) - companion MCP server for running rules from agents.
- [Puppeteer Server](https://github.com/tecnomanu/puppeteer-server) - safe-by-default browser automation through MCP.
- [MCP Telegram Agent](https://github.com/tecnomanu/mcp-telegram-agent) - Telegram notifications from AI agents.
- [Bootstrap Project MCP](https://github.com/tecnomanu/bootstrap-project-mcp) - guided project generation from templates.
- [PAMPA](https://github.com/tecnomanu/pampa) - semantic code memory and MCP-compatible search for repositories.

---

## Backend, Laravel and infrastructure

- [PHP8 FPM + Nginx + Supervisor](https://github.com/tecnomanu/docker-php8-laravel-nginx-supervisor) - optimized Alpine image for Laravel/Lumen.
- [PHP 7.4 Laravel variants](https://github.com/tecnomanu/docker-php74-laravel-nginx-supervisor)
- [PHP 7.4 + MongoDB](https://github.com/tecnomanu/docker-php74-mongodb-nginx-supervisor)
- [Multitenant NestJS API base](https://github.com/tecnomanu/multitenant-nestjs-api-base) - SaaS multi-tenant boilerplate with auth, seeds and DevOps tooling.
- [Panel base Angular + Lumen](https://github.com/tecnomanu/panel-base-frontend-api) - internal panel frontend/backend starter.

---

## Contact

- GitHub: https://github.com/tecnomanu
- LinkedIn: https://www.linkedin.com/in/manuelbrunia/
- Instagram: https://www.instagram.com/tecno.manu/
- TikTok: https://www.tiktok.com/@tecno.manu
- Web: https://tecnomanu.com/

> Build fast. Ship simple. Keep context.
