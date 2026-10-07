# Задание 4. Работа в ветке

**Цель:** создать ветку, поработать в ней, запушить.

## Что сделать

1. Создай и сразу перейди в ветку:

```bash
git switch -c feature/greeting
```

2. Измени `hello.py` — добавь функцию приветствия.

3. Закоммить и отправь ветку:

```bash
git add hello.py
git commit -m "feat: add greeting function"
git push -u origin feature/greeting
```

4. Вернись на main и убедись, что изменений там нет:

```bash
git switch main
cat hello.py
```

## Вопросы для размышления

- Где сейчас находятся изменения с функцией приветствия?
- Что будет, если ты сейчас сделаешь `git log` на main?

## Критерий успеха

На сервере видны две ветки: `main` и `feature/greeting`.
