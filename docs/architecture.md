# Архитектура системы DevPlane

> Версия документа по коду проекта: **DevPlane 1.6.0** (`package.json`). Документация подготовлена по фактическому состоянию кодовой базы; нотация — модель C4, диаграммы — Mermaid.

## Обзор

**DevPlane — Engineering Control Plane** — локальный интерактивный прототип control plane для управляемой AI-разработки и «доверенной автономности»: платформа, в которой команды готовят (настраивают, выпускают и наблюдают) автономные запуски AI-агентов на продуктовых задачах под регуляторными ограничениями. Демонстрационный домен — банковский продукт «Аккредитив» (Trade Finance), репозитории `bank/lc-trade-api` и `bank/lc-retail-api`.

Система реализована как **монолит в одном Node.js-процессе**: SPA-интерфейс на React (собирается Vite в `dist/`), HTTP-сервер на встроенном `node:http` без внешних фреймворков и хранилище SQLite через встроенный модуль `node:sqlite`. Всё доменное ядро написано на TypeScript в каталоге `lib/` и исполняется сервером напрямую (Node.js 24 нативно запускает `.ts`-модули со снятием типов); тот же код бандлится Vite для клиентской части, поэтому правила домена не дублируются.

Ключевая особенность прототипа: оркестраторы, Git, CI (Jenkins), Task Tracker, Model Gateway/LLM и Knowledge MCP **являются демонстрационной симуляцией** внутри доменного движка (`lib/engine.ts`, детерминированные mock-артефакты). Реально работают интерфейс, доменная логика, RBAC по ролям и permissions, переходы состояний, версии, транзакции SQLite и аудит. Граница прототипа зафиксирована в `README.md`.

---

## Технологический стек

| Компонент | Технология | Версия |
|-----------|-----------|--------|
| SPA-интерфейс | React, react-dom | 19.2.6 |
| UI-примитивы | Radix UI, lucide-react, sonner, class-variance-authority, clsx, tailwind-merge | 1.6.7 / 1.31.0 / 2.0.8 / 0.7.1 / 2.1.1 / 3.6.0 |
| Стилизация | Tailwind CSS (PostCSS), tw-animate-css | 4.2.1 |
| Сборка | Vite + @vitejs/plugin-react | 8.0.13 / 6.0.2 |
| Типизация | TypeScript (strict, `noEmit`-typecheck) | 5.9.3 |
| Сервер | Node.js, только встроенные модули (`node:http`, `node:sqlite`, `node:crypto`, `node:fs`) | >= 24 (`.nvmrc` = 24) |
| База данных | SQLite (WAL), файл `data/kontur.sqlite` (создаётся автоматически) | встроенная в Node |
| Тестирование | `node:test` (runtime/domain/api/setup/journey), render- и watch-тесты | встроенный |
| Offline-сборка | собственный `scripts/build-offline.cjs` + закреплённый runtime `vendor/runtime/vendor-v15.js` | — |

Конфигурация запуска: `HOST` (по умолчанию `127.0.0.1`), `PORT` (`3000`), `DATA_FILE` (`data/kontur.sqlite`); `.env` подхватывается через `--env-file-if-exists`.

---

## C1 — System Context

```mermaid
C4Context
  title System Context — DevPlane (Engineering Control Plane)

  Person(engineer, "Инженер команды", "Product Owner, Platform Engineer, Product Engineer (демо-переключение ролей)")
  Person_Ext(regulator, "Регулятор", "Контур control functions: направления Information Security, Reliability, Risk")
  Person_Ext(aiAgent, "AI-агент (Web MCP)", "Браузерный агент; вызывает devplane_read_workspace, devplane_open_surface, devplane_start_task")

  System(devplane, "DevPlane", "Локальный прототип control plane для управляемой AI-разработки и доверенной автономности")

  System_Ext(orchestrator, "Оркестраторы", "HG SDLC, Maestro, AI Conductor (AI Manager недоступна) — демонстрационная симуляция")
  System_Ext(resources, "Ресурсы платформы", "Git-репозитории, Task Tracker, CI Jenkins — демонстрационная симуляция")
  System_Ext(gateway, "Model Gateway / Knowledge MCP", "LLM и доставка контекста агенту — демонстрационная симуляция")

  Rel(engineer, devplane, "Работает в Team Space", "HTTPS (локально)")
  Rel(regulator, devplane, "Управляет политиками, принимает решения по рискам, читает Evidence Registry", "HTTPS (локально)")
  Rel(aiAgent, devplane, "Читает состояние и запускает задачи supervised", "Web MCP через document.modelContext")
  Rel(devplane, orchestrator, "Моделирует запуск Flow от имени платформы", "Симуляция в lib/engine.ts")
  Rel(devplane, resources, "Моделирует checkout, PR и проверки", "Симуляция (mock-артефакты)")
  Rel(devplane, gateway, "Моделирует доставку контекста и судью", "Симуляция (Context Supply Chain, Benchmarks)")
```

### Описание взаимодействий
- **Инженер команды** → **DevPlane**: основной контур — настройка продукта и команды, подключение платформы и ресурсов, создание Workflow/Capability, запуски, Benchmarks, выпуск автономности.
- **Регулятор** → **DevPlane**: отдельный контур control functions — сегментация систем, жизненный цикл Policy Package (Draft → Current → Deprecating → Retired), трёхэтапное применение политик (Требования / Реализация / Проверки), решение о риске и ИБ-допуске, чтение Evidence Registry (read-only).
- **AI-агент (Web MCP)** → **DevPlane**: SPA регистрирует в `document.modelContext` три инструмента (`devplane_read_workspace` — только чтение, `devplane_open_surface` — навигация, `devplane_start_task` — запуск в supervised mode); все проверки прав применяются те же, что и для UI.
- **DevPlane → внешние системы**: отсутствуют реальные сетевые вызовы. Оркестраторы, Git, Task Tracker, Jenkins, Model Gateway/Knowledge MCP воспроизводятся детерминированной симуляцией доменного движка.

---

## C2 — Container Diagram

```mermaid
C4Container
  title Container Diagram — DevPlane

  Person(engineer, "Инженер команды")
  Person_Ext(regulator, "Регулятор")
  Person_Ext(aiAgent, "AI-агент (Web MCP)")

  System_Boundary(devplane, "DevPlane (единый Node.js-процесс)") {
    Container(spa, "DevPlane UI", "React 19 / TypeScript / Vite / Tailwind 4", "SPA Team Space; hash-роутинг; Web MCP-инструменты; тосты sonner")
    Container(server, "HTTP-сервер", "Node.js >= 24 / node:http (без фреймворков)", "Статика dist/, маршрутизация API, cookie-сессии, защита запросов")
    ContainerDb(sqlite, "SQLite", "node:sqlite (DatabaseSync), WAL", "Единственное хранилище: kontur_state (main|empty), kontur_sessions")
    Container(devmon, "Dev-надзиратель", "Node.js (server/dev.mjs)", "Только разработка: спавн сервера, перезапуск при изменении server/ и lib/, Vite HMR")
  }

  System_Ext(resources, "Ресурсы платформы (Git / Task Tracker / Jenkins)", "Демонстрационная симуляция")
  System_Ext(gateway, "Model Gateway / Knowledge MCP", "Демонстрационная симуляция")

  Rel(engineer, spa, "Использует", "HTTPS")
  Rel(regulator, spa, "Использует", "HTTPS")
  Rel(aiAgent, spa, "Вызывает MCP-инструменты", "document.modelContext")
  Rel(spa, server, "GET/POST /api/state, GET /api/evidence", "fetch / JSON / cookie kontur_session")
  Rel(server, spa, "Отдаёт собранную статику (SPA)", "HTTP GET/HEAD")
  Rel(server, sqlite, "Читает и пишет состояние в транзакциях", "node:sqlite")
  Rel(devmon, server, "Запускает и перезапускает сервер", "child_process + IPC kontur:shutdown")
```

### Контейнеры

| Контейнер | Технология | Ответственность |
|-----------|-----------|-----------------|
| DevPlane UI (SPA) | React 19, TypeScript, Vite, Tailwind 4, Radix UI | Весь интерфейс Team Space: навигация по hash-роутам (`#/screen/ref/tab`), сцены `components/kontur/*`, примитивы `components/ui/*` (shadcn-стиль); хранит весь `State` в React и отправляет команды на сервер |
| HTTP-сервер | Node.js >= 24, `node:http` | Точка входа `server/index.mjs` (ENV-конфигурация, graceful shutdown по SIGINT/SIGTERM/IPC), роутер `server/app.mjs` (API + статика + защита), обработчики `server/api.mjs` и `server/evidence-api.mjs` |
| SQLite | `node:sqlite` (DatabaseSync), WAL, FK on | Два сценария данных в одной БД (`main` — «С данными», `empty` — «С нуля»), сессии; миграции состояния выполняются на чтении |
| Dev-надзиратель | `server/dev.mjs` | Режим `npm run dev`: спавн `server/index.mjs --dev`, опрос хэшей `server/` и `lib/` каждые 350 мс с перезапуском, Vite в middleware-режиме с HMR |

---

## C3 — Component Diagram (HTTP-сервер и доменное ядро)

```mermaid
C4Component
  title Component Diagram — HTTP-сервер и доменное ядро (server/, lib/)

  Container_Ext(spa, "DevPlane UI (SPA)")
  ContainerDb_Ext(sqlite, "SQLite (data/kontur.sqlite)")

  Container_Boundary(server, "HTTP-сервер (server/, ESM .mjs)") {
    Component(entry, "index.mjs", "точка входа", "ENV HOST/PORT/DATA_FILE; проверка сборки dist/; graceful shutdown; в dev подключает Vite middleware")
    Component(router, "app.mjs", "node:http роутер", "/api/state, /api/evidence*, прочие /api/* → 404, статика dist/ с защитой от path traversal и MIME-таблицей")
    Component(stateApi, "api.mjs", "API-обработчик", "POST/GET /api/state: cookie-сессия, проверка Origin, лимиты тела (800 КБ), транзакция, контроль revision, диспетчеризация action")
    Component(evidenceApi, "evidence-api.mjs", "API-обработчик", "GET /api/evidence[/recordId]: read-only, только Regulator, фильтры (policyPackage, requirement, taskId, runId, status, teamId, productId), лимит 1–500")
    Component(store, "store.mjs", "Store (класс)", "SQLite WAL; таблицы kontur_state и kontur_sessions; сид и миграция на чтении; CAS-запись по revision; BEGIN IMMEDIATE/COMMIT/ROLLBACK")
  }

  Container_Boundary(core, "Доменное ядро (lib/, TypeScript)") {
    Component(domainMod, "domain.ts", "модель", "State (products, teams, tasks, capabilities, runs, policies, knowledge, suites, benchmarks...), роли и permissions, платформы, Flow-узлы и шаблоны, Snapshot/Release/Gate, seed/migrate, mock-артефакты")
    Component(engine, "engine.ts", "механизм", "applyAction (~50 команд), RBAC (role/permission/teamAccess), validateConfig/flowIssues, исполнение Flow и Human Gates, релизный конвейер, Benchmarks, refreshHealth/policyHealth")
    Component(scope, "scope.ts", "проекция", "projectStateForActor / projectActionResult — в ответ отдаются только данные в scope актора")
    Component(assistant, "assistant.ts", "ассистент", "Детерминированные ответы ask_assistant по спроецированному состоянию (без LLM)")
    Component(context, "context-supply.ts", "симуляция", "Context Supply Chain: compileContextBundle / compileContextDeliveryTrace, детерминированный hash (FNV-1a)")
    Component(evidence, "evidence-registry.ts", "реестр", "Проекция run.evidence в записи Evidence Registry; фильтры и сводка")
    Component(kg, "knowledge-graph-queries.ts", "запросы", "Cypher-пресеты Knowledge Graph (product/team/relations/implementation/regulatory) и их in-memory исполнение")
    Component(demo, "demo-v16.ts", "демо-данные", "Судья (judge prompt/schema), шаблоны Knowledge MCP, сид-дополнения, миграция v16")
  }

  Rel(spa, stateApi, "Команды и состояние", "HTTPS/JSON")
  Rel(spa, evidenceApi, "Чтение evidence", "HTTPS/JSON")
  Rel(stateApi, store, "Транзакции", "node:sqlite")
  Rel(evidenceApi, store, "Транзакции", "node:sqlite")
  Rel(stateApi, engine, "applyAction")
  Rel(stateApi, assistant, "ask_assistant")
  Rel(stateApi, scope, "Проекция ответа")
  Rel(evidenceApi, evidence, "Формирование записей")
  Rel(store, domainMod, "createSeed / migrateState")
  Rel(engine, domainMod, "Модель и хелперы")
  Rel(engine, context, "Context Supply Chain")
  Rel(engine, demo, "Судья и шаблоны")
  Rel(scope, domainMod, "releaseRiskAssessment")
  Rel(store, sqlite, "SQL", "node:sqlite")
```

### Компоненты

| Компонент | Тип | Ответственность |
|-----|-----|-----------------|
| `server/index.mjs` | точка входа (ESM) | ENV-конфигурация, валидация PORT, проверка наличия сборки `dist/`, запуск HTTP-сервера, корректное закрытие (SIGINT/SIGTERM/IPC `kontur:shutdown`); в `--dev` поднимает Vite в middleware-режиме |
| `server/app.mjs` | HTTP-роутер | Маршрутизация `/api/state` и `/api/evidence*`; для остальных `/api/*` — 404 JSON; раздача `dist/` (SPA), защита от path traversal, MIME, `Cache-Control: immutable` для `/assets/`, `X-Content-Type-Options: nosniff` |
| `server/api.mjs` | обработчик `/api/state` | Сессия по cookie `kontur_session` (HttpOnly, SameSite=Strict); для POST — проверка Origin, `Content-Type: application/json`, лимит тела 800 000 байт / 200 000 символов; вся обработка в транзакции Store; контроль scenario и revision (409); диспетчеризация ~50 action в `applyAction`; проекция ответа под актора |
| `server/evidence-api.mjs` | обработчик `/api/evidence` | Read-only GET; доступ только роли Regulator; фильтрация по направлениям регулятора; запись по id, список с `limit` 1–500 и сводкой |
| `server/store.mjs` | Store (SQLite) | Создание схемы (`kontur_state`: id `main`/`empty`, revision, JSON body; `kontur_sessions`: actor_id, scenario), WAL; сид `createSeed`/`createEmptyState` и миграция `migrateState` на чтении; оптимистическая конкуренция — UPDATE … WHERE revision = ? (иначе 409); сессии/актор по cookie |
| `lib/domain.ts` | модель домена | Типы и константы: `State`, роли (Product Owner, Platform Engineer, Product Engineer, Regulator), permissions, платформы-оркестраторы (HG SDLC, Maestro, AI Conductor; AI Manager — недоступна), ResourceRequest YAML, Flow-узлы/шаблоны (`dependency-update@1`, `sdd-statements@1`, custom), Snapshot/Release/Gate/Run, валидация `flowIssues`, генерация mock-артефактов, сид `createSeed`, миграция |
| `lib/engine.ts` | доменный механизм | `applyAction` — единственная точка мутаций: ~50 команд (setup, teams/bindings/environment, задачи, Capability draft/save/clone, start_run, Flow-исполнение, гейты/decision/takeover/workspace, release pipeline: freeze → UAT → risk → security → promote, benchmark, knowledge propose/review/publish, policy lifecycle, инициативы); RBAC-хелперы `role/permission/teamAccess`; `refreshHealth` — перевод production-релизов в `migration_required`/`suspended` при уходе политик |
| `lib/scope.ts` | проекция | `projectStateForActor` — фильтрует коллекции State до видимых актору (команды, продукты, задачи, запуски, знания, аудит); `resolveScope` — выбор Product/Team; скрытие приватных ссылок в frozen snapshots |
| `lib/assistant.ts` | ассистент | Ответы `ask_assistant` по правилам (регулярки на текст вопроса, роль, состояние Environment/гейтов) с подсказкой целевого раздела; provider-специфичная диагностика HG SDLC |
| `lib/context-supply.ts` | симуляция CSC | Компиляция `ContextBundle` и `ContextDeliveryTrace`: темы из задачи, слои Product/Team Knowledge, правила политик, ожидаемая Regulatory Verification, детерминированный hash |
| `lib/evidence-registry.ts` | Evidence Registry | Преобразует `run.evidence.results` в плоские записи (policyPackage, requirement, статус, runtime, skill, артефакты), фильтры и сводка |
| `lib/knowledge-graph-queries.ts` | запросы знаний | Пять готовых запросов (Cypher-пресеты как контракты будущего MCP) и их in-memory исполнение по State |
| `lib/demo-v16.ts` | демо-фикстуры | Судья (промпт + схема), Knowledge MCP-шаблоны, receipts, миграция v16 |

### Структура SPA (`src/`, `components/`)

| Группа модулей | Ответственность |
|----------------|-----------------|
| `src/main.tsx` | Точка входа: подключение стилей, монтирование `KonturApp` |
| `components/kontur/app.tsx` | Корневой компонент: hash-роутинг, выбор сценария (`demo`/`empty`), Shell с сайдбаром, переключение ролей, регистрация Web MCP-инструментов, контекст `AppContext` (`context.tsx`), единый `act()` для POST `/api/state` с обработкой 409 через reload |
| `components/kontur/ui.tsx` + `components/ui/*` | Прикладные и базовые UI-примитивы (shadcn-стиль на Radix): Card, Modal, Status, Table, Sidebar и т.д. |
| Экраны Team Space | `home`, `tasks` (доски), `messenger`, `notifications`, `knowledge` (+`knowledge-query-console`), `environment`, `runs` (Automation и RunView), `capabilities`, `benchmark`, `settings`, `catalog`, `regulation`, `onboarding` (сценарий, гид, JourneyOverview), `assistant-bubble` |
| Редактор Flow | `flow-create`, `flow-editor`, `flow-launch`, `sandbox-preview`, `configuration` |
| Context Supply Chain | `context-overview`, `context-ontology`, `context-graph`, `context-segmentation`, `context-policy`, `context-publication`, `context-delivery`, `context-supply-nav` |
| Evidence | `evidence-registry`, `regulatory-evidence-readiness`, `run-knowledge` |

---

## Ключевые потоки данных

### Поток 1: Загрузка состояния (GET /api/state)
1. SPA → HTTP-сервер: `fetch('/api/state')` с cookie `kontur_session`.
2. `api.mjs` → `store.session()`: чтение или создание сессии (Set-Cookie при первом визите).
3. `store.readState(scenario)`: чтение JSON State из SQLite; при отсутствии — сид; `migrateState` при несовпадении версии (ревизия +1).
4. `refreshHealth(state)`: пересчёт статуса production-релизов по `policyHealth` (миграции/приостановка) с уведомлениями.
5. `scope.ts → projectStateForActor`: проекция состояния до scope актора.
6. Ответ: `{state, actor, scenario, scenarioChosen}` → SPA устанавливает контекст и выбирает Product/Team (`resolveScope`).

### Поток 2: Команда (POST /api/state)
1. SPA → HTTP-сервер: `{revision, scenario, action, payload}`; локальный `actionLock` предотвращает дубли.
2. `api.mjs`: проверка Origin, Content-Type, лимитов тела; транзакция `BEGIN IMMEDIATE`.
3. Проверка scenario (409 при смене в другой вкладке) и revision (409 «Данные изменились»).
4. `engine.applyAction(state, actor, action, payload, identity)`: RBAC (`role`, `permission`, `teamAccess`), валидации, мутация копии State, события/уведомления.
5. `store.writeState`: CAS-обновление по revision; несовпадение → 409.
6. `projectStateForActor`/`projectActionResult` → JSON-ответ; SPA обновляет State или (при 409) перезагружается.

### Поток 3: Supervised-запуск Flow (start_run → gate_decision → finishRun)
1. Product Engineer запускает задачу: `start_run` — создаётся `Run` с **замороженным Execution Snapshot** (конфигурация, knowledge-версии, bindings, policy packages, тестовые корзины).
2. `advanceFlow` исполняет сохранённые узлы Flow детерминированной симуляцией; на узлах `input`/`approval` создаются Human Gates (`addGate`), статус `input_required`/`approval_required`, уведомления и сообщения.
3. Назначенный участник решает гейт (`gate_decision`: approve / rework / take_over); при takeover — `workspace_save`/`workspace_checks`/`return_control` с ростом artifactRevision.
4. `finishRun`: генерация mock-артефактов (diff, tests, manifest — помечены `demo:true`), Regulatory Evidence Report (PASS/FAIL), метрики (токены/стоимость — детерминированная оценка), задача получает `done`.

### Поток 4: Выпуск автономности (Release Pipeline)
1. `freeze_release`: фиксация Release Snapshot; требуется история успешных запусков той же конфигурации (`sameExecutionConfiguration`); оценка риска (`releaseRiskAssessment`: ≥100 прогонов, тестовая корзина, бенчмарки).
2. `run_uat` → UAT-запуск по тому же snapshot; отчёт по корзинам; FAIL → rejected.
3. `risk_decision` — Product Owner (permission `risk.accept`); `security_decision` — Regulator направления Information Security (four-eyes на уровне API).
4. `promote` — Product Engineer: релиз в `production`, предыдущие `superseded`; далее автосимуляция production-запусков. При выводе/отзыве политик `refreshHealth` переводит релиз в `migration_required`/`suspended`.

### Поток 5: Evidence Registry (GET /api/evidence)
1. Regulator → HTTP-сервер: GET с фильтрами (`policyPackage`, `requirement`, `taskId`, `runId`, `status`, `teamId`, `productId`).
2. `evidence-api.mjs`: сессия и проверка роли (403 для остальных); фильтр по направлениям регулятора.
3. `evidence-registry.ts`: проекция `run.evidence` в записи реестра; сводка (reports/checks/pass/fail).
4. Ответ: список с `limit` 1–500 или запись по `recordId`; read-only, мутаций нет.

### Поток 6: Вспомогательные симуляции
- **Ассистент**: `ask_assistant` → `assistant.ts` возвращает детерминированный ответ по спроецированному состоянию и роли; доступ к Team Space проверяется на API.
- **Context Supply Chain**: `save_context_bundle` / delivery trace — симуляция планировщика контекста с hash-фиксацией состава.
- **Benchmarks**: сохранение набора из завершённых запусков, версия судьи (`save_judge`), оценка `benchmark` в изолированной копии состояния.
- **Web MCP**: браузерный агент вызывает `devplane_read_workspace` / `devplane_open_surface` / `devplane_start_task`; второй и третий проходят через те же проверки, что и UI.

---

## Сборка, запуск и проверка

| Сценарий | Команда | Примечание |
|----------|---------|------------|
| Готовый прототип | `npm start` | Не требует `npm install`: сервер на встроенных модулях, интерфейс уже собран в `dist/` |
| Полная разработка | `npm ci` → `npm run dev` | Vite HMR + надзиратель `server/dev.mjs`; `npm run build` = `tsc --noEmit` + `vite build` |
| Проверки | `npm test` | `node:test` без React/Vite: runtime (совместимость Node), domain (правила движка), api (HTTP и права), setup (сценарий «С нуля»), journey-v16 (приёмка сценария Dependency Update) |
| Offline-сборка | `npm run build:offline` | Транспиляция `components/kontur` и `lib` на закреплённый runtime; проверяет синтаксис, но не заменяет полный typecheck |

---

## Известные ограничения и технический долг

- **Демонстрационная аутентификация**: вход — переключатель демо-ролей в верхней панели; реальной аутентификации нет. Приложение рассчитано на локальное использование (`127.0.0.1` по умолчанию), публиковать как рабочую систему нельзя (README).
- **Внешние интеграции — симуляция**: оркестраторы, Git, Jenkins, Task Tracker, Model Gateway/LLM, Knowledge MCP, UAT и production execution не вызываются; артефакты — детерминированные фикстуры (`demo:true`, `demo fixture`), метрики токенов/стоимости — оценка, не замер.
- **Хранение одним документом**: весь `State` сериализуется в одну строку SQLite (`kontur_state.body`); каждая мутация копирует и перезаписывает документ целиком (изменяемая копия через `copy()`); нормализация и точечные апдейты отсутствуют — приемлемо для демо, ограничивает масштаб.
- **Единый процесс и синхронность**: нет фоновых задач/очередей; все переходы состояний выполняются внутри HTTP-запроса; масштабирование на несколько процессов не поддерживается (SQLite WAL + `BEGIN IMMEDIATE`, CAS по revision разрешает конфликты через 409).
- **Сессии без очистки**: записи `kontur_sessions` не удаляются (cookie живёт год); сессия хранит сценарий и выбранного актора.
- **Фильтр направлений Evidence API**: берётся только первое направление регулятора (`(actor.directions || []).slice(0, 1)`) — многонаправленный доступ ограничен.
- **Dev-надзиратель на опросе**: изменения `server/` и `lib/` отслеживаются хэш-опросом файловой системы каждые 350 мс вместо watch-API; перезапуск рвёт HTTP-соединения.
- **Offline-сборка без typecheck**: `scripts/build-offline.cjs` транспилирует без полной проверки типов — контроль типов только через `npm run build` (`tsc --noEmit`).
- **Незавершённые платформы**: runtime `AI Manager` объявлен с `available:false` — заготовка под будущий режим «Agent directed».
- **Пороговые константы в коде**: лимиты запросов (800 КБ), лимиты записей evidence (500), минимум прогонов для риска (100), лимит токенов конфигурации — захардкожены; вынесение в конфигурацию — потенциальное улучшение.
- **Подробная HTML-документация для UI**: `public/docs/devplane-architecture.html` отображается в разделе «Документация» интерфейса; настоящий файл — независимый C4-обзор по коду, при изменении архитектуры их следует обновлять совместно.
