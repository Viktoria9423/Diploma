# UI + API Automation (YoNote)
## Описание проекта
Этот проект —  пример автоматизации тестирования сервиса **YoNote**:
- **UI‑тесты**: Selenium WebDriver + Page Object
- **API‑тесты**: `requests` + простой API‑клиент

Цель: показать базовую структуру автотестов, разнести логику по PageObject/классам и запускать тесты по маркерам `ui` и `api`.
---
## Стек
- Python
- pytest
- selenium
- webdriver-manager
- requests
- allure-pytest
---
## Структура проекта

DIPLOMA/
│
├─ pages/ # PageObject-классы + API клиент 
│ ├─ init.py 
│ ├─ AuthPage.py # Страница авторизации 
│ ├─ MainPage.py # Главная страница (коллекции/поиск/документы) 
│ └─ ApiClient.py # API клиент (collections/documents/shares/comments) 
│ 
├─ test/ # Автотесты и фикстуры pytest 
│ ├─ init.py 
│ ├─ conftest.py # Фикстуры browser и api_client 
│ ├─ ui_test.py # UI тесты (маркер ui) 
│ └─ api_test.py # API тесты (маркер api) 
│ 
├─ config.py # BASE_URL, логин/пароль, токен (для учебных целей) 
├─ pytest.ini # Настройки pytest + маркеры + allure 
├─ requirements.txt # Зависимости 
└─ README.md # Описание проекта
---
## Важно про минимизацию дублирования кода
Чтобы тесты были чище и поддерживаемее:
- Повторяющиеся действия UI (авторизация, переходы, создание/удаление сущностей) вынесены в **PageObject-классы** (`pages/AuthPage.py`, `pages/MainPage.py`).
- Повторяющиеся запросы API (создание коллекции/документа/ссылки/комментария) вынесены в **API‑клиент** (`pages/ApiClient.py`).
- Общее создание драйвера/логин для всех UI‑тестов вынесены в **pytest fixtures** (`test/conftest.py`).
---
## Подготовка окружения (установка)
1) Откройте терминал в корне проекта (там, где лежит `requirements.txt`).
2) Установите зависимости:
```bash
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

Настройка конфигурации
Файл: config.py

В нём задаются:

BASE_URL — базовый адрес API
USER_LOGIN, USER_PASSWORD — для UI‑авторизации
USER_TOKEN — токен для API

Запуск тестов

Все тесты - pytest
Только UI - pytest -m ui
Только API - pytest -m api

Allure-отчет - allure serve allure-files


  
Ручное тестирование

https://qa120.yonote.ru/share/f9990a2f-4276-454e-afd8-de372ae2e185 
