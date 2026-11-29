<div align="center">

# ● anix-llm
### *Единый OpenAI-совместимый LLM-роутер с автономным радаром бесплатных раздач*

[![TypeScript](https://img.shields.io/badge/typescript-monorepo-18181b.svg?style=for-the-badge&logo=typescript&logoColor=white)](package.json)
[![API](https://img.shields.io/badge/API-OpenAI_Compatible-18181b.svg?style=for-the-badge)](docs/en/api/01-rest-api.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-18181b.svg?style=for-the-badge)](LICENSE)

[English](README.md) · **Русский**

<br/>

<img src="repo-assets/github-hero.png" alt="Панель anix-llm" width="880" />

</div>

---

Единый LLM-роутер и локальный OpenAI/Anthropic-совместимый шлюз `/v1` на базе FreeLLMAPI, дополненный автономным радаром бесплатных раздач (Free Drops Radar), SSRF-защищённой проверкой ключей и локальной десктопной авторизацией.

## Возможности

- **Единый шлюз `/v1`**: объединяет бесплатные тарифы и собственные OpenAI-совместимые эндпоинты (чат, эмбеддинги, изображения, аудио) с шифрованным хранением ключей.
- **Автономный радар раздач (`drops-crawler.ts`)**: отслеживает активные бесплатные фиды (`mnfst/awesome-free-llm-apis`, OpenRouter `:free`, Coarena AI) и проверяет доступность эндпоинтов.
- **Проверка ключей с защитой от SSRF (`routes/drops.ts`)**: валидирует API-ключи строго по серверному каталогу провайдеров.
- **Автоматический fallback и учёт квот**: переключает провайдера при rate limit и ведёт статистику токенов по ключам.
- **Веб-панель, десктоп и CLI (`client/`, `desktop/`, `cli/`)**: удобное управление моделями, цепочками fallback и тестами в Playground.

## Быстрый старт

Требуется Node.js 20+.

```bash
git clone https://github.com/an1zy/anix-llm.git
cd anix-llm
npm install
npm run dev
```

## Команды

```bash
npm run build   # сборка shared, server, cli и client
npm test        # запуск тестов server, cli и client
npm run lint    # проверка линтером
```

## Документация

- [Установка и развёртывание](docs/en/install/01-install.md)
- [Справочник REST API](docs/en/api/01-rest-api.md)
- [Клиенты и кодинг-агенты](docs/en/clients/01-agent-clients.md)
- [Архитектура](docs/en/architecture/00-high-level-index.md)
