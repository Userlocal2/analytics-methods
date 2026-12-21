# Analytics Methods Demo

Небольшой проект на Node.js/JavaScript, который показывает базовые методы анализа и визуализацию данных.

## Что внутри

- Методы доходности и риска:
  - Arithmetic Mean
  - Geometric Mean
  - Variance
  - Standard Deviation
  - Downside Deviation
  - Volatility
  - Sharpe Ratio
  - Sortino Ratio
- Методы взаимосвязи активов:
  - Pearson Correlation Coefficient
  - Covariance
  - Autocorrelation
- Регрессионные методы:
  - Ordinary Least Squares (OLS)
  - Simple Linear Regression
  - Multiple Linear Regression
  - Coefficient of Determination (R²)
- Анализ временных рядов
- Пространственный (перекрестный) анализ
- Дисперсионный анализ (ANOVA)
- CAPM
- Диагностика регрессии:
  - Durbin-Watson
  - Breusch-Pagan-Godfrey
  - White test

## Запуск

Через Docker Compose:

```bash
cd analytics-methods
docker compose up -d
```

Остановить контейнер:

```bash
docker compose down
```

Запустить миграции:

```bash
docker compose run --rm analytics-methods npm run migrate
```

Запустить тесты в контейнере:

```bash
docker compose run --rm analytics-methods npm test
```

Открыть в браузере:

- <http://localhost:3000>

## Deployment inventory

Real deployment addresses, host paths and runtime inventory are maintained exclusively
in `/var/www/PROJECTS.yml`. The commands above are portable local-development examples;
run application code, migrations and tests only inside containers.

Чтобы загрузить реальные данные из Yahoo Finance:

- открой приложение в браузере
- выбери `Yahoo Finance`
- укажи тикеры и период при необходимости
- нажми кнопку `Загрузить данные`

Примечание: Yahoo иногда отвечает `429 Too Many Requests`, тогда проект использует кэш, если он уже есть.

Для real-time потока прямо в браузере на JavaScript:

- используй блок `Live data для JS (WebSocket)`
- укажи symbol, например `btcusdt` или `ethusdt`
- нажми `Старт WebSocket`
- приложение подключится к Binance WebSocket и начнёт обновлять live price chart без перезагрузки страницы

Важно: это именно browser-side JS через WebSocket. Для акций такой real-time обычно требует отдельный платный провайдер/API.

Для вывода чистого JSON-анализа:

```bash
docker compose run --rm analytics-methods npm run analyze
```

## Доступы

Проект автоматически читает файл:

```bash
config/access.yml
```

Формат:

```yaml
database:
  host: ""
  port: "3306"
  username: "..."
  password: "..."
  name: "..."

marketApi:
  key: "..."
  provider: "alphavantage"

rapidApi:
  key: "..."
  host: "linkedin-data-api.p.rapidapi.com"
```

Для режима `market-api` используется поле `marketApi.key`.

## Структура

- `src/data.js` - демо-данные
- `src/stats.js` - статистические функции
- `src/analysis.js` - сборка результатов по методам
- `src/server.js` - простой HTTP сервер и API для статуса доступов
- `public/` - фронтенд с Chart.js визуализациями

## Примечание

Это учебный и демонстрационный проект. Сейчас расчёты делаются на демо-данных, а следующая естественная доработка, загрузка CSV/Excel и библиотечное вычислительное ядро для более академичной точности.
