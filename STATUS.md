# STATUS

> Живой статус плагина. Обновляется в каждом PR.
> Детали — в [roadmap](docs/plans/roadmap.md) и [backlog](docs/plans/backlog.md).

- **Статус:** `Future` — реализация после стабилизации IPC и TUI ядра
- **Версия:** пока нет (код ещё не начат); стартует с `0.1.0` на первом PR с кодом
- **Зависимость:** бинарник/демон `rezka` (не Cargo-крейт)
- **Обновлено:** 2026-12-03

---

## Сделано

- [x] Репозиторий выделен, документация и требования `PLG-###`.
- [x] ADR: тонкий плагин; зависимость от бинарника, а не от Cargo.
- [x] Бейджи в README, LICENSE (MIT), этот `STATUS.md`.

## Следующее

- [ ] Дождаться стабилизации IPC (`hello`/`pin`/`list`/`add`) в ядре.
- [ ] `plugin.toml` + entry points-заглушки (`service/panel/widget/launcher`).
- [ ] IPC-клиент (сокет или `rezka --json`).
- [ ] panel: очередь и форма добавления.

## Follow-ups

- [ ] CI для Luau (lint/format) — когда появится код.
- [ ] `plugin_api` — уточнить актуальное значение из docs Noctalia.