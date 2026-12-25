# Стандарт работы с репозиториями `shaman7`

Единый набор правил для всех проектов пользователя `shaman7` и для ИИ-агентов, которые помогают с ними работать.

## 1. Создание и публикация репозиториев через `gh` CLI

Для новой пустой папки:

```bash
git init -b main
git add .
git commit -m "chore: initial project structure"
gh repo create shaman7/<repo-name> --public --source=. --remote=origin --push
```

Для существующего локального проекта с личными конфигами или черновиками используй `--private`:

```bash
gh repo create shaman7/<repo-name> --private --source=. --remote=origin --push
```

- Remote `origin` добавлять только если его ещё нет (`git remote -v`).
- При ошибке авторизации `gh` подскажи пользователю один раз выполнить локально `gh auth login`.
- Никогда не запрашивай и не сохраняй GitHub PAT (Personal Access Token) в коде, файлах или чате.

## 2. Эталонная структура папок по типам проектов

### ESP32 / ESP8266 (PlatformIO)

```text
.
├── src/
├── include/
│   ├── secrets.example.h   # коммитится
│   └── secrets.h           # в .gitignore, не коммитится
├── lib/
├── data/                   # LittleFS / SPIFFS
├── platformio.ini
├── .gitignore
└── README.md
```

### Python (Desktop / PySide6 / CLI / FastAPI)

```text
.
├── app/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

### Однофайловый веб-интерфейс (HTML / CSS / JS / PWA)

```text
.
├── index.html
├── assets/                 # опционально
├── .gitignore
└── README.md
```

## 3. Правила `.gitignore`

- Всегда создавать `.gitignore` **до** первого `git add .`.
- Обязательно исключать:

```text
.DS_Store
.vscode/
.idea/
.env
.env.*
secrets.h
config.local.*
*.pem
*.key
*.bak
.pio/
.pioenvs/
.piolibdeps/
__pycache__/
*.py[cod]
.venv/
venv/
dist/
build/
*.spec
.pytest_cache/
```

Готовые шаблоны находятся по следующим путям:

- `templates/gitignore-esp32`
- `templates/gitignore-python`
- `templates/gitignore-web`
- `templates/README-template.md`

## 4. Проверка на утечку ключей и секретов

Перед каждым коммитом и пушем выполни:

```bash
git status
git diff --cached | grep -E -i "(sk-|ghp_|AIza|gsk_|password|secret|token|ssid)" || echo "No obvious secrets found"
```

Если найден секрет:

1. Вынести значение в `secrets.h` или `.env` (файл должен быть в `.gitignore`).
2. Оставить в репозитории шаблон `secrets.example.h` или `.env.example` без реальных значений.
3. Снять чувствительный файл с индекса:

```bash
git restore --staged <file>
```

## 5. Коммиты и ветки

- Использовать Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`.
- Для крупных изменений в активных репозиториях создавать отдельную ветку вместо пуша напрямую в `main`:

```bash
git checkout -b feat/<name>
```

## 6. Запрет на разрушительные действия

Без явного подтверждения пользователя запрещено выполнять:

- `git push --force` / `git push -f`
- `gh repo delete <repo>`
- `rm -rf <dir>`
