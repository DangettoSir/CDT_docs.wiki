<div align="center">

# Git · 1. Начало работы

Пустой репозиторий через `git init` и `remote add`

<img src="docs/images/logo_white.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## Что мы делаем

На первой паре:

1. Создаём **пустой** репозиторий на сервере (GitBucket / GitHub)
2. Локально инициализируем Git
3. Подключаем удалённый репозиторий
4. Создаём `README.md`
5. Делаем первый коммит и отправляем на сервер

---

## Пошагово

### Шаг 1. Создай пустой репозиторий на сервере

- New Repository
- Имя проекта
- **Без** README, **без** .gitignore, **без** лицензии (полностью пустой)
- Скопируй SSH-ссылку (например `git@сервер:логин/проект.git`)

### Шаг 2. Создай папку проекта и инициализируй Git

```bash
mkdir имя-проекта
cd имя-проекта
git init
```

### Шаг 3. Подключи удалённый репозиторий

```bash
git remote add origin git@сервер:логин/проект.git
```

Проверка:

```bash
git remote -v
```

### Шаг 4. Создай README.md

```bash
echo "# Мой первый проект" > README.md
```

Или открой файл в редакторе и напиши текст.

### Шаг 5. Первый коммит и отправка

```bash
git add README.md
git commit -m "docs: initial README"
git branch -M master
git push -u origin master
```

---

## Что происходит на каждом шаге

| Команда | Зачем |
|---------|-------|
| `git init` | Создаёт локальный репозиторий (папка `.git`) |
| `git remote add origin ...` | Привязывает локальный репозиторий к серверу |
| `git add` | Добавляет файл в staging |
| `git commit` | Создаёт снимок |
| `git branch -M master` | Называет текущую ветку `master` |
| `git push -u origin master` | Отправляет ветку на сервер и запоминает upstream |

---

## Проверка

Обнови страницу репозитория в браузере.  
Должен появиться файл `README.md` и один коммит.

---

## Картинка для понимания

![Три области Git](https://git-scm.com/book/en/v2/images/areas.png)

*Источник: официальная книга Pro Git. Working Directory → Staging Area → Repository.*

---

<div align="center">

<img src="docs/images/logo_white.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
