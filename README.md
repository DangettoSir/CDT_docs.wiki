# Вики «Введение в специальность» · КЦТ

Готовый набор страниц для **GitHub Wiki**.

## Важно про ссылки в GitHub Wiki

Пространство имён страниц **плоское**.  
Папки на диске — только для удобства хранения.  
В сайдбаре и внутри страниц ссылки пишутся **без пути и без .md**:

```markdown
[Начало работы](Git-01-Nachalo)
```

Нельзя писать:
- `subjects/.../01-nachalo`
- `Git-01-Nachalo.md`

Иначе GitHub отдаёт raw.githubusercontent.com.

## Как залить

```bash
git clone https://github.com/USER/REPO.wiki.git
cd REPO.wiki
# скопировать всё содержимое этой папки
# положить logo_white.png в docs/images/
git add .
git commit -m "docs: init wiki Введение в специальность"
git push
```

## Структура файлов

```
├── Home.md
├── _Sidebar.md          ← ссылки только по имени страницы
├── _Footer.md
├── Vvedenie-Obzor.md
├── Git-01-Nachalo.md
├── Git-02-Bazovye.md
├── ...
├── RedOS-01-Osnovy.md
├── ...
├── templates/
├── tasks/               ← практические задания (отдельный блок)
└── docs/images/
    └── logo_white.png   ← обязательно положи сюда
```

## Логотип

Используется **logo_white.png**.  
Положи файл в `docs/images/logo_white.png`.

©2021–2026 АНПОО «Колледж Цифровых Технологий»
