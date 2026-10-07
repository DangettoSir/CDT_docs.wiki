<div align="center">

# Git · 6. Примеры

Готовые последовательности команд

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## 1. Новый проект с нуля

```bash
git clone git@сервер:логин/проект.git
cd проект
echo "# Проект" > README.md
git add README.md
git commit -m "docs: initial README"
git push -u origin main
```

---

## 2. Добавил новые файлы

```bash
git pull
# создал index.html и style.css
git add index.html style.css
git commit -m "feat: add main page and styles"
git push
```

---

## 3. Работа в отдельной ветке

```bash
git switch -c feature/contact
# пишем код
git add .
git commit -m "feat: add contact form"
git push -u origin feature/contact
```

---

## 4. Исправление бага

```bash
git switch main
git pull
git switch -c fix/header
# правим
git add .
git commit -m "fix: prevent header overflow"
git push -u origin fix/header
```

---

## 5. Нужно быстро переключиться

```bash
git stash
git switch другая-ветка
# сделал дело
git switch -
git stash pop
```

---

## 6. Обновить свою ветку свежим main

```bash
git switch feature/моя
git fetch origin
git merge origin/main
# если конфликты — решаем
git push
```

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
