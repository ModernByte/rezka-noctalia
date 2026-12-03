# Rezka Noctalia

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Core: ModernByte/rezka](https://img.shields.io/badge/core-ModernByte%2Frezka-blue.svg)](https://github.com/ModernByte/rezka)
[![Status: planned](https://img.shields.io/badge/status-planned-informational.svg)](docs/plans/roadmap.md)
[![Noctalia v5+](https://img.shields.io/badge/noctalia-v5%2B-purple.svg)](https://noctalia.dev)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](AGENTS.md)

**Плагин Noctalia для [Rezka](https://github.com/ModernByte/rezka)** — тонкий
UI-фронтенд к демону загрузчика: panel, widget, launcher, уведомления.

> Отделён от основного проекта в отдельный репозиторий. Ядро (daemon + CLI + TUI)
> живёт в [ModernByte/rezka](https://github.com/ModernByte/rezka).

---

## Что это

Плагин **не содержит бизнес-логики**. Он:

- показывает очередь и форму добавления (паритет с popup HDrezka Grabber);
- отображает bar-widget со скоростью и счётчиком;
- следит за демоном и поднимает его при необходимости;
- общается с `rezka` по Unix-socket IPC (канон протокола — в основном репозитории).

Источник истины для состояния очереди — **демон**, а не плагин.

---

## Документация

Вся документация — в [`docs/`](docs/README.md). Для агентов и контрибьюторов
обязателен [AGENTS.md](AGENTS.md).

| Раздел | Содержимое |
|--------|------------|
| [docs/product](docs/product/) | [vision](docs/product/vision.md), [ux](docs/product/ux.md), [features](docs/product/features.md) |
| [docs/architecture](docs/architecture/) | [overview](docs/architecture/overview.md), [ipc-client](docs/architecture/ipc-client.md) |
| [docs/specs](docs/specs/) | [SPEC 001 — плагин](docs/specs/001-plugin.md) |
| [docs/reference](docs/reference/) | [IPC-протокол (канон)](docs/reference/ipc-protocol.md) |
| [docs/plans](docs/plans/) | [roadmap](docs/plans/roadmap.md), [backlog](docs/plans/backlog.md) |
| [docs/adr](docs/adr/) | Принятые решения |

---

## Статус

Отложено (`Future`): основной клиент основного проекта — TUI.
Плагин реализуется после стабилизации IPC и TUI.

---

## Зависимости

- **`rezka` (бинарник/демон ядра)** — в `PATH` или указан в настройках плагина.
  Это **runtime-зависимость**: плагин запускает/следит за демоном и общается по
  IPC. Luau **не** линкует Rust-крейт из crates.io.
- **Noctalia Shell v5+** (Luau).
- Совместимость версий — через `protocol_version` (см.
  [reference/ipc-protocol.md](docs/reference/ipc-protocol.md)).

---

## Лицензия

MIT (планируется)
