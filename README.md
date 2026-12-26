# shaman7/.github

Служебный репозиторий с единым стандартом оформления проектов `shaman7` и инструкциями для ИИ-агентов.

## Файлы

- [`AGENTS.md`](AGENTS.md) — стандарт работы с репозиториями: структура по типам проектов, `.gitignore`, защита секретов, Conventional Commits, паспорт проекта, версии, SHA-256, статусы проверок и правила витрины.
- [`CHANGELOG.md`](CHANGELOG.md) — история изменений самого стандарта.
- [`templates/gitignore-esp32`](templates/gitignore-esp32) — `.gitignore` для PlatformIO / ESP32 / ESP8266.
- [`templates/gitignore-python`](templates/gitignore-python) — `.gitignore` для Python (PySide6 / CLI / FastAPI).
- [`templates/gitignore-web`](templates/gitignore-web) — `.gitignore` для однофайловых веб-интерфейсов (HTML / CSS / JS / PWA).
- [`templates/README-template.md`](templates/README-template.md) — универсальный шаблон `README.md`.

## Как использовать

1. В новом проекте скопируй `AGENTS.md` в корень и выбери нужный `.gitignore`:

   ```bash
   cp AGENTS.md /path/to/new-project/
   cp templates/gitignore-python /path/to/new-project/.gitignore
   ```

2. При аудите существующего репозитория ссылайся на `shaman7/.github/AGENTS.md` как на эталон.


## Аудит репозиториев

[Отчёт первичного аудита от 2026-12-26](AUDIT-2026-12-26.md).
