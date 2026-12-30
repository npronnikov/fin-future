# Архитектура системы DevPlane

> C4-описание проекта `fin-future` (DevPlane · Engineering Control Plane v1.6.0).
> Диаграммы — Mermaid в нотации C4. Документ построен по фактическому коду репозитория;
> навык `c4-architecture` ориентирован на Java/Spring, поэтому уровни C1–C3 адаптированы
> к реальному стеку: React SPA + Node.js-сервер + SQLite.

## Обзор

DevPlane — локальный интерактивный прототип **control plane для управляемой разработки и доверенной автономности**. Система моделирует полный жизненный цикл команды: настройку продукта и команды, подключение платформы исполнения (HG SDLC / Maestro / AI Conductor), доски задач, Workflow и Trusted Capability с frozen-снапшотами конфигурации, supervised/production запуски с Human Gates и takeover, регуляторные пакеты политик с версиями и four-eyes согласованием, Evidence Registry, бенчмарки с «судьёй», UAT/риск/ИБ-допуск и выпуск автономности в production.

Система состоит из двух развёртываемых единиц в одном процессе: SPA-интерфейса (React 19, собирается Vite в `dist/`) и HTTP-сервера на встроенных модулях Node.js 24 (`node:http`, `node:sqlite`) без внешних npm-зависимостей в рантайме. Единственное хранилище — SQLite (`data/kontur.sqlite`, WAL), в котором всё состояние приложения хранится как версионированный JSON-документ (`kontur_state`) плюс таблица сессий (`kontur_sessions`).

Архитектурный стиль — **state-sync + командный шлюз**: фронтенд отправляет команды (`action` + `payload`) на единственный мутационный эндпоинт `POST /api/state`, сервер в транзакции применяет команду через единственную точку мутаций `applyAction` (проверки ролей, permissions, scope, optimistic concurrency по `revision`) и возвращает спроецированное для текущего актёра состояние целиком. Все внешние системы (Git, Task Tracker, Jenkins CI, оркестраторы, MCP, LLM) — **демонстрационная симуляция внутри доменного состояния**, реальных сетевых вызовов нет; приложение предназначено для локального демо на `127.0.0.1:3000`.

---

## Технологический стек

| Компонент | Технология | Версия / детали |
|-----------|-----------|-----------------|
| Frontend | React + TypeScript (SPA, hash-роутинг) | React 19.2.6, TypeScript 5.9.3 |
| Сборка FE | Vite + @vitejs/plugin-react; альтернатива — offline-сборка на закреплённом vendor-runtime | Vite 8.0.13; `scripts/build-offline.cjs` + `vendor/runtime/` |
| UI-кит | Radix UI, Tailwind CSS, lucide-react, sonner (тосты) | Radix 1.6.7, Tailwind 4.2.1, `components/ui/*` (shadcn-подобный) |
| Backend | Node.js, только встроенные модули | `node:http`, `node:sqlite` (`DatabaseSync`), `node:crypto`, `node:fs`; Node ≥ 24 (`.nvmrc`) |
| Database | SQLite, WAL | `data/kontur.sqlite` (создаётся при первом запуске); параметр `DATA_FILE` |
| Транспорт | HTTP/JSON, same-origin | `GET/POST /api/state`, `GET /api/evidence[/{recordId}]`, статика из `dist/` |
| Сессии | Cookie `kontur_session` | `HttpOnly; SameSite=Strict`, TTL 1 год; таблица `kontur_sessions` |
| Конфигурация | Переменные окружения / `.env` | `HOST` (127.0.0.1), `PORT` (3000), `DATA_FILE` (`--env-file-if-exists`) |
| Тесты | `node:test` без React/Vite | `tests/runtime|domain|api|setup|journey-v16.test.mjs`, `watch.test.mjs`, `render.cjs`, `run-timeline.test.cjs` |
| Dev-режим | Vite middleware + собственный наблюдатель | `server/dev.mjs`: скан хэшей `server/`+`lib/` (350 мс), перезапуск сервера; HMR для фронтенда |
| Typecheck | `tsc --noEmit` | строгий режим, `erasableSyntaxOnly` (TS-типы стираются, сервер исполняет `.ts` напрямую) |

---

## C1 — System Context

```mermaid
C4Context
  title System Context — DevPlane (локальный прототип)

  Person(po, "Product Owner", "Продукт, команда, ответственность, решение по риску выпуска")
  Person(platform, "Platform Engineer", "Платформа исполнения, Resource Bindings, Environment")
  Person(engineer, "Product Engineer", "Доски и задачи, Workflow, запуски, бенчмарки, релизы")
  Person(regulator, "Regulator", "Политики и Evidence по направлениям: ИБ, Risk, Reliability")

  System(devplane, "DevPlane", "Control plane управляемой разработки и доверенной автономности (локальный прототип)")

  System_Ext(git, "Git-репозитории", "Симулируются в домене (Resource Binding Repository)")
  System_Ext(tracker, "Task Tracker", "Симулируется (Resource Binding Task Tracker)")
  System_Ext(ci, "Jenkins CI", "Симулируется (Resource Binding CI, token не сохраняется)")
  System_Ext(orch, "Оркестраторы HG SDLC / Maestro / AI Conductor", "Рантаймы агентов; симуляция; AI Manager недоступна")
  System_Ext(llm, "LLM и Knowledge MCP", "Context Planner, Judge, доставка знаний; симуляция")

  Rel(po, devplane, "Работает в браузере", "HTTP/JSON")
  Rel(platform, devplane, "Работает в браузере", "HTTP/JSON")
  Rel(engineer, devplane, "Работает в браузере", "HTTP/JSON")
  Rel(regulator, devplane, "Работает в браузере", "HTTP/JSON")
  Rel(devplane, git, "Имитирует подключения и grants", "доменная симуляция")
  Rel(devplane, tracker, "Имитирует доски и задачи", "доменная симуляция")
  Rel(devplane, ci, "Имитирует сборки и проверки", "доменная симуляция")
  Rel(devplane, orch, "Имитирует исполнение Workflow", "доменная симуляция")
  Rel(devplane, llm, "Имитирует planner и доставку контекста", "доменная симуляция")
```

### Описание взаимодействий

- **Product Owner** → **DevPlane**: создание продукта и команды, «Ответственность команды», приёмка риска выпуска (`risk.accept`).
- **Platform Engineer** → **DevPlane**: выбор платформы исполнения, YAML-запрос ресурсов оркестратора, подключение Repository / Task Tracker / CI, provision и promotion Environment.
- **Product Engineer** → **DevPlane**: доски и задачи, создание и редактирование Workflow (версии), supervised/production запуски, решения на Human Gates, бенчмарки и судьи, выпуск Trusted Capability.
- **Regulator** → **DevPlane**: тексты и версии Policy Package по своим направлениям, статусы (Draft → Current → Deprecating → Retired) с four-eyes, сегментация систем, журнал Evidence Registry (read-only API), ИБ-допуск выпуска.
- **DevPlane → внешние системы**: связей по сети нет — Git, Task Tracker, Jenkins, оркестраторы и LLM/MCP существуют как модели в состоянии и как детерминированные симуляции исполнения (см. «Известные ограничения»).
- Роли переключаются в верхней панели (демонстрационная смена ролей); текущий актёр хранится в серверной сессии.

---

## C2 — Container Diagram

```mermaid
C4Container
  title Container Diagram — DevPlane (один процесс, localhost)

  Person(user, "Инженер / Регулятор", "Любая из четырёх демонстрационных ролей")

  System_Boundary(devplane, "DevPlane — процесс Node.js на 127.0.0.1:3000") {
    Container(spa, "SPA Interface", "React 19 / TypeScript / Vite / Tailwind 4", "Единственная страница, hash-роутинг, около 30 экранов, вызовы API через fetch")
    Container(api, "Node HTTP Server", "Node.js 24 / node:http, без фреймворков", "Командный эндпоинт /api/state, read-only /api/evidence, раздача статики dist/")
    ContainerDb(db, "SQLite", "node:sqlite DatabaseSync, WAL", "data/kontur.sqlite: kontur_state (сценарии main и empty), kontur_sessions")
    Container(vite, "Vite Dev Server", "Vite 8 middleware-mode", "Только npm run dev: сборка и HMR фронтенда внутри того же HTTP-сервера")
  }

  Rel(user, spa, "Открывает интерфейс", "HTTP, hash-роутинг")
  Rel(spa, api, "Команды и чтение состояния", "fetch JSON /api/state, /api/evidence")
  Rel(api, db, "Читает и пишет состояние", "SQL, BEGIN IMMEDIATE, CAS по revision")
  Rel(api, vite, "Проксирует запросы к фронтенду в dev", "middleware, HMR over WebSocket")
```

### Контейнеры

| Контейнер | Технология | Ответственность |
|-----------|-----------|-----------------|
| **SPA Interface** (`src/main.tsx`, `components/kontur/*`) | React 19 + TypeScript, Vite, Tailwind 4, Radix UI | Единственный UI: экраны ролей, редактор Flow, журналы запусков, регуляторные разделы; hash-роутинг (`#/screen/ref/tab`); регистрирует 3 инструмента model-context (`devplane_read_workspace`, `devplane_open_surface`, `devplane_start_task`) для агентных клиентов браузера |
| **Node HTTP Server** (`server/index.mjs`, `app.mjs`) | Node.js 24, встроенный `node:http` | Маршрутизация API и статики, сессии (cookie), проверки Origin/Content-Type, лимиты тела, защита от path traversal, graceful shutdown (SIGINT/SIGTERM/IPC); в `dist/` уже есть сборка, поэтому `npm start` работает без `npm install` |
| **SQLite** (`server/store.mjs`) | `node:sqlite` (DatabaseSync), WAL, `foreign_keys=ON` | Единственное хранилище: `kontur_state(id, revision, body JSON)` — по строке на сценарий (`main` — «С данными», `empty` — «С нуля»); `kontur_sessions(id, actor_id, scenario, scenario_chosen)`; транзакции `BEGIN IMMEDIATE`; запись CAS по `revision` |
| **Vite Dev Server** (только `npm run dev`) | Vite 8 в middleware-mode | Сборка и HMR фронтенда; запросы не-API принимает Vite, API остаётся у Node-сервера; `server/dev.mjs` наблюдает хэши `server/` и `lib/` и перезапускает сервер |

Статика: `/assets/*` отдаются с `Cache-Control: immutable`, остальное — `no-cache`; `public/docs/devplane-architecture.html` — автономная HTML-документация, встроенная в приложение через iframe.

---

## C3 — Component Diagram (Node HTTP Server)

```mermaid
C4Component
  title Component Diagram — Node HTTP Server и доменное ядро

  Container_Ext(spa, "SPA Interface")
  ContainerDb_Ext(db, "SQLite")

  Container_Boundary(server, "Node HTTP Server") {
    Component(indexMjs, "server/index.mjs", "точка входа", "Конфигурация HOST/PORT/DATA_FILE, Store, graceful shutdown, запуск Vite в dev")
    Component(appMjs, "server/app.mjs", "HTTP-роутер", "Маршрутизация /api/*, раздача статики, MIME, path traversal, заголовки безопасности")
    Component(apiMjs, "server/api.mjs", "REST handler", "POST/GET /api/state: сессии, сценарии, revision CAS, проекция ответа, ask_assistant")
    Component(evApi, "server/evidence-api.mjs", "REST handler", "GET /api/evidence и /api/evidence/{id}: только Regulator, фильтры, limit 1-500")
    Component(store, "server/store.mjs", "Store (node:sqlite)", "Транзакции, seed и миграция состояния, CAS-запись, сессии и актёры")
  }

  Container_Boundary(domain, "Доменное ядро (lib/)") {
    Component(engine, "lib/engine.ts", "applyAction", "Единственная точка мутаций: около 40 команд, права и scope, машина Flow, релизы, политики, бенчмарки")
    Component(domain, "lib/domain.ts", "Доменная модель", "Типы State/Run/Snapshot/Policy..., константы платформ и сегментов, seed, миграция, defaultConfig")
    Component(scope, "lib/scope.ts", "Проекция состояния", "resolveScope, projectStateForActor (RLS-подобная фильтрация ответа), projectActionResult")
    Component(assistant, "lib/assistant.ts", "Ассистент", "Детерминированные ответы ask_assistant с подсказкой перехода")
    Component(ctxSupply, "lib/context-supply.ts", "Context Supply Chain", "Delivery Trace, Context Bundle, граф знаний, FNV-1a hash бандла")
    Component(evidence, "lib/evidence-registry.ts", "Evidence Registry", "Записи evidence из runs, фильтры, сводка")
    Component(kg, "lib/knowledge-graph-queries.ts", "Knowledge Query", "5 пресетов запросов к графу знаний: Cypher-строка плюс фильтрация в памяти")
    Component(demo, "lib/demo-v16.ts", "Демо-слой", "upgradeDemoState (миграция seed v22), buildKnowledgeReceipt (симуляция Knowledge MCP), промпт и схема судьи")
  }

  Rel(spa, appMjs, "HTTP", "fetch JSON")
  Rel(appMjs, apiMjs, "Маршрутизирует /api/state")
  Rel(appMjs, evApi, "Маршрутизирует /api/evidence")
  Rel(apiMjs, store, "Транзакция: session, readState, writeState")
  Rel(evApi, store, "Транзакция: session, readState")
  Rel(apiMjs, engine, "applyAction(state, actor, action, payload)")
  Rel(apiMjs, scope, "Проекция state и результата для актёра")
  Rel(apiMjs, assistant, "assistantReply для ask_assistant")
  Rel(evApi, evidence, "records, фильтрация, summary")
  Rel(engine, domain, "Типы, константы, makeRun/makeSnapshot, миграция")
  Rel(engine, ctxSupply, "compileContextDeliveryTrace, compileContextBundle")
  Rel(engine, demo, "buildKnowledgeReceipt, judge-дефолты, upgradeDemoState")
  Rel(store, domain, "createSeed/createEmptyState, migrateState")
  Rel(demo, kg, "Cypher-пресеты для receipt")
  Rel(store, db, "SQL", "DatabaseSync, WAL")
```

### Компоненты сервера

| Компонент | Тип | Ответственность |
|-----|-----|-----------------|
| `server/index.mjs` | точка входа | Валидация `PORT`, проверка наличия `dist/index.html`, создание `Store` и HTTP-сервера; корректное закрытие по SIGINT/SIGTERM/IPC (`kontur:shutdown` от dev-надзирателя) |
| `server/app.mjs` | роутер | `createApp({store, clientDir, middleware})`: `/api/state` → `handleApi`, `/api/evidence*` → `handleEvidenceApi`, прочее `/api/*` → 404 JSON; статика с защитой (`target.startsWith(root + sep)`, запрет `\\` и `\0`), `X-Content-Type-Options`, кэш-политика |
| `server/api.mjs` | командный шлюз | Методы GET/POST; проверка Origin (анти-CSRF) и `Content-Type: application/json`; лимиты 800 КБ / 200 тыс. символов; сессия по cookie; выбор сценария (`select_scenario`) и конфликт сценария между вкладками (409); `refreshHealth` на GET с автоинкрементом revision; проверка `body.revision === state.revision` перед мутацией (409 при расхождении); `reset_scenario` только для сценария «С нуля» с явным `confirmation`; проекция ответа через `projectStateForActor`; установка cookie новой сессии |
| `server/evidence-api.mjs` | read-only API | Только Regulator; фильтры `policyPackage, requirement, taskId, runId, status, teamId, productId` (длина ≤ 200) с ограничением по направлениям регулятора; `limit` 1–500; возврат записи по `recordId` или списка с `summary` |
| `server/store.mjs` | хранилище | Схема из двух таблиц + аддитивная миграция колонок; `transaction()` на `BEGIN IMMEDIATE`; `readState` — seed при первом чтении и `migrateState` при изменении схемы; `writeState` — `UPDATE ... WHERE id = ? AND revision = ?` (CAS, 409 при конфликтe); `session/actorFor/selectActor/selectScenario` |

### Компоненты доменного ядра

| Компонент | Ответственность |
|-----|-----------------|
| `lib/engine.ts` | `applyAction` — switch примерно на 40 команд: продукт/команда/люди (`create_product`, `create_team`, `add_person`, `update_assignments`...), ресурсы (`approve_resource_request`, `save_binding`, `classify_system`, `save_environment`, `provision`, `promote_environment`), доски и задачи (`create_board`, `add_mock_tasks`, `update_task`), Workflow/Capability (`create_capability`, `clone_release`, `save_config`, `start_run`, `emulate_release`), исполнение (`gate_decision`, `workspace_save`, `workspace_checks`, `return_control`, `cancel_run`, `extend_run_scope`), знания и контекст (`knowledge_propose/review/publish`, `save_context_bundle`), бенчмарки (`save_suite`, `save_judge`, `benchmark`), релиз (`freeze_release`, `run_uat`, `risk_decision`, `security_decision`, `promote`), политики (`save_policy`, `policy_status`); хелперы `role/permission/teamAccess/scopeMatch`, `DomainError`; машина Flow: `startExecution/advanceFlow/resumeFlow/reworkFlow/openFlowGate/completeRun`, takeover и возврат управления; `refreshHealth` и `policyHealth` (active / migration_required / suspended); `emulateProductionRelease` — прогон на изолированной копии состояния |
| `lib/domain.ts` | Доменная модель и константы: `State`, `Person` (4 роли, permissions `ASSIGNMENTS`), `Product`, `Team` (+`Binding`, `Environment`), `Board`, `Task`, `FlowNode`, `Config`, `Snapshot` (frozen: config, policyPackages, версии знаний, bindings), `Release`, `Capability`, `Gate`, `Run` (events, gates, attempts, artifacts, metrics, workspace), `Policy` (трёхэтапные назначения skills/subagents), `Knowledge`, `Concept`, `ContextBundle`, `Suite`, `Asset`; каталог `RUNTIME_PLATFORMS`, `SEGMENTS`, `REPOSITORIES`, онтология «Аккредитив»; `createSeed/createEmptyState/migrateState`, `defaultConfig/defaultEnvironment`, ключи и хелперы (`policyKey`, `configKey`, `currentRelease`, `releaseRiskAssessment`, `sameExecutionConfiguration`) |
| `lib/scope.ts` | `resolveScope` — выбор Product/Team по правам актёра; `projectStateForActor` — копия состояния, отфильтрованная по членству в командах, владению продуктом и направлениям Regulator (скрытые ссылки в frozen snapshot не затрагиваются); `projectActionResult` — групповые результаты скрывают чужие команды |
| `lib/assistant.ts` | `assistantReply` — детерминированный разбор вопроса (regexp) на спроецированном состоянии: диагностика HG SDLC-запуска, подсказки следующего шага по роли и состоянию Environment; возвращает `text` и целевой экран |
| `lib/context-supply.ts` | Context Supply Chain: `compileContextDeliveryTrace(taskId)` — темы Planner по названию/тегу задачи, подбор фрагментов Product/Team Knowledge, резолв политик по сегменту с Applicability Rules, stage slices по узлам Flow, предпросмотр регуляторной верификации (PASS/FAIL/INCONCLUSIVE и маршрут Result/Rework/Human Approval Gate), unknown/blocking и FNV-1a hash; `compileContextBundle` — отчёт поставки с `agentContext`; `contextGraph` — узлы и связи (product/team/category/concept/knowledge/system/policy) |
| `lib/evidence-registry.ts` | Разворачивает `run.evidence.results` в плоский журнал записей с привязкой к Policy Package/requirement/task/run/runtime/skill; фильтрация (включая направления регулятора) и сводка (reports, checks, pass/fail, tasks, packages) |
| `lib/knowledge-graph-queries.ts` | Пять пресетов (product, team, relations, implementation, regulatory) в виде Cypher-строк «для показа» и фактическим исполнением фильтрацией состояния в памяти |
| `lib/demo-v16.ts` | `upgradeDemoState` — идемпотентная аддитивная миграция демо-состояния (`demoVersion` 22): регуляторы по направлениям, knowledge-mcp skill, judge-профиль, delivery receipt для RUN-912; `buildKnowledgeReceipt` — неизменяемая квитанция доставки знаний узла Implementation (transport MCP, planner, запросы, фрагменты); константы судьи и командного знания |

### C3 (кратко) — SPA Interface

```mermaid
C4Component
  title Component Diagram — SPA Interface (кратко)

  Container_Ext(api, "Node HTTP Server")

  Container_Boundary(spa, "SPA Interface") {
    Component(konturApp, "KonturApp (components/kontur/app.tsx)", "Корневой компонент", "Загрузка /api/state, dispatch act(), hash-роутинг, смена ролей и сценариев, Shell с sidebar, model-context tools")
    Component(appCtx, "KonturContext (context.tsx)", "React Context", "AppContext: state, actor, team, product, go/act/ask/can/has")
    Component(screens, "Экраны components/kontur/*.tsx", "около 30 view-компонентов", "Home, Tasks, Environment, Settings, Capabilities, Automation и RunView, Messenger, Knowledge и Context Supply, Regulation, Benchmark, Catalog, Notifications, Onboarding, Flow editor, Evidence Registry UI")
    Component(uiKit, "UI-кит components/ui/*.tsx и ui.tsx", "Radix UI + Tailwind", "Button, Dialog, Sheet, Sidebar, Table, Tabs, Select, Toaster (sonner) и др.")
  }

  Rel(konturApp, api, "GET/POST /api/state, GET /api/evidence", "fetch JSON")
  Rel(appCtx, konturApp, "useKontur()")
  Rel(screens, appCtx, "Читают контекст и вызывают act/go/ask")
  Rel(screens, uiKit, "Композиция UI")
```

Ключевые особенности SPA: состояние приходит целиком с сервера после каждой команды (локальная доменная логика на клиенте отсутствует); `act()` сериализует команды (`actionLock`), при 409 автоматически перезагружает состояние; маршрутизация — hash (`readRoute`, whitelist `surfaces`); ассистент вызывается через `ask()` (`ask_assistant`); инструменты `modelContext` браузера повторяют серверные проверки прав и scope.

---

## Ключевые потоки данных

### Поток 1: Команда пользователя → новое состояние (базовый цикл)
1. Пользователь → `KonturApp.act(action, payload)`: `POST /api/state` с `{revision, scenario, action, payload}`.
2. `server/api.mjs`: проверка Origin, Content-Type, лимитов тела; открытие транзакции `BEGIN IMMEDIATE`.
3. `store.session()` по cookie `kontur_session`; сверка сценария (конфликт вкладок → 409); `readState(scenario)`.
4. `engine.applyAction(state, actor, action, payload, identity)`: проверки роли, permission, team/product scope, ревизий объектов; мутация копии состояния; запись в `state.audit`; `state.revision++`.
5. `store.writeState` — CAS по прежней revision (иначе 409 «Данные изменились в другой вкладке»); COMMIT.
6. `scope.projectStateForActor` / `projectActionResult`; ответ `{state, actor, result, scenario, scenarioChosen}`.
7. SPA: `acceptSnapshot` → перерисовка; при 409 — автоматический `reload()`.

### Поток 2: Запуск Task (supervised) и Human Gates
1. Product Engineer → `start_run {taskId, capabilityId, mode: supervised}`.
2. `engine.createTaskRun`: тег Flow = тег задачи, Environment ready, лимит параллельных запусков, отсутствие активного запуска задачи, `validateConfig` (runtime команды, подключённые Repository/CI, grants `pathAllowed`, skills/subagents из каталога, действующий Information Security пакет на сегмент, gate assignee с `capability.review`).
3. `makeRun` + `makeSnapshot` — frozen snapshot: конфигурация, policyPackages, версии Product/Team Knowledge, bindings, environment. `executionGrants` перепроверяет текущие bindings против snapshot.
4. `startExecution` → `advanceFlow`: детерминированный прогон узлов Flow (task → analysis → [specification/approval] → implementation (+`deliverKnowledge`) → checks → result); на `input/approval` узлах — `openFlowGate` и `gateNotice` (notification + message назначенному).
5. Человек → `gate_decision {input|approve|rework|takeover}` с проверкой gate/artifact revision: `resumeFlow`, `reworkFlow` (новая attempt с нуля, предыдущие trace сохраняются) либо takeover (writer='human', правка workspace, `workspace_save/checks`, `return_control`).
6. `completeRun`: задача → done, PR/golden фиксируются; `finishRun` формирует `run.evidence` (Regulatory Evidence Report, транзакционно в состоянии запуска).

### Поток 3: Выпуск Trusted Capability
1. `freeze_release`: требуется история успешных запусков той же конфигурации (`sameExecutionConfiguration`) либо чистая policy-migration; snapshot получает `historyRefs`, опционально `benchmarkRefs`; stage `frozen`.
2. `run_uat`: UAT-run на том же snapshot без Human Gates, отчёт по тестовым корзинам; stage `uat_passed|rejected`.
3. `risk_decision` (permission `risk.accept`): подтверждение всех рисков выпуска → stage `admitted`.
4. `security_decision` (Regulator направления Information Security): ИБ-допуск.
5. `promote`: все три согласования одного snapshot; прежний production → `superseded`; автоматическая `emulateProductionRelease` на изолированной копии состояния + `sendSecurityEvidenceMessage` регулятору ИБ.

### Поток 4: Жизненный цикл политики и health capability
1. Regulator → `save_policy` (версия, 1–100 требований, трёхэтапные назначения Skills/Subagents) → `Draft`.
2. `policy_status`: ввод в действие с four-eyes (автор не может сам утвердить; API проверяет), Deprecating требует sunset; прежняя Current автоматически уходит в Deprecating.
3. `refreshHealth` пересчитывает `policyHealth` всех production-выпусков: `active` / `migration_required` (Deprecating) / `suspended` (Retired или истёк sunset) с уведомлениями; suspended запрещает новые автономные запуски.

### Поток 5: Знания и Context Supply Chain
1. `knowledge_propose` → `knowledge_review` → `knowledge_publish`: публикация поднимает версию слоя (Product/Team) и создаёт Concept в онтологии.
2. На узле Implementation запуска `deliverKnowledge` → `demo-v16.buildKnowledgeReceipt`: текст задачи → план потребностей (LLM Planner, симуляция) → Cypher-пресет → фрагменты Product/Team/Policy → события в журнале запуска и `artifacts.knowledgeContext`; версии источников фиксируются в snapshot.
3. `save_context_bundle` → `compileContextDeliveryTrace`/`compileContextBundle`: трассировка поставки по узлам, hash бандла, статус `ready/incomplete/blocked`, текст `agentContext` для агента.

### Поток 6: Evidence Registry
1. `GET /api/evidence?...` (только Regulator) → `evidence-api.mjs` → `filterEvidenceRegistry(evidenceRegistryRecords(state), filters)` с ограничением направлениями регулятора.
2. Ответ: записи PASS/FAIL/INCONCLUSIVE с точными версиями Policy Package, requirement, задачи, запуска, runtime, skill и артефактами; либо отдельная запись по `recordId`.

### Поток 7: Бенчмарк с судьёй
1. `save_suite` — набор из успешно решённых задач с эталонным diff; `save_judge` — версия промпта и выходной схемы.
2. `benchmark`: изолированная копия состояния, прогон каждой задачи на выбранной версии Workflow, детерминированный судья сравнивает операции diff с эталоном (completeness/precision), учитывает evidence, покрытие и «критические уязвимости» (помеченные fixtures); сводка `passed/total`, исходные задачи не меняются.

### Поток 8: Dev-режим
1. `npm run dev` → `server/dev.mjs` порождает `server/index.mjs --dev` (IPC `kontur:shutdown` для graceful restart).
2. Наблюдатель каждые 350 мс сравнивает SHA-256 хэши файлов `server/` и `lib/`; при изменении — перезапуск сервера.
3. Vite middleware внутри того же HTTP-сервера обслуживает фронтенд с HMR.

---

## Известные ограничения и технический долг

- **Внешние интеграции — симуляция**: Git, Jenkins, Task Tracker, оркестраторы, MCP, LLM, UAT и production execution не вызываются по сети; всё исполнение детерминировано внутри `lib/engine.ts` (README, раздел «Граница прототипа»). Свободный промпт судьи сохраняется, но внешняя LLM его не исполняет; покрытие и безопасность — fixtures (`demo: true`).
- **Роли ≠ аутентификация**: переключатель ролей в UI и cookie-сессия — демонстрационный механизм; приложение рассчитано на `127.0.0.1` и не должно публиковаться как рабочая система.
- **Состояние одним JSON-документом**: весь домен на сценарий хранится в `kontur_state.body`; целостность обеспечивается транзакцией и CAS по `revision`, но нет реляционной схемы, индексов и частичных обновлений — фильтрация всегда в памяти, рост документа ограничивает масштаб.
- **Проекция только в ответе**: `projectStateForActor` фильтрует лишь данные ответа; мутации внутри транзакции работают с полным состоянием — приемлемо для локального одного пользователя, но требует пересмотра при многопользовательском сценарии.
- **Cypher-пресеты декоративны**: `knowledge-graph-queries.ts` содержит Cypher-строки для показа, фактическое исполнение — фильтрация массивов в памяти; Neo4j и целевой контракт Context Service описаны только в демонстрационной документации `public/docs/devplane-architecture.html`.
- **Требования к рантайму**: `node:sqlite` и прямой запуск `.ts` предполагают Node ≥ 24 (`.nvmrc`); на Node 22.16 нужен `--experimental-strip-types`.
- **Лимиты платформы**: тело запроса ≤ 800 КБ / 200 тыс. символов; текст ассистенту ≤ 10 тыс. символов; фильтры Evidence API ≤ 200 символов.
- **Offline-сборка не заменяет полный build**: `scripts/build-offline.cjs` проверяет только синтаксис TS и использует закреплённый vendor-runtime; полный контроль — `npm ci && npm run build` (включает `tsc --noEmit`).
- **Два сценария данных** («С данными» / «С нуля») хранятся как отдельные строки состояния; смена сценария в другой вкладке приводит к 409 и требует обновления экрана.
- **`dist/` обязателен для `npm start`**: без собранного фронтенда сервер стартует с ошибкой (в репозитории `dist/` присутствует в поставке).