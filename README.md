# ai-review-ones-quickstart

![License](https://img.shields.io/github/license/pravets/ai-review-ones-quickstart)
[![Telegram](https://telegram-badge.vercel.app/api/telegram-badge?channelId=@pravets_IT)](https://t.me/+GKGRmAwghxllYzIy)

Quickstart-репозиторий с готовой конфигурацией [ai-review](https://github.com/Nikita-Filonov/ai-review) для проектов на платформе 1С:Предприятие.

Предназначен для быстрого старта: скопируйте файлы в свой проект, настройте CI/CD-переменные и запустите ревью прямо из Merge Request в GitLab.

> **Статус:** конфигурация в разработке и нестабильна. Используйте как отправную точку в своих проектах.

---

## Что такое ai-review

[ai-review](https://github.com/Nikita-Filonov/ai-review) — инструмент автоматического code-review с помощью LLM (Large Language Models). Запускается в GitLab CI, анализирует изменения в Merge Request и оставляет комментарии прямо в интерфейсе GitLab.

Поддерживает:
- **Inline-комментарии** — замечания к конкретным строкам кода
- **Summary-комментарии** — итоговый обзор всего MR
- **Context-режим** — дополнительный сбор контекста перед ревью
- **Agent-режим** — выполнение команд для самостоятельного сбора контекста (опционально)

Подробная документация оригинального проекта: [github.com/Nikita-Filonov/ai-review](https://github.com/Nikita-Filonov/ai-review/tree/main/docs)

---

## Структура репозитория

```
.gitlab-ci.yml              # Пайплайн GitLab CI
.ai-review-ones.yaml        # Конфигурация ревью кода 1С
.ai-review-docs.yaml        # Конфигурация ревью документации
ai-review/
  pricing.yaml              # Цены на токены для расчёта стоимости
  prompts/
    common/system/
      inline.md             # Системный промпт для inline-ревью (общий)
      context.md            # Системный промпт для context-режима (общий)
      summary.md            # Системный промпт для summary-ревью (общий)
    docs/system/
      inline.md             # Системный промпт для ревью документации
    ones/tasks/
      title-review.md       # Промпт: проверка заголовка MR
      description-review.md # Промпт: проверка описания MR
```

---

## Быстрый старт

### 1. Предварительные требования

- GitLab с настроенным раннером, помеченным тегом `ai-review`
- Доступ к LLM API (OpenAI, Anthropic, OpenRouter, cloud.ru или совместимый провайдер)
- GitLab-токен с правами на чтение/запись комментариев в MR (в пайплайне MR формируется автоматически)

### 2. Скопируйте файлы в ваш проект

Скопируйте всё содержимое этого репозитория в корень вашего проекта (или слейте `.gitlab-ci.yml` с существующим).

### 3. Настройте CI/CD-переменные в GitLab

Перейдите в **Settings → CI/CD → Variables** вашего проекта и добавьте:

| Переменная | Описание |
|---|---|
| `AI_REVIEW_GITLAB_TOKEN` | GitLab Personal Access Token (scope: `api`) |
| `AI_REVIEW_API_PROVIDER` | Провайдер LLM: `OPENAI`, `ANTHROPIC`, `OPENROUTER` и др. |
| `AI_REVIEW_API_URL` | Базовый URL API провайдера |
| `AI_REVIEW_API_TOKEN` | API-ключ провайдера |
| `AI_REVIEW_MODEL` | Имя модели, например `anthropic/claude-sonnet-4.5` |

> Подробнее о поддерживаемых провайдерах и переменных окружения: [документация ai-review](https://github.com/Nikita-Filonov/ai-review/tree/main/docs/ci)

### 4. Запустите ревью

Откройте Merge Request в GitLab → раздел **CI/CD → Pipelines** → запустите нужный job вручную (все задачи настроены как `when: manual`).

---

## Конфигурационные файлы

### `.gitlab-ci.yml`

Пайплайн содержит два набора задач: для кода 1С и для документации. Все задачи запускаются **вручную** только при наличии открытого Merge Request и наличии изменений в соответствующих файлах.

**Задачи для кода 1С** (триггер: изменения в `src/**/*.bsl`, `src/**/*.mdo`, `src/**/*.txt`):

| Job | Команда | Описание |
|---|---|---|
| `ai-review-ones-run` | `ai-review run` | Полный прогон: context + inline + summary |
| `ai-review-ones-inline` | `ai-review run-inline` | Только inline-комментарии |
| `ai-review-ones-context` | `ai-review run-context` | Сбор контекста |
| `ai-review-ones-summary` | `ai-review run-summary` | Только summary-комментарий |
| `ai-review-ones-inline-reply` | `ai-review run-inline-reply` | Ответы на inline-комментарии |
| `ai-review-ones-summary-reply` | `ai-review run-summary-reply` | Ответ на summary-комментарий |
| `ai-review-ones-clear-inline` | `ai-review clear-inline` | Удалить inline-комментарии |
| `ai-review-ones-clear-summary` | `ai-review clear-summary` | Удалить summary-комментарий |

**Задачи для документации** (триггер: изменения в `docs/**/*.md`, `docs/**/*.mts`) — аналогичный набор с префиксом `ai-review-docs-*`.

Артефакты (логи запросов к LLM и ответы VCS) сохраняются на 36 часов в папку `build/ai-review/`.

> Описание всех команд `ai-review`: [документация ai-review](https://github.com/Nikita-Filonov/ai-review/tree/main/docs/cli)

### `.ai-review-ones.yaml`

Основной конфиг для ревью кода 1С. Ключевые настройки:

- **`review.mode: FULL_FILE_DIFF`** — ревью полного диффа файла
- **`review.allow_changes`** — ревьюируются только файлы из `src/*`
- **`review.ignore_changes`** — исключены тесты YAXUnit, модули МФ и МодификацияФорм
- **`prompt.summary_prompt_files`** — подключены промпты для проверки заголовка и описания MR
- **`agent.enabled: false`** — agent-режим отключён (можно включить при необходимости)

Теги для управления комментариями в MR:
- `#ai-review-ones-inline` — inline-комментарии
- `#ai-review-ones-summary` — summary-комментарий

### `.ai-review-docs.yaml`

Конфиг для ревью файлов документации (`docs/**/*.md`, `docs/**/*.mts`). Аналогичен `ones`-конфигу, но:

- Нет `summary_prompt_files` — summary по документации не настроен
- `allow_changes` ограничен только папкой `docs/`
- Теги: `#ai-review-docs-inline`, `#ai-review-docs-summary`

### `ai-review/pricing.yaml`

Файл стоимости токенов для расчёта затрат на каждое ревью. В конфиге прописаны цены (USD за 1 токен) для нескольких провайдеров:

| Модель | Input | Output |
|---|---|---|
| `Qwen/Qwen3-Coder-480B-A35B-Instruct` (cloud.ru) | $0.64 / 1M | $1.27 / 1M |
| `z-ai/glm-5` (openrouter) | $0.30 / 1M | $2.55 / 1M |
| `anthropic/claude-sonnet-4.6` | $3.00 / 1M | $15.00 / 1M |
| `anthropic/claude-sonnet-4.5` | $3.00 / 1M | $15.00 / 1M |

Актуальные цены: [openai.com/api/pricing](https://openai.com/api/pricing), [anthropic.com/pricing](https://www.anthropic.com/pricing), [openrouter.ai](https://openrouter.ai)

> Расширенный файл цен есть в [оригинальном репозитории](https://github.com/Nikita-Filonov/ai-review/blob/main/ai_review/resources/pricing.yaml)

---

## Промпты

### Общие системные промпты (`ai-review/prompts/common/system/`)

Применяются во всех режимах ревью (и для кода 1С, и для документации):

- **`inline.md`** — системная инструкция для inline-комментариев
- **`context.md`** — системная инструкция для context-режима
- **`summary.md`** — системная инструкция для summary

Сейчас все три содержат одну директиву: `Always answer in Russian` — ИИ будет отвечать на русском языке.

### Специфичные промпты для кода 1С (`ai-review/prompts/ones/tasks/`)

Подключаются только в summary-режиме (см. `summary_prompt_files` в `.ai-review-ones.yaml`):

- **`title-review.md`** — проверяет заголовок MR: если ветка содержит `feature/`, а в названии нет номера задачи в формате `#TaskNumber`, бот упоминает автора и просит исправить
- **`description-review.md`** — проверяет описание MR: если оно пустое — просит написать; если изменены файлы форм (`*ОписанияМодификацийФормТМ/Templates/*/Template.txt`), а в описании нет скриншотов — просит добавить

### Специфичные промпты для документации (`ai-review/prompts/docs/system/`)

- **`inline.md`** — правила ревью документации: проверка орфографии, пунктуации, терминологии 1С, логической связности

> Как создавать и подключать собственные промпты: [документация ai-review](https://github.com/Nikita-Filonov/ai-review/tree/main/docs/prompts)

---

## Полезные ссылки

- [ai-review — оригинальный проект](https://github.com/Nikita-Filonov/ai-review)
- [Docker-образ nikitafilonov/ai-review](https://hub.docker.com/r/nikitafilonov/ai-review)
- [Telegram-канал автора](https://t.me/+GKGRmAwghxllYzIy)
- [Docker-образы 1С](https://github.com/pravets/onec-images)
- [Docker-образы OneScript](https://github.com/pravets/oscript-images)