# IPC-протокол (канон)

> **Это указатель, а не копия.** Каноническая спецификация живёт в основном
> репозитории и там же версионируется, чтобы избежать расхождений между
> репозиториями.

**Канон:**
https://github.com/ModernByte/rezka/blob/main/docs/specs/003-ipc-protocol.md

## Кратко (только для ориентира)

- Транспорт: Unix Domain Socket `$XDG_RUNTIME_DIR/rezka.sock` (права `0600`);
  опционально HTTP на `127.0.0.1` (только при явном включении).
- Формат: JSON Lines — `request` / `response` / `event`.
- Рукопожатие: `hello` + `protocol_version`.
- Команды: `ping`, `list`, `get`, `search`, `resolve`, `add`, `pause`, `resume`,
  `cancel`, `retry`, `set_priority`, `config.get`/`config.set`, `subscribe`,
  `doctor`.

Если нужной команды нет — задача в основном репозитории (не в плагине).
