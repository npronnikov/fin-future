# Архитектура системы DevPlane (fin-future)

> Документация восстановлена по кодовой базе (пакет `devplane-react-node`, версия 1.6.0) в нотации C4.
> Диаграммы — Mermaid C4 (`C4Context`, `C4Container`, `C4Component`).

## Обзор

**DevPlane** — «Engineering Control Plane» для управляемой разработки с AI-агентами и «доверенной автономности» (trusted autonomy). Система позволяет командам банка описывать Flow (настраиваемые workflow для coding-агентов), запускать задачи в supervised-режиме с обязательными Human Gates, накапливать статистику и доказательства (Evidence), а затем — только после цепочки согласований UAT → принятие риска Product Owner → ИБ-допуск Regulator — выпускать Flow в автономный (production) режим. Регуляторный контур включает Policy Packages (пакеты требований по направлениям Information Security / Reliability / Risk), 4-eyes approval при вводе политик в действие, Evidence Registry и пересчёт «здоровья» production-релизов при изменении политик.

Демонстрационный домен — банковский продукт «Аккредитив» (letters of credit): задачи `dep-update` (обновление зависимостей) и `statement-doc` (изменение условий документа) в репозиториях `bank/lc-trade-api` / `bank/lc-retail-api`. Все интеграции с Git, Task Tracker и CI **симулируются внутри системы** (mock-bindings, генерируемые артефакты); внешних вызовов по сети нет.

Система состоит из двух контейнеров и одного хранилища: SPA на React 19 (сборка Vite), backend на «чистом» Node.js ≥ 24 (встроенный `node:http`, без Express и других рантайм-зависимостей) и встроенная SQLite (`node:sqlite`, WAL). Состояние приложения хранится как один JSON-документ (`kontur_state`) с оптимистичной блокировкой по полю `revision`; сессии — в таблице `kontur_sessions`. Доменная логика вынесена в общий слой `lib/` (TypeScript), который сервер импортирует напрямую (type stripping в Node 24), а фронтенд использует типы и утилиты. Масштаб кодовой базы: ~600 строк сервера, ~4,4 тыс. строк `components/kontur` + `lib`, UI-кит из 18 shadcn-подобных компонентов на Radix UI, набор тестов на `node:test`.

## Технологический стек

| Слой | Технология | Версия |
|------|-----------|--------|
| Frontend | React | 19.2.6 |
| Frontend язык | TypeScript (`strict`, noEmit) | 5.9.3 |
| Сборка frontend | Vite (`@vitejs/plugin-react`) | 8.0.13 |
| Стили | Tailwind CSS + PostCSS, `tw-animate-css` | 4.2.1 |
| UI-кит | Radix UI + shadcn-подобные компоненты (`components/ui/*`), lucide-react, sonner (тосты) | radix-ui 1.6.7 |
| Backend | Node.js (встроенные `node:http`, `node:sqlite`, `node:crypto`, `node:fs`) | >= 24.0.0 |
| Database | SQLite (journal_mode = WAL, синхронный `DatabaseSync`) | встроена в Node |
| Аутентификация | Cookie-сессия `kontur_session` (HttpOnly, SameSite=Strict), без пароля | — |
| Тесты | `node:test` (`tests/*.test.mjs`), render-проверка `tests/render.cjs` | — |
| Офлайн-сборка | `scripts/build-offline.cjs` — собственный bundler на TypeScript Compiler API + pinned vendor runtime `vendor/runtime/vendor-v15.js` | — |

Конфигурация backend: переменные окружения `HOST` (по умолчанию `127.0.0.1`), `PORT` (по умолчанию `3000`), `DATA_FILE` (по умолчанию `data/kontur.sqlite`); файл `.env` подключается флагом `--env-file-if-exists`.

---

## C1 — System Context

```mermaid
C4Context
  title System Context — DevPlane (Engineering Control Plane)

  Person(po, "Product Owner", "Владеет продуктом и командами, принимает риск выпуска автономии")
  Person(pe, "Platform Engineer", "Выбирает платформу-оркестратор, настраивает окружение и ресурсные биндинги")
  Person(eng, "Product Engineer", "Проектирует Flow, запускает задачи, готовит и выпускает релизы")
  Person(reg, "Regulator", "Контрольная функция: политики, ИБ-допуск, Evidence Registry (профили по направлениям)")

  System(devplane, "DevPlane", "Engineering Control Plane: Flow для AI-агентов с Human Gates, Policy Packages и Evidence")

  System_Ext(agent, "AI-агент в браузере", "Подключается к SPA через model-context инструменты devplane_*")

  Rel(po, devplane, "Создаёт продукт/команды, принимает риск релиза", "HTTPS/REST")
  Rel(pe, devplane, "Настраивает Environment, платформу и Resource Bindings", "HTTPS/REST")
  Rel(eng, devplane, "Проектирует Flow, запускает Task, выпускает Release", "HTTPS/REST")
  Rel(reg, devplane, "Публикует Policy Packages, выдаёт ИБ-допуск, читает Evidence", "HTTPS/REST")
  Rel(agent, devplane, "Читает Team Space, открывает разделы, запускает Task", "Model Context Tools (JS браузера)")
```

### Описание взаимодействий

- **Product Owner** → **DevPlane**: сценарий «С нуля» — создание Product, Team, людей и назначений (permissions); принятие риска выпуска (`risk_decision`, permission `risk.accept`).
- **Platform Engineer** → **DevPlane**: выбор оркестратора (HG SDLC / Maestro / AI Conductor; AI Manager помечена `available: false`), подключение Repository / Task Tracker / CI, provisioning окружения.
- **Product Engineer** → **DevPlane**: доски и задачи, Flow (Config + FlowNode), supervised-запуски, работа с Human Gates (approve / rework / takeover), benchmarks, заморозка и продвижение релизов.
- **Regulator** → **DevPlane**: два профиля (автор и проверяющий) по направлениям; создание и публикация Policy Packages (самоутверждение запрещено на уровне API), ИБ-допуск релиза, read-only Evidence Registry.
- **AI-агент в браузере** → **DevPlane**: SPA регистрирует инструменты (`devplane_read_workspace`, `devplane_open_surface`, `devplane_start_task`) через `document.modelContext`; все вызовы проходят через тот же API с проверками роли/scope на сервере.
- Роли — демонстрационные персоны: переключение роли (`select_actor`) доступно любому клиенту, аутентификации по паролю нет (см. «Ограничения»).

---

## C2 — Container Diagram

```mermaid
C4Container
  title Container Diagram — DevPlane

  Person(user, "Пользователь", "Роль: Product Owner / Platform Engineer / Product Engineer / Regulator")
  System_Ext(agent, "AI-агент в браузере", "Model-context инструменты")

  System_Boundary(devplane, "DevPlane") {
    Container(spa, "Web SPA", "React 19 / TypeScript / Vite / Tailwind 4 / Radix UI", "Единственный интерфейс: Team Space, Automation, Capabilities, Regulation, Knowledge, Context Supply Chain")
    Container(api, "Backend API", "Node.js >= 24, встроенный node:http", "REST: GET/POST /api/state, GET /api/evidence; сессии, транзакции, раздача статики")
    ContainerDb(db, "SQLite", "node:sqlite, WAL", "Единственное хранилище: kontur_state (JSON состояния), kontur_sessions")
    Container(assets, "Статические ассеты", "Vite build (dist/) + public/", "Сборка SPA, документация docs/devplane-architecture.html (iframe)")
  }

  Rel(user, spa, "Работает в браузере", "HTTPS")
  Rel(agent, spa, "Вызывает инструменты", "JS API браузера")
  Rel(spa, api, "fetch: /api/state, /api/evidence", "HTTPS/JSON")
  Rel(api, db, "Читает/пишет состояние и сессии", "node:sqlite (синхронно)")
  Rel(api, assets, "Раздаёт файлы", "Файловая система")
```

### Контейнеры

| Контейнер | Технология | Ответственность |
|-----------|-----------|-----------------|
| Web SPA | React 19, TypeScript, Vite, Tailwind 4, Radix UI | Hash-роутинг (`#/screen/ref/tab`), состояние UI, вызовы `act()`/`ask()`/`reload()`, сценарии данных (demo/empty), переключение Product/Team/роли, регистрация model-context инструментов |
| Backend API | Node.js ≥ 24 (`node:http`) | Роутинг `/api/*`, cookie-сессии, проверка Origin (CSRF), лимиты тела (800 КБ), транзакции SQLite, оптимистичная конкурентность, раздача статики с защитой от path traversal |
| SQLite | `node:sqlite` (DatabaseSync, WAL) | Таблицы `kontur_state` (ключи `main`/`empty` — сценарии «С данными»/«С нуля») и `kontur_sessions` (actor, scenario); миграции схемы на старте, миграция данных на чтении (`migrateState`) |
| Статические ассеты | `dist/` (Vite build), `public/` | Кэш `immutable` для `/assets/`, `no-cache` для остального; встроенная документация отдаётся как HTML и встраивается через iframe |

Dev-инфраструктура (не развёртывается отдельно): `server/dev.mjs` — watchdog, который порождает дочерний процесс `server/index.mjs --dev` (graceful shutdown по IPC), каждые 350 мс сравнивает SHA-256 снимки каталогов `server/` и `lib/` и перезапускает сервер при изменениях; Vite работает в middleware-режиме на том же порту (HMR). `npm run build:offline` собирает приложение без скачивания пакетов — на pinned vendor runtime.

---

## C3 — Component Diagram (Backend API и доменный слой)

```mermaid
C4Component
  title Component Diagram — Backend API и доменный слой lib/

  Container_Ext(spa, "Web SPA")
  ContainerDb_Ext(db, "SQLite")

  Container_Boundary(api, "Backend API (Node.js)") {
    Component(index, "server/index.mjs", "Bootstrap", "HOST/PORT/DATA_FILE, graceful shutdown (SIGINT/SIGTERM/IPC), dev-middleware Vite")
    Component(app, "server/app.mjs", "HTTP-роутер", "/api/state, /api/evidence/*, 404 для прочих /api/*, раздача статики")
    Component(stateApi, "server/api.mjs", "API /api/state", "Сессии, Origin/CSRF, лимиты тела, транзакция, revision-check, проекция ответа")
    Component(evidenceApi, "server/evidence-api.mjs", "API /api/evidence", "Read-only реестр для Regulator: фильтры, limit 1..500, summary")
    Component(store, "server/store.mjs", "Store", "SQLite: схема, BEGIN IMMEDIATE, seed, migrateState, сценарии, сессии")
    Component(devwatch, "server/dev.mjs", "Dev-runner", "Watchdog-перезапуск по SHA-256 снимков server/ и lib/")
    Component(engine, "lib/engine.ts", "Доменный движок", "applyAction — 48 действий; валидация role/permission/teamAccess/scope; policyHealth, refreshHealth; гейты, релизы, UAT, риск, ИБ-допуск")
    Component(domain, "lib/domain.ts", "Модель домена", "Типы State/Run/Snapshot/Policy/FlowNode; createSeed, createEmptyState, migrateState; makeSnapshot/makeRun/makePlan; валидация Flow")
    Component(scope, "lib/scope.ts", "Проекция данных", "resolveScope; projectStateForActor — фильтрация state под роль/команды; projectActionResult")
    Component(assistant, "lib/assistant.ts", "Ассистент", "Rule-based assistantReply без внешнего LLM")
    Component(evidence, "lib/evidence-registry.ts", "Evidence Registry", "Вычисление записей из run.evidence, фильтры, summary")
    Component(ctxSupply, "lib/context-supply.ts", "Context Supply Chain", "compileContextDeliveryTrace, compileContextBundle (FNV-1a hash), contextGraph")
    Component(kg, "lib/knowledge-graph-queries.ts", "Knowledge Graph Queries", "Пресеты «Knowledge MCP» (cypher-подобные) и их in-memory исполнение")
    Component(demo, "lib/demo-v16.ts", "Демо-фикстуры", "upgradeDemoState, judge-промпт/схема, knowledge receipt")
  }

  Rel(spa, stateApi, "GET состояние / POST действие", "JSON")
  Rel(spa, evidenceApi, "GET реестр evidence", "JSON")
  Rel(stateApi, engine, "applyAction, refreshHealth", "импорт TS")
  Rel(stateApi, scope, "Проекция state под актора", "импорт TS")
  Rel(stateApi, assistant, "ask_assistant", "импорт TS")
  Rel(evidenceApi, evidence, "Записи, фильтрация, summary", "импорт TS")
  Rel(engine, domain, "Модель и фабрики снимков/планов", "импорт TS")
  Rel(engine, ctxSupply, "Context Bundle / Delivery Trace", "импорт TS")
  Rel(domain, demo, "upgradeDemoState", "импорт TS")
  Rel(store, domain, "createSeed / createEmptyState / migrateState", "импорт TS")
  Rel(store, db, "SQL", "node:sqlite")
```

### Компоненты (сервер и доменный слой)

| Компонент | Тип | Ответственность |
|-----------|-----|-----------------|
| `server/index.mjs` | Bootstrap-процесс | Валидация конфигурации, создание `Store` и HTTP-сервера, graceful shutdown, подключение Vite (режим `--dev`) |
| `server/app.mjs` | HTTP-роутер | Диспетчеризация `/api/*`, статика с MIME-таблицей, `Cache-Control`, защита от `..`/`\0` в пути |
| `server/api.mjs` | Единственный мутирующий endpoint | Cookie `kontur_session`, проверка Origin и Content-Type, JSON-лимиты (800 КБ тело / 200 КБ строка / 10 000 символов вопрос ассистенту), `BEGIN IMMEDIATE`, сверка `revision` (409 при конфликте), сценарии `demo`/`empty`, `reset_scenario` с подтверждением |
| `server/evidence-api.mjs` | Read-only endpoint | Только Regulator, фильтры по пакету/требованию/задаче/запуску/статусу/команде/продукту + направление профиля |
| `server/store.mjs` | Хранилище | SQLite-схема, `PRAGMA foreign_keys`, WAL, миграция колонок, seed при первом чтении, `writeState` c проверкой `revision` |
| `server/dev.mjs` | Dev-инфраструктура | Наблюдение исходников, рестарт сервера, IPC-shutdown |
| `lib/engine.ts` | Доменный движок | Все 48 действий (`create_product`, `create_team`, `save_binding`, `save_environment`, `provision`, `create_capability`, `save_config`, `start_run`, `gate_decision`, `workspace_save/checks`, `return_control`, `cancel_run`, `freeze_release`, `run_uat`, `risk_decision`, `security_decision`, `promote`, `save_policy`, `policy_status`, `knowledge_propose/review/publish`, `save_context_bundle`, `save_suite`, `save_judge`, `benchmark`, `ask_assistant`-склад и др.), `DomainError` со HTTP-статусами |
| `lib/domain.ts` | Модель домена | `State` — корневой документ (products, teams, responsibilities, people, tasks, capabilities, runs, policies, knowledge, concepts, contextBundles, suites, assets, benchmarks, messages, notifications, initiatives, audit); фабрики `createSeed`/`createEmptyState`; `migrateState`; Flow-модель (`Config`, `FlowNode`, `flowIssues`, `getFlowNodes`) |
| `lib/scope.ts` | Проекция | `resolveScope`, `projectStateForActor` (скрывает приватные historyRefs/бенчмарки, фильтрует по командам/продуктам/направлениям Regulator), `projectActionResult` |
| `lib/assistant.ts` | Ассистент | Детерминированные rule-based ответы по состоянию (без внешнего LLM); provider-специфичная диагностика HG SDLC |
| `lib/evidence-registry.ts` | Реестр evidence | Разворачивание `run.evidence.results` в плоские записи `EvidenceRegistryRecord`, фильтры и summary |
| `lib/context-supply.ts` | Context Supply Chain | Симуляция доставки контекста по стадиям Flow (Planner → Product/Team Knowledge, Resolver → Policy по system/segment), сборка `ContextBundle` с детерминированным hash и markdown-`agentContext`, построение графа знаний |
| `lib/knowledge-graph-queries.ts` | Knowledge-запросы | 5 пресетов (product/team/relations/implementation/regulatory) с cypher-подобным текстом и in-memory исполнением |
| `lib/demo-v16.ts` | Демо-данные | Обновление демо-состояния до v16, judge-артефакты, чек-лист знаний |

### Компоненты frontend (SPA)

| Группа | Файлы | Ответственность |
|--------|-------|-----------------|
| Корень приложения | `components/kontur/app.tsx`, `context.tsx` | `KonturApp`: глобальное состояние, hash-роутинг, `act`/`ask`/`reload`, выбор сценария, Products & Teams switcher, model-context инструменты; `KonturContext` + `useKontur` |
| Каркас UI | `ui.tsx`, `components/ui/*` (18 файлов) | Примитивы (Button, Card, Modal, Field, Pick, Status, Pill, Notice, Flow…) на Radix UI/shadcn |
| Онбординг | `onboarding.tsx` | Сценарий данных (demo/empty), Setup Guide, карта ролей (JourneyOverview) |
| Team Space | `home.tsx`, `tasks.tsx`, `messenger.tsx`, `notifications.tsx`, `environment.tsx`, `settings.tsx`, `configuration.tsx` | Главная, доски задач, сообщения, уведомления, окружение и биндинги, настройки продукта/команды/людей |
| Автоматизация | `runs.tsx`, `flow-editor.tsx`, `flow-create.tsx`, `flow-launch.tsx`, `sandbox-preview.tsx` | Реестр запусков и Automation, редактор Flow (узлы, SDD-правила), создание и запуск |
| Доверенная автономность | `capabilities.tsx`, `benchmark.tsx` | Capabilities и релизы (freeze → UAT → риск → ИБ → production), тестовые корзины, судьи, benchmark |
| Знания | `knowledge.tsx`, `knowledge-query-console.tsx`, `run-knowledge.tsx` | Онтология → review → publish, граф знаний, консоль запросов |
| Context Supply Chain | `context-supply-nav.tsx`, `context-overview.tsx`, `context-graph.tsx`, `context-ontology.tsx`, `context-policy.tsx`, `context-segmentation.tsx`, `context-publication.tsx`, `context-delivery.tsx` | Экраны цепочки поставки контекста: обзор, граф, онтология, политики, сегментация, публикация, трассировка доставки |
| Регуляторный контур | `regulation.tsx`, `evidence-registry.tsx`, `regulatory-evidence-readiness.tsx` | Policy Packages (4-eyes), Evidence Registry, индикаторы готовности |
| Прочее | `catalog.tsx`, `assistant-bubble.tsx`, `home` (assistant-поверхность) | Каталог шаблонов Flow, плавающий ассистент |

---

## Ключевые потоки данных

### Поток 1: Загрузка рабочего пространства

1. Браузер → SPA: открытие страницы, чтение hash-роута.
2. SPA → Backend API: `GET /api/state` (`cache: no-store`).
3. Backend: `store.session(cookie)` — чтение или создание сессии (`Set-Cookie: kontur_session`, HttpOnly, SameSite=Strict).
4. `store.readState(scenario)`: чтение JSON из `kontur_state`; при отсутствии — seed (`createSeed`/`createEmptyState`) или `migrateState`.
5. `refreshHealth(state)`: пересчёт статусов production-релизов по `policyHealth` (active / migration_required / suspended) с уведомлениями.
6. `projectStateForActor`: проекция состояния под роль и команды актора.
7. Ответ `{state, actor, identity, scenario}` → SPA: `resolveScope` (Product/Team по умолчанию) → рендер поверхности.

### Поток 2: Выполнение действия (POST /api/state)

1. SPA `act(action, payload)`: `POST /api/state` с телом `{revision, scenario, action, payload:{teamId, productId, ...}}`.
2. Backend: проверка `Origin` (CSRF), `Content-Type: application/json`, лимит тела.
3. Транзакция `BEGIN IMMEDIATE`: сессия → проверки сценария (409 при смене сценария «в другой вкладке») → `readState`.
4. Сверка `body.revision === state.revision` — иначе 409 «Данные обновились».
5. `applyAction`: копия state, валидация (`role`, `permission`, `teamAccess`, scope, границы полей), мутации домена, уведомления/сообщения.
6. `writeState`: `UPDATE kontur_state ... WHERE id=? AND revision=?` — оптимистичная блокировка; `changes !== 1` → 409.
7. Проекция ответа (`projectStateForActor`, `projectActionResult`), установка cookie при создании сессии.
8. SPA при 409 выполняет `reload()`; успех/ошибка — тосты sonner. Служебные действия (`mark_notification`, `message`, `select_actor`, `select_scenario`) без тоста успеха.

### Поток 3: Supervised-запуск задачи

1. Product Engineer: `start_run` (задача + Capability, mode `supervised`) — доступен и через model-context инструмент `devplane_start_task`.
2. `engine`: `validateConfig` → заморозка Execution Snapshot (`makeSnapshot`: конфигурация, knowledge-версии, биндинги, тестовые корзины, Policy Packages) → `makeRun` → `makePlan` (Regulatory Plan из применимых требований пакетов).
3. Мок-исполнение Flow по узлам: артефакты (`generateArtifacts` — демо diff/coverage/security/tests), Human Gates (`addGate`: Human Input / Human Approval) переводят запуск в `input_required` / `approval_required`.
4. Человек: `gate_decision` (approve / rework), `takeover` → `workspace_save`, `workspace_checks`, `return_control`; `cancel_run` — отмена; `extend_run_scope` — расширение scope с новым Regulatory Plan.
5. `finishRun`: Regulatory Evidence Report (результаты по каждому требованию), метрики (latency, cost, tokens, rework, takeover…), статус `accepted`; Rework увеличивает `attempt` и повторяет шаги (`flowReworkNodes` — точный возврат к узлу гейта).

### Поток 4: Выпуск автономного Flow

1. `freeze_release`: Draft → Release Snapshot (`frozen`); требуется история запусков текущей конфигурации (≥ 100 завершённых прогонов) либо «policy migration»; опциональные benchmark-refs.
2. `run_uat`: UAT-прогоны в UAT-окружении.
3. `risk_decision`: Product Owner с permission `risk.accept` принимает риск (с оценкой `releaseRiskAssessment`) → релиз `admitted`.
4. `security_decision`: Regulator направления Information Security (в демо — профиль «Безник») выдаёт ИБ-допуск.
5. `promote`: проверка всех трёх согласований для того же Snapshot и `policyHealth !== 'suspended'` → `stage: production`, прежний production-релиз `superseded`, `emulateProductionRelease` — автоматические демо-прогоны продуктовых задач.

### Поток 5: Жизненный цикл знаний и Context Supply Chain

1. `knowledge_propose` (permission `knowledge.contribute`) → `knowledge_review` (`knowledge.review`) → `knowledge_publish`; версии знаний инкрементируются (`knowledgeVersion` продукта/команды).
2. Онтология продукта: `ConceptCategory` → `ProductConcept` (источники-ссылки: ГК РФ, Положение ЦБ 762-П и т.д.).
3. `save_context_bundle` / симуляции: `compileContextDeliveryTrace` — Planner выбирает темы Product Knowledge по задаче; Resolver подбирает Policy по `repo → system → segment`; проверка evidence-артефактов (PASS / FAIL / INCONCLUSIVE → маршрут Result / Rework / Human Approval Gate).
4. `compileContextBundle`: детерминированный hash (FNV-1a), `sourceVersions`, markdown-`agentContext`, статус `ready / incomplete / blocked`.
5. Консоль Knowledge Graph: пресеты запросов `knowledge-graph-queries.ts` исполняются в памяти над `State`.

### Поток 6: Политики и «четыре глаза»

1. Regulator-автор: `save_policy` — новый пакет/версия со статусом Draft (skills, subagents, стадии requirements/implementation/checks, evidence rules).
2. Regulator-проверяющий (другой профиль): `policy_status` — перевод в Current/Deprecating/Retired; **API запрещает самоутверждение**, независимо от UI.
3. `policyHealth(snapshot)` при каждом чтении/действии: отзыв пакета или истёкший sunset → production-релиз `suspended` (новые автономные запуски запрещены, уведомление); Deprecating → `migration_required`.

### Поток 7: Evidence Registry

1. Завершённый запуск содержит `run.evidence` (результаты по требованиям пакетов: observed, artifacts, verificationSkill, subagents).
2. Regulator: `GET /api/evidence?limit=500` → `evidenceRegistryRecords(state)` + фильтр по направлению профиля и параметрам запроса.
3. Ответ: `summary` (отчёты, проверки, PASS/FAIL, задачи, пакеты, последняя запись) + записи; экран `evidence-registry.tsx` показывает журнал и карточку записи.

### Поток 8: Ассистент и AI-агент

1. `ask_assistant`: проверка доступа к Team Space (кроме Regulator), лимит 10 000 символов → `assistantReply` по проекции состояния (rule-based, провайдер-специфичная диагностика для HG SDLC).
2. AI-агент в браузере: SPA регистрирует `devplane_read_workspace` (read-only), `devplane_open_surface`, `devplane_start_task` через `document.modelContext`; мутации идут через тот же `act` → `/api/state` с серверными проверками.

---

## Известные ограничения и технический долг

- **Единый JSON-документ состояния**: всё приложение хранится одной строкой в `kontur_state`; каждое действие копирует и перезаписывает документ целиком, запись сериализуется транзакцией `BEGIN IMMEDIATE`. Нет нормализации и индексов — масштаб по задачам/запускам ограничен; синхронный `DatabaseSync` блокирует event loop на время транзакции.
- **Нет настоящей аутентификации**: identity = cookie-сессия; смена демонстрационной роли (`select_actor`) доступна любому клиенту без пароля. Для продуктива нужны SSO/аутентификация и разделение demo-персон.
- **Внешние системы симулируются**: Repository / Task Tracker / CI — записи в состоянии (mock-bindings); `generateArtifacts` и `emulateProductionRelease` создают фиктивные diff/coverage/security; ассистент — rule-based, без внешнего LLM; `MODEL_OPTIONS` (GLM/GPT/Claude) и цены — демонстрационные.
- **Толстый ответ API**: на каждое действие сервер возвращает полное (спроецированное) состояние; лимит тела запроса 800 КБ, при росте состояния возможны деградации сети/памяти (статика читается в память целиком, без потоковой отдачи).
- **Сайд-эффекты на чтении**: `GET /api/state` может записывать состояние (`refreshHealth`, `migrateState` инкрементируют `revision`) — усложняет кэширование и репликацию.
- **Требование Node ≥ 24**: сервер импортирует TypeScript (`lib/*.ts`) напрямую из `.mjs` и использует `node:sqlite` — нет компиляции серверного кода и совместимости со старыми рантаймами.
- **Тестовое покрытие смещено на сервер**: `node:test` покрывают домен/API/runtime/setup/journey; UI покрыт минимально (`tests/render.cjs`, запуск с npm-зависимостями).
- **Dev-наблюдение опросом**: `server/dev.mjs` сканирует исходники по таймеру (350 мс) вместо файловых событий — задержка рестарта и лишние чтения диска.