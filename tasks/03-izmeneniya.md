# Задание 3. Изменения и несколько файлов

**Цель:** работать с несколькими файлами и смотреть diff.

## Что сделать

1. Создай два файла:

```bash
echo "print('Hello')" > hello.py
echo "# Заметки" > notes.md
```

2. Добавь только `hello.py`, закоммить:

```bash
git add hello.py
git commit -m "feat: add hello script"
```

3. Потом добавь `notes.md` и закоммить отдельно:

```bash
git add notes.md
git commit -m "docs: add notes file"
git push
```

4. Измени `hello.py` (добавь ещё одну строку), посмотри:

```bash
git diff
git add hello.py
git diff --staged
git commit -m "feat: improve hello script"
git push
```

## Вопросы для размышления

- Почему лучше делать маленькие осмысленные коммиты, а не один огромный?
- Чем `git diff` отличается от `git diff --staged`?

## Критерий успеха

В истории минимум 3 коммита, все с правильными сообщениями.
