<div align="center">

# Git · 3. Продвинутые команды

Когда базовых уже мало

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## История

```bash
git log --oneline --graph --all
git show <хеш>
git blame файл.js
```

---

## Stash — временное хранилище

```bash
git stash                 # спрятать изменения
git stash list
git stash pop             # вернуть и удалить из stash
git stash apply           # вернуть, но оставить в stash
```

---

## Отмена коммитов

| Задача | Команда | Опасность |
|--------|---------|-----------|
| Отменить последний, оставить изменения | `git reset --soft HEAD~1` | низкая |
| Отменить последний, убрать из staging | `git reset HEAD~1` | средняя |
| Полностью откатить | `git reset --hard HEAD~1` | **высокая** |
| Создать коммит-отмену | `git revert <хеш>` | низкая |

---

## Теги

```bash
git tag v1.0.0
git tag -a v1.0.0 -m "первый релиз"
git push origin v1.0.0
```

---

## Алиасы (удобство)

```bash
git config --global alias.st status
git config --global alias.lg "log --oneline --graph --all"
```

Теперь можно писать `git st` и `git lg`.

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
