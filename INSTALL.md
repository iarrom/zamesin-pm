# Установка плагина zamesin-pm в любой проект

Плагин — самодостаточный. Можно подключать к любому проекту в Claude Code тремя способами.

## Вариант 1. Локально из этой папки (быстрее всего)

В новом проекте, где хочешь использовать плагин:

```bash
# Из любого терминала / Claude Code сессии в новом проекте
claude plugin marketplace add /Users/iarromanov/Documents/code/h/zamesin-pm
claude plugin install zamesin-pm@zamesin-pm-marketplace
```

Или внутри Claude Code:
```
/plugin marketplace add /Users/iarromanov/Documents/code/h/zamesin-pm
/plugin install zamesin-pm@zamesin-pm-marketplace
```

## Вариант 2. Через GitHub (для шаринга команде)

1. Положи плагин в Git-репозиторий (см. блок ниже).
2. Опубликуй на GitHub.
3. В любом проекте:

```
/plugin marketplace add <username>/zamesin-pm
/plugin install zamesin-pm@zamesin-pm-marketplace
```

### Как отправить на GitHub

```bash
cd /Users/iarromanov/Documents/code/h/zamesin-pm
git init
git add .
git commit -m "Initial: zamesin-pm v0.1.0 — 12 скиллов + субагент + 10 команд + 7 промптов"
gh repo create zamesin-pm --public --source=. --push
```

После пуша — поделиться ссылкой `github.com/<username>/zamesin-pm` с командой.

## Вариант 3. Глобальная установка для всех проектов пользователя

Положить плагин в user-scoped папку Claude Code:

```bash
mkdir -p ~/.claude/plugins/zamesin-pm
cp -R /Users/iarromanov/Documents/code/h/zamesin-pm/* ~/.claude/plugins/zamesin-pm/
```

После этого скиллы, субагент и команды будут доступны автоматически в любом проекте.

## Проверка установки

В любом новом проекте после установки:

```
/zamesin-segments-b2c
```

Должна появиться команда. Если нет — перезапусти Claude Code.

Список всех команд плагина:
- `/zamesin-analyze` — общий разбор продукта
- `/zamesin-pmf-check` — проверка PMF по 4 критериям
- `/zamesin-pivot` — сценарии пивота
- `/zamesin-strategy` — стратегический навигатор (тренды + 4 фазы)
- `/zamesin-interview-analyze` — разбор интервью по AJTBD
- `/zamesin-landing` — текст лендинга для сегмента
- `/zamesin-rat` — рискованные предположения
- `/zamesin-job-graph` — граф работ ниже уровнем
- `/zamesin-segments-b2c` — топ-5 B2C-сегментов
- `/zamesin-segments-b2b` — топ-5 B2B-сегментов с ЛПР

Список скиллов (активируются автоматически):
jtbd-interview, formulate-job, find-segment, create-value, find-pmf, grow-product, switch-interview, expert-interview, conversion-funnel, habit-analysis, b2b-adaptation, ooda-strategy, apply-prompt-template.

Субагент: `@pm-zamesin`.

## Обновление промптов в других проектах

Промпты лежат в `prompts/*.md`. Можно редактировать там — при следующем вызове команды `/zamesin-*` они применятся в новой версии. Имена и frontmatter менять только если знаешь, что делаешь — на них завязаны команды и скилл `apply-prompt-template`.

## Добавление новых промптов

1. Положи новый промпт в `prompts/XX-name.md` с frontmatter:
   ```yaml
   ---
   name: my-prompt
   title: ...
   description: ...
   mode: verbatim
   when_to_use: ...
   ---
   ```
2. Создай команду в `commands/zamesin-my-prompt.md` по образцу существующих.
3. Готово — следующий вызов /zamesin-my-prompt подхватит новый шаблон.
