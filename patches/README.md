# Applied downstream patches: terminal

Only currently applied maintainer differences from the exact official baseline are included.
Содержит только текущие применённые нами отличия от указанного официального upstream.
Mainstream-only commits, rejected proposals and reverted experiments are excluded.
Коммиты самого mainstream, неприменённые предложения и отменённые эксперименты исключены.

Official baseline: `31e77f21bb264a856cbcd46cb14e9b2c4f4e1662`. Downstream snapshot: `c1a774a16ac30882734792458ff563ee0454d055`.
Patches are already applied in this fork. Apply `series` only to a clean checkout of that exact baseline.
В этом форке патчи уже применены. `series` предназначен только для чистого checkout указанной базы.
Apply the numbered patches in the order listed in `series`. Each row describes one topic.
Накладывайте патчи в порядке файла `series`. Изменения в общих файлах остаются вместе.
The manifest records each patch’s exact file list and SHA256.

Credential and OS-user identity isolation, managed authenticated readiness, bounded Unicode-aware search, and non-mutating-by-default Cline discovery.

| Order | Patch | Description | Files |
|---:|---|---|---:|
| 1 | [01-execute-pager.patch](01-execute-pager.patch) | Avoid pager waits on non-interactive commands (#283), retaining local command handling / Отключает ожидание пейджера в командах, сохраняет локальное выполнение. | 1 |
| 2 | [02-git-worktree.patch](02-git-worktree.patch) | Treat bare repositories as ordinary folders (#301), preserving credential isolation / Обрабатывает голые репозитории как папки, сохраняет изоляцию ключей. | 1 |
| 3 | [03-agent-home.patch](03-agent-home.patch) | Probe providers from home (#299) with Cline opt-in / Ищет модели из домашней папки, Cline только при явном включении. | 1 |
| 4 | [04-credential-isolation.patch](04-credential-isolation.patch) | Remove host Git and SSH credentials from other OS users and require Cline discovery opt-in / Изолирует ключи Git и SSH между пользователями ОС и требует явного включения поиска Cline. | 5 |
| 5 | [05-bounded-search.patch](05-bounded-search.patch) | Skip implicit bare repositories (#301). Пропускает голые репозитории. Limit filesystem traversal and keep Unicode search previews bounded / Ограничивает обход файлов и размер Unicode-фрагментов поиска. | 5 |
| 6 | [06-document-comparison.patch](06-document-comparison.patch) | Extract text from office documents and compare files / Извлекает текст из офисных документов и сравнивает файлы. | 2 |
| 7 | [07-chrome-proxy.patch](07-chrome-proxy.patch) | Adapt the Chrome proxy and verify browser access contracts / Адаптирует прокси Chrome и проверяет правила доступа к браузеру. | 2 |
| 8 | [08-skills-paths.patch](08-skills-paths.patch) | Normalize skill metadata and resource paths / Нормализует метаданные навыков и пути к их ресурсам. | 1 |
| 9 | [09-service-api.patch](09-service-api.patch) | Provide authenticated readiness, CLI CORS, MCP startup, bounded logs and file edit recovery hints / Добавляет проверку готовности с авторизацией, CORS для CLI, запуск MCP, ограничение логов и подсказку при ошибке правки файла. | 13 |
| 10 | [10-localization-checks.patch](10-localization-checks.patch) | Check localization coverage in the portable package / Проверяет полноту переводов в переносимом пакете. | 1 |
| 11 | [11-package-runtime.patch](11-package-runtime.patch) | Pin pypdf 7.4.2, check Pillow usage in Terminal and set container entry points / Обновляет pypdf до 7.4.2, проверяет использование Pillow в Terminal и настраивает запуск контейнера. | 6 |
| 12 | [12-portable-install.patch](12-portable-install.patch) | Provide portable build commands and the fork installer / Добавляет команды переносимой сборки и установщик. | 4 |
| 13 | [13-ci-build.patch](13-ci-build.patch) | Pin toolchains and package inputs, and run the fork build and publication checks / Закрепляет инструменты и входы сборки, запускает проверки пакетов и публикации. | 10 |
| 14 | [14-project-docs.patch](14-project-docs.patch) | Document fork setup, support and license terms / Описывает установку, поддержку и условия лицензирования форка. | 3 |
| 15 | [15-fork-records.patch](15-fork-records.patch) | Record fork changes, upstream reviews and qualification measurements / Хранит журнал изменений, разбор upstream и результаты проверок. | 2 |
