<div align="center">

# Git · 8. Правила коммитов

Как писать сообщения, чтобы было понятно

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="200">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>

---

## Формат

```
тип: краткое описание
```

### Хорошие примеры

```
feat: add login form
fix: correct header overflow on mobile
docs: update README with install steps
style: format code with prettier
refactor: extract validation function
chore: update dependencies
test: add unit tests for auth
```

---

## Типы (запомни)

| Тип | Когда |
|-----|-------|
| `feat` | Новая функциональность |
| `fix` | Исправление бага |
| `docs` | Только документация |
| `style` | Форматирование (логика не меняется) |
| `refactor` | Рефакторинг без изменения поведения |
| `test` | Тесты |
| `chore` | Всё остальное (зависимости, конфиги) |

---

## Правила

1. Тип — строчными буквами
2. После типа — двоеточие и пробел
3. Описание — в повелительном наклонении (`add`, не `added`)
4. Первая буква описания — строчная
5. Без точки в конце
6. Короткая первая строка (до 50–72 символов)

---

## Коммит через файл (рекомендуется)

```bash
git commit
```

Откроется редактор. Пиши:

```
feat: add user profile page

- создана страница профиля
- добавлены стили
- подключена навигация
```

Или:

```bash
git commit -F сообщение.txt
```

---

## Плохие примеры (так нельзя)

```
update
fix bug
changes
asdf
работа
```

---

<div align="center">

<img src="../../../docs/images/logo_dark.png" alt="Логотип КЦТ" width="160">

©2021–2026 АНПОО «Колледж Цифровых Технологий»

</div>
