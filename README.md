# Привет! 👋

![PyPI - finance-kit-ru](https://img.shields.io/pypi/v/finance-kit-ru?label=finance-kit-ru)
![PyPI - handy-decorators-zmey](https://img.shields.io/pypi/v/handy-decorators-zmey?label=handy-decorators-zmey)
![Python versions](https://img.shields.io/pypi/pyversions/finance-kit-ru)
[![Downloads finance-kit-ru](https://static.pepy.tech/badge/finance-kit-ru)](https://pepy.tech/projects/finance-kit-ru)
[![Downloads handy-decorators-zmey](https://static.pepy.tech/badge/handy-decorators-zmey)](https://pepy.tech/projects/handy-decorators-zmey)
[![Docs](https://readthedocs.org/projects/handy-decorators/badge/?version=latest)](https://handy-decorators.readthedocs.io/)

Я Python-разработчик, специализируюсь на создании **продуктовых решений**:
от библиотек и Telegram-ботов до full-stack SaaS-платформ.

**Ключевые направления:**
- 🧾 **Финансовые библиотеки** — автоматизация бухгалтерии и расчётов в РФ/СНГ
- 🤖 **Telegram-боты** — с монетизацией, AI и полноценной бизнес-логикой
- 🎨 **Full-stack SaaS** — Python + TypeScript, визуальные конструкторы
- 🛠️ **Open-source библиотеки** — production-grade инструменты для Python без зависимостей
- 🖼 **Обработка изображений и AI-интеграции**

---

## 📦 Проекты

### [finance-kit-ru](https://github.com/wilhelmwilleyit-cpu/finance-kit-ru) — финтех-библиотека

**Python-библиотека для финансовых расчётов в РФ/СНГ.**

- 📈 **3.5k+ скачиваний** на PyPI за первый месяц
- Поддержка налоговых режимов: УСН, Патент, НПД, НДФЛ
- Генерация PDF-документов (счета, акты, договоры)
- Валидация реквизитов (ИНН, БИК, СНИЛС, УНП, ИИН)
- Интеграция с ФНС API для проверки контрагентов
- Экспорт в Excel, мультирегион (РФ, Беларусь, Казахстан)

`Python` · `Decimal` · `ReportLab` · `openpyxl` · `TOML`

[PyPI](https://pypi.org/project/finance-kit-ru/) · [Статистика загрузок](https://pepy.tech/projects/finance-kit-ru) · [GitHub](https://github.com/wilhelmwilleyit-cpu/finance-kit-ru)

---

### [handy-decorators-zmey](https://github.com/wilhelmwilleyit-cpu/handy-decorators) — open-source библиотека

**Production-grade декораторы для Python. Без зависимостей. Sync + async.**

Типичный проект тащит 5+ мелких библиотек ради базовых декораторов: `tenacity`, `cachetools`, `loguru`, `func-timeout`, `ratelimit`. **handy-decorators-zmey заменяет их все одной библиотекой.**

- 🛠️ **8 декораторов**: таймер, ретраи с backoff, кэш с **singleflight** (20 одновременных запросов → 1 вычисление), rate limit, таймаут, дисковый кэш на SQLite, логирование вызовов, `@deprecated`
- 🧵 Потокобезопасность — `RLock`, `threading.Event`, token bucket
- 🏷️ Type-safe — `ParamSpec` + `py.typed` (mypy strict clean)
- ✅ **61 тест** — включая гонки и property-based
- 📚 **Документация** на ReadTheDocs — 9 страниц, 0 warnings
- 🚀 **0 runtime-зависимостей** — только stdlib

```python
from handy import cache, memoize_on_disk, rate_limit, retry, timeout, timer

@timer
@retry(times=5, delay=1, backoff=2, jitter=0.1)
@timeout(seconds=30)
@cache(ttl=60, maxsize=128)
async def fetch(url: str) -> bytes:
    ...
```

`Python` · `ParamSpec` · `SQLite WAL` · `Singleflight` · `Sphinx`

[PyPI](https://pypi.org/project/handy-decorators-zmey/) · [Документация](https://handy-decorators.readthedocs.io/) · [Статистика загрузок](https://pepy.tech/projects/handy-decorators-zmey) · [GitHub](https://github.com/wilhelmwilleyit-cpu/handy-decorators)

---

### [Bot Platform (TG_BOT_CONSTRUCT)](https://github.com/wilhelmwilleyit-cpu/TG_BOT_CONSTRUCT) — SaaS-конструктор ботов

**SaaS-платформа для создания Telegram-ботов без кода.**

**Frontend:** Next.js 16 · React 19 · TypeScript · React Flow · Tailwind CSS v4
**Backend:** Python 3.14 · FastAPI · SQLAlchemy · aiogram 3 · JWT (python-jose + bcrypt)

- 14 типов элементов (text, button, condition, variable, counter, payment, game, delay и др.)
- Система переменных (глобальные + пользовательские) с интерполяцией
- Условная логика, циклы, случайные переходы
- Визуальный drag-and-drop редактор графов переходов
- BotManager — динамический запуск/остановка ботов

`FastAPI` · `Next.js 16` · `React Flow` · `aiogram 3` · `TypeScript`

[GitHub](https://github.com/wilhelmwilleyit-cpu/TG_BOT_CONSTRUCT)

---

### [InkFlow (Tattoo_Matchmaking_bot)](https://github.com/wilhelmwilleyit-cpu/Tattoo_Matchmaking_bot) — маркетплейс тату-мастеров

**Продуктовый Telegram-бот с полной бизнес-логикой.**

**Для клиентов:** Tinder-браузер мастеров, избранное, отзывы, запись с выбором даты/времени, напоминания за 24 часа
**Для мастеров:** кабинет с аналитикой (записи/30д/7д, отмены, топ-5 клиентов), расписание с гибкими слотами, портфолио, монетизация Free/Boost/Pro/VIP

- 11 миграций БД (идемпотентные)
- FSM на 9+ состояний
- Интеграция с ЮKassa + Telegram Stars
- Оферта на 14 разделов с редактируемыми реквизитами
- Админ-панель со статистикой и рассылкой

`Python` · `aiogram 3` · `SQLite (WAL)` · `Pillow` · `qrcode`

[GitHub](https://github.com/wilhelmwilleyit-cpu/Tattoo_Matchmaking_bot)

---

### [Tattoo Stencil Bot](https://github.com/wilhelmwilleyit-cpu/Tattoo_stencil_bot) — AI-ассистент для тату-мастеров

**Трафареты и AI-генерация эскизов.**

- Создание трафаретов из фото с нарезкой на A4
- 3 режима обработки: Контраст / Контур / Контур+пунктир
- Удаление фона через нейросеть (`rembg`)
- AI-генерация эскизов через Replicate (`FLUX.2 Pro`)
- Регулировка толщины линий и чувствительности
- История последних 10 трафаретов, реферальная программа
- Монетизация: подписки (1/6/12 мес), пакеты трафаретов, Telegram Stars

`Python` · `aiogram` · `OpenCV` · `rembg` · `Replicate API` · `Pillow`

[GitHub](https://github.com/wilhelmwilleyit-cpu/Tattoo_stencil_bot)

---

## 🛠 Стек технологий

**Backend:** `Python 3.11–3.14` · `FastAPI` · `aiogram 3` · `SQLAlchemy` · `SQLite` · `PostgreSQL` · `Decimal` · `ReportLab` · `openpyxl`

**Frontend:** `Next.js 16` · `React 19` · `TypeScript` · `Tailwind CSS v4` · `React Flow` · `Axios` · `Lucide React`

**AI & ML:** `Replicate API (FLUX.2 Pro)` · `OpenCV` · `rembg`

**Инфраструктура:** `Docker` · `Git` · `GitHub Actions` · `JWT` · `REST API` · `PyPI publishing` · `Sphinx/ReadTheDocs`

---

## 📊 Достижения

- 📚 **2 open-source библиотеки** на PyPI с полной документацией (ReadTheDocs, 0 warnings)
  - 📈 `finance-kit-ru` — **3.5k+ скачиваний** за первый месяц · [статистика](https://pepy.tech/projects/finance-kit-ru)
  - 📈 `handy-decorators-zmey` — **610 скачиваний** за первые сутки · [статистика](https://pepy.tech/projects/handy-decorators-zmey)
- ✅ **61 автотест** в `handy-decorators-zmey`, включая гонки и property-based тесты
- 🤖 **4 продукта** за 2 недели — от идеи до рабочего релиза
- 🎨 **Full-stack SaaS** с визуальным конструктором на React Flow
- 💰 **Продуктовое мышление:** монетизация, оферта, аналитика, тарифы

---

## 🎯 Что я ценю в работе

- **Продуктовое мышление** — не просто код, а решение бизнес-задач
- **Качество** — тесты, документация, конфигурируемость, zero-deps
- **Самостоятельность** — от идеи до деплоя и публикации
- **Обучение** — быстро осваиваю новые технологии (Next.js, React Flow, AI API, singleflight)

---

## 📬 Контакты

- **Email:** wilhelmwilleyit@gmail.com
- **GitHub:** [@wilhelmwilleyit-cpu](https://github.com/wilhelmwilleyit-cpu)
- **PyPI:** [finance-kit-ru](https://pypi.org/project/finance-kit-ru/) · [handy-decorators-zmey](https://pypi.org/project/handy-decorators-zmey/)
- **Статистика загрузок:** [finance-kit-ru](https://pepy.tech/projects/finance-kit-ru) · [handy-decorators-zmey](https://pepy.tech/projects/handy-decorators-zmey)
- **Telegram:** @misfit_tattoo

---

## 💼 Открыт к предложениям

**Middle Python Developer / Full-stack Developer**

💰 Ожидаемая зарплата: **от 200 000 ₽ / $2000+**
```
