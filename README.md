# Блогикум. Финальный проект (часть 3)

Финальный проект спринта «Доработка Блогикум» на Django 5.1.1.

## Что реализовано

- Регистрация, вход и выход, смена и сброс пароля, профиль и его редактирование.
- Пагинация: не более 10 публикаций на главной, в категории и профиле.
- Изображения у публикаций.
- Создание, редактирование и удаление публикаций; чужие публикации редактировать и удалять нельзя.
- Комментарии: добавление, редактирование и удаление собственных, сортировка от старых к новым.
- Отложенные и снятые с публикации посты видны только автору на его странице.
- Кастомные страницы ошибок 403 CSRF, 404 и 500.
- Статичные страницы на CBV: `/pages/about/` и `/pages/rules/`.
- Файловый почтовый бэкенд; письма сохраняются в `sent_emails/`.
- Админка для Category, Location, Post, Comment; пользователь — через UserAdmin.

## Запуск

Используйте Python 3.12 и зависимости из `requirements.txt`:

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py loaddata db.json
python blogicum/manage.py runserver
```

Шаблоны находятся в `blogicum/templates/`, статика — в `blogicum/static/`.
Для проверки кастомных страниц ошибок запустите проект с `DEBUG=False`:

```bash
python blogicum/manage.py runserver --insecure
```

## Тесты

```bash
python -m pytest
```

Все 26 автотестов Практикума проходят.
