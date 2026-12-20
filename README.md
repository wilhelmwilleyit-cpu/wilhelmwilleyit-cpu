# Привет! 👋

Я Python-разработчик, специализируюсь на создании продуктовых решений: от библиотек и Telegram-ботов до full-stack SaaS-платформ.

**Ключевые направления:**
- 🧾 Финансовые библиотеки и автоматизация бухгалтерии
- 🛠️ Production-grade декораторы для Python без зависимостей —
   кэш с singleflight, ретраи, rate limit, таймауты. 61 тест.
- 🤖 Telegram-боты с монетизацией и AI
- 🎨 Full-stack SaaS-платформы (Python + TypeScript)
- 🖼 Обработка изображений и AI-интеграции

---

## 📦 Проекты

### [finance-kit-ru](https://github.com/wilhelmwilleyit-cpu/finance-kit-ru)
**Python-библиотека для финансовых расчётов в РФ/СНГ**

- 📈 **3.5k+ скачиваний** на PyPI за первый месяц
- Поддержка налоговых режимов: УСН, Патент, НПД, НДФЛ
- Генерация PDF-документов (счета, акты, договоры)
- Валидация реквизитов (ИНН, БИК, СНИЛС, УНП, ИИН)
- Интеграция с ФНС API для проверки контрагентов
- Экспорт в Excel
- Мультирегиональная архитектура (РФ, Беларусь, Казахстан)
- Полная конфигурируемость ставок через TOML

**Стек:** Python, Decimal, ReportLab, openpyxl, TOML

---

### [Bot Platform (TG_BOT_CONSTRUCT)](https://github.com/wilhelmwilleyit-cpu/TG_BOT_CONSTRUCT)
**SaaS-платформа для создания Telegram-ботов без кода**

Full-stack приложение с визуальным конструктором:

**Frontend:**
- Next.js 16 + React 19 + TypeScript
- React Flow для drag-and-drop конструктора
- Tailwind CSS v4 с тёмной темой

**Backend:**
- Python 3.14 + FastAPI + SQLAlchemy
- aiogram 3 для Telegram Bot API
- JWT авторизация (python-jose + bcrypt)
- BotManager с динамическим запуском/остановкой ботов

**Возможности:**
- 14 типов элементов (text, button, condition, variable, counter, random, payment, game, delay и др.)
- Система переменных (глобальные + пользовательские) с интерполяцией
- Условная логика, циклы, случайные переходы
- Визуальный редактор графов переходов

---

### [InkFlow (Tattoo_Matchmaking_bot)](https://github.com/wilhelmwilleyit-cpu/Tattoo_Matchmaking_bot)
**Маркетплейс тату-мастеров в Telegram**

Продуктовый бот с полной бизнес-логикой:

**Для клиентов:**
- Tinder-браузер мастеров с карточками
- Избранное, отзывы с ответами мастера
- Запись с выбором даты/времени
- Напоминания за 24 часа

**Для мастеров:**
- Кабинет с аналитикой (записи/30д/7д, отмены, топ-5 клиентов)
- Расписание с гибкими слотами (15-480 минут)
- Портфолио с фотографиями
- Монетизация: Free / Boost (7д/30д) / Pro (30д) / VIP

**Технические особенности:**
- 11 миграций БД (идемпотентные)
- FSM на 9+ состояний
- Интеграция с ЮKassa + Telegram Stars
- Оферта на 14 разделов с редактируемыми реквизитами
- Админ-панель со статистикой и рассылкой

**Стек:** Python, aiogram 3, SQLite (WAL), Pillow, qrcode

---

### [Tattoo Stencil Bot](https://github.com/wilhelmwilleyit-cpu/Tattoo_stencil_bot)
**AI-ассистент для тату-мастеров: трафареты и генерация эскизов**

**Возможности:**
- Создание трафаретов из фото с нарезкой на A4
- 3 режима обработки: Контраст / Контур / Контур+пунктир
- Удаление фона через нейросеть (rembg)
- AI-генерация эскизов через Replicate (FLUX.2 Pro)
- Регулировка толщины линий и чувствительности
- История последних 10 трафаретов
- Реферальная программа с бонусами

**Монетизация:**
- Подписки (1 мес / 6 мес / 1 год)
- Пакеты трафаретов (10 / 30 / 100)
- Telegram Stars для оплаты

**Стек:** Python, aiogram, OpenCV, rembg, Replicate API, Pillow

---

## 🛠 Стек технологий

**Backend:**
- Python 3.11-3.14
- FastAPI, aiogram 3
- SQLAlchemy, SQLite, PostgreSQL
- Decimal для финансовых расчётов
- ReportLab, openpyxl

**Frontend:**
- Next.js 16, React 19, TypeScript
- Tailwind CSS v4, React Flow
- Axios, Lucide React

**AI & ML:**
- Replicate API (FLUX.2 Pro)
- OpenCV, rembg
- Обработка изображений

**Инфраструктура:**
- Docker, Git, GitHub Actions
- JWT авторизация
- REST API

---

### 🎯 [Handy-Decorators](https://github.com/wilhelmwilleyit-cpu/handy-decorators)

> **Production-grade декораторы для Python. Без зависимостей. Sync + async. Thread-safe.**

Типичный Python-проект тащит 5+ мелких библиотек только ради базовых декораторов: `tenacity` для ретраев, `cachetools` для кэша, `loguru` для логов, `func-timeout` для таймаутов, `ratelimit` для лимитов. Разные API, разные версии, непоследовательная поддержка async.

**handy-decorators заменяет их все одной библиотекой.**

```python
from handy import cache, memoize_on_disk, rate_limit, retry, timeout, timer

@timer
@retry(times=5, delay=1, backoff=2, jitter=0.1)
@timeout(seconds=30)
@cache(ttl=60, maxsize=128)
async def fetch(url: str) -> bytes:
    ...

@memoize_on_disk(path="cache.sqlite", ttl=3600)
def expensive_hash(data: bytes) -> str:
    ...

@rate_limit(calls=10, period=1.0, burst=20)
def call_api(endpoint: str) -> dict:
    ...
```
---


## 📊 Достижения

- 🚀 **3.5k+ скачиваний** библиотеки finance-kit-ru на PyPI за первый месяц
- 📦 Опубликовано на PyPI с профессиональной документацией
- 🤖 4 продукта за 2 недели (от идеи до рабочего прототипа)
- 🎨 Full-stack SaaS с визуальным конструктором
- 💰 Продуктовое мышление: монетизация, оферта, аналитика

---

## 🎯 Что я ценю в работе

- **Продуктовое мышление** — не просто код, а решение бизнес-задач
- **Качество** — тесты, документация, конфигурируемость
- **Самостоятельность** — от идеи до деплоя
- **Обучение** — быстро осваиваю новые технологии (Next.js, React Flow, AI API)

---

## 📬 Контакты

- **Email:** wilhelmwilleyit@gmail.com
- **GitHub:** [@wilhelmwilleyit-cpu](https://github.com/wilhelmwilleyit-cpu)
- 
- **PyPI:**
-    I. [finance-kit-ru](https://pypi.org/project/finance-kit-ru/)
-    II. [handy-decorators-zmey](https://pypi.org/project/handy-decorators-zmey/)
- 
- **Telegram:** @misfit_tattoo

---

**Открыт к предложениям на позиции Middle Python Developer / Full-stack Developer**

💰 Ожидаемая зарплата: от 150 000 ₽ / $1500+
