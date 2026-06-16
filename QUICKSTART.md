# Быстрый Старт - Vehicle Matching Agent

## Установка и Запуск (5 минут)

### 1. Установка зависимостей
```bash
composer install
```

### 2. Настройка окружения
```bash
cp .env.example .env
php artisan key:generate
```

### 3. Создание и заполнение БД
```bash
touch database/database.sqlite
php artisan migrate
php artisan db:seed
```

### 4. Запуск сервера
```bash
php artisan serve
```

Приложение доступно на: **http://localhost:8000**

## Использование

### Веб-Интерфейс (Рекомендуется)
Откройте браузер и перейдите на:
```
http://localhost:8000/public/dashboard.html
```

На этой странице вы можете:
- Просмотреть статистику системы
- Создавать новые запросы на доставку
- Генерировать множество запросов сразу
- Видеть рекомендации агента в реальном времени

### Командная строка

#### Создать 1 запрос
```bash
php artisan delivery:generate-requests --count=1
```

#### Создать 100 запросов
```bash
php artisan delivery:generate-requests --count=100
```

#### Создать 400+ запросов (суточная норма)
```bash
php artisan delivery:generate-requests --count=400
```

### API Запросы

#### Создать новый запрос
```bash
curl -X POST http://localhost:8000/api/delivery-requests \
  -H "Content-Type: application/json" \
  -d '{
    "yuk_ortish_joyi": "Ташкент",
    "yuk_tushirish_joyi": "Самарканд",
    "yuklash_sanasi": "2026-06-16T14:00:00"
  }'
```

#### Получить все запросы
```bash
curl http://localhost:8000/api/delivery-requests
```

#### Получить статистику
```bash
curl http://localhost:8000/api/delivery-requests/statistics/overview
```

#### Получить список автомобилей
```bash
curl http://localhost:8000/api/vehicles
```

#### Создать новое ТС
```bash
curl -X POST http://localhost:8000/api/vehicles \
  -H "Content-Type: application/json" \
  -d '{
    "mashina_raqami": "UZ-21-AB-120",
    "joriy_lokatsiya": "Ташкент",
    "latitude": 41.2995,
    "longitude": 69.2401
  }'
```

## Примеры Результатов

### Создание запроса
```json
{
  "zapros": {
    "id": 1,
    "yuk_ortish_joyi": "Ташкент",
    "yuk_tushirish_joyi": "Самарканд",
    "yuklash_sanasi": "2026-06-16T14:00:00",
    "created_at": "2026-06-16T10:00:00",
    "updated_at": "2026-06-16T10:00:00"
  },
  "suggestion": {
    "id": 1,
    "zapros_id": 1,
    "mashina_id": 3,
    "matching_score": 92,
    "zapros_yaratilgan_vaqti": "2026-06-16T10:00:00",
    "agent_taklif_bergan_vaqti": "2026-06-16T10:00:00.125"
  },
  "message": "Запрос обработан. Рекомендуется машина #3"
}
```

### Статистика
```json
{
  "total_requests": 150,
  "processed_requests": 145,
  "unprocessed_requests": 5,
  "processing_rate": 96.67,
  "average_latency_ms": 125.45,
  "average_matching_score": 87.3
}
```

## Архитектура Системы

```
┌─────────────────────────────────────────────────────┐
│         Веб-Интерфейс (dashboard.html)              │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP
┌──────────────────────▼──────────────────────────────┐
│            API Controllers                           │
│  - DeliveryRequestController                         │
│  - VehicleController                                 │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│        VehicleMatchingAgent (AI Service)             │
│  1. Определяет координаты места погрузки             │
│  2. Находит ближайшие ТС                            │
│  3. Рассчитывает оценку совпадения                  │
│  4. Логирует результаты                             │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│            Database (SQLite)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │  zaproslar   │  │ malumotlar    │  │agent_takli │ │
│  │  (Requests)  │  │  (Vehicles)   │  │ flari      │ │
│  └──────────────┘  └──────────────┘  └────────────┘ │
└─────────────────────────────────────────────────────┘
```

## Известные Локации

Система поддерживает следующие локации:
- Ташкент
- Бухара
- Самарканд
- Фергона
- Андижан
- Наманган
- Навои
- Хорезм
- Каракалпакстан
- И их области

## Планировщик Задач (Опционально)

Для автоматического создания 400+ запросов в день, используйте планировщик:

```bash
# Запустить в отдельном терминале
while true; do php artisan schedule:run; sleep 60; done
```

Или используйте cron (Linux/Mac):
```bash
* * * * * cd /path/to/project && php artisan schedule:run >> /dev/null 2>&1
```

## Отладка

### Включить режим отладки
В файле `.env` установите:
```
APP_DEBUG=true
```

### Просмотреть логи
```bash
tail -f storage/logs/laravel.log
```

### Проверить базу данных
```bash
php artisan tinker
> DB::table('zaproslar')->count()
> DB::table('agent_takliflari')->avg('matching_score')
```

## Что Дальше?

- [ ] Запустить систему
- [ ] Создать первый запрос через веб-интерфейс
- [ ] Создать 100+ запросов
- [ ] Проверить статистику
- [ ] Добавить свои локации
- [ ] Расширить функциональность агента
- [ ] Интегрировать реальные GPS данные

## Помощь

Для подробной информации см. [README.md](README.md)
