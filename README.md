# Forgetly — Claude plugin

Your chats, posts and profile may be training AI models by default. Forgetly checks what each AI service keeps about you or your company, gives exact verified steps to switch it off, and drafts the legal requests when a toggle is not enough.

## Install

**Claude app (web, desktop):** Plugins → add a marketplace from a GitHub repository → `xelA31B/forgetly` → install **Forgetly**. Once approved in the Claude directory, search for **Forgetly** in Plugins.

**Claude Code (VS Code or terminal):**

```
/plugin marketplace add xelA31B/forgetly
/plugin install forgetly@forgetly
```

## Commands

Type `/` in Claude and pick a command:

| Command | What it does |
|---|---|
| `/privacy-check [services] [region] [personal or company]` | Privacy score, per-service findings (training, memory, retention, public data) and a step-by-step action plan with links |
| `/erasure-request [provider] [request type] [region]` | Ready-to-send access, deletion, correction or objection requests (GDPR, UK GDPR, CCPA) with channel, deadline and tracker |
| `/privacy-watch [services] [period]` | Verified briefing on privacy-policy changes, new training defaults and request deadlines |

## Covered services

ChatGPT, Gemini, Claude, Microsoft Copilot, GitHub Copilot, Meta AI (Facebook, Instagram, WhatsApp), LinkedIn, Grok (X), Perplexity, Mistral Le Chat, DeepSeek — and AI crawler controls for company websites.

## Sources (free, public)

| Source | What it adds |
|---|---|
| Official provider privacy policies, help centres and privacy portals | Current setting names, defaults and request channels |
| GDPR on EUR-Lex, EDPB Opinion 28/2024 | Rights to access, erasure, correction and objection; AI-training guidance |
| ICO (UK), California Privacy Protection Agency | UK and California rights, deadlines and complaint routes |
| National data protection authorities | Complaint forms when a provider does not respond |

Every finding shows the rule, what was checked and the source with its date. The plugin never needs access to your accounts: you change settings and send requests yourself.

## Where it works best

Works in all Claude apps. If a page cannot be opened directly, the plugin uses web search or asks you to open a link, and marks unchecked items. Claude Code gives the most complete checks.

## Reports

Concise reports in the language of your request, presented in the branded house style where supported. Schedule a regular re-check on your own frequency, day and time.

Not legal advice.

## License

MIT
