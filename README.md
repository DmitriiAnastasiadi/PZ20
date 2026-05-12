# PZ4: Мониторинг приложения на Go с Prometheus и Grafana

## Архитектура

- **HTTP Service**: Приложение на Go предоставляет REST API для проверки здоровья и получения информации о студенте.
- **Metrics**: Приложение экспортирует Prometheus-метрики через endpoint `/metrics`.
- **Prometheus**: Собирает метрики с Go-приложения.
- **Grafana**: Визуализирует метрики из Prometheus.

## Структура проекта

```
pz4-monitoring/
├── cmd/server/main.go
├── internal/
│   ├── httpapi/
│   │   ├── handler.go
│   │   ├── middleware.go
│   │   └── response_writer.go
│   ├── metrics/
│   │   └── metrics.go
│   └── student/
│       ├── model.go
│       └── repo.go
├── monitoring/
│   └── prometheus.yml
├── go.mod
└── README.md
```

## Установка зависимостей

```powershell
cd "c:\Users\dimma\Desktop\ПИШ\2 СЕМ\Технологии создания ПО\PZ20"
go mod tidy
```

## Запуск сервиса

```powershell
go run ./cmd/server
```

Сервис запускается на порту `8080`.

## Быстрая проверка работоспособности

### 1. Проверка здоровья сервиса

```powershell
curl http://localhost:8080/health
```

### 2. Получение информации о студенте

```powershell
curl http://localhost:8080/students/1
```

### 3. Тест невалидного ID

```powershell
curl http://localhost:8080/students/abc
```

### 4. Тест отсутствующего студента

```powershell
curl http://localhost:8080/students/999
```

### 5. Просмотр метрик

```powershell
curl http://localhost:8080/metrics
```

#### Описание ключевых метрик

- `app_http_requests_total` — общее число HTTP-запросов.
- `app_http_errors_total` — число HTTP-ошибок с лейблами `method`, `path`, `status_code`.
- `app_http_request_duration_seconds` — распределение времени обработки запросов.

## Prometheus

Файл конфигурации `monitoring/prometheus.yml` добавляет задачу сбора для Go-приложения и самого Prometheus.

```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: "go_app"
    static_configs:
      - targets: ["host.docker.internal:8080"]

  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]
```

> Если Prometheus запущен в Docker, доступ к хосту обычно идёт через `host.docker.internal`.

## Настройка Grafana

1. Откройте Grafana на `http://localhost:3000`.
2. Перейдите в Data sources.
3. Добавьте источник данных Prometheus.
4. Укажите URL: `http://localhost:9090`.
5. Сохраните источник.

## Базовые панели Grafana

- Общее число запросов: `sum(app_http_requests_total)`
- Число ошибок: `sum(app_http_errors_total)`
- Запросы по маршрутам: `sum by (path) (app_http_requests_total)`
- Средняя длительность обработки:
  `sum(rate(app_http_request_duration_seconds_sum[1m])) / sum(rate(app_http_request_duration_seconds_count[1m]))`
- Ошибки по коду ответа: `sum by (status_code) (app_http_errors_total)`

## Генерация данных для графиков

```powershell
1..20 | ForEach-Object { curl http://localhost:8080/health }
1..15 | ForEach-Object { curl http://localhost:8080/students/1 }
1..5  | ForEach-Object { curl http://localhost:8080/students/999 }
```
## Панели Grafana и Prometheus

![](misc/протетеус%20с%20данными.png)
![](misc/графана%20с%20данными.png)
![](misc/графана%20с%20панелью.png)

## Контрольные вопросы

1. Что такое метрики приложения?
   - Метрики приложения — это числовые показатели, описывающие состояние и поведение сервиса во времени: количество запросов, число ошибок, задержки, использование ресурсов.
2. Чем метрики отличаются от логов?
   - Логи фиксируют конкретные события и детали отдельных случаев, а метрики дают агрегированный обзор работы системы и позволяют видеть тренды, нагрузку и аномалии.
3. Какую роль выполняет Prometheus?
   - Prometheus регулярно опрашивает HTTP-эндпоинты приложений, собирает метрики и сохраняет их как временные ряды для последующего анализа и визуализации.
4. Что такое scraping в Prometheus?
   - Scraping — это процесс, когда Prometheus периодически делает HTTP-запросы к цели (`target`) и считывает её метрики по заданному `/metrics`.
5. Зачем приложению маршрут `/metrics`?
   - `/metrics` нужен для экспонирования текущих значений метрик в формате, который Prometheus может считать и сохранить.
6. Что делает `promhttp.Handler()`?
   - `promhttp.Handler()` создаёт HTTP-обработчик, который отдаёт все зарегистрированные Prometheus-метрики в текстовом формате.
7. Для чего нужна Grafana?
   - Grafana подключается к Prometheus как источник данных и строит визуальные панели, дашборды и графики по метрикам.
8. Какие три основные метрики реализованы в этой работе?
   - `app_http_requests_total`, `app_http_errors_total` и `app_http_request_duration_seconds`.
9. Что показывает histogram?
   - Histogram показывает распределение значений, например времени ответа, по диапазонам (bucket) и позволяет оценить среднее, медленные запросы и поведение задержек.
10. Почему мониторинг важен для сопровождения backend-приложений?
   - Мониторинг позволяет быстро увидеть рост ошибок, падение производительности и изменение нагрузки, что помогает находить и исправлять проблемы до серьёзных инцидентов.
