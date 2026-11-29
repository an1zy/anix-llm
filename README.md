<div align="center">

# ● anix-llm
### *Unified OpenAI-Compatible LLM Router with Autonomous Free Drops Radar*

[![TypeScript](https://img.shields.io/badge/typescript-monorepo-18181b.svg?style=for-the-badge&logo=typescript&logoColor=white)](package.json)
[![API](https://img.shields.io/badge/API-OpenAI_Compatible-18181b.svg?style=for-the-badge)](docs/en/api/01-rest-api.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-18181b.svg?style=for-the-badge)](LICENSE)

**English** · [Русский](README.ru.md)

<br/>

<img src="repo-assets/github-hero.png" alt="anix-llm dashboard" width="880" />

</div>

---

Unified LLM router and local OpenAI/Anthropic-compatible `/v1` gateway based on FreeLLMAPI, extended with an autonomous Free Drops Radar, SSRF-guarded key validation, monochrome provider branding, and local desktop authentication.

## Features

- **Unified `/v1` Gateway**: Routes chat, embeddings, image, and audio endpoints across free-tier providers and custom OpenAI-compatible backends with encrypted local key storage.
- **Autonomous Free Drops Radar (`drops-crawler.ts`)**: Periodically discovers active free-tier model feeds (`mnfst/awesome-free-llm-apis`, OpenRouter `:free`, Coarena AI) and checks endpoint liveness.
- **SSRF-Guarded Key Validation (`routes/drops.ts`)**: Validates provider API keys strictly against catalog endpoints.
- **Automatic Fallback & Quota Tracking**: Fails over on rate limits and tracks per-key token usage.
- **Desktop & CLI (`desktop/`, `cli/`)**: Includes a web dashboard, desktop shell, and CLI runner.

## Quick Start

Requires Node.js 20+.

```bash
git clone https://github.com/an1zy/anix-llm.git
cd anix-llm
npm install
npm run dev
```

## Scripts

```bash
npm run build   # build shared, server, cli, and client
npm test        # run bootstrap, hook, server, cli, and client tests
npm run lint    # run server and cli linters
```

## Documentation

- [Install & Deploy](docs/en/install/01-install.md)
- [REST API Reference](docs/en/api/01-rest-api.md)
- [Clients & Coding Agents](docs/en/clients/01-agent-clients.md)
- [Architecture](docs/en/architecture/00-high-level-index.md)
