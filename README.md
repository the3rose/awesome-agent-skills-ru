# Awesome Agent Skills

[English](https://github.com/the3rose/awesome-agent-skills) | Русский

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Отобранная коллекция полезных навыков, плагинов, MCP-серверов, инструментов, правил и рабочих процессов для ИИ-агентов, которые пишут код.

В каталоге 290 репозиториев. Каждый проверен по его README и метаданным GitHub 26 декабря 2026 года. В [RESEARCH.md](RESEARCH.md) описано, как искали проекты и почему часть из них не вошла.

## Содержание

- [Как читать записи](#как-читать-записи)
- [Поддерживаемые агенты](#поддерживаемые-агенты)
- [Claude Code](#claude-code)
  - [Навыки](#claude-code-навыки) · [Плагины](#claude-code-плагины) · [MCP-серверы](#claude-code-mcp-серверы) · [Хуки](#claude-code-хуки) · [Команды](#claude-code-команды) · [Рабочие процессы](#claude-code-рабочие-процессы) · [Субагенты](#claude-code-субагенты) · [Инструменты](#claude-code-инструменты)
- [OpenAI Codex](#openai-codex)
  - [Навыки](#codex-навыки) · [Плагины](#codex-плагины) · [MCP-серверы](#codex-mcp-серверы) · [Агенты](#codex-агенты) · [Инструменты](#codex-инструменты) · [Рабочие процессы](#codex-рабочие-процессы)
- [OpenCode](#opencode)
  - [Плагины](#opencode-плагины) · [Навыки](#opencode-навыки) · [MCP-серверы](#opencode-mcp-серверы) · [Агенты](#opencode-агенты) · [Инструменты](#opencode-инструменты)
- [Cursor](#cursor)
  - [Правила](#cursor-правила) · [Расширения](#cursor-расширения) · [MCP-серверы](#cursor-mcp-серверы) · [Рабочие процессы](#cursor-рабочие-процессы)
- [Windsurf](#windsurf)
  - [Расширения](#windsurf-расширения) · [Правила](#windsurf-правила) · [MCP-серверы](#windsurf-mcp-серверы) · [Рабочие процессы](#windsurf-рабочие-процессы)
- [Gemini CLI](#gemini-cli)
  - [Расширения](#gemini-cli-расширения) · [Навыки](#gemini-cli-навыки) · [MCP-серверы](#gemini-cli-mcp-серверы) · [Инструменты](#gemini-cli-инструменты)
- [Cline](#cline)
  - [MCP-серверы](#cline-mcp-серверы) · [Правила](#cline-правила) · [Расширения](#cline-расширения)
- [Roo Code](#roo-code)
  - [Режимы](#roo-code-режимы) · [MCP-серверы](#roo-code-mcp-серверы) · [Расширения](#roo-code-расширения)
- [Aider](#aider)
  - [Архитектуры](#aider-архитектуры) · [Соглашения](#aider-соглашения) · [Интеграции](#aider-интеграции)
- [Continue](#continue)
  - [Расширения](#continue-расширения) · [Правила](#continue-правила) · [MCP-серверы](#continue-mcp-серверы)
- [GitHub Copilot](#github-copilot)
  - [Расширения](#github-copilot-расширения) · [Инструкции](#github-copilot-инструкции) · [Агенты](#github-copilot-агенты) · [MCP-серверы](#github-copilot-mcp-серверы)
- [Zed AI](#zed-ai)
  - [Расширения](#zed-расширения) · [Правила](#zed-правила) · [MCP-серверы](#zed-mcp-серверы)
- [Универсальные ресурсы](#универсальные-ресурсы)
  - [Универсальные навыки](#универсальные-навыки) · [Универсальные MCP-серверы](#универсальные-mcp-серверы) · [Фреймворки для агентов](#фреймворки-для-агентов) · [Инструменты для разработки с ИИ](#инструменты-для-разработки-с-ии) · [Коллекции промптов](#коллекции-промптов) · [Мультиагентные рабочие процессы](#мультиагентные-рабочие-процессы) · [Стандарты и каталоги](#стандарты-и-каталоги)
- [Участие в проекте](#участие-в-проекте)
- [Лицензия](#лицензия)

---

## Как читать записи

- `Звёзды`: снимок на 26 декабря 2026 года, значение не обновляется.
- `Тип`: в каком виде поставляется проект. Значения оставлены на английском, потому что это названия из документации агентов. MCP-сервер не обозначается как навык (`Skill`), а список ссылок обозначается как `Directory`.
- `Агенты`: агенты, названные в документации самого проекта. Для каталога проекты не устанавливали и не тестировали.
- `Официальный`: проект публикует владелец агента, протокола или подключаемого сервиса. Все записи без этой метки сделаны сообществом.
- `В архиве`: репозиторий на GitHub доступен только для чтения.
- `Не поддерживается`: проект сам сообщает, что устарел или больше не поддерживается.
- `Неактивен`: за 12 месяцев до снимка в репозиторий ничего не отправляли.

> [!WARNING]
> Навыки, хуки, плагины и MCP-серверы могут выполнять команды и читать ваши файлы. Перед установкой изучите исходный код и запрашиваемые разрешения.

---

## Поддерживаемые агенты

| Агент | Состояние на декабрь 2026 | Документация |
| --- | --- | --- |
| [Claude Code](#claude-code) | Активен | [Документация](https://code.claude.com/docs/en/overview) |
| [OpenAI Codex](#openai-codex) | Активен | [Документация](https://learn.chatgpt.com/docs) |
| [OpenCode](#opencode) | Активен | [Документация](https://opencode.ai/docs/) |
| [Cursor](#cursor) | Переименован в Grok Build | [Документация](https://docs.grok.com/build) |
| [Windsurf](#windsurf) | Переименован в Devin Desktop | [Документация](https://docs.devin.ai/get-started/devin-intro) |
| [Gemini CLI](#gemini-cli) | Только для Code Assist Standard и Enterprise | [Документация](https://geminicli.com/docs/) |
| [Cline](#cline) | Переходит в Replit; аккаунты Cline работают до января 2027 | [Документация](https://docs.cline.bot/cline-overview) |
| [Roo Code](#roo-code) | Закрыт | [Объявление](https://roocodeinc.github.io/Roo-Code/) |
| [Aider](#aider) | Почти не развивается | [Документация](https://aider.chat/docs/) |
| [Continue](#continue) | Только для чтения, вышел последний выпуск | [Документация](https://docs.continue.dev/) |
| [GitHub Copilot](#github-copilot) | Активен | [Документация](https://docs.github.com/en/copilot) |
| [Zed AI](#zed-ai) | Активен | [Документация](https://zed.dev/docs/ai/overview) |

---

## Claude Code

### Claude Code: навыки

- **[Anthropic Skills](https://github.com/anthropics/skills)** — Собственные навыки Anthropic для Claude: творческие, технические и для работы с документами. `Звёзды: 212.4k` · `Тип: Skill` · `Агенты: Claude Code` · `Официальный`
- **[n8n-skills](https://github.com/czlonkowski/n8n-skills)** — Набор из 14 навыков для сборки процессов n8n с сервером n8n-mcp. `Звёзды: 6.9k` · `Тип: Skill` · `Агенты: Claude Code, Codex`
- **[skill-codex](https://github.com/skills-directory/skill-codex)** — Позволяет Claude Code вызывать Codex CLI для анализа, рефакторинга и правок. `Звёзды: 1.5k` · `Тип: Skill` · `Агенты: Claude Code`

### Claude Code: плагины

- **[claude-code-templates](https://github.com/davila7/claude-code-templates)** — Каталог и CLI для установки агентов, команд, навыков, хуков и настроек. `Звёзды: 35.2k` · `Тип: Directory` · `Агенты: Claude Code`
- **[claude-hud](https://github.com/jarrodwatts/claude-hud)** — Показывает под строкой ввода заполнение контекста, лимиты, активные инструменты, запущенных агентов и ход задач. `Звёзды: 29.4k` · `Тип: Plugin` · `Агенты: Claude Code`
- **[claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Собственные плагины Anthropic и маркетплейс claude-plugins-official. `Звёзды: 50.7k` · `Тип: Plugin` · `Агенты: Claude Code` · `Официальный`
- **[codex-plugin-cc](https://github.com/openai/codex-plugin-cc)** — Запускает ревью кода в Codex и передаёт ему задачи прямо из Claude Code. `Звёзды: 36.2k` · `Тип: Plugin` · `Агенты: Claude Code, Codex` · `Официальный`
- **[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)** — Плагины под разные рабочие роли, созданные для Claude Cowork и совместимые с Claude Code. `Звёзды: 38.7k` · `Тип: Plugin` · `Агенты: Claude Code` · `Официальный`
- **[Ozon или Wildberries](https://github.com/mpdata-dev/ozon-or-wildberries)** — Сравнивает один и тот же товар на двух площадках для покупателя. `Тип: Plugin` · `Агенты: Claude Code`
- **[Почему упали продажи](https://github.com/mpdata-dev/wb-ozon-seller-analyst)** — По данным кабинета продавца находит товар, на котором упали заказы. `Тип: Plugin` · `Агенты: Claude Code`

### Claude Code: MCP-серверы

- **[claude-code-mcp](https://github.com/steipete/claude-code-mcp)** — Открывает Claude Code как MCP-инструмент для разовых вызовов; по умолчанию обходит запросы разрешений, поэтому изучите его перед использованием. `Звёзды: 1.3k` · `Тип: MCP Server` · `Агенты: Claude Code, Cursor, Windsurf` · `В архиве`

### Claude Code: хуки

- **[cchooks](https://github.com/GowayLee/cchooks)** — Библиотека на Python, которая обрабатывает входной и выходной JSON для собственных хуков. `Звёзды: 131` · `Тип: Hook` · `Агенты: Claude Code`
- **[claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery)** — Учебный проект, показывающий, как управлять Claude Code с помощью хуков. `Звёзды: 4k` · `Тип: Hook` · `Агенты: Claude Code`
- **[claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability)** — Перехватывает события хуков и показывает активность агентов на панели в реальном времени. `Звёзды: 1.6k` · `Тип: Hook` · `Агенты: Claude Code`
- **[karanb192/claude-code-hooks](https://github.com/karanb192/claude-code-hooks)** — Маркетплейс защитных хуков, которые проверяют команды оболочки и правки файлов до их выполнения. `Звёзды: 609` · `Тип: Hook` · `Агенты: Claude Code, Codex`
- **[tdd-guard](https://github.com/nizos/tdd-guard)** — Следит за соблюдением TDD, проверяя правки агента; для новых проектов автор рекомендует преемника, Probity. `Звёзды: 2.4k` · `Тип: Hook` · `Агенты: Claude Code`

### Claude Code: команды

- **[Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite)** — Слэш-команды для ревью, создания функций, аудита безопасности и анализа архитектуры. `Звёзды: 1.4k` · `Тип: Command` · `Агенты: Claude Code`
- **[SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework)** — Конфигурационный фреймворк с 30 слэш-командами на весь цикл разработки. `Звёзды: 24k` · `Тип: Command` · `Агенты: Claude Code`

### Claude Code: рабочие процессы

- **[claude-code-action](https://github.com/anthropics/claude-code-action)** — GitHub Action, который отвечает на вопросы и вносит изменения в pull request и issue. `Звёзды: 10.9k` · `Тип: Workflow` · `Агенты: Claude Code` · `Официальный`
- **[claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** — Описанные практики и примеры для навыков, субагентов, команд и хуков. `Звёзды: 76.1k` · `Тип: Workflow` · `Агенты: Claude Code`
- **[claude-code-security-review](https://github.com/anthropics/claude-code-security-review)** — GitHub Action, который проверяет изменения кода на уязвимости. `Звёзды: 7.5k` · `Тип: Workflow` · `Агенты: Claude Code` · `Официальный`
- **[claude-code-workflows](https://github.com/shinpr/claude-code-workflows)** — Процессы разработки, которые удерживают изучение кода в рамках нужного результата. `Звёзды: 727` · `Тип: Workflow` · `Агенты: Claude Code`
- **[ralph](https://github.com/snarktank/ralph)** — Запускает Amp или Claude Code в цикле, пока не выполнены все пункты PRD. `Звёзды: 22.5k` · `Тип: Workflow` · `Агенты: Claude Code`

### Claude Code: субагенты

- **[awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)** — Более 160 описаний субагентов в 10 категориях. `Звёзды: 27.5k` · `Тип: Agent` · `Агенты: Claude Code`

### Claude Code: инструменты

- **[ccstatusline](https://github.com/sirmalloc/ccstatusline)** — Настраиваемая строка состояния с моделью, веткой git и расходом токенов. `Звёзды: 13.8k` · `Тип: Tool` · `Агенты: Claude Code`
- **[claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)** — Python SDK для создания агентов на основе среды Claude Code. `Звёзды: 8.9k` · `Тип: Framework` · `Агенты: Claude Code` · `Официальный`
- **[claude-code-ide.el](https://github.com/manzaltu/claude-code-ide.el)** — Подключает Claude Code к Emacs через MCP. `Звёзды: 1.7k` · `Тип: Integration` · `Агенты: Claude Code`
- **[claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)** — Отслеживает системные промпты в каждом выпуске Claude Code. `Звёзды: 13.4k` · `Тип: Prompt` · `Агенты: Claude Code`
- **[Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)** — Терминальный монитор расхода токенов и лимитов Claude Code. `Звёзды: 8.8k` · `Тип: Tool` · `Агенты: Claude Code`
- **[claudecode.nvim](https://github.com/coder/claudecode.nvim)** — Интеграция Claude Code с Neovim, написанная на Lua. `Звёзды: 3.2k` · `Тип: Integration` · `Агенты: Claude Code`
- **[opcode](https://github.com/winfunc/opcode)** — Графическое приложение для управления сессиями, собственными и фоновыми агентами. `Звёзды: 22.5k` · `Тип: Tool` · `Агенты: Claude Code`
- **[tweakcc](https://github.com/Piebald-AI/tweakcc)** — CLI для настройки системных промптов, тем, наборов инструментов и интерфейса Claude Code. `Звёзды: 2.7k` · `Тип: Tool` · `Агенты: Claude Code`

---

## OpenAI Codex

### Codex: навыки

- **[am-will/codex-skills](https://github.com/am-will/codex-skills)** — Навыки для планирования, доступа к документации, фронтенда и автоматизации браузера. `Звёзды: 1k` · `Тип: Skill` · `Агенты: Codex`
- **[awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills)** — Практические навыки для автоматизации процессов через Codex CLI и API. `Звёзды: 17.7k` · `Тип: Skill` · `Агенты: Codex`
- **[codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch)** — Автономно выполняет итерации, улучшая заданную вами метрику репозитория. `Звёзды: 3.4k` · `Тип: Skill` · `Агенты: Codex`
- **[OpenAI Skills](https://github.com/openai/skills)** — Прежний каталог навыков Codex, объявленный устаревшим в пользу openai/plugins. `Звёзды: 30.8k` · `Тип: Skill` · `Агенты: Codex` · `Официальный` · `Не поддерживается`

### Codex: плагины

- **[awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins)** — Подборка плагинов и навыков для Codex и ChatGPT. `Звёзды: 1.8k` · `Тип: Directory` · `Агенты: Codex`
- **[OpenAI Plugins](https://github.com/openai/plugins)** — Подборка примеров плагинов Codex от OpenAI с манифестами маркетплейса. `Звёзды: 13.2k` · `Тип: Plugin` · `Агенты: Codex` · `Официальный`

### Codex: MCP-серверы

- **[codex-mcp-server](https://github.com/cexll/codex-mcp-server)** — Подключает MCP-клиент, например Claude или Cursor, к Codex CLI. `Звёзды: 178` · `Тип: MCP Server` · `Агенты: Claude Code, Codex, Cursor`
- **[CodexMCP](https://github.com/GuDaStudio/codexmcp)** — Позволяет Claude Code передавать работу Codex с сохранением сессий. `Звёзды: 2k` · `Тип: MCP Server` · `Агенты: Claude Code, Codex`

### Codex: агенты

- **[awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents)** — Более 170 описаний субагентов Codex в 13 категориях. `Звёзды: 6.7k` · `Тип: Agent` · `Агенты: Codex`

### Codex: инструменты

- **[awesome-codex-cli](https://github.com/RoggeOhta/awesome-codex-cli)** — Подборка инструментов, навыков, субагентов и плагинов для Codex CLI. `Звёзды: 612` · `Тип: Directory` · `Агенты: Codex`
- **[codex-acp](https://github.com/agentclientprotocol/codex-acp)** — Адаптер, который открывает Codex клиентам протокола Agent Client Protocol. `Звёзды: 653` · `Тип: Integration` · `Агенты: Codex, Любой ACP-клиент` · `Официальный`
- **[CodexMonitor](https://github.com/Dimillian/CodexMonitor)** — Настольное приложение для запуска нескольких агентов Codex в локальных рабочих папках. `Звёзды: 4.4k` · `Тип: Tool` · `Агенты: Codex`

### Codex: рабочие процессы

- **[codex-action](https://github.com/openai/codex-action)** — GitHub Action, который запускает Codex с ограниченными правами. `Звёзды: 1.4k` · `Тип: Workflow` · `Агенты: Codex` · `Официальный`
- **[codex-cli-best-practice](https://github.com/shanraisshan/codex-cli-best-practice)** — Практики и рабочие примеры для субагентов, навыков и MCP в Codex. `Звёзды: 1.1k` · `Тип: Workflow` · `Агенты: Codex`
- **[oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)** — Добавляет к Codex CLI промпты, рабочие процессы и вспомогательные средства. `Звёзды: 34k` · `Тип: Workflow` · `Агенты: Codex`

---

## OpenCode

У OpenCode отдельная документация по плагинам для V1 и V2. Перед установкой проверьте, какую версию поддерживает плагин.

### OpenCode: плагины

- **[micode](https://github.com/vtemian/micode)** — Процесс из мозгового штурма, плана и реализации с сохранением контекста между сессиями. `Звёзды: 513` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-dynamic-context-pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning)** — Сокращает расход токенов, удаляя устаревший вывод инструментов; разработка замедлилась в пользу преемника, Sleev. `Звёзды: 4.6k` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-mem](https://github.com/tickernelz/opencode-mem)** — Постоянная память агента в локальной векторной базе данных. `Звёзды: 2k` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-morph-plugin](https://github.com/morphllm/opencode-morph-plugin)** — Добавляет быстрое применение правок Morph, поиск по коду и сжатие контекста. `Звёзды: 94` · `Тип: Plugin` · `Агенты: OpenCode` · `Официальный`
- **[opencode-notifier](https://github.com/mohak34/opencode-notifier)** — Подаёт звук и настольное уведомление, когда сессия требует внимания. `Звёзды: 874` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-pty](https://github.com/shekohex/opencode-pty)** — Даёт агенту интерактивные псевдотерминалы для долгих процессов. `Звёзды: 617` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-quota](https://github.com/slkiser/opencode-quota)** — Показывает лимиты, расход и стоимость внутри OpenCode. `Звёзды: 1.2k` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-scheduler](https://github.com/different-ai/opencode-scheduler)** — Запускает задачи агента по расписанию через launchd или systemd. `Звёзды: 521` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-supermemory](https://github.com/supermemoryai/opencode-supermemory)** — Постоянная память между сессиями через сервис Supermemory. `Звёзды: 1.7k` · `Тип: Plugin` · `Агенты: OpenCode` · `Официальный`
- **[opencode-vibeguard](https://github.com/inkdust2021/opencode-vibeguard)** — Заменяет указанные секреты заглушками до отправки запроса поставщику модели. `Звёзды: 217` · `Тип: Plugin` · `Агенты: OpenCode`
- **[subtask2](https://github.com/spoons-and-mirrors/subtask2)** — Объединяет промпты, команды и субагентов в цепочки внутри слэш-команд OpenCode. `Звёзды: 259` · `Тип: Plugin` · `Агенты: OpenCode`
- **[type-inject](https://github.com/nick-vi/type-inject)** — Добавляет сигнатуры типов TypeScript при чтении файлов и сообщает об ошибках типов при записи. `Звёзды: 146` · `Тип: Plugin` · `Агенты: Claude Code, OpenCode`

### OpenCode: навыки

- **[opencode-agent-skills](https://github.com/joshuadavidthomas/opencode-agent-skills)** — Инструменты для динамической загрузки навыков; теперь в OpenCode есть и встроенная поддержка. `Звёзды: 300` · `Тип: Plugin` · `Агенты: OpenCode`
- **[opencode-shell-strategy](https://github.com/JRedeker/opencode-shell-strategy)** — Инструкции, которые не дают командам оболочки зависать в неинтерактивной среде. `Звёзды: 137` · `Тип: Rules` · `Агенты: OpenCode`

### OpenCode: MCP-серверы

- **[opencode-mcp](https://github.com/AlaeddineMessadi/opencode-mcp)** — Передаёт задачи по коду от MCP-клиента серверу OpenCode 2.x. `Звёзды: 183` · `Тип: MCP Server` · `Агенты: OpenCode, Любой MCP-клиент`

### OpenCode: агенты

- **[oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)** — Набор агентов, который распределяет задачи между разными моделями. `Звёзды: 10.7k` · `Тип: Agent` · `Агенты: OpenCode`
- **[OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** — Агенты и команды для разработки по плану с этапами согласования. `Звёзды: 5k` · `Тип: Agent` · `Агенты: OpenCode`
- **[opencode-swarm](https://github.com/ZaxbyHub/opencode-swarm)** — Агент-архитектор, который поручает задачи с контрольными этапами профильным агентам. `Звёзды: 576` · `Тип: Agent` · `Агенты: OpenCode`

### OpenCode: инструменты

- **[awesome-opencode](https://github.com/awesome-opencode/awesome-opencode)** — Список плагинов, тем, агентов и проектов от сообщества. `Звёзды: 11.4k` · `Тип: Directory` · `Агенты: OpenCode`
- **[CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad)** — Рабочая среда для OpenCode на компьютере, в браузере и на телефоне. `Звёзды: 2.7k` · `Тип: Tool` · `Агенты: OpenCode`
- **[nickjvandyke/opencode.nvim](https://github.com/nickjvandyke/opencode.nvim)** — Подключает Neovim к запущенному OpenCode и передаёт контекст редактора. `Звёзды: 4k` · `Тип: Integration` · `Агенты: OpenCode`
- **[ocx](https://github.com/kdcokenny/ocx)** — Управляет переносимыми профилями и компонентами OpenCode. `Звёзды: 982` · `Тип: Tool` · `Агенты: OpenCode`
- **[OpenChamber](https://github.com/openchamber/openchamber)** — Интерфейс OpenCode для браузера, компьютера и VS Code. `Звёзды: 14k` · `Тип: Tool` · `Агенты: OpenCode`
- **[sudo-tee/opencode.nvim](https://github.com/sudo-tee/opencode.nvim)** — Чат-интерфейс OpenCode для Neovim с просмотром правок. `Звёзды: 994` · `Тип: Integration` · `Агенты: OpenCode`

---

## Cursor

Настольное приложение Cursor [переименовано в Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623) 30 ноября 2026 года. По [текущей документации](https://docs.grok.com/build/agents-window/rules) правила проекта по-прежнему лежат в `.cursor/rules`. В каталоге оставлено имя Cursor, потому что его используют проекты ниже.

### Cursor: правила

- **[awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc)** — Сгенерированные файлы правил MDC для многих библиотек и сам скрипт генерации. `Звёзды: 3.6k` · `Тип: Rules` · `Агенты: Cursor`
- **[awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)** — Большая коллекция проектных правил Cursor по фреймворкам и языкам. `Звёзды: 41.3k` · `Тип: Rules` · `Агенты: Cursor`
- **[cursor-security-rules](https://github.com/matank001/cursor-security-rules)** — Правила безопасности, которые уберегают Cursor от раскрытия секретов и опасных команд. `Звёзды: 385` · `Тип: Rules` · `Агенты: Cursor` · `Неактивен`
- **[flyeric0212/cursor-rules](https://github.com/flyeric0212/cursor-rules)** — Правила для нескольких языков и фреймворков с документацией на китайском. `Звёзды: 1.9k` · `Тип: Rules` · `Агенты: Cursor`
- **[kinopeee/cursorrules](https://github.com/kinopeee/cursorrules)** — Инструкции и команды, настроенные для Cursor, на английском и японском. `Звёзды: 1.1k` · `Тип: Rules` · `Агенты: Cursor` · `Неактивен`

### Cursor: расширения

- **[community-plugins](https://github.com/cursor/community-plugins)** — Исходный код каталога плагинов сообщества; в README он теперь называется Grok Build Directory. `Звёзды: 4k` · `Тип: Directory` · `Агенты: Cursor` · `Официальный`
- **[Cursor Plugins](https://github.com/cursor/plugins)** — Официальные плагины Cursor для инструментов разработки, фреймворков и SaaS-продуктов. `Звёзды: 27.9k` · `Тип: Plugin` · `Агенты: Cursor` · `Официальный`

### Cursor: MCP-серверы

- **[cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp)** — Позволяет агенту читать и менять макеты Figma через плагин Figma. `Звёзды: 7.2k` · `Тип: MCP Server` · `Агенты: Claude Code, Cursor`

### Cursor: рабочие процессы

- **[Cursor Cookbook](https://github.com/cursor/cookbook)** — Небольшие примеры для хуков, SDK и облачных агентов Cursor. `Звёзды: 4.2k` · `Тип: Workflow` · `Агенты: Cursor` · `Официальный`
- **[cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank)** — Процесс работы над задачами с постоянной памятью проекта, управляемый командами Cursor. `Звёзды: 3.1k` · `Тип: Workflow` · `Агенты: Cursor`
- **[devin.cursorrules](https://github.com/grapeot/devin.cursorrules)** — Правила и инструменты на Python, которые добавляют планирование, доступ в интернет и самоисправление. `Звёзды: 5.9k` · `Тип: Workflow` · `Агенты: Cursor, Windsurf, GitHub Copilot` · `Неактивен`
- **[vibe-tools](https://github.com/eastlondoner/vibe-tools)** — CLI, который даёт агентам веб-поиск, модели с большим контекстом и автоматизацию браузера. `Звёзды: 4.8k` · `Тип: Tool` · `Агенты: Claude Code, Codex, Cursor, Windsurf, Cline` · `Неактивен`

---

## Windsurf

Windsurf [переименован в Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop) 2 июня 2026 года. По документации правила лежат в `.devin/rules`, а `.windsurf/rules` остаётся запасным вариантом. Большинство проектов ниже появились до переименования.

### Windsurf: расширения

- **[windsurf.nvim](https://github.com/Exafunction/windsurf.nvim)** — Нативный источник автодополнения Windsurf для Neovim. `Звёзды: 1.3k` · `Тип: Extension` · `Агенты: Windsurf` · `Официальный` · `В архиве`
- **[windsurf.vim](https://github.com/Exafunction/windsurf.vim)** — Автодополнение кода для Vim и Neovim. `Звёзды: 5.1k` · `Тип: Extension` · `Агенты: Windsurf` · `Официальный` · `В архиве`

### Windsurf: правила

- **[awesome-devin](https://github.com/detailobsessed/awesome-devin)** — Список ресурсов от сообщества, ранее awesome-windsurf. `Звёзды: 549` · `Тип: Directory` · `Агенты: Windsurf`
- **[awesome-windsurfrules](https://github.com/balqaasem/awesome-windsurfrules)** — Форк awesome-cursorrules, переработанный под глобальные и проектные правила Windsurf. `Звёзды: 48` · `Тип: Rules` · `Агенты: Windsurf` · `Неактивен`
- **[rules-gen](https://github.com/blencorp/rules-gen)** — Интерактивный CLI, который создаёт файлы правил под выбранный стек. `Звёзды: 16` · `Тип: Tool` · `Агенты: Cursor, Windsurf` · `Неактивен`
- **[RuleSurf](https://github.com/akapug/RuleSurf)** — Набор правил, который сохраняет контекст проекта между сессиями Windsurf. `Звёзды: 19` · `Тип: Rules` · `Агенты: Windsurf` · `Неактивен`
- **[windsurf-antigravity-rules](https://github.com/kinopeee/windsurf-antigravity-rules)** — Инструкции, адаптированные для Windsurf Cascade и Antigravity. `Звёзды: 360` · `Тип: Rules` · `Агенты: Windsurf, Antigravity` · `Неактивен`

### Windsurf: MCP-серверы

Ни один MCP-сервер, созданный специально для Windsurf, не прошёл проверку. Windsurf сам является MCP-клиентом, поэтому подойдут серверы из раздела [Универсальные MCP-серверы](#универсальные-mcp-серверы).

### Windsurf: рабочие процессы

- **[windsurf_best_practice](https://github.com/kamusis/windsurf_best_practice)** — Рекомендации, рабочие процессы и соглашения о коммитах для Windsurf. `Звёзды: 43` · `Тип: Workflow` · `Агенты: Windsurf`

---

## Gemini CLI

18 июня 2026 года Google перевела бесплатный доступ и тарифы AI Pro и Ultra на Antigravity CLI. Gemini CLI остаётся доступен пользователям Code Assist Standard и Enterprise. Актуальные условия указаны в [README Gemini CLI](https://github.com/google-gemini/gemini-cli#readme).

### Gemini CLI: расширения

- **[awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions)** — Подборка расширений для Gemini CLI. `Звёзды: 220` · `Тип: Directory` · `Агенты: Gemini CLI`
- **[CI/CD](https://github.com/gemini-cli-extensions/cicd)** — Автоматизирует развёртывание и конвейеры в Google Cloud. `Звёзды: 53` · `Тип: Extension` · `Агенты: Claude Code, Gemini CLI, Antigravity` · `Официальный`
- **[Code Review](https://github.com/gemini-cli-extensions/code-review)** — Добавляет команду для ревью изменений кода. `Звёзды: 541` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Conductor](https://github.com/gemini-cli-extensions/conductor)** — Разработка по спецификациям с постоянным контекстом, требованиями и планами. `Звёзды: 3.9k` · `Тип: Extension` · `Агенты: Claude Code, Gemini CLI, Antigravity` · `Официальный`
- **[Google Workspace](https://github.com/gemini-cli-extensions/workspace)** — Работает с Google Docs, Sheets, Slides, Gmail, Chat и Calendar из терминала. `Звёзды: 666` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Jules](https://github.com/gemini-cli-extensions/jules)** — Передаёт задачи по коду асинхронному агенту Jules. `Звёзды: 422` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Nano Banana](https://github.com/gemini-cli-extensions/nanobanana)** — Создаёт и редактирует изображения моделями Gemini. `Звёзды: 1.2k` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Ralph](https://github.com/gemini-cli-extensions/ralph)** — Запускает цикл разработки с самоисправлением на несколько ходов. `Звёзды: 339` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Security](https://github.com/gemini-cli-extensions/security)** — Добавляет команду, которая проверяет изменения кода на уязвимости. `Звёзды: 805` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`
- **[Stitch](https://github.com/gemini-cli-extensions/stitch)** — Подключается к MCP-серверу Stitch для управления проектами дизайна интерфейсов. `Звёзды: 496` · `Тип: Extension` · `Агенты: Gemini CLI` · `Официальный`

### Gemini CLI: навыки

Ни одна коллекция навыков только для Gemini CLI не прошла проверку. Коллекции, где Gemini CLI указан среди поддерживаемых агентов, собраны в разделе [Универсальные навыки](#универсальные-навыки).

### Gemini CLI: MCP-серверы

- **[gemini-cli-mcp-server](https://github.com/centminmod/gemini-cli-mcp-server)** — Связывает Gemini CLI с Claude Code и другими MCP-клиентами. `Звёзды: 141` · `Тип: MCP Server` · `Агенты: Claude Code, Gemini CLI` · `Неактивен`
- **[gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool)** — Позволяет MCP-клиенту использовать Gemini CLI или Antigravity CLI для анализа большого контекста; по умолчанию теперь выбран Antigravity. `Звёзды: 2.3k` · `Тип: MCP Server` · `Агенты: Claude Code, Gemini CLI, Antigravity`

### Gemini CLI: инструменты

- **[awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli)** — Подборка инструментов, расширений и руководств по Gemini CLI. `Звёзды: 837` · `Тип: Directory` · `Агенты: Gemini CLI`
- **[gemini-cli-desktop](https://github.com/Piebald-AI/gemini-cli-desktop)** — Настольный и веб-интерфейс для Gemini CLI и Qwen Code. `Звёзды: 527` · `Тип: Tool` · `Агенты: Gemini CLI`
- **[run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli)** — GitHub Action, который запускает Gemini CLI для ревью, разбора issue и задач по запросу. `Звёзды: 2.2k` · `Тип: Workflow` · `Агенты: Gemini CLI` · `Официальный`

---

## Cline

Cline [переходит в Replit](https://docs.cline.bot/joining-replit). Аккаунты Cline, кредиты и ClinePass перестанут работать 15 января 2027 года. Открытое расширение, CLI и настольное приложение продолжат работать с другими поставщиками моделей.

### Cline: MCP-серверы

- **[mcp-marketplace](https://github.com/cline/mcp-marketplace)** — Репозиторий для подачи серверов в MCP Marketplace Cline с установкой в один клик. `Звёзды: 801` · `Тип: Directory` · `Агенты: Cline` · `Официальный` · `Неактивен`
- **[memory-bank-mcp](https://github.com/alioshr/memory-bank-mcp)** — Сервер удалённого банка памяти по мотивам Cline Memory Bank. `Звёзды: 924` · `Тип: MCP Server` · `Агенты: Claude Code, Cursor, Cline, Roo Code` · `Неактивен`

### Cline: правила

- **[blitzingminty/clinerules](https://github.com/blitzingminty/clinerules)** — Стандартизированные правила для документации, работы с Git и других задач разработки. `Звёзды: 9` · `Тип: Rules` · `Агенты: Cline`
- **[Cline Prompts](https://github.com/cline/prompts)** — Правила и рабочие процессы сообщества, доступные в библиотеке промптов расширения. `Звёзды: 1.2k` · `Тип: Rules` · `Агенты: Cline` · `Официальный`
- **[clinerules-bank](https://github.com/nurolytix/clinerules-bank)** — Правила для Spark, Trino, Flink, Iceberg, Delta Lake и похожих инструментов обработки данных. `Звёзды: 3` · `Тип: Rules` · `Агенты: Cline` · `Неактивен`
- **[rules_template](https://github.com/Bhartendu-Kumar/rules_template)** — Общий шаблон правил и памяти, который связывается с собственным форматом каждого агента. `Звёзды: 1.1k` · `Тип: Rules` · `Агенты: Cursor, Windsurf, Cline, Roo Code` · `Неактивен`

### Cline: расширения

- **[vscode-clinerules](https://github.com/henryalps/vscode-clinerules)** — Расширение VS Code для управления правилами проекта в `.clinerules/` или `.roo/`. `Звёзды: 48` · `Тип: Extension` · `Агенты: Cline, Roo Code` · `Неактивен`

---

## Roo Code

Расширение Roo Code [закрыто 15 мая 2026 года](https://roocodeinc.github.io/Roo-Code/), его репозиторий в архиве. Проекты ниже полезны в основном тем, у кого Roo Code уже установлен, и пользователям Zoo Code, продолжения от сообщества.

### Roo Code: режимы

- **[Custom-Modes-Roo-Code](https://github.com/jtgsystems/Custom-Modes-Roo-Code)** — Библиотека из более чем 200 пользовательских режимов. `Звёзды: 182` · `Тип: Mode` · `Агенты: Roo Code`
- **[roo-code-memory-bank](https://github.com/GreatScottyMac/roo-code-memory-bank)** — Правила режимов, которые хранят контекст проекта в Markdown-файлах между сессиями. `Звёзды: 1.7k` · `Тип: Mode` · `Агенты: Roo Code` · `Неактивен`
- **[RooFlow](https://github.com/GreatScottyMac/RooFlow)** — Экспериментальные режимы и системные промпты в YAML со встроенным банком памяти. `Звёзды: 1.3k` · `Тип: Mode` · `Агенты: Roo Code` · `Неактивен`
- **[rooroo](https://github.com/marv1nnnnn/rooroo)** — Минималистичная оркестрация с небольшой командой профильных агентов. `Звёзды: 369` · `Тип: Mode` · `Агенты: Roo Code` · `Неактивен`

### Roo Code: MCP-серверы

- **[modes-mcp-server](https://github.com/ccc0168/modes-mcp-server)** — Создаёт, читает и обновляет пользовательские режимы Roo Code через MCP. `Звёзды: 29` · `Тип: MCP Server` · `Агенты: Roo Code` · `Неактивен`
- **[roo-logger](https://github.com/annenpolka/roo-logger)** — Записывает в журнал команды и генерацию кода, выполненные агентом. `Звёзды: 25` · `Тип: MCP Server` · `Агенты: Claude Code, Cline, Roo Code` · `Неактивен`

### Roo Code: расширения

- **[RunVSAgent](https://github.com/wecode-ai/RunVSAgent)** — Запускает агентов для VS Code внутри IDE JetBrains. `Звёзды: 709` · `Тип: Extension` · `Агенты: Cline, Roo Code`
- **[Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code)** — Продолжение расширения Roo Code силами сообщества и бывших участников проекта. `Звёзды: 2.2k` · `Тип: Extension` · `Агенты: Roo Code`

---

## Aider

В последнее время Aider почти не развивается. [cecli](https://github.com/cecli-dev/cecli): активно развиваемый форк от сообщества.

### Aider: архитектуры

- **[AiderDesk](https://github.com/magiksoft/aider-desk)** — Настольная платформа, которая добавляет к Aider агентов, задачи и ревью. `Звёзды: 1.5k` · `Тип: Tool` · `Агенты: Aider`
- **[cecli](https://github.com/cecli-dev/cecli)** — Форк Aider от сообщества с субагентами, хуками и дополнительными возможностями расширения. `Звёзды: 438` · `Тип: Tool` · `Агенты: Aider`
- **[disler/aider-mcp-server](https://github.com/disler/aider-mcp-server)** — Позволяет Claude Code планировать работу, а правки поручать Aider. `Звёзды: 311` · `Тип: MCP Server` · `Агенты: Claude Code, Aider` · `Неактивен`

### Aider: соглашения

- **[Aider Conventions](https://github.com/Aider-AI/conventions)** — Файлы соглашений от сообщества о стилях и практиках написания кода. `Звёзды: 206` · `Тип: Rules` · `Агенты: Aider` · `Официальный` · `Неактивен`
- **[chr15m/aider-conventions](https://github.com/chr15m/aider-conventions)** — Собирает файл CONVENTIONS.md из фрагментов Markdown. `Звёзды: 2` · `Тип: Tool` · `Агенты: Aider` · `Неактивен`

### Aider: интеграции

- **[ai-code-interface.el](https://github.com/tninja/ai-code-interface.el)** — Единый интерфейс Emacs для нескольких агентов от автора aider.el. `Звёзды: 312` · `Тип: Integration` · `Агенты: Claude Code, Codex, OpenCode, Aider, GitHub Copilot, Antigravity`
- **[aider-github-action](https://github.com/mirrajabi/aider-github-action)** — GitHub Action, который запускает Aider и отправляет изменения в ветку. `Звёзды: 59` · `Тип: Workflow` · `Агенты: Aider`
- **[aider.vim](https://github.com/nekowasabi/aider.vim)** — Отправляет буферы и выделенный текст в Aider из Vim или Neovim. `Звёзды: 97` · `Тип: Integration` · `Агенты: Aider` · `Неактивен`
- **[aidermacs](https://github.com/MatthewZMD/aidermacs)** — Интерфейс Aider для Emacs. `Звёзды: 937` · `Тип: Integration` · `Агенты: Aider`
- **[coding-aider](https://github.com/p-wegner/coding-aider)** — Плагин Aider для JetBrains. `Звёзды: 105` · `Тип: Integration` · `Агенты: Aider`

---

## Continue

[Репозиторий Continue](https://github.com/continuedev/continue#readme) доступен только для чтения и активно не поддерживается; последний выпуск: 2.0.0. Проектов специально для Continue мало.

### Continue: расширения

- **[Continue](https://github.com/continuedev/continue)** — Агент для VS Code, JetBrains и терминала; после последнего выпуска 2.0.0 доступен только для чтения. `Звёзды: 36.7k` · `Тип: Extension` · `Агенты: Continue` · `Официальный` · `Не поддерживается`

### Continue: правила

- **[czam01/continue-dev](https://github.com/czam01/continue-dev)** — Полная конфигурация Continue с профильными ассистентами и документацией на испанском. `Звёзды: 14` · `Тип: Rules` · `Агенты: Continue` · `Неактивен`

### Continue: MCP-серверы

- **[context-sync](https://github.com/Intina47/context-sync)** — Локальная память для решений, ограничений и текущей работы по проекту. `Звёзды: 190` · `Тип: MCP Server` · `Агенты: Claude Code, Codex, Cursor, Windsurf, Continue, GitHub Copilot, Zed`
- **[ux-mcp-server](https://github.com/elsahafy/ux-mcp-server)** — Даёт рекомендации по UX, доступности и удобству использования в виде ресурсов и инструментов MCP. `Звёзды: 41` · `Тип: MCP Server` · `Агенты: Claude Code, Cursor, Cline, Continue, Zed`

---

## GitHub Copilot

### GitHub Copilot: расширения

- **[copilot.el](https://github.com/copilot-emacs/copilot.el)** — Автодополнение и чат Copilot для Emacs. `Звёзды: 2.3k` · `Тип: Extension` · `Агенты: GitHub Copilot`
- **[copilot.lua](https://github.com/zbirenbaum/copilot.lua)** — Замена copilot.vim на Lua с API для других плагинов. `Звёзды: 4.1k` · `Тип: Extension` · `Агенты: GitHub Copilot`
- **[copilot.vim](https://github.com/github/copilot.vim)** — Подсказки Copilot для Vim и Neovim. `Звёзды: 11.7k` · `Тип: Extension` · `Агенты: GitHub Copilot` · `Официальный`
- **[CopilotChat.nvim](https://github.com/CopilotC-Nvim/CopilotChat.nvim)** — Copilot Chat в Neovim. `Звёзды: 3.6k` · `Тип: Extension` · `Агенты: GitHub Copilot`
- **[CopilotForXcode](https://github.com/github/CopilotForXcode)** — Автодополнение, чат и ревью кода Copilot для Xcode. `Звёзды: 6.5k` · `Тип: Extension` · `Агенты: GitHub Copilot` · `Официальный`
- **[GitHub Copilot for Azure](https://github.com/microsoft/GitHub-Copilot-for-Azure)** — Расширения для разработки и развёртывания приложений Azure. `Звёзды: 282` · `Тип: Extension` · `Агенты: Claude Code, GitHub Copilot` · `Официальный`

### GitHub Copilot: инструкции

- **[awesome-copilot](https://github.com/github/awesome-copilot)** — Инструкции, агенты, навыки, хуки, процессы и плагины сообщества, размещённые GitHub. `Звёзды: 42.5k` · `Тип: Directory` · `Агенты: GitHub Copilot` · `Официальный`
- **[awesome-copilot-agents](https://github.com/Code-and-Sorts/awesome-copilot-agents)** — Подборка инструкций, промптов, навыков, MCP-серверов и файлов агентов. `Звёзды: 607` · `Тип: Directory` · `Агенты: GitHub Copilot`
- **[SebastienDegodez/copilot-instructions](https://github.com/SebastienDegodez/copilot-instructions)** — Стандарты кода и инструкции по предметно-ориентированному проектированию и тестированию. `Звёзды: 198` · `Тип: Rules` · `Агенты: GitHub Copilot`

### GitHub Copilot: агенты

- **[copilot-sdk](https://github.com/microsoft/copilot-sdk)** — SDK для встраивания среды агента Copilot в приложения, ранее github/copilot-sdk. `Звёзды: 10.8k` · `Тип: Framework` · `Агенты: GitHub Copilot` · `Официальный`
- **[HVE Core](https://github.com/microsoft/hve-core)** — Агенты, промпты, инструкции и навыки для структурированной инженерной работы. `Звёзды: 1.7k` · `Тип: Agent` · `Агенты: GitHub Copilot` · `Официальный`
- **[Squad](https://github.com/github/squad)** — Команда профильных агентов, которая живёт в репозитории и хранит контекст. `Звёзды: 3.5k` · `Тип: Agent` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot, Antigravity` · `Официальный`

### GitHub Copilot: MCP-серверы

- **[azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)** — Даёт агентам доступ к Azure DevOps; для новых установок Microsoft рекомендует свой удалённый сервер. `Звёзды: 2.1k` · `Тип: MCP Server` · `Агенты: GitHub Copilot, Любой MCP-клиент` · `Официальный`
- **[github-mcp-server](https://github.com/github/github-mcp-server)** — Даёт агентам доступ к репозиториям, issue, pull request и Actions. `Звёзды: 35.6k` · `Тип: MCP Server` · `Агенты: GitHub Copilot, Любой MCP-клиент` · `Официальный`

---

## Zed AI

Zed планирует отказаться от расширений с MCP-серверами в пользу [официального MCP Registry](https://github.com/modelcontextprotocol/registry). Серверы ниже пока устанавливаются как расширения.

### Zed: расширения

- **[Zed Extensions](https://github.com/zed-industries/extensions)** — Центральный реестр расширений Zed, включая MCP-серверы и серверы агентов. `Звёзды: 2k` · `Тип: Directory` · `Агенты: Zed` · `Официальный`
- **[zed-claude-code-connect](https://github.com/josephsintum/zed-claude-code-connect)** — Сообщает Claude Code CLI, какой файл и фрагмент открыты в Zed. `Звёзды: 1` · `Тип: Extension` · `Агенты: Claude Code, Zed`
- **[zed-stakpak-agent-server](https://github.com/stakpak/zed-stakpak-agent-server)** — Запускает DevOps-агента Stakpak в Zed через ACP. `Звёзды: 25` · `Тип: Extension` · `Агенты: Zed` · `Официальный`

### Zed: правила

Ни одна поддерживаемая коллекция правил для Zed не прошла проверку. Общий формат проектных инструкций: [AGENTS.md](#стандарты-и-каталоги). Чтобы создать файлы правил сразу для нескольких агентов, используйте Ruler и rulesync из раздела [Инструменты для разработки с ИИ](#инструменты-для-разработки-с-ии).

### Zed: MCP-серверы

- **[mcp-server-brave-search](https://github.com/zed-extensions/mcp-server-brave-search)** — Обёртка официального MCP-сервера Brave Search для Zed. `Звёзды: 30` · `Тип: Extension` · `Агенты: Zed`
- **[zed-exa-mcp-extension](https://github.com/exa-labs/zed-exa-mcp-extension)** — Подключает Zed к размещённому поисковому MCP-серверу Exa. `Звёзды: 30` · `Тип: Extension` · `Агенты: Zed` · `Официальный`
- **[zed-mcp-grafana](https://github.com/sd2k/zed-mcp-grafana)** — Добавляет в Zed MCP-сервер Grafana. `Звёзды: 14` · `Тип: Extension` · `Агенты: Zed`
- **[zed-mcp-server-context7](https://github.com/akbxr/zed-mcp-server-context7)** — Добавляет в Zed документацию библиотек из Context7. `Звёзды: 119` · `Тип: Extension` · `Агенты: Zed` · `Неактивен`
- **[zed-mcp-server-figma](https://github.com/LoamStudios/zed-mcp-server-figma)** — Добавляет в Zed MCP-сервер Framelink Figma. `Звёзды: 43` · `Тип: Extension` · `Агенты: Zed` · `Неактивен`
- **[zed-mcp-server-github](https://github.com/LoamStudios/zed-mcp-server-github)** — Добавляет в Zed MCP-сервер GitHub. `Звёзды: 97` · `Тип: Extension` · `Агенты: Zed`
- **[zed-svelte-mcp](https://github.com/ghostdevv/zed-svelte-mcp)** — Настраивает в Zed официальный MCP-сервер Svelte. `Звёзды: 14` · `Тип: Extension` · `Агенты: Zed`

---

## Универсальные ресурсы

Эти проекты поддерживают несколько агентов или не привязаны к одному из них. В каждой записи указаны агенты, названные в документации проекта.

### Универсальные навыки

- **[.NET Skills](https://github.com/dotnet/skills)** — Навыки и агенты, отобранные командой .NET. `Звёзды: 6.6k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor, GitHub Copilot` · `Официальный`
- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** — Навыки, в которых описаны инженерные процессы, критерии качества и практики. `Звёзды: 126.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot, Antigravity`
- **[Agent Skills for Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering)** — Навыки для агентов, которые создают и отлаживают других агентов. `Звёзды: 18.6k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor`
- **[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** — Правила поведения, которые сокращают типичные ошибки моделей в коде. `Звёзды: 243.3k` · `Тип: Skill` · `Агенты: Claude Code, Cursor`
- **[antfu/skills](https://github.com/antfu/skills)** — Навыки для экосистемы Vue, Vite и Nuxt на основе практик Anthony Fu. `Звёзды: 6.2k` · `Тип: Skill` · `Агенты: Любой агент`
- **[ast-grep Skill](https://github.com/ast-grep/agent-skill)** — Учит агентов писать правила ast-grep для структурного поиска по коду. `Звёзды: 921` · `Тип: Skill` · `Агенты: Claude Code` · `Официальный`
- **[awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** — Навыки разработки игр для Godot, Unity, Unreal и других движков. `Звёзды: 18.3k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Azure Skills](https://github.com/microsoft/azure-skills)** — Навыки для выбора, проверки и развёртывания сервисов Azure. `Звёзды: 1.7k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot` · `Официальный`
- **[Callstack Agent Skills](https://github.com/callstackincubator/agent-skills)** — Навыки React Native на основе рабочих проектов Callstack. `Звёзды: 1.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[caveman](https://github.com/JuliusBrussee/caveman)** — Сокращает ответы агента, чтобы уменьшить расход токенов. `Звёзды: 128.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI`
- **[cc-skills-golang](https://github.com/samber/cc-skills-golang)** — Навыки для идиоматичной разработки на Go. `Звёзды: 4.2k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Cloudflare Skills](https://github.com/cloudflare/skills)** — Навыки для Workers, Agents SDK и платформы Cloudflare. `Звёзды: 3.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot` · `Официальный`
- **[Expo Skills](https://github.com/expo/skills)** — Навыки для сборки, развёртывания, обновления и отладки приложений Expo. `Звёзды: 4.5k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor` · `Официальный`
- **[Firebase Agent Skills](https://github.com/firebase/agent-skills)** — Навыки для работы с Firebase. `Звёзды: 564` · `Тип: Skill` · `Агенты: Codex, Cursor, Windsurf, Gemini CLI, GitHub Copilot` · `Официальный`
- **[Flutter Agent Plugins](https://github.com/flutter/agent-plugins)** — Плагины с навыками, конфигурацией MCP и правилами для разработки на Flutter. `Звёзды: 3.3k` · `Тип: Plugin` · `Агенты: Любой агент` · `Официальный`
- **[Gemini API Skills](https://github.com/google-gemini/gemini-skills)** — Навыки с актуальными рекомендациями по Gemini API и SDK. `Звёзды: 8.3k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor, Antigravity` · `Официальный`
- **[Google Skills](https://github.com/google/skills)** — Навыки для продуктов и технологий Google, включая Google Cloud. `Звёзды: 27.7k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Antigravity` · `Официальный`
- **[HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills)** — Навыки для Terraform и Packer. `Звёзды: 962` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot` · `Официальный`
- **[Hugging Face Skills](https://github.com/huggingface/skills)** — Навыки для создания датасетов, обучения и оценки моделей. `Звёзды: 11.6k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor, Gemini CLI` · `Официальный`
- **[impeccable](https://github.com/pbakaus/impeccable)** — Команды для проектирования, критики и доработки фронтенда. `Звёзды: 131.2k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[mattpocock/skills](https://github.com/mattpocock/skills)** — Инженерные навыки, которыми автор пользуется в повседневной работе. `Звёзды: 357.9k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[planning-with-files](https://github.com/OthmanAdi/planning-with-files)** — Хранит планы и прогресс в Markdown-файлах, чтобы работа пережила сброс контекста. `Звёзды: 28.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[ponytail](https://github.com/DietrichGebert/ponytail)** — Направляет агентов к наименьшему полному решению. `Звёзды: 220k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Cline, GitHub Copilot`
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Навыки для создания видео с помощью Remotion. `Звёзды: 10.3k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode` · `Официальный`
- **[scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — Навыки для научных библиотек, баз данных и исследовательских задач. `Звёзды: 61.8k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor, Gemini CLI`
- **[Stripe AI](https://github.com/stripe/ai)** — Плагины, навыки и бенчмарки Stripe для разработки на Stripe. `Звёзды: 2.2k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor` · `Официальный`
- **[Supabase Agent Skills](https://github.com/supabase/agent-skills)** — Навыки для работы с Supabase. `Звёзды: 3.3k` · `Тип: Skill` · `Агенты: Claude Code, Cursor, Cline, GitHub Copilot` · `Официальный`
- **[Superpowers](https://github.com/obra/superpowers)** — Методология разработки из сочетаемых навыков для планирования, тестирования и ревью. `Звёзды: 344k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Antigravity`
- **[SwiftUI Agent Skill (AvdLee)](https://github.com/AvdLee/SwiftUI-Agent-Skill)** — Рекомендации по управлению состоянием, композиции и производительности в SwiftUI. `Звёзды: 4k` · `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor, Gemini CLI`
- **[terraform-skill](https://github.com/antonbabenko/terraform-skill)** — Рекомендации по модулям, тестированию и CI для Terraform и OpenTofu. `Звёзды: 2.5k` · `Тип: Skill` · `Агенты: Любой агент`
- **[Trail of Bits Skills](https://github.com/trailofbits/skills)** — Навыки для анализа безопасности, тестирования и разработки. `Звёзды: 9.2k` · `Тип: Skill` · `Агенты: Claude Code, Codex`
- **[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — База стилей интерфейса, палитр и UX-рекомендаций с поиском для нескольких фреймворков. `Звёзды: 172.6k` · `Тип: Skill` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Roo Code, GitHub Copilot`
- **[Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)** — Навыки для React, веб-дизайна и оптимизации под Vercel. `Звёзды: 36.4k` · `Тип: Skill` · `Агенты: Любой агент` · `Официальный`
- **[VoltAgent skill collection](https://github.com/VoltAgent/claude-code-skills)** — Подборка навыков от команд разработчиков и сообщества, ранее awesome-agent-skills. `Звёзды: 38.6k` · `Тип: Directory` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Vue Skills](https://github.com/vuejs-ai/skills)** — Навыки разработки на Vue 3, основанные на реальных проблемах. `Звёзды: 3.5k` · `Тип: Skill` · `Агенты: Claude Code`
- **[Навыки Ozon и Wildberries](https://github.com/mpdata-dev/ozon-wildberries-skills)** — Цены конкурентов, место в поиске и разбор отзывов для продавца на маркетплейсах. `Тип: Skill` · `Агенты: Claude Code, Codex, Cursor`

### Универсальные MCP-серверы

- **[AWS MCP Servers](https://github.com/awslabs/mcp)** — Набор специализированных серверов для сервисов и документации AWS. `Звёзды: 10.1k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[basic-memory](https://github.com/basicmachines-co/basic-memory)** — Хранит постоянные знания в Markdown-файлах. `Звёзды: 5.1k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — Управляет запущенным браузером Chrome и анализирует его для отладки и работы над производительностью. `Звёзды: 64.8k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[claude-context](https://github.com/zilliztech/claude-context)** — Семантический поиск по всей кодовой базе с помощью векторной базы данных. `Звёзды: 12.8k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** — Строит локальный граф, который связывает код, документацию и конфигурацию. `Звёзды: 50.4k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[Context7](https://github.com/upstash/context7)** — Передаёт модели актуальную документацию библиотек. `Звёзды: 67k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)** — Управление терминалом, поиск и редактирование файлов на локальном компьютере. `Звёзды: 10.7k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)** — Веб-поиск и загрузка содержимого страниц через Exa. `Звёзды: 5.4k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)** — Веб-поиск, сбор данных и взаимодействие со страницами через Firecrawl. `Звёзды: 8.1k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP)** — Передаёт данные о макетах Figma для их реализации в коде. `Звёзды: 16.5k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[GitMCP](https://github.com/idosal/git-mcp)** — Превращает любой репозиторий GitHub в удалённый сервер документации. `Звёзды: 8.6k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[GitNexus](https://github.com/abhigyanpatwari/GitNexus)** — Индексирует кодовую базу в граф символов, вызовов и потоков выполнения. `Звёзды: 49.3k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[MCP Reference Servers](https://github.com/modelcontextprotocol/servers)** — Эталонные серверы, которые поддерживает проект MCP. `Звёзды: 93.2k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox)** — Подключает агентов напрямую к корпоративным базам данных. `Звёзды: 17.4k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[mcp-atlassian](https://github.com/sooperset/mcp-atlassian)** — Работает с Jira и Confluence в версиях Cloud и Data Center. `Звёзды: 6.2k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[mcp-grafana](https://github.com/grafana/mcp-grafana)** — Даёт доступ к экземпляру Grafana и его источникам данных. `Звёзды: 3.8k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)** — Удалённые серверы для управления сервисами Cloudflare. `Звёзды: 4.6k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[mobile-mcp](https://github.com/mobile-next/mobile-mcp)** — Автоматизирует устройства iOS и Android, симуляторы и эмуляторы. `Звёзды: 11.6k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** — Собирает, запускает и отлаживает проекты iOS и macOS, ранее XcodeBuildMCP. `Звёзды: 6.7k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** — Создаёт, редактирует и отлаживает процессы n8n. `Звёзды: 23.5k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[notion-mcp-server](https://github.com/makenotion/notion-mcp-server)** — Сервер Notion для собственного размещения; сейчас Notion поддерживает только свой удалённый сервер. `Звёзды: 4.8k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный` · `Не поддерживается`
- **[Ozon Prices](https://github.com/mpdata-dev/ozon-prices-mcp)** — Подключение по MCP к ценам, остаткам и отзывам товаров Ozon. `Тип: MCP Server` · `Агенты: Claude Code, Codex, Cursor`
- **[pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server)** — Подключает агента к другим моделям и CLI-агентам, чтобы получить второе мнение. `Звёзды: 11.9k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[playwright-mcp](https://github.com/microsoft/playwright-mcp)** — Автоматизация браузера через структурированные снимки дерева доступности. `Звёзды: 41.5k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp)** — Доступ к Postgres с подбором индексов, планами запросов и проверкой состояния. `Звёзды: 3.6k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[Sentry Toolkit](https://github.com/getsentry/toolkit)** — CLI и MCP-сервер Sentry для разбора ошибок, ранее sentry-mcp. `Звёзды: 1k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[Serena](https://github.com/oraios/serena)** — Инструменты семантического поиска, правки, рефакторинга и отладки кода. `Звёзды: 32.5k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server)** — Анализ качества и безопасности кода с помощью SonarQube. `Звёзды: 703` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** — Разработка по спецификациям с панелью для согласований. `Звёзды: 4.3k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[Supabase MCP](https://github.com/supabase/mcp)** — Подключает проекты Supabase к ИИ-ассистентам. `Звёзды: 3.1k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server)** — Работает с API Terraform Registry и HCP Terraform. `Звёзды: 1.6k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)** — Подключает агентов к редактору Unity для работы со сценами, ресурсами и скриптами. `Звёзды: 4.9k` · `Тип: MCP Server` · `Агенты: Любой MCP-клиент`
- **[Wildberries Competitors](https://github.com/mpdata-dev/wildberries-competitors-mcp)** — Показывает по MCP, какие товары стоят выше вашего в поиске Wildberries. `Тип: MCP Server` · `Агенты: Claude Code, Codex, Cursor`

### Фреймворки для агентов

- **[Agent Development Kit](https://github.com/google/adk-python)** — Python-фреймворк Google для создания и оценки агентов на уровне кода. `Звёзды: 22.8k` · `Тип: Framework` · `Агенты: Любой агент`
- **[CrewAI](https://github.com/crewAIInc/crewAI)** — Python-фреймворк для мультиагентных процессов. `Звёзды: 62.3k` · `Тип: Framework` · `Агенты: Любой агент`
- **[FastMCP](https://github.com/PrefectHQ/fastmcp)** — Python-фреймворк для MCP-серверов, клиентов и интерактивных приложений. `Звёзды: 29.1k` · `Тип: Framework` · `Агенты: Любой MCP-клиент`
- **[LangGraph](https://github.com/langchain-ai/langgraph)** — Низкоуровневый фреймворк оркестрации для агентов с состоянием. `Звёзды: 46.8k` · `Тип: Framework` · `Агенты: Любой агент`
- **[Mastra](https://github.com/mastra-ai/mastra)** — TypeScript-фреймворк для ИИ-приложений и агентов. `Звёзды: 30.4k` · `Тип: Framework` · `Агенты: Любой агент`
- **[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)** — Фреймворк для агентов и мультиагентных процессов на .NET и Python. `Звёзды: 510` · `Тип: Framework` · `Агенты: Любой агент`
- **[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)** — Python-фреймворк для мультиагентных процессов, не привязанный к поставщику моделей. `Звёзды: 31.6k` · `Тип: Framework` · `Агенты: Любой агент`

### Инструменты для разработки с ИИ

- **[Agent Package Manager](https://github.com/microsoft/apm)** — Менеджер зависимостей с lock-файлом для навыков, плагинов и MCP-серверов. `Звёзды: 4.7k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[agent-browser](https://github.com/vercel-labs/agent-browser)** — Автоматизация браузера для агентов из командной строки. `Звёзды: 56.9k` · `Тип: Tool` · `Агенты: Любой агент`
- **[agent-scan](https://github.com/snyk/agent-scan)** — Проверяет агентов, MCP-серверы и навыки на инъекции промптов и уязвимости. `Звёзды: 3.4k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[agent-shell](https://github.com/xenodium/agent-shell)** — Нативная оболочка Emacs для ACP-агентов. `Звёзды: 2.2k` · `Тип: Integration` · `Агенты: Любой ACP-клиент`
- **[cc-safety-net](https://github.com/kenryu42/cc-safety-net)** — Блокирует разрушительные команды git и файловой системы до их выполнения. `Звёзды: 2.3k` · `Тип: Hook` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[cc-switch](https://github.com/farion1231/cc-switch)** — Настольное приложение для переключения API-провайдеров и управления MCP, навыками и промптами. `Звёзды: 164.2k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI`
- **[ccusage](https://github.com/ccusage/ccusage)** — Показывает расход токенов и стоимость по локальным журналам агентов. `Звёзды: 20.1k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI, Cline, GitHub Copilot, Antigravity`
- **[claude-mem](https://github.com/thedotmack/claude-mem)** — Записывает ход сессий и позже восстанавливает нужный контекст. `Звёзды: 124.2k` · `Тип: Plugin` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[codecompanion.nvim](https://github.com/olimorris/codecompanion.nvim)** — Ассистент для Neovim с поддержкой моделей и ACP-агентов. `Звёзды: 7k` · `Тип: Integration` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[context-mode](https://github.com/mksglu/context-mode)** — Не пускает объёмный вывод инструментов в контекстное окно агента. `Звёзды: 44.6k` · `Тип: Plugin` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[ctxlint](https://github.com/YawLabs/ctxlint)** — Сверяет файлы контекста агента с реальной кодовой базой. `Звёзды: 14` · `Тип: Tool` · `Агенты: Claude Code, Codex, Cursor, GitHub Copilot`
- **[MCP Inspector](https://github.com/modelcontextprotocol/inspector)** — Инструмент разработчика для тестирования MCP-серверов. `Звёзды: 11.6k` · `Тип: Tool` · `Агенты: Любой MCP-клиент` · `Официальный`
- **[mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh)** — Менеджер пакетов для MCP-серверов с поддержкой профилей. `Звёзды: 1k` · `Тип: Tool` · `Агенты: Codex, Cursor, Windsurf, Gemini CLI, Cline`
- **[Plannotator](https://github.com/backnotprop/plannotator)** — Визуальные пометки к планам, спецификациям и изменениям кода. `Звёзды: 17.8k` · `Тип: Plugin` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[playwright-cli](https://github.com/microsoft/playwright-cli)** — Интерфейс командной строки Playwright для ИИ-агентов. `Звёзды: 16.2k` · `Тип: Tool` · `Агенты: Claude Code, GitHub Copilot` · `Официальный`
- **[Repomix](https://github.com/yamadashy/repomix)** — Упаковывает репозиторий в один файл, удобный для ИИ. `Звёзды: 30.1k` · `Тип: Tool` · `Агенты: Claude Code, Cursor, Cline`
- **[rtk](https://github.com/rtk-ai/rtk)** — Прокси, который сокращает вывод команд до передачи модели. `Звёзды: 91.2k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, GitHub Copilot`
- **[Ruler](https://github.com/intellectronica/ruler)** — Применяет единый набор правил ко многим агентам. `Звёзды: 3k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, Aider, GitHub Copilot, Zed`
- **[rulesync](https://github.com/dyoshikawa/rulesync)** — Создаёт файлы конфигурации агентов из единых файлов правил. `Звёзды: 1.8k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, GitHub Copilot, Zed`
- **[Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)** — Превращает документацию, репозитории и файлы в навыки. `Звёзды: 15.6k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor`
- **[skills CLI](https://github.com/vercel-labs/skills)** — CLI для поиска и установки навыков. `Звёзды: 45.2k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor`
- **[SpecStory](https://github.com/specstoryai/getspecstory)** — Сохраняет диалоги с ИИ о разработке в файлы с возможностью поиска. `Звёзды: 1.4k` · `Тип: Tool` · `Агенты: Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot`
- **[tokscale](https://github.com/junhoyeo/tokscale)** — Отслеживает расход токенов и стоимость в разных агентах. `Звёзды: 6.1k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Cline, Roo Code, GitHub Copilot`
- **[worktrunk](https://github.com/max-sixty/worktrunk)** — Менеджер git worktree для параллельного запуска агентов. `Звёзды: 13.2k` · `Тип: Tool` · `Агенты: Claude Code, Codex`

### Коллекции промптов

- **[12-factor-agents](https://github.com/humanlayer/12-factor-agents)** — Принципы создания надёжных приложений на основе LLM. `Звёзды: 27.8k` · `Тип: Prompt` · `Агенты: Любой агент` · `Неактивен`
- **[agent-rules-books](https://github.com/ciembor/agent-rules-books)** — Правила и навыки, составленные по известным книгам о разработке ПО. `Звёзды: 3.6k` · `Тип: Rules` · `Агенты: Claude Code, Codex, Cursor`
- **[ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)** — Промпты в Markdown, которые ведут от PRD к списку задач и реализации. `Звёзды: 7.8k` · `Тип: Prompt` · `Агенты: Claude Code, Windsurf` · `Неактивен`
- **[ai-prompts](https://github.com/instructa/ai-prompts)** — Промпты и правила, сгруппированные по фреймворкам и задачам. `Звёзды: 1.1k` · `Тип: Prompt` · `Агенты: Cursor, Windsurf, Cline, GitHub Copilot`
- **[lirantal/agent-rules](https://github.com/lirantal/agent-rules)** — Устанавливаемые правила безопасного кода и тестирования для нескольких агентов. `Звёзды: 67` · `Тип: Rules` · `Агенты: Claude Code, Cursor, Gemini CLI, GitHub Copilot`
- **[system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)** — Архив системных промптов и описаний инструментов из многих ИИ-продуктов для разработки. `Звёзды: 145.3k` · `Тип: Prompt` · `Агенты: Любой агент`

### Мультиагентные рабочие процессы

- **[Agent OS](https://github.com/buildermethods/agent-os)** — Извлекает стандарты кода из кодовой базы и добавляет их в спецификации. `Звёзды: 5.7k` · `Тип: Workflow` · `Агенты: Claude Code, Cursor, Antigravity`
- **[Beads](https://github.com/gastownhall/beads)** — Трекер задач на основе графа, созданный для агентов. `Звёзды: 29.9k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, Cursor, GitHub Copilot`
- **[BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)** — Agile-метод с профильными агентами от идеи до реализации. `Звёзды: 57.4k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, Cursor, GitHub Copilot`
- **[cc-sdd](https://github.com/gotalab/cc-sdd)** — Устанавливает процессы работы с требованиями, дизайном, задачами и реализацией в виде навыков. `Звёзды: 3.8k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[ccmanager](https://github.com/kbwo/ccmanager)** — Управляет сессиями агентов в разных git worktree. `Звёзды: 1.3k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Cline, GitHub Copilot`
- **[CCPM](https://github.com/automazeio/ccpm)** — Превращает PRD в эпики и issue на GitHub для параллельной работы агентов. `Звёзды: 8.5k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, OpenCode, Cursor`
- **[claude-squad](https://github.com/smtg-ai/claude-squad)** — Терминальное приложение, которое запускает несколько агентов в отдельных рабочих областях. `Звёзды: 9k` · `Тип: Tool` · `Агенты: Claude Code, Codex, Gemini CLI, Aider`
- **[cmux](https://github.com/manaflow-ai/cmux)** — Терминал для macOS с вертикальными вкладками и уведомлениями от агентов. `Звёзды: 29.3k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Gemini CLI`
- **[Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin)** — Навыки для планирования, ревью и записи выводов после каждого изменения. `Звёзды: 26.6k` · `Тип: Plugin` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot`
- **[GitHub Agentic Workflows](https://github.com/github/gh-aw)** — Запускает агентов в GitHub Actions с мерами безопасности. `Звёзды: 5.9k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, GitHub Copilot` · `Официальный`
- **[GSD Core](https://github.com/open-gsd/gsd-core)** — Разработка по спецификациям и управление контекстом, продолжение get-shit-done. `Звёзды: 12.6k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot, Antigravity`
- **[gstack](https://github.com/garrytan/gstack)** — Команды для планирования, ревью, тестирования и выпуска. `Звёзды: 145.9k` · `Тип: Workflow` · `Агенты: Claude Code, Codex`
- **[Happy](https://github.com/slopus/happy)** — Мобильный и веб-клиент для удалённого управления агентами. `Звёзды: 25.2k` · `Тип: Tool` · `Агенты: Claude Code, Codex`
- **[oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)** — Мультиагентная оркестрация для Claude Code. `Звёзды: 41.4k` · `Тип: Plugin` · `Агенты: Claude Code`
- **[oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)** — Среда для агентов с фоновыми агентами и оркестрацией нескольких моделей, ранее oh-my-opencode. `Звёзды: 71.7k` · `Тип: Agent` · `Агенты: Codex, OpenCode`
- **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** — Лёгкие спецификации в Markdown, которые согласуются до начала работы над кодом. `Звёзды: 77.9k` · `Тип: Workflow` · `Агенты: Любой агент`
- **[Ruflo](https://github.com/ruvnet/ruflo)** — Среда для агентов с группами агентов и памятью, ранее claude-flow. `Звёзды: 85.3k` · `Тип: Workflow` · `Агенты: Claude Code, Codex`
- **[Spec Kit](https://github.com/github/spec-kit)** — Набор процессов и шаблонов GitHub для разработки по спецификациям. `Звёзды: 157k` · `Тип: Workflow` · `Агенты: Любой агент`
- **[Taskmaster](https://github.com/eyaltoledano/claude-task-master)** — Управление задачами, которое превращает требования в упорядоченные задачи для агента. `Звёзды: 28.7k` · `Тип: Workflow` · `Агенты: Claude Code, Codex, Cursor, Windsurf`
- **[vibe-kanban](https://github.com/BloopAI/vibe-kanban)** — Канбан-доска для планирования, запуска и проверки работы агентов. `Звёзды: 29.1k` · `Тип: Tool` · `Агенты: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[wshobson/agents](https://github.com/wshobson/agents)** — Маркетплейс плагинов, агентов, навыков и команд. `Звёзды: 44.1k` · `Тип: Plugin` · `Агенты: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot`

### Стандарты и каталоги

- **[ACP Registry](https://github.com/agentclientprotocol/registry)** — Реестр агентов, которые поддерживают ACP. `Звёзды: 510` · `Тип: Directory` · `Агенты: Любой ACP-клиент` · `Официальный`
- **[Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol)** — Протокол, который связывает редакторы кода и ИИ-агентов. `Звёзды: 5k` · `Тип: Protocol` · `Агенты: Любой ACP-клиент` · `Официальный`
- **[Agent Skills](https://github.com/agentskills/agentskills)** — Спецификация и документация открытого формата Agent Skills. `Звёзды: 28.4k` · `Тип: Protocol` · `Агенты: Любой агент` · `Официальный`
- **[AGENTS.md](https://github.com/agentsmd/agents.md)** — Открытый формат проектных инструкций для ИИ-агентов. `Звёзды: 26.2k` · `Тип: Protocol` · `Агенты: Любой агент` · `Официальный`
- **[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** — Вручную отобранный список ресурсов по Claude Code. `Звёзды: 60.8k` · `Тип: Directory` · `Агенты: Claude Code`
- **[awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** — Большой список MCP-серверов от сообщества. `Звёзды: 99.6k` · `Тип: Directory` · `Агенты: Любой MCP-клиент`
- **[claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp)** — ACP-адаптер для Claude Agent SDK. `Звёзды: 2.9k` · `Тип: Integration` · `Агенты: Claude Code, Любой ACP-клиент` · `Официальный`
- **[heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills)** — Руководства, уроки и каталоги по навыкам агентов. `Звёзды: 6.5k` · `Тип: Directory` · `Агенты: Любой агент`
- **[MCP Registry](https://github.com/modelcontextprotocol/registry)** — Сервис-реестр, который отдаёт клиентам список MCP-серверов. `Звёзды: 7.6k` · `Тип: Directory` · `Агенты: Любой MCP-клиент` · `Официальный`

---

## Участие в проекте

Предложения и исправления приветствуются. Критерии и формат записи описаны в [CONTRIBUTING.md](CONTRIBUTING.md). Можно также открыть issue.

## Лицензия

Структура и собственные тексты каталога распространяются по [лицензии MIT](LICENSE). Она не распространяется на перечисленные проекты: они принадлежат своим авторам и сохраняют свои лицензии. Включение в каталог не означает одобрения со стороны разработчиков агентов или связи с ними.
