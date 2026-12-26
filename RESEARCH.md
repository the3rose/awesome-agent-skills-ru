# Заметки об исследовании

Здесь описано, как собирали каталог. Все числа приведены по состоянию на 26 декабря 2026 года.

## Результаты

| Этап | Количество |
| --- | --- |
| Поисковые запросы на GitHub | 56 |
| Запросы веб-поиска | 19 |
| Готовые списки и каталоги, давшие ссылки | 25 |
| Уникальные репозитории из поиска GitHub | 3 707 |
| Уникальные репозитории из поиска, списков и ручного отбора | 12 340 |
| Репозитории, чей README загружен и просмотрен | 569 |
| Репозитории, отобранные для детальной проверки | 415 |
| Отобраны, но исключены из-за архивного статуса | 10 |
| Отобраны, но убраны ради компактности каталога | 115 |
| **Вошли в README** | **290** |

Из 290 проектов каталога 84 официальных и 206 созданы сообществом.

## Как проверяли проекты

Для каждого проекта каталога:

1. API GitHub подтвердил существование репозитория и вернул текущее имя, звёзды, дату последней отправки, признаки архива и форка.
2. README загружен. Прочитано его начало, скрипт нашёл места с названиями агентов, а слабые совпадения просмотрены вручную. Длинные README целиком не читались.
3. Описание составлено по README и сверено с описанием репозитория на GitHub.
4. Агенты указаны, только если документация проекта называет их поддерживаемыми.
5. Для переименованных репозиториев взят текущий URL, дубли удалены по URL.
6. Итоговый URL запрошен по HTTPS и должен был вернуть статус 200 без перенаправления.

## Источники

### Веб-страницы

- [Windsurf теперь Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop)
- [Cursor теперь Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623)
- [Документация Grok Build о правилах](https://docs.grok.com/build/agents-window/rules)
- [Cline переходит в Replit](https://docs.cline.bot/joining-replit)
- [Документация Roo Code с сообщением о закрытии](https://roocodeinc.github.io/Roo-Code/)
- [README Continue](https://github.com/continuedev/continue#readme)
- [README Gemini CLI](https://github.com/google-gemini/gemini-cli#readme)

Также использована документация OpenCode, Zed, GitHub Copilot, Codex и Claude Code.

### Списки и каталоги

По ним искали кандидатов. Присутствие в списке само по себе не было основанием для включения.

- `hesreallyhim/awesome-claude-code`
- `jqueryscript/awesome-claude-code`
- `rohitg00/awesome-claude-code-toolkit`
- `VoltAgent/awesome-agent-skills`
- `ComposioHQ/awesome-codex-skills`
- `RoggeOhta/awesome-codex-cli`
- `hashgraph-online/awesome-codex-plugins`
- `awesome-opencode/awesome-opencode`
- `PatrickJS/awesome-cursorrules`
- `ichoosetoaccept/awesome-windsurf`
- `Piebald-AI/awesome-gemini-cli`
- `Piebald-AI/awesome-gemini-cli-extensions`
- `github/awesome-copilot`
- `cline/mcp-marketplace`
- `punkpeye/awesome-mcp-servers`
- `travisvn/awesome-claude-skills`
- `ComposioHQ/awesome-claude-skills`
- `bradAGI/awesome-cli-coding-agents`
- `sanjeed5/awesome-cursor-rules-mdc`
- `RooCodeInc/Roo-Code`
- `cursor/community-plugins`
- `jtgsystems/Custom-Modes-Roo-Code`
- `alarno/RooFlow`
- `heilcheng/awesome-agent-skills`
- `skillmatic-ai/awesome-agent-skills`

## Поисковые запросы

### Поиск репозиториев на GitHub

Число показывает, сколько совпадений сообщил GitHub. Анонимный поиск сортировался по звёздам, из каждого запроса взяты только первые 100 результатов.

| Запрос | Совпадения |
| --- | ---: |
| `topic:claude-code` | 165 524 |
| `topic:claude-skills` | 25 350 |
| `topic:claude-code-skills` | 4 118 |
| `topic:claude-code-plugin` | 23 135 |
| `topic:claude-code-plugins` | 1 390 |
| `topic:claude-code-hooks` | 1 439 |
| `topic:claude-code-commands` | 82 |
| `topic:claude-code-subagents` | 154 |
| `topic:agent-skills` | 70 449 |
| `topic:codex-skills` | 4 422 |
| `topic:codex-plugin` | 2 774 |
| `topic:codex-cli` | 4 623 |
| `topic:opencode` | 17 149 |
| `topic:opencode-plugin` | 2 816 |
| `topic:opencode-skills` | 329 |
| `topic:cursor-rules` | 929 |
| `topic:windsurf` | 2 088 |
| `windsurf rules in:name,description` | 354 |
| `topic:gemini-cli` | 7 103 |
| `topic:gemini-cli-extension` | 5 723 |
| `org:gemini-cli-extensions` | 45 |
| `topic:cline` | 1 328 |
| `topic:clinerules` | 6 |
| `cline rules in:name,description` | 158 |
| `topic:roo-code` | 125 |
| `topic:aider` | 650 |
| `aider conventions in:name,description` | 8 |
| `aider in:name neovim OR emacs OR vscode` | 1 952 |
| `topic:continue-dev` | 60 |
| `continue.dev in:name,description` | 458 |
| `org:continuedev` | 10 |
| `topic:github-copilot` | 5 983 |
| `topic:copilot-instructions` | 149 |
| `topic:copilot-extension` | 43 |
| `copilot agents in:name` | 531 |
| `topic:zed-extension mcp` | 46 |
| `zed mcp in:name,description` | 444 |
| `zed agent in:name,description extension` | 47 |
| `topic:mcp-server stars:>1500` | 284 |
| `topic:mcp stars:>3000` | 478 |
| `topic:agents-md` | 4 316 |
| `topic:agent-client-protocol` | 1 034 |
| `topic:subagents` | 2 746 |
| `topic:spec-driven-development` | 4 008 |
| `topic:vibe-coding stars:>500` | 165 |
| `topic:coding-agents` | 14 830 |
| `git worktree agents parallel in:description stars:>200` | 16 |
| `system prompts coding in:name,description stars:>1000` | 9 |
| `org:modelcontextprotocol` | 49 |
| `org:anthropics` | 100 |
| `copilot chat neovim OR emacs in:name,description` | 3 027 |
| `org:zed-industries mcp OR agent OR acp OR claude OR codex` | 3 |
| `opencode in:name plugin in:description` | 7 616 |
| `org:github mcp OR copilot OR spec OR agent` | 43 |
| `org:microsoft mcp OR copilot OR skills` | 427 |
| `roo modes in:name,description` | 382 |

### Веб-поиск

- best Claude Code skills plugins hooks collection GitHub 2026
- OpenAI Codex skills repository plugins subagents GitHub awesome codex
- OpenCode plugins ecosystem list GitHub opencode.ai docs ecosystem
- Windsurf rules workflows community GitHub repository Cascade workflows collection
- Zed editor AI MCP server extension GitHub context server extensions rules library
- aider conventions repository aider integrations neovim emacs vscode plugin GitHub
- Continue.dev rules GitHub awesome-rules continue extension config MCP blocks
- Roo Code custom modes GitHub collection roomodes memory bank status 2026
- Gemini CLI extensions gallery GitHub best community extensions skills
- Windsurf rebrand Devin Desktop Cognition 2026 rules workflows Cascade still supported
- Gemini CLI Antigravity CLI transition 2026 extensions support announcement
- Roo Code shutdown OR sunset OR archived 2026 extension announcement successor
- GitHub Copilot custom agents instructions skills collection repository awesome-copilot coding agent MCP
- Cursor plugins marketplace GitHub repository cursor rules mdc collection community workflows
- Cline MCP marketplace GitHub cline hooks skills clinerules prompts repository
- aider no longer maintained 2026 fork successor cecli aider-ce
- docs.devin.ai desktop Cascade end of life rules workflows skills Devin Local .windsurf/rules supported
- Cursor Continue.dev acquisition 2026 announcement Continue joins Cursor
- Cursor renamed Grok Build xAI SpaceX Cursor desktop app December 2026

## Исключённые проекты

### В архиве, закрыты или заменены

| Проект | Причина |
| --- | --- |
| `gsd-build/get-shit-done` | Продолжен как `open-gsd/gsd-core`, который есть в каталоге. |
| `stravu/crystal` | По собственному описанию, заменён на Nimbalyst. |
| `gemini-cli-extensions/firebase` | Устарел, заменён на `firebase/agent-skills`, который есть в каталоге. |
| `anthropics/claude-plugins-community` | Устарел. В README сказано, что репозиторий отправят в архив и удалят. |
| `semgrep/mcp`, `dagger/container-use`, `coder/agentapi`, `microsoft/autogen`, `browserbase/mcp-server-browserbase`, `docker/mcp-gateway` | В архиве на GitHub. |
| `Pleaseprompto/notebooklm-skill`, `iannuttall/claude-agents`, `steipete/agent-rules`, `wshobson/commands` | В архиве на GitHub. |
| `malhashemi/opencode-skills`, `zenobi-us/opencode-skillful`, `kdcokenny/opencode-worktree`, `kdcokenny/opencode-workspace`, `kdcokenny/opencode-background-agents` | В архиве на GitHub. |
| `joshuavial/aider.nvim`, `GeorgesAlkhouri/nvim-aider`, `lee88688/aider-composer`, `Exafunction/codeium.el` | В архиве на GitHub. |
| `continuedev/instinct`, `noesamaille/continue-watsonx`, `jezweb/roo-commander`, `github/copilot-plugins` | В архиве на GitHub. |
| Плагины целей (goal) для OpenCode | Теперь эта функция встроена в OpenCode. |

### Безопасность и правила сервисов

| Проект | Причина |
| --- | --- |
| Мосты для подписок и учётных данных, например `opencode-claude-auth`, `opencode-openai-codex-auth`, `opencode-gemini-auth` и `copilot-api` | Используют учётные данные подписки вне клиента самого поставщика. Это может нарушать его условия, поэтому в каталог они не включены. |
| Переключатели и перепродажа аккаунтов | Та же причина. |
| `raniaalmeida54/windsurf-rules`, `newshellowl9899/copilot-instructions` | Почти одинаковые шаблонные страницы с близким числом звёзд. Не проверены и не включены. |

### Не найдены

Эти имена встречаются в других списках или статьях, но возвращают 404: `continuedev/rules`, `continuedev/awesome-rules`, `SchneiderSam/awesome-windsurfrules`, `Mnehmos/rooroo`, `bmadcode/cursor-custom-agents-rules-generator`, `tuannvm/codex-mcp-server`.

### Убраны ради компактности

Проекты ниже были отобраны, но не вошли: ту же задачу решает проект из каталога, область применения узкая или раздел стал бы слишком длинным. Их можно добавить позже. Пользователям `agentdeskai/browser-tools-mcp`: его README сообщает о критических уязвимостях в неподдерживаемых версиях 1.x, исправленных в 2.0.

<details>
<summary>Показать 115 репозиториев</summary>

- `aannoo/hcom`
- `addyosmani/gemini-cli-tips`
- `agent-of-empires/agent-of-empires`
- `agentdeskai/browser-tools-mcp`
- `agnusdei1207/opencode-orchestrator`
- `aider-ai/grep-ast`
- `alicodex/cline-rules-nextjs-template`
- `andreaswasita/copilot-agents-dojo`
- `angristan/opencode-wakatime`
- `apify/agent-skills`
- `arabold/docs-mcp-server`
- `asheshgoplani/agent-deck`
- `ast-grep/ast-grep-mcp`
- `astronomer/agents`
- `austenstone/copilot-cli`
- `avdlee/swift-concurrency-agent-skill`
- `batrachianai/toad`
- `blader/humanizer`
- `bradagi/awesome-cli-coding-agents`
- `ccplugins/awesome-claude-code-plugins`
- `cedarscript/cedarscript-integration-aider`
- `centminmod/my-claude-code-setup`
- `chriswiles/claude-code-showcase`
- `cluster444/agentic`
- `codegraphcontext/codegraphcontext`
- `conorluddy/ios-simulator-skill`
- `contains-studio/agents`
- `continuedev/checks`
- `coreyhaines31/marketingskills`
- `davepoon/buildwithclaude`
- `daymade/claude-code-skills`
- `derekbar90/opencode-conductor`
- `dicklesworthstone/destructive_command_guard`
- `diet103/claude-code-infrastructure-showcase`
- `different-ai/opencode-browser`
- `different-ai/openwork`
- `doobidoo/mcp-memory-service`
- `dpearson2699/swift-ios-skills`
- `enescingoz/roo-advanced-memory-bank`
- `feiskyer/codex-settings`
- `firecrawl/opencode-firecrawl`
- `folke/sidekick.nvim`
- `frankbria/ralph-claude-code`
- `franlol/opencode-md-table-formatter`
- `g36maid/zed-mcp-server-markitdown`
- `gastownhall/gastown`
- `gemini-cli-extensions/flutter`
- `gemini-cli-extensions/genkit`
- `gentleman-programming/gentle-ai`
- `getsentry/skills`
- `ghoulr/opencode-websearch-cited`
- `github/copilot-cli-for-beginners`
- `glittercowboy/taches-cc-resources`
- `gmickel/flow-next`
- `goldziher/ai-rulez`
- `graphify-labs/graphify`
- `greatscottymac/context-portal`
- `greggh/claude-code.nvim`
- `haleclipse/ccometixline`
- `hosenur/portal`
- `jaktestowac/awesome-copilot-for-testers`
- `jeremylongshore/tons-of-skills-marketplace`
- `jwadow/agentic-prompts`
- `kleosr/cursorkleosr`
- `lackeyjb/playwright-skill`
- `langchain-ai/deepagents`
- `leonxlnx/taste-skill`
- `ljagiello/ctf-skills`
- `loamstudios/zed-mcp-server-linear`
- `loamstudios/zed-mcp-server-sequential-thinking`
- `lst97/claude-code-sub-agents`
- `lutzleonhardt/mcpm-aider`
- `marcinjahn/gemini-cli.nvim`
- `matlab/matlab-agentic-toolkit`
- `mco-org/mco`
- `microsoft/mcp`
- `microsoft/skills`
- `mongodb-js/mongodb-mcp-server`
- `mruprizing/zed-mcp-server-shadcn`
- `mtymek/opencode-obsidian`
- `neondatabase/mcp-server-neon`
- `obra/episodic-memory`
- `obra/superpowers-marketplace`
- `obsidianmd/obsidian-skills`
- `parcadei/continuous-claude-v3`
- `peonping/peon-ping`
- `perrypixel/10x-tool-calls`
- `pimzino/claude-code-spec-workflow`
- `qdrant/mcp-server-qdrant`
- `raine/workmux`
- `rait-09/obsidian-agent-client`
- `ravitemer/mcphub.nvim`
- `ruvnet/ruv-dev`
- `sawyerhood/dev-browser`
- `secondsky/claude-skills`
- `sellisd/roomodes`
- `semgrep/skills`
- `sengokudaikon/aider-mcp-server`
- `shanraisshan/claude-code-hooks`
- `stevemolitor/claude-code.el`
- `stolinski/opencode-sentry-monitor`
- `strands-agents/harness-sdk`
- `supabase-community/opencode-supabase`
- `superclaude-org/supergemini_framework`
- `tavily-ai/tavily-mcp`
- `taylorwilsdon/google_workspace_mcp`
- `timescale/pg-aiguide`
- `tirth8205/code-review-graph`
- `tninja/aider.el`
- `travisvn/awesome-claude-skills`
- `twostraws/swiftui-agent-skill`
- `vshulcz/deja-vu`
- `vtemian/octto`
- `weisser-dev/awesome-opencode`
- `xingkongliang/skills-manager`

</details>

## Недостаточно представленные категории

| Категория | Записей | Пояснение |
| --- | ---: | --- |
| Windsurf: MCP-серверы | 0 | Windsurf использует общие MCP-серверы. Ни один специальный проект не прошёл проверку. |
| Gemini CLI: навыки | 0 | Коллекции навыков обычно поддерживают несколько агентов и находятся в универсальных навыках. |
| Zed: правила | 0 | Zed читает общие файлы инструкций, поэтому коллекций только для Zed мало. |
| Windsurf: рабочие процессы | 1 | Мало публичных материалов, продукт переименован. |
| Claude Code: MCP-серверы | 1 | Большинство серверов работает с любым MCP-клиентом и находится в универсальных MCP-серверах. |
| Claude Code: субагенты | 1 | Многие коллекции пересекаются. Включена одна крупная. |
| Codex: агенты | 1 | Мало коллекций только для Codex. |
| OpenCode: MCP-серверы | 1 | OpenCode использует общие MCP-серверы. |
| Cursor: MCP-серверы | 1 | Cursor использует общие MCP-серверы. |
| Aider: соглашения | 2 | Мало поддерживаемых коллекций. |
| Continue: расширения | 1 | Продукт доступен только для чтения, экосистема небольшая. |
| Continue: правила | 1 | Продукт доступен только для чтения, экосистема небольшая. |

## Известные ограничения

- Проекты каталога не устанавливали, не запускали и не проверяли на безопасность. Совместимость взята из их документации.
- Число звёзд зафиксировано на дату снимка и устареет. Звёзды можно накрутить, поэтому доказательством качества они не считались.
- Поиск даёт до 100 результатов на запрос с сортировкой по звёздам, поэтому новые и небольшие проекты могли не попасть.
- Метка `Неактивен` основана на последней отправке в любую ветку. Завершённый инструмент может быть неактивным и при этом работать.
- В 2026 году несколько продуктов сменили название или владельца. В документации проектов могут оставаться старые имена.
- Выбор между похожими проектами остаётся редакторским решением.
