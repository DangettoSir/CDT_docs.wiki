# Вики «Введение в специальность» · КЦТ

Готовый набор страниц для GitHub Wiki (или GitBucket).

## Содержимое

- Предмет **Введение в специальность**
  - Полный гайд по **Git** (с нуля)
  - Основы **РедОС / Linux** (структура системы, команды, права)
- Красивые HTML-шапки и футеры
- Шаблоны страниц
- Отдельный блок **tasks/** — практические задания по Git с нарастающей сложностью

## Как залить в Wiki

```bash
git clone https://github.com/USER/REPO.wiki.git
cd REPO.wiki
# скопировать всё содержимое этой папки сюда
# положить logo_dark.png в docs/images/
git add .
git commit -m "docs: init wiki Введение в специальность"
git push
```

## Структура

```
wiki-vvedenie/
├── Home.md
├── _Sidebar.md
├── _Footer.md
├── subjects/vvedenie-v-specialnost/
│   ├── 00-obzor.md
│   ├── git/          (9 файлов)
│   └── redos/        (5 файлов)
├── templates/
├── tasks/            ← практические задания (отдельно)
└── docs/images/
```

## Логотипы

Положи в `docs/images/`:

- `logo_dark.png` — основной
- `logo_white.png` — по желанию

©2021–2026 АНПОО «Колледж Цифровых Технологий»
