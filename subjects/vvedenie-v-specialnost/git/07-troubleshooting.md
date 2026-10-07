<div align="center">

# Git · 7. Траблшутинг

Когда что-то пошло не так

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## 1. `fatal: not a git repository`

Ты не внутри папки репозитория.

```bash
pwd
cd /путь/к/проекту
```

---

## 2. Есть незакоммиченные изменения

```bash
git stash
# или
git add . && git commit -m "wip: temporary"
```

---

## 3. Конфликт при merge / pull

1. Открой файлы с конфликтами
2. Найди `<<<<<<<` `=======` `>>>>>>>`
3. Оставь нужный код, удали маркеры
4. `git add .`
5. `git commit -m "merge: resolve conflicts"`

---

## 4. `rejected` при push

На сервере есть коммиты, которых у тебя нет.

```bash
git pull --rebase
# или просто git pull
# решаем конфликты если есть
git push
```

---

## 5. Забыл файл в последнем коммите

```bash
git add забытый-файл.js
git commit --amend --no-edit
```

Работает только если ещё **не** делал `git push`.

---

## Золотое правило

Перед опасными командами (`reset --hard`, `push --force`) сделай бэкап:

```bash
git branch backup-$(date +%Y%m%d)
```

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
