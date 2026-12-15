# Welcome to CoachSteff's AI Workspace

**Human-centred tools for working with AI.** By Steff Vanhaverbeke, [CoachSteff.live](https://coachsteff.live).

[![Release](https://img.shields.io/github/v/release/CoachSteff/Start-Here?color=00BFFF&label=release)](https://github.com/CoachSteff/Start-Here/releases)
[![Licence: MIT](https://img.shields.io/github/license/CoachSteff/Start-Here?color=659E2E)](LICENSE)
[![Brand: all rights reserved](https://img.shields.io/badge/brand-all%20rights%20reserved-393939)](TRADEMARKS.md)
[![Purpose: educational example](https://img.shields.io/badge/purpose-educational%20example-7E00FF)](CONTRIBUTING.md)
[![Contributions: not accepted](https://img.shields.io/badge/contributions-not%20accepted-A61C38)](CONTRIBUTING.md)

> **Examples for educational purposes.** Every repository on this page is real work, published so you can learn from
> it. Copy, fork and adapt what you need under each repository's own licence, and leave the CoachSteff brand out.
> The repositories do not take contributions: issues and pull requests are closed without review, see
> [CONTRIBUTING.md](CONTRIBUTING.md).

I'm Steff Vanhaverbeke (she/her), a.k.a. CoachSteff: AI adoption coach, trainer and facilitator. I run CS Workx and
I'm a partner at [The House of Coaching](https://thehouseofcoaching.com) and [The House of AI](https://thehouseof.ai).
My work is about the human side of AI: cognitive agility, strategic thinking, and the skills that keep you in the
driver's seat.

This GitHub account is where I share the tools, skills and templates I use in my courses.

---

## Start with the learning space

The repos on this page are the hands-on half of my courses. The explanations, exercises and courses themselves live
on [coachsteff.live](https://coachsteff.live).

[Create a free account](https://coachsteff.live/account) and you get your own learning space, *Mijn leerruimte*, with:

- **Articles**: short, practical pieces on working with AI, agents, prompts, privacy and the AI Act, plus a toolkit of
  worksheets, checklists and templates.
- **Courses**: self-paced programmes such as AI Poweruser, Gemini & NotebookLM Poweruser, Imagineering and
  Toekomstdenken.
- **Workshops and events**: the [agenda](https://coachsteff.live/agenda) with my open trainings.

Three levels: **Learn** is free and covers reading and the first module of each course.
**[Leverage](https://coachsteff.live/leverage)** opens the full toolbox (slides, downloads, videos) at your own pace.
**[Leap](https://coachsteff.live/leap)** adds coaching and support from me.

Most of the content is in Dutch, with English and French translations.

---

## Skills for your AI agent

Skills are small instruction files (`SKILL.md`) that teach your agent a way of working. They run in Claude Code,
Craft Agents, Codex and any other tool that reads SKILL.md files.

### [handover-skills](https://github.com/CoachSteff/handover-skills)
Two skills, `/handover` and `/resume`, that keep long sessions with your agent from going off the rails. At the end
of a phase, the agent writes the real state of your project into files. In a fresh session, it reads them back,
checks them against your actual files and git, and only then carries on.

**When to use it:** your chats get long, your agent starts forgetting or contradicting itself, or you want to continue
tomorrow (or on another computer) exactly where you stopped. It goes with the article
[Hand-off in plaats van compacteren](https://coachsteff.live/hand-off-in-plaats-van-compacteren).

### [backlog-sprint-skills](https://github.com/CoachSteff/backlog-sprint-skills)
A project backlog with hard "done when" criteria, and sprints that hand its items to worker sessions and close them
only with evidence.

**When to use it:** your project has more work than one session, and you want your agent to pick the next thing,
finish it properly, and prove it.

### [superpowers-skill](https://github.com/CoachSteff/superpowers-skill)
The five-step protocol from my book *Finally Superpowers*, as one skill. Before you start, your agent asks for your
intent, your thinking mode, your scope, what stays human, and what "done" looks like.

**When to use it:** you want to stay in the driver's seat instead of drifting along with the agent.

### [secrets-skill](https://github.com/CoachSteff/secrets-skill)
A skill that keeps API keys in your operating system's own vault (macOS, Windows, Linux) instead of in plain files.

**When to use it:** your agent needs API keys and you don't want them lying around in `.env` files or chat history.

### [n8n-mcp-skills](https://github.com/CoachSteff/n8n-mcp-skills)
Skills to build, debug and manage [n8n](https://n8n.io) workflows by talking to your assistant, through the n8n API
and the n8n-mcp server. Works with Claude Desktop, Claude Code, ChatGPT Desktop and Codex.

**When to use it:** you follow my n8n automation course, or you build n8n workflows and want your AI to do the
clicking.

### [craft-agent-n8n](https://github.com/CoachSteff/craft-agent-n8n)
The same n8n work as a complete, ready-made Craft Agents workspace: sources, skills and instructions in one clone.

**When to use it:** you use Craft Agents and want an n8n workspace that works on day one.

---

## Memory and context for your agent

### [AgentBrain](https://github.com/CoachSteff/AgentBrain)
A light second brain for AI agents: a folder of small Markdown files and three skills to set it up, use it every day,
and tidy it up at night.

**When to use it:** you want your agent to remember decisions and lessons across sessions, in files you own.

### [WorkOS](https://github.com/CoachSteff/WorkOS)
A portable, file-based work operating system for knowledge workers. You keep your context (profile, projects, style)
in plain files you own, and any agent that can read files works with it. A GitHub template: click *Use this template*
and make it yours.

**When to use it:** you want AI that knows your situation without re-explaining it in every chat.

---

## Templates, workbooks and frameworks

### [vibe-coding-werkboek](https://github.com/CoachSteff/vibe-coding-werkboek)
The participant workbook for my course *Vibe Coding met AI* (in Dutch): five checklists and nine templates that take
you from an empty screen to a working, safe app built together with AI.

**When to use it:** you're building your first app with AI and want a route from idea to go-live.

### [imagineering](https://github.com/CoachSteff/imagineering)
An instruction set that turns your AI into a creative thinking partner. It asks about your challenge first, then
coaches, advises or facilitates with structured creativity frameworks. It pairs with the Imagineering course in the
learning space.

**When to use it:** you face a complex problem and want an AI that thinks with you instead of handing you the first
answer.

### [ai-adoption](https://github.com/CoachSteff/ai-adoption)
An open playbook for AI adoption in European organisations, with people at the centre: a five-phase adoption
approach, checklists per role, and the EU AI Act, NIS2 and GDPR in plain terms. Read it as a website at
[coachsteff.github.io/ai-adoption](https://coachsteff.github.io/ai-adoption/).

**When to use it:** you lead or support AI adoption in a team or company and want a structure to start from.

### [superprompt](https://github.com/CoachSteff/superprompt)
My framework for structured prompts, built around CRAFTER. Still useful for older and simpler models; today's models
need far less structure. The articles in the learning space show the current way of working.

---

## Apps and studios

### [future-thinking-studio](https://github.com/CoachSteff/future-thinking-studio)
A studio for systems thinking and strategic foresight: causal loop diagrams, simulation, scenarios and wind
tunnelling, in Dutch, English and French. The user guide lives in
[future-thinking-studio-docs](https://github.com/CoachSteff/future-thinking-studio-docs).

**When to use it:** you follow the Toekomstdenken course, or you want to map a system and test strategies against
possible futures.

### [creamymusic](https://github.com/CoachSteff/creamymusic)
An agent-first algorithmic music workstation: you write patterns, and an AI agent reads and edits them with you.
The one exception on this page: it welcomes contributions with a DCO sign-off.

**When to use it:** you want to see how an AI agent can be a real collaborator inside a creative tool.

### [creatorbud](https://github.com/CoachSteff/creatorbud)
A speech-to-vault assistant for Obsidian on macOS, with a karaoke teleprompter and a live concept visualiser.

**When to use it:** you present or record, and want your spoken words to land in your notes as you go.

---

## Design and websites

### [designed-by-coachsteff](https://github.com/CoachSteff/designed-by-coachsteff)
The design system behind every CoachSteff site and app: tokens, components, app templates and the design rules I
give my agents.

**When to use it:** you want to see how a design system can steer AI-built apps, and build your own.

### [supersite](https://github.com/CoachSteff/supersite)
A website framework on Next.js that you configure with YAML and markdown, with an AI chat assistant and SEO built in.

**When to use it:** you want a content site you can build and maintain mostly by describing it to your agent.

---

## Small tools

### [agentops](https://github.com/CoachSteff/agentops)
A lightweight macOS window that brings all your local agent tools and web interfaces together in one sidebar, without
the noise of a browser.

**When to use it:** you run several local services and you're tired of hunting through browser tabs.

### [agentshade](https://github.com/CoachSteff/agentshade)
A cinematic macOS screen shade that shows your AI agents at work, with models, harnesses and sessions in slowly
turning rings.

### [dayshade](https://github.com/CoachSteff/dayshade)
A living macOS wallpaper with soft gradients that follow the sun and light and dark mode.

### [cs-crawler-mcp](https://github.com/CoachSteff/cs-crawler-mcp)
An MCP server that lets your AI tools crawl web pages and bring back clean content.

**When to use it:** your agent needs live web content as context.

---

## Licences at a glance

Each repository carries its own licence; the CoachSteff name, logos and signature are reserved in all of them (see
each repository's `TRADEMARKS.md`).

| Repository | Licence |
|---|---|
| handover-skills, backlog-sprint-skills, WorkOS, future-thinking-studio-docs | CC BY-SA 4.0 |
| superpowers-skill, vibe-coding-werkboek | CC BY 4.0 |
| imagineering | CC BY-NC-SA 4.0 |
| AgentBrain | CC BY-SA 4.0 for text, GPL-3.0-or-later for scripts |
| n8n-mcp-skills, craft-agent-n8n, agentshade | GPL-3.0 |
| future-thinking-studio, dayshade | AGPL-3.0, content CC BY-SA 4.0 |
| secrets-skill, ai-adoption, superprompt, creamymusic, creatorbud, designed-by-coachsteff, supersite, agentops, cs-crawler-mcp, this page | MIT |

---

## The bigger picture

These tools are part of how I help people become **Superworkers**: professionals who combine their human strengths
with AI. Not by working harder, but by working differently. If that's what you're after, you're in the right place.

---

## Get in touch

- **Website and learning space:** [coachsteff.live](https://coachsteff.live)
- **Book an intro call:** [coachsteff.live/meet](https://coachsteff.live/meet)
- **LinkedIn:** [in/steffvanhaverbeke](https://www.linkedin.com/in/steffvanhaverbeke/)
- **YouTube:** [@coachstefflive](https://www.youtube.com/@coachstefflive)
- **Bluesky:** [@coachsteff.bsky.social](https://bsky.app/profile/coachsteff.bsky.social)
- **Instagram:** [@coachsteff](https://www.instagram.com/coachsteff/)

Questions about a course or working together go through the website, not through GitHub issues.
