# Code Review — stock_prediction

Дата: 2026-12-07. Методика: `code-review-skill` (фазы: контекст → архитектура →
построчный разбор → итог). Метки: 🔴 blocking, 🟡 important, 🟢 nit, 💡 suggestion,
🎉 praise.

Вердикт: **💬 Comment** — блокеров нет, можно апрувить после правок 🟡-пунктов 1–5.

---

## 🔴 Blocking

Нет. Явных критических уязвимостей в основном коде не обнаружено.
читает: в ветке с `..` только печатает текст. Это имитация, не эксплойт.

---

## 🟡 Important

| # | Файл | Замечание |
|---|---|---|
| 1 | `app.py` | UI игнорирует `DATABASE_URL`: используется `psycopg2.connect(**DB_CONFIG)` вместо готового `connect()` из `etl/db.py`. Исправлено. |
| 2 | `.gitignore` | Регрессия от коммита `3e61c6f`: пропали `.env`, `.DS_Store`, `*.log`, `.streamlit/secrets.toml`, `pgdata/`, `venv/`. Риск утечки секретов. Исправлено. |
| 3 | `Makefile` | `make db` не применял `seed_tickers.sql` (только `schema`), при том что `help` и README обещают «схему + справочник». Исправлено. |
| 4 | (нет `.dockerignore`) | `COPY . .` тянет `.env`/`.venv`/`.git` в образ. Добавлен `.dockerignore`. |
| 5 | `docker-compose.yml` | Контейнер `app` не инициализировал схему. Добавлен mount `sql/*.sql` в `/docker-entrypoint-initdb.d/`. |

---

## 🟢 Nit (по желанию)

| # | Файл | Замечание |
|---|---|---|
| 6 | весь код | Неполные аннотации типов (`query_df`, `get_tickers`, `get_ticker`, `next_trading_days -> list`, `_num/_int`). |
| 7 | `etl/predict.py:127` | `warnings.simplefilter("ignore")` глушит все предупреждения при обучении ARIMA, включая non-convergence. |
| 8 | `etl/predict.py:129` | Порядок ARIMA `(2,1,2)` захардкожен «магическими числами». |
| 9 | `sql/schema.sql` | Нет CHECK-ограничений (`close > 0`, `high >= low` и т.д.). |
| 10 | `etl/predict.py:138-166` | Для модели `naive` бэктест сравнивает naive с самим собой. |
| 11 | `etl/db.py:12-24` | Конфиг читается из `os.getenv` на этапе импорта — неудобно для тестов. |
| 12 | `etl/predict.py:98` | `while len(days) < count` без верхней границы (формально возможен вечный цикл). |

---

## 💡 Suggestion

- Тесты + CI (реализовано: `tests/test_predict.py`, `.github/workflows/ci.yml`).
- Lock-файл зависимостей (`pip freeze` → `requirements.lock`).
- Кеширование ARIMA в Streamlit (`@st.cache_data` по `(ticker_id, days, model)`).
- Walk-forward вместо одного отреза бэктеста.
- Доверительные интервалы (`get_forecast().conf_int()`).
- `pandas_market_calendars` вместо самописного календаря NYSE.

---

## 🎉 Praise

- Параметризованные запросы везде — SQL-инъекции исключены.
- Идемпотентная схема + upsert'ы.
- Соединение на запрос через `contextlib.closing` (обойдена непотокобезопасность psycopg2).
- Понятные сообщения об ошибках на русском; ошибка по одному тикеру не роняет ETL.
- Чистое разделение слоёв (UI / домен / ETL / доступ к данным).
- XSS-безопасно: `unsafe_allow_html=True` подставляет только константы.
- Документация (`README` + `ARCHITECTURE.md`) выше среднего для учебного проекта.
