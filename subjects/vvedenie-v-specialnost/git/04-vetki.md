<div align="center">

# Git · 4. Ветки

Самая важная идея Git

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## Зачем ветки

Основная ветка (`main`) должна всегда работать.  
Новые фичи и эксперименты делаем в отдельных ветках.

---

## Команды

```bash
git branch                        # список
git switch -c feature/login       # создать и перейти
git switch main                   # вернуться
git branch -d feature/login       # удалить (после merge)
```

---

## Первый push новой ветки

```bash
git push -u origin feature/login
```

---

## Слияние

```bash
git switch main
git pull
git merge feature/login
git push
```

Если появились конфликты — Git покажет файлы.  
Открой их, убери маркеры `<<<<<<<` `=======` `>>>>>>>`, оставь нужный код, потом:

```bash
git add .
git commit -m "merge: resolve conflicts"
```

---

## Диаграмма (Mermaid)

```mermaid
gitGraph
    commit id: "start"
    branch feature
    checkout feature
    commit id: "работа"
    commit id: "ещё работа"
    checkout main
    merge feature
```

GitHub Wiki поддерживает Mermaid — диаграмма отрисуется автоматически.

---

## Как называть ветки

| Тип | Пример |
|-----|--------|
| Фича | `feature/название` |
| Исправление | `fix/описание` |
| Домашка | `hw/номер` |

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
