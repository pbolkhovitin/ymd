# AGENT_CONTEXT

> Текущее состояние проекта. Обновляется на каждой вехе. Не хранить здесь лог сессии.

## Проект

- **Название:** ymd
- **Корень:** `/home/pbolk/github/ymd`
- **Стек:** Rust (демон `ymd`, GStreamer `playbin3` → PipeWire), Qt 6/QML (`ymd-qt`),
  KDE Plasma 6 (плазмоид), Noctalia (Luau), SwiftUI (`ymd-menubar`);
  тесты и пакеты — Docker.
- **Репозиторий:** `git@github.com:pbolkhovitin/ymd.git` (public, MIT)

## Текущая веха

- **Цель:** бар Noctalia — показывать артиста и различать play/pause.
- **Критерий приёмки:** в баре читаются артист и состояние воспроизведения;
  проверено на живом Noctalia; обновлены `docs/design/noctalia.md` и
  `notes/noctalia-ui-findings.md`; `bash scripts/docs-check.sh` → `ok`.
- **Статус:** planned
- **Ветка:** будет `fix/noctalia-bar` от `main`; WORK-сессия ещё не открыта.

## Ограничения

- Клиенты (плазмоид, `ymd-qt`, Noctalia) не обращаются к API Яндекса и не
  хранят токен — только демон.
- В QML и Luau нет `#rrggbb`: цвета — `Kirigami.Theme`/`PlasmaComponents3`
  и `noctalia.getColor(role)`.
- Ноль анимаций по умолчанию: без Behavior, marquee и интерполяций.
- Секреты — только `agent-vault` или `{env:...}`; не печатать, не писать
  в файлы, не коммитить.
- На хосте нет Rust/GStreamer dev: тесты — `bash packaging/run-tests.sh`
  (Docker, Ubuntu 26.04).
- Один PR — один клиент; версии меняет только `scripts/version.sh`.
- Корень панели Noctalia — `ui.column({ flexGrow = 1 })`, списки — в
  `ui.scroll({ flexGrow = 1 })`.

## Решения

| Дата | Решение | Причина |
| --- | --- | --- |
| 2026-12-12 | В проект добавлен контракт сессий | Базовая схема OpenCode (`instructions/project-sessions.md`) |
| 2026-12-12 | Принят вариант A: HUB + одна активная WORK | Один владелец, минимум параллельных веток и конфликтов |
| 2026-12-12 | PR #31 (перцептивная громкость) принят squash-merge | CI зелёный; ревью заменено admin-merge владельца |

## Следующий шаг

1. Открыть WORK `Бар Noctalia — подпись артиста и play/pause` по handoff
   из этого файла.
2. Закрыть SUB: выводы TUI и i18n уже перенесены в `docs/ROADMAP.md` → Backlog.
3. После бара — `Тексты — кнопка в плазмоиде и ymd-qt`.
4. Релиз 0.5.0 — после приёмки бара.

## Открытые вопросы

- Нужен ли отдельный аккаунт `ymd-bot` для PR-автоматизации (остаток
  `ARCHIVE · репозиторий`)?
- Когда планируется живая проверка macOS на Ventura?
