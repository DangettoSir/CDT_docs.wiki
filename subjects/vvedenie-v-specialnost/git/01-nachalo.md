<div align="center">

# Git · 1. Начало работы

Первый репозиторий и первый коммит

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## Что мы делаем

На первой паре обычно:

1. Создаём **пустой** репозиторий на сервере (GitBucket / GitHub)
2. Клонируем его к себе
3. Создаём файл `README.md`
4. Делаем первый коммит
5. Отправляем на сервер

---

## Пошагово

### Шаг 1. Создай репозиторий на сервере

- New Repository
- Имя проекта
- **Без** README, **без** .gitignore (пустой)
- Скопируй SSH-ссылку

### Шаг 2. Клонируй

```bash
git clone git@сервер:твой-логин/имя-репо.git
cd имя-репо
```

### Шаг 3. Создай README

```bash
echo "# Мой первый проект" > README.md
```

Или открой файл в редакторе и напиши текст.

### Шаг 4. Закоммить и отправь

```bash
git add README.md
git commit -m "docs: initial README"
git push -u origin main
```

> Если ветка называется `master` — пиши `master`.

---

## Проверка

Обнови страницу репозитория в браузере.  
Должен появиться файл README.md.

---

## Картинка для понимания

![Три области Git](https://git-scm.com/book/en/v2/images/areas.png)

*Источник: официальная книга Pro Git. Working Directory → Staging Area → Repository.*

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
