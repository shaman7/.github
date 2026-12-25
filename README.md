# shaman7/.github

Единый стандарт разработки, оформления и сопровождения проектов владельца `shaman7`. Репозиторий содержит инструкции для ИИ-агентов и повторно используемые шаблоны.

## Состав

- [`AGENTS.md`](AGENTS.md) — правила работы с GitHub и `gh` CLI, эталонные структуры ESP32/PlatformIO, Python и Web, защита секретов, Conventional Commits и безопасные изменения.
- [`templates/gitignore-esp32`](templates/gitignore-esp32) — исключения для ESP32 / ESP8266 / PlatformIO.
- [`templates/gitignore-python`](templates/gitignore-python) — исключения для Python, виртуальных окружений и инструментов разработки.
- [`templates/gitignore-web`](templates/gitignore-web) — исключения для HTML / CSS / JS и веб-сборок.
- [`templates/README-template.md`](templates/README-template.md) — заготовка README для новых проектов.

## Быстрое применение

Скопируй подходящий шаблон в корень нового проекта под именем `.gitignore`:

```bash
# ESP32 / PlatformIO
curl -fsSL https://raw.githubusercontent.com/shaman7/.github/main/templates/gitignore-esp32 -o .gitignore

# Python
curl -fsSL https://raw.githubusercontent.com/shaman7/.github/main/templates/gitignore-python -o .gitignore

# Web
curl -fsSL https://raw.githubusercontent.com/shaman7/.github/main/templates/gitignore-web -o .gitignore
```

Скопируй [шаблон README](templates/README-template.md), заполни разделы под проект и проверь, что в репозитории нет реальных секретов.

## Базовые принципы

1. Сначала структура проекта и `.gitignore`, затем первый коммит.
2. Новые репозитории по умолчанию приватные; публичная публикация — только по явному решению владельца.
3. Секреты и локальные конфиги не попадают в Git.
4. Значимые изменения выполняются в отдельных ветках и оформляются Conventional Commits.
5. Перед удалением, перезаписью, force push или сменой видимости требуется явное подтверждение.
