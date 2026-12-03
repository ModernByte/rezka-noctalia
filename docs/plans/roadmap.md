# Roadmap — плагин

Порядок работ после того, как плагин выйдет из `Future`. Требования —
[`../product/features.md`](../product/features.md), приоритеты —
[`backlog.md`](backlog.md).

> Плагин зависит от ядра. Начинаем только когда IPC и TUI стабильны.

---

## Phase P0 — Каркас и связь

- [ ] `plugin.toml`, entry points-заглушки
- [ ] IPC-клиент: сокет либо `rezka --json` мост — PLG-001/002
- [ ] service.luau: watch + autostart — PLG-003/004

**Exit criteria:** плагин поднимает и «видит» демон, `ping` устойчив.

---

## Phase P1 — Основной UI

- [ ] panel: очередь и статусы — PLG-010
- [ ] форма добавления с паритетом popup — PLG-011..015
- [ ] управление загрузками — PLG-016
- [ ] widget — PLG-020/021
- [ ] настройки — PLG-030/031
- [ ] уведомления по значимым событиям — PLG-040

**Exit criteria:** паритет popup/settings достигнут.

---

## Phase P2 — Полировка

- [ ] launcher provider — PLG-022
- [ ] детали job и логи — PLG-017
- [ ] локализация ru/en — PLG-032
- [ ] действия из уведомлений — PLG-041

---

## Критерий паритета

Любой сценарий HDrezka Grabber доступен из Noctalia с равным или лучшим UX.
