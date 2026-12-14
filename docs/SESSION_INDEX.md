# SESSION_INDEX — ymd

> Реестр сессий. Одна строка на сессию. Активные — сверху.
> Типы: HUB, WORK, SUB, OPS, ARCHIVE. Лимит: 1 HUB, ≤ 3 активных WORK.

| ID | Тип | Область | Цель | Статус | Открыта | Закрыта | Заметки |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `ses_d95a04c56ffedIlG80bd2FTA8u` | HUB | ymd | структура сессий и следующая веха | active | 2026-12-12 |  | текущая |
| `ses_d89dca5ffffefO5fBnaGYtPgWo` | WORK | очередь | обновление списка проигрываемых треков (панель Noctalia) | active | 2026-12-14 |  | ветка при необходимости — `fix/noctalia-queue` |
| `ses_e01840c92ffegq733LpXJ4Glaf` | SUB | TUI | оценка консольного клиента | done | 2026-11-21 | 2026-11-21 | вывод — в Backlog |
| `ses_e254d2ac0ffeUs72zJCdgsRISm` | SUB | i18n | оценка английской версии | done | 2026-11-14 | 2026-11-14 | вывод — в Backlog |
| `ses_e2580c3ccffew98vxXYS0zwGi5` | OPS | сессии | восстановление сессии дизайна | done | 2026-11-14 | 2026-11-14 | перенесла `ses_e295…` в каталог проекта |
| `ses_e29596358ffenR3FhlEJEYJWU2` | ARCHIVE | дизайн | аудит и исправления | archived | 2026-11-13 | 2026-11-14 |  |
| `ses_e244e6a82ffeKOvB3fwqsd6Moc` | ARCHIVE | репозиторий | PR-политика и автоматизация | archived | 2026-11-14 | 2026-11-22 | остаток — P2 в ROADMAP |
| `ses_0347ba7d0ffepp3O1Mb3ZQRVgZ` | ARCHIVE | ymd | клиенты и релизы 0.2–0.4 | archived | 2026-08-04 | 2026-11-26 | мега-сессия, не разрезать |
| ses_d89dca5ffffefO5fBnaGYtPgWo | WORK | eager-nebula | eager-nebula | active | 2026-12-14 | — | — |

## Правила

- Новая WORK — только после строки в `ROADMAP.md`.
- `SUB` и `OPS` не считаются активными рабочими сессиями.
- `ARCHIVE` — явный статус; продолжать архивную сессию нельзя.
- Перед закрытием — handoff в `AGENT_CONTEXT.md`.
