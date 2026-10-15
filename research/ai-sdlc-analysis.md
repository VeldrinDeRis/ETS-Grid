# AI SDLC: обзор подходов и разбор процесса ETS GRID

15.10.2026. Только анализ: ни процесс, ни конфиги пока не меняются — решения по рекомендациям принимает Дмитрий (записывать как D-0NN).

## 1. Какие AI-SDLC подходы есть сейчас

| Подход | Суть | Гейты человека | Зрелость |
|---|---|---|---|
| **Anthropic, Claude Code best practices** ([docs](https://code.claude.com/docs/en/best-practices)) | Explore → Plan → Implement → Commit; агенту дают способ проверить себя (тесты, скриншот); короткий CLAUDE.md; то, что обязано выполняться всегда, — в hooks; Writer/Reviewer сабагентами; worktrees | план, ревью | вендорский стандарт |
| **GitHub Spec Kit** ([repo](https://github.com/github/spec-kit)) | constitution → specify → plan → tasks → implement; ID требований и задач; clarify / analyze для сверки артефактов | ревью каждого артефакта | растущая; Thoughtworks Radar — Assess |
| **AWS Kiro** ([docs](https://kiro.dev/docs/specs/)) | requirements.md (EARS: «WHEN … THE SYSTEM SHALL …») → design.md → tasks.md; steering-файлы как постоянный контекст; hooks на события; property-based тесты | между фазами (кроме Quick Spec) | продукт GA |
| **AWS AI-DLC** ([блог](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle/)) | Inception → Construction → Operations; ИИ предлагает, команда утверждает на mob-сессиях; артефакты в `aidlc-docs/` | каждый шаг | ранняя (Operations не выпущена) |
| **BMAD Method** | ролевые агенты: Analyst → PM (PRD) → Architect → SM (stories) → Dev → QA | документы планирования | популярна, без независимых оценок |
| **Tessl** | spec-as-source: правится только спецификация, код генерируется | спецификация | экспериментальная, сместилась в реестр skills |
| **OpenAI: AGENTS.md + harness engineering** ([AAIF](https://openai.com/index/agentic-ai-foundation/), [пост](https://openai.com/index/harness-engineering/)) | открытый формат инструкций (Linux Foundation); инженер проектирует среду и обратные связи, код пишет агент | среда, ревью PR | формат принят широко; harness — кейс одного вендора |
| **Thoughtworks Radar Vol. 34** | «harness controls»: feedforward (skills, SDD) + feedback-сенсоры (типы, линтеры, тесты, mutation testing); предупреждение о cognitive debt | — | ориентир |
| **DORA 2025 AI Capabilities Model** ([отчёт](https://cloud.google.com/devops/state-of-devops)) | ИИ — усилитель системы; 7 способностей: политика по ИИ, данные, VCS, малые партии, фокус на пользователе, платформа | — | исследование, ~5 000 респондентов |

Таксономия SDD по Бёклер ([martinfowler.com](https://www.martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)): spec-first → spec-anchored → spec-as-source.

**Что известно о рисках.** Спецификации раздуваются и устают ревьюить (Fowler). Узкое место смещается в ревью (Faros: время ревью +91%, вторичн.). Контекст-файлы, особенно сгенерированные, могут снижать качество и поднимать стоимость >20% ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)). METR 2025: опытные разработчики с ИИ на 19% медленнее, хотя считали себя быстрее. Prompt injection через rules-файлы и slopsquatting зависимостей — подтверждённые угрозы.

## 2. Как устроен процесс здесь

ТЗ (`brief/`) → решение `D-0NN` → гипотеза `H-0NN` → `SPEC-0NN` с `AC-NN` → коммит `approved` → отдельная команда на код (D-032) → `wip/…` → тесты `SPEC-0NN/AC-NN` → приёмка Дмитрием → слияние при зелёном `test:all` → zip.

Цифры на 15.10: 154 коммита за ~32 часа; 76 решений (`DECISIONS.md` — 138 КБ); 18 вопросов, 7 открыто; 13 гипотез; 10 спецификаций, 101 строка ревизий; 83 тестовых файла, ~497 кейсов; 225 AC в спецификациях, 205 с тегом в тестах.

По таксономии это **spec-anchored SDD**, ближе всего к Spec Kit (spec + AC как constitution/requirements) с гейтами в стиле AI-DLC (человек подтверждает каждый переход).

## 3. Сопоставление

| Практика | Внешний стандарт | ETS GRID | Оценка |
|---|---|---|---|
| Спецификация с критериями приёмки | Spec Kit, Kiro | `specs/` + AC-NN | ✅ сильнее среднего |
| Трассируемость требование → тест → коммит | Spec Kit (ID), Kiro | теги `SPEC/AC` в тестах, индекс в `tests/README.md` | ✅; ~20 AC без автотеста |
| Журнал решений и гипотез | AI-DLC артефакты | `DECISIONS.md`, `HYPOTHESES.md` | ✅ по содержанию; ⚠ размер |
| Человеческие гейты | AI-DLC, Kiro | approved → команда на код → приёмка | ✅ |
| Изоляция параллельной работы | Claude Code worktrees | worktrees, `wip/*` | ✅; висят старые ветки |
| **Детерминированные гейты** (hooks, CI, pre-commit) | Claude Code, Radar Vol. 34 | нет: только соглашение | ❌ главный пробел |
| Линтеры / типы как сенсоры | Radar Vol. 34 | `astro check` внутри build; ESLint нет | ⚠ |
| Независимый ревьюер (Writer/Reviewer) | Claude Code | тесты и код пишет один агент | ❌ |
| Короткий rules-файл | Claude Code, arXiv 2602.11988 | CLAUDE.md компактный, но обязывает к 138-КБ журналу | ⚠ |
| Производительность в тестах | — | Lighthouse вручную; Q-18 (LCP 2,73 с > 2,5) | ⚠ |
| Проверка гипотез | DORA «фокус на пользователе» | 0 из 13 проверены | ⚠ ожидаемо для прототипа |
| Безопасность (секреты, injection, зависимости) | Backslash, NVIDIA | репо публичный, secret-scan ручной, `MOTION_TOKEN` | ⚠ |
| Метрики процесса (токены, цикл, rework) | DORA, Faros | не ведутся | ⚠ |
| Малые партии | DORA | ревизии по 10–40 мин | ✅ |

Отдельно: в `ets-grid-site/` нет `DECISIONS.md` и `QUESTIONS.md`, которые требует инструкция 02 (`brief/v1.0/02_*.md`) и на которые ссылается CLAUDE.md. Признак ненадёжной правки больших markdown — коммиты `a30b1e4`, `2b42a9f` (восстановление потерянных строк ревизий).

## 4. Рекомендации (по отдаче)

1. **Перевести пороги D-024 из соглашения в автоматику.** Git pre-commit: `test:unit` + `test:data`; GitHub Actions на PR/merge: `test:all` (visual — на Linux-эталонах). Плюс Stop-hook Claude Code, который не даёт закончить ход с красными unit-тестами.
2. **Ревьюер в чистом контексте** перед слиянием модуля: `/code-review` или сабагент, сверяющий дифф с AC спецификации. Не гнаться за каждой находкой.
3. **Разрезать `DECISIONS.md`**: архив закрытых записей отдельным файлом, в рабочем — индекс и активные. Сократить то, что агент читает каждую сессию.
4. **Ревизии спецификаций** — вынести историю из поля «Статус» в таблицу «Ревизии», нумерацию сделать целой; правку больших спецификаций проверять тестом-линтером (структура, отсутствие потерянных строк).
5. **Закрыть требование заказчика**: `ets-grid-site/DECISIONS.md` и `QUESTIONS.md` (выжимка из корневых).
6. **Безопасность**: secret-scanning (gitleaks в pre-commit / GitHub push protection), проверка нужности публичного `brief/`, правило «новая зависимость — только с подтверждением».
7. **Lighthouse в тесты** (Lighthouse CI с порогом LCP), чтобы Q-18 ловился автоматически.
8. **Метрики** — минимально: время цикла ревизии, доля переделок (ревизий на спецификацию), токены по `/cost` раз в неделю.
9. Уборка: удалить слитые ветки `claude/*`, решить судьбу `wip/home-rev6.1`; включить `motion-plus` в `enabledMcpjsonServers`, раз CLAUDE.md на него опирается.

Spec Kit / Kiro / BMAD целиком **не внедрять**: свой процесс уже покрывает их ядро, а переход дал бы дублирование артефактов — главный известный риск SDD.
