# my-skills

Мои скилы для ИИ-агентов (Claude Code, Cursor, Codex и др.) в формате [Agent Skills](https://github.com/vercel-labs/skills).

## Установка

```bash
npx skills add <твой-github-юзернейм>/my-skills
```

CLI найдёт все скилы из каталога `skills/`, предложит выбрать нужные и спросит, куда установить (в проект или глобально).

## Список скилов

| Скил | Назначение |
|------|------------|
| [code-review](skills/code-review/SKILL.md) | Ревью кода / diff'а / PR: корректность, читаемость, стиль |

## Структура

Каждый скил — это папка в `skills/` с файлом `SKILL.md`:

```
skills/
└── <имя-скила>/
    └── SKILL.md      # YAML-фронтматтер (name, description) + инструкции в Markdown
```

## Как добавить новый скил

1. Создай папку `skills/<имя>/`
2. Положи туда `SKILL.md` с обязательными полями `name` и `description`
3. В `description` пиши конкретно, *когда* применять скил — по нему агент решает, подключать его или нет
4. Добавь строку в таблицу выше и сделай commit + push
