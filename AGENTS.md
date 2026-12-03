# AGENTS.md — канон репозитория rezka-noctalia

Обязательная инструкция для ИИ-агентов и контрибьюторов. Читай до изменений.

---

## 1. Что это

**rezka-noctalia** — плагин Noctalia (Luau) для загрузчика
[Rezka](https://github.com/ModernByte/rezka). Это **тонкий фронтенд**: UI и
вызовы демона, без бизнес-логики.

Основной проект (Rust daemon + CLI + TUI) — **отдельный репозиторий**:
`https://github.com/ModernByte/rezka`.

## 2. Золотые правила

1. **Никакой бизнес-логики в плагине.** Состояние очереди — у демона.
2. **Контракт IPC — канон из основного репозитория.** Не переизобретать; при
   необходимости изменения — issue/PR в `ModernByte/rezka`, затем обновить
   [`docs/reference/ipc-protocol.md`](docs/reference/ipc-protocol.md).
3. **Решение — в ADR** ([`docs/adr/`](docs/adr/)).
4. **Спека прежде кода**, документация и `CHANGELOG.md` — часть задачи.
5. **Требования** имеют ID `PLG-###` в
   [`docs/product/features.md`](docs/product/features.md).
6. **Приоритеты** — `P0..P3` в [`docs/plans/backlog.md`](docs/plans/backlog.md).
7. **Не удаляй чужое молча.**

## 3. Стек и конвенции

- **Luau** (рантайм Noctalia v5+).
- Файлы entry points: `service.luau`, `panel.luau`, `widget.luau`,
  `launcher.luau`; манифест — `plugin.toml`.
- Переводы — `translations/{ru,en}.json`.
- Взаимодействие с демоном: прямое подключение к Unix-socket или (проще на
  старте) `rezka --json <cmd>` через `noctalia.runAsync`.
- Имя плагина: `modernbyte/rezka`.

Структура:

```
rezka-noctalia/
├── AGENTS.md
├── README.md
├── CHANGELOG.md
├── plugin.toml
├── service.luau
├── panel.luau
├── widget.luau
├── launcher.luau
├── translations/
└── docs/
```

## 4. Документация

| Директория | Вопрос | Нумерация |
|------------|--------|-----------|
| `product/` | Что и для кого | нет |
| `architecture/` | Как устроено | нет |
| `specs/` | Точный контракт | `NNN-kebab.md` |
| `plans/` | Что и когда | нет |
| `adr/` | Почему так решили | `NNNN-kebab.md` |
| `reference/` | Внешний/канонический контракт | нет |

Правило изменений: спека/ADR → код → `CHANGELOG.md`.

## 5. Зависимость от ядра

- Плагин написан на **Luau** и **не может** линковать Rust-крейт из crates.io.
- Плагин зависит от **установленного бинарника и запущенного демона `rezka`**
  (runtime-зависимость) и общается по IPC или через `rezka --json`.
- Библиотечные Rust-крейты ядра (`rezka-core`, `rezka-ipc`, …) — для
  Rust-потребителей, **не** для плагина.
- Совместимость версий — через `hello`/`protocol_version`, а не Cargo SemVer.
- Если нужной команды нет в IPC — это задача в основном репозитории, не обход
  через парсинг вывода.
- Обоснование — [ADR-0002](docs/adr/0002-depend-on-daemon-binary.md).

## 6. Быстрые ссылки

- Канон IPC: [`docs/reference/ipc-protocol.md`](docs/reference/ipc-protocol.md)
- Спека плагина: [`docs/specs/001-plugin.md`](docs/specs/001-plugin.md)
- План: [`docs/plans/roadmap.md`](docs/plans/roadmap.md)
- Основной проект: `https://github.com/ModernByte/rezka`
