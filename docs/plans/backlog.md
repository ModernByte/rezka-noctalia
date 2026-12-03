# Backlog — плагин

Приоритеты требований плагина. Источник — [`../product/features.md`](../product/features.md),
фазы — [`roadmap.md`](roadmap.md).

## Шкала

| Метка | Значение |
|-------|----------|
| `P0` | Без этого плагина нет |
| `P1` | Ядро плагина |
| `P2` | Полировка |

Статусы: `Todo` → `Doing` → `Review` → `Done`; `Blocked` — с причиной.

> Весь репозиторий в статусе `Future` основного проекта: старт после
> стабилизации IPC и TUI ядра.

## P0 — Каркас и связь

| ID | Требование | Спека | Статус |
|----|------------|-------|--------|
| PLG-001 | Прямое подключение к демону по Unix-socket | [001](../specs/001-plugin.md) | Todo |
| PLG-002 | Fallback через `rezka --json` | [001](../specs/001-plugin.md) | Todo |
| PLG-003 | Сервис: watch + autostart демона | [001](../specs/001-plugin.md) | Todo |
| PLG-010 | Panel: очередь, статусы, прогресс | [001](../specs/001-plugin.md) | Todo |
| PLG-011 | Panel: форма добавления (паритет popup) | [001](../specs/001-plugin.md) | Todo |
| PLG-012 | Диапазон серий «с/до» | [001](../specs/001-plugin.md) | Todo |
| PLG-013 | Выбор озвучки | [001](../specs/001-plugin.md) | Todo |
| PLG-014 | Выбор качества + размер | [001](../specs/001-plugin.md) | Todo |

## P1 — Ядро плагина

| ID | Требование | Спека | Статус |
|----|------------|-------|--------|
| PLG-004 | Проверка `ping` и восстановление связи | [001](../specs/001-plugin.md) | Todo |
| PLG-015 | Предупреждение о реальном качестве `(i)` | [001](../specs/001-plugin.md) | Todo |
| PLG-016 | Управление (pause/resume/cancel/retry) | [001](../specs/001-plugin.md) | Todo |
| PLG-020 | Widget: скорость + счётчик | [001](../specs/001-plugin.md) | Todo |
| PLG-021 | Widget: badge ошибок, клик → panel | [001](../specs/001-plugin.md) | Todo |
| PLG-030 | Настройки: все группы из оригинала | [001](../specs/001-plugin.md) | Todo |
| PLG-031 | Путь к бинарю, preferred quality/voices | [001](../specs/001-plugin.md) | Todo |
| PLG-040 | Уведомления по значимым событиям | [001](../specs/001-plugin.md) | Todo |

## P2 — Полировка

| ID | Требование | Спека | Статус |
|----|------------|-------|--------|
| PLG-017 | Детали job и логи | [001](../specs/001-plugin.md) | Todo |
| PLG-022 | Launcher: `/rezka`, add из буфера | [001](../specs/001-plugin.md) | Todo |
| PLG-032 | Локализация ru/en | [001](../specs/001-plugin.md) | Todo |
| PLG-041 | Действия из уведомлений | [001](../specs/001-plugin.md) | Todo |

---

## Как поддерживать

1. Новое требование — сначала `PLG-###` в
   [`../product/features.md`](../product/features.md).
2. Затем строка здесь с приоритетом и ссылкой на спеку.
3. Меняя статус — не удаляй строку.
