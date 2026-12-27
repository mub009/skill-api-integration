<p align="center">
  <img src="assets/banner.svg" alt="api-integration: clean, reusable API integrations in any programming language" width="100%">
</p>

<p align="center">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/version-1.0.0-152238" alt="Version 1.0.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-All%20rights%20reserved-5fd0a5" alt="License: all rights reserved"></a>
  <a href="skills/api-integration/SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skills-f5c451" alt="Agent Skills format"></a>
</p>

**api-integration** is a skill for AI coding tools. It makes the AI study your requirements first, then build the integration in a clean structure where every type of file has its own folder.

Use it for payment gateways, SMS, shipping, government or healthcare APIs, webhooks and SDKs, or to clean up old integration code.

**Contents:** [Benefits](#benefits) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Folder structure](#folder-structure) · [Languages](#languages) · [Install](#install) · [Safety](#safety) · [Contributing](#contributing)

## Benefits

| Benefit | How the skill helps |
| --- | --- |
| **Less rework** | You see a plan and approve it before any code is written |
| **Less repeated prompting** | Your structure rules are in the skill, so you don't explain them each time |
| **Easy to find things** | Statuses are in `Enums/`, fields in `DTO/`, logic in `Repositories/` |
| **Less duplicate code** | Shared code is written once and used by every provider |
| **Easier testing** | Logic is outside the controllers, and tests never call the live API |
| **Safer payments** | Retry rules help avoid charging a customer twice after a timeout |
| **Better security** | Keys stay out of code, logs are masked, webhook signatures are checked |
| **Easier handover** | Every integration has the same layout, so a new developer finds their way faster |

For one very small API call, this structure can be more than you need.

## Quick start

Run this in your project folder and choose your AI tools from the list. You need [Node.js](https://nodejs.org).

```bash
npx skills add mub009/skill-api-integration
```

Then tell your AI what to connect:

```text
Use api-integration. Connect my Laravel shop to this payment API: <documentation link>
```

## How it works

| Step | What the AI does |
| --- | --- |
| **1. Collect** | Reads your messages, files, the API documentation and your project |
| **2. Study** | Works out the operations, the data flow, what can be reused and what is missing |
| **3. Summarize** | Shows the goal, the files it will create, its assumptions and the open points |
| **4. Let you choose** | Start the work, add more details, or go through questions |
| **5. Build and check** | Writes the code and tests, then checks them against the rules |

## Folder structure

```text
Integrations/
├── Shared/            code used by every provider
└── {Provider}/
    ├── Enums/         statuses, types, endpoints
    ├── DTO/           getter and setter classes for request and response data
    ├── Repositories/  all logic and database access
    ├── Services/      one method per API operation
    ├── Client/        the only place that sends HTTP requests
    ├── Exceptions/    typed errors
    └── Contracts/, Mappers/, Webhooks/, Support/   only when needed
```

Every request follows the same path:

```text
Controller → Repository → Service → Client → API
```

- **Controllers only control data.** They take the request, check permission, call one repository method and return the response.
- **Code is written once.** The AI looks for existing code before it creates a new class.
- **Providers can be swapped.** When several providers do the same job, you change them in config.

## Languages

The skill works with any programming language. It has layouts for:

PHP (Laravel, CodeIgniter, CakePHP) · Node.js and TypeScript · Python · .NET · Java and Kotlin · Go · Ruby · Swift · Rust · C and C++ · Flutter · Godot

For other languages it gives the AI general rules. The code examples inside the skill are in PHP.

## Install

| Tool | Command |
| --- | --- |
| Claude Code | `npx skills add mub009/skill-api-integration -a claude-code` |
| OpenAI Codex | `npx skills add mub009/skill-api-integration -a codex` |
| Cursor | `npx skills add mub009/skill-api-integration -a cursor` |
| GitHub Copilot | `npx skills add mub009/skill-api-integration -a github-copilot` |
| Gemini CLI | `npx skills add mub009/skill-api-integration -a gemini-cli` |
| Any other tool | `npx skills add mub009/skill-api-integration` and pick it from the list |

Add `-g` to install it for all your projects. Run the same command again to update.

**Without Node.js:** copy the folder `skills/api-integration` into `.claude/skills/` for Claude Code, or `.agents/skills/` for Codex, Cursor, GitHub Copilot and Gemini CLI.

**Chat apps:** upload [api-integration.zip](https://github.com/mub009/skill-api-integration/raw/main/api-integration.zip) if your app supports skills. Otherwise paste the text of [SKILL.md](https://raw.githubusercontent.com/mub009/skill-api-integration/main/skills/api-integration/SKILL.md) as your first message.

## Safety

The skill tells the AI to:

- keep keys out of code and logs
- set timeouts, and retry payments only when it is safe
- verify webhook signatures and ignore duplicate events
- never turn off TLS certificate checks

These are instructions to the AI, not a technical lock. Review the code and test it in the provider's sandbox before you go live. Never paste live keys into any AI.

## Contributing

Bug reports and ideas are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md), or [open an issue](https://github.com/mub009/skill-api-integration/issues/new/choose).

## License

© 2026 [Mubashir Palakkan](https://github.com/mub009). All rights reserved.

You can install the skill and use it for free. You need permission to copy, share, change or sell it. See [LICENSE](LICENSE).
