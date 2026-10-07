# Задание 2. Первый коммит

**Цель:** пройти полный цикл add → commit → push.

## Что сделать

1. Создай файл `README.md` с текстом:

```
# Git Practice

Мой учебный репозиторий для закрепления Git.
```

2. Выполни:

```bash
git status
git add README.md
git status
git commit -m "docs: initial README"
git push -u origin main
```

3. Обнови страницу репозитория в браузере.

## Вопросы для размышления

- Чем отличается `git status` до и после `git add`?
- Зачем нужен флаг `-u` при первом `push`?

## Критерий успеха

На сервере виден файл README.md и один коммит.
