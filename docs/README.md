# Документация Rezka Noctalia

Документация плагина Noctalia для [Rezka](https://github.com/ModernByte/rezka).

- Ядро и канон IPC — в основном репозитории.
- Здесь — только то, что относится к плагину.

## Карта

| Директория | Отвечает на вопрос | Содержимое |
|------------|--------------------|------------|
| [`product/`](product/) | Что и для кого? | [vision](product/vision.md), [ux](product/ux.md), [features](product/features.md) |
| [`architecture/`](architecture/) | Как устроено? | [overview](architecture/overview.md), [ipc-client](architecture/ipc-client.md) |
| [`specs/`](specs/) | Точный контракт? | [SPEC 001](specs/001-plugin.md) |
| [`reference/`](reference/) | Внешний контракт? | [IPC-протокол (канон)](reference/ipc-protocol.md) |
| [`plans/`](plans/) | Что и когда? | [roadmap](plans/roadmap.md), [backlog](plans/backlog.md) |
| [`adr/`](adr/) | Почему так решили? | Architecture Decision Records |

## Соглашения

- Язык документов — русский, идентификаторы кода — английский.
- Требования — `PLG-###` в [features](product/features.md).
- Приоритеты — `P0..P3` в [backlog](plans/backlog.md).
- ADR/спеки нумеруются, номера не переиспользуются.

## Порядок чтения

1. [vision](product/vision.md)
2. [ux](product/ux.md)
3. [architecture/overview](architecture/overview.md)
4. [specs/001](specs/001-plugin.md)
5. [plans/roadmap](plans/roadmap.md)
