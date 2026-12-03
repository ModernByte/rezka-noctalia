# Архитектура плагина

## Обзор

Плагин — тонкий Luau-фронтенд поверх демона `rezka`. Он не хранит очередь и не
выполняет сетевые операции; всё это делает демон.

```
service.luau ──┐
panel.luau   ──┼── IPC client ──▶ rezka daemon (Unix socket)
widget.luau  ──┤
launcher.luau─┘
```

## Структура

```
rezka-noctalia/
├── plugin.toml
├── service.luau          # следит за daemon, поднимает при необходимости
├── panel.luau            # основной UI очереди + форма добавления
├── widget.luau           # bar indicator
├── launcher.luau         # быстрый add через launcher
└── translations/
    ├── ru.json
    └── en.json
```

## plugin.toml (эскиз)

```toml
id           = "modernbyte/rezka"
name         = "Rezka"
version      = "0.1.0"
plugin_api   = 43          # актуальный на момент реализации
author       = "ModernByte"
license      = "MIT"
icon         = "download"
description  = "Надёжный загрузчик HDrezka и зеркал"
tags         = ["download", "media", "rezka"]
dependencies = ["rezka"]   # системный бинарь

[[service]]
id    = "daemon-watch"
entry = "service.luau"

[[panel]]
id    = "queue"
entry = "panel.luau"

[[widget]]
id    = "status"
entry = "widget.luau"

[[launcher_provider]]
id    = "add"
entry = "launcher.luau"
```

## Роли entry points

### service.luau

- При старте проверяет, жив ли демон.
- Если нет — запускает `rezka daemon` (через `noctalia.runAsync` или systemd).
- Периодически делает `ping`.
- Публикует общее состояние в `noctalia.state` (для widget).

### panel.luau

- Список job'ов, фильтры, детали.
- Форма добавления (паритет с popup оригинала).
- Управление (pause/resume/cancel/retry).

### widget.luau

- Иконка + короткая сводка (`↓ 12.4 MB/s · 3`).
- Цвет/badge при ошибках.
- Клик открывает panel.

### launcher.luau

- Префикс `/rezka` или `/r`.
- Быстрое добавление из буфера обмена.

## Настройки плагина (`[[setting]]`)

- Путь к бинарю `rezka` (если не в PATH).
- Preferred quality.
- Preferred voices (упорядоченный список).
- Показывать ли субтитры по умолчанию.
- Уровень уведомлений.

## См. также

- [IPC-клиент](ipc-client.md) — как плагин общается с демоном.
- [Спецификация плагина](../specs/001-plugin.md).
