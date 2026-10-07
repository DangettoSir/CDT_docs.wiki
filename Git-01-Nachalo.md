<div align="center">

# Git · 1. Начало работы

Пустой репозиторий на GitBucket

<img src="docs/images/logo_white.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## Что делаем

Создаём пустой репозиторий на GitBucket и заливаем туда первый файл через `git remote add origin` и `git push -u origin master`.

---

## Шаг 1. Создай пустой репозиторий на GitBucket

1. Зайди в GitBucket
2. **New Repository**
3. Имя проекта
4. **Ничего не ставь** (без README, без .gitignore, без лицензии)
5. Create Repository

После создания GitBucket покажет блок инструкций.  
Нас интересует раздел:

**Push an existing repository from the command line**

Скопируй оттуда ссылку (она понадобится дальше).

---

## Шаг 2. Локально

```bash
mkdir имя-проекта
cd имя-проекта
git init
```

---

## Шаг 3. Создай README.md

```bash
echo "# Мой первый проект" > README.md
```

---

## Шаг 4. Первый коммит

```bash
git add README.md
git commit -m "docs: initial README"
```

---

## Шаг 5. Подключи origin и запушь

Подставь свою ссылку из GitBucket:

```bash
git remote add origin git@сервер:логин/имя-проекта.git
git push -u origin master
```

Именно эти две команды показывает GitBucket на странице пустого репозитория.

---

## Проверка

Обнови страницу репозитория в GitBucket.  
Должен появиться файл `README.md`.

---

## Если ветка называется main

Иногда создаётся ветка `main`. Тогда:

```bash
git branch -M master
git push -u origin master
```

или пушь в main:

```bash
git push -u origin main
```

---

<div align="center">

<img src="docs/images/logo_white.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
