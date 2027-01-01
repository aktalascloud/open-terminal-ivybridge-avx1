# Open Terminal · Windows x64 · AVX1

[Скачать · Download](https://github.com/aktalascloud/open-terminal-ivybridge-avx1/releases/latest) · [English](#english) · [Патчи · Patches](patches/README.md) · [Upstream](https://github.com/open-webui/open-terminal) · [License](LICENSE)

## Русский

Распакуйте ZIP и запустите `Install.cmd`. Подключите Terminal к WebUI по адресу сервиса с его ключом. Сервис запускается отдельно от Desktop.

- `/execute` отключает постраничный вывод по умолчанию. Можно явно передать `PAGER` и `GIT_PAGER`.
- Поиск ограничивает объём вывода и обрабатывает голые репозитории как папки. Модели агентов определяются из домашнего каталога пользователя.
- Изоляция учётных данных, проверка владельца, совместимость MCP и сравнение документов. [Настройки](docs/configuration.md).

## English

Extract the ZIP and run `Install.cmd`. Connect WebUI using the service URL and its key. Terminal runs independently of Desktop.

- `/execute` avoids pager waits by default and accepts explicit pager overrides.
- Bounded search treats bare Git repositories as folders. Agent discovery starts from the user’s home directory.
- User-scoped credentials and tool results, MCP and document comparison. [Configuration](docs/configuration.md).

## Сборка · Build

Python 3.12+, Git, GitHub CLI · `Build.cmd status` → `Build.cmd build`

Патчи уже применены. Для воспроизведения начните с [официальной базы](https://github.com/open-webui/open-terminal/tree/31e77f21bb264a856cbcd46cb14e9b2c4f4e1662) и следуйте [порядку](patches/series). [Манифест](patches/manifest.json) содержит пути и SHA-256.

Patches are already applied. Replay [series](patches/series) only on the pinned upstream commit. The manifest lists files and checksums.

[Проверенный релиз · Verified release](https://github.com/aktalascloud/open-terminal-ivybridge-avx1/releases/tag/daily-20270101-715a80a7) · [Source 715a80a73](https://github.com/aktalascloud/open-terminal-ivybridge-avx1/tree/715a80a731bfbff4955ccd38a2692dbafc0e7cfe) · [CI](https://github.com/aktalascloud/open-terminal-ivybridge-avx1/actions/runs/53110356150)

SHA-256 · `3de589506c9dd4f251effa62b4769596af07582aa1b0564b94dae9b890923a6a`
