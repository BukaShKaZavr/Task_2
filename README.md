# Stellar Burgers · REST API

Проверяю HTTP-коды и JSON-ответы сервиса заказов. В наборе 14 тестовых методов, которые после параметризации дают 20 кейсов.

## Что внутри

- [Регистрация](tests/test_user_create.py) и [вход](tests/test_user_login.py) — корректные данные, повторная регистрация и пропуск обязательных полей.
- [Изменение профиля](tests/test_change_user_data.py) — запросы с авторизацией и без неё.
- [Создание заказа](tests/test_create_order.py) и [история](tests/test_get_orders.py) — проверка состава, пустого списка и некорректных идентификаторов.

[HTTP-клиент](api_requests.py) использует Requests. [Фикстуры](conftest.py) подготавливают и удаляют пользователей в сценариях с `create_and_delete_user`. Отдельный тест успешной регистрации оставляет учётную запись на стенде.

## Запуск

Python 3.12. Выполняй команды из корня этого репозитория в отдельном виртуальном окружении.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest --collect-only -q tests
```

В Linux или macOS для активации используй `source .venv/bin/activate`. Ожидается 20 кейсов.

Команда очищает локальную папку allure-results.

Полный запуск обращается к учебному стенду из [urls.py](urls.py), создаёт данные и требует разрешённого доступа. Для просмотра отчёта после запуска используй `allure serve allure-results` с установленным Allure CLI. Не публикуй необработанные результаты с данными пользователей.

```sh
python -m pytest -q tests --alluredir=allure-results --clean-alluredir
```

[GitHub Actions](.github/workflows/checks.yml) проверяет сбор тестов без обращения к стенду. Полный прогон запускается отдельно.
