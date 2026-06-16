# AI Agent Automatic Vehicle Matching System

Система автоматического подбора транспортных средств для запросов на доставку груза с использованием AI агента.

## Описание

Это Laravel-приложение, которое автоматически генерирует запросы на доставку груза и рекомендует подходящие транспортные средства на основе их местоположения и доступности.

## Основные компоненты

### 1. **Таблица Запросов (zaproslar)**
Содержит все запросы на доставку груза:
- `id` - Уникальный идентификатор
- `yuk_ortish_joyi` - Место погрузки
- `yuk_tushirish_joyi` - Место разгрузки
- `yuklash_sanasi` - Дата и время загрузки
- `created_at`, `updated_at` - Временные метки

### 2. **Таблица Данных о ТС (malumotlar)**
Информация о транспортных средствах:
- `id` - Уникальный идентификатор
- `mashina_raqami` - Номер транспортного средства
- `joriy_lokatsiya` - Текущее местоположение
- `latitude`, `longitude` - GPS координаты
- `created_at`, `updated_at` - Временные метки

### 3. **Таблица Рекомендаций Агента (agent_takliflari)**
Логирование рекомендаций агента:
- `id` - Уникальный идентификатор
- `zapros_id` - Связь на запрос
- `mashina_id` - Связь на транспортное средство
- `zapros_yaratilgan_vaqti` - Время создания запроса
- `agent_taklif_bergan_vaqti` - Время выдачи рекомендации
- `matching_score` - Оценка совпадения (0-100)
- `created_at`, `updated_at` - Временные метки

## Установка

### Требования
- PHP 8.1+
- Composer
- SQLite (или другая БД)

### Шаги установки

1. **Установка зависимостей**
```bash
composer install
```

2. **Копирование файла конфигурации**
```bash
cp .env.example .env
```

3. **Генерация ключа приложения**
```bash
php artisan key:generate
```

4. **Создание базы данных**
```bash
touch database/database.sqlite
```

5. **Запуск миграций**
```bash
php artisan migrate
```

6. **Заполнение базы тестовыми данными**
```bash
php artisan db:seed
```

## Использование

### Запуск приложения

```bash
php artisan serve
```

Приложение будет доступно на http://localhost:8000

### Команды Artisan

#### Генерирование одного запроса
```bash
php artisan delivery:generate-requests --count=1
```

#### Генерирование 400+ запросов (суточная норма)
```bash
php artisan delivery:generate-requests --count=400
```

#### Автоматический планировщик
```bash
php artisan delivery:schedule-generator
```

## API Endpoints

### Запросы на доставку

#### Получить все запросы
```http
GET /api/delivery-requests
```

**Ответ:**
```json
{
  "data": [
    {
      "id": 1,
      "yuk_ortish_joyi": "Ташкент",
      "yuk_tushirish_joyi": "Самарканд",
      "yuklash_sanasi": "2026-06-16T10:30:00",
      "created_at": "2026-06-16T10:00:00",
      "updated_at": "2026-06-16T10:00:00"
    }
  ],
  "links": {...},
  "meta": {...}
}
```

#### Создать новый запрос
```http
POST /api/delivery-requests
Content-Type: application/json

{
  "yuk_ortish_joyi": "Ташкент",
  "yuk_tushirish_joyi": "Бухара",
  "yuklash_sanasi": "2026-06-16T14:00:00"
}
```

**Ответ:**
```json
{
  "zapros": {
    "id": 1,
    "yuk_ortish_joyi": "Ташкент",
    "yuk_tushirish_joyi": "Бухара",
    "yuklash_sanasi": "2026-06-16T14:00:00",
    "created_at": "2026-06-16T10:00:00",
    "updated_at": "2026-06-16T10:00:00"
  },
  "suggestion": {
    "id": 1,
    "zapros_id": 1,
    "mashina_id": 5,
    "zapros_yaratilgan_vaqti": "2026-06-16T10:00:00",
    "agent_taklif_bergan_vaqti": "2026-06-16T10:00:01",
    "matching_score": 95
  },
  "message": "Запрос обработан. Рекомендуется машина #5"
}
```

#### Получить запрос с рекомендациями
```http
GET /api/delivery-requests/{id}
```

#### Статистика по запросам
```http
GET /api/delivery-requests/statistics/overview
```

**Ответ:**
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

#### Ежедневная статистика
```http
GET /api/delivery-requests/statistics/daily?days=7
```

### Транспортные средства

#### Получить все ТС
```http
GET /api/vehicles
```

#### Создать новое ТС
```http
POST /api/vehicles
Content-Type: application/json

{
  "mashina_raqami": "UZ-21-AB-120",
  "joriy_lokatsiya": "Ташкент",
  "latitude": 41.2995,
  "longitude": 69.2401
}
```

#### Получить ТС с историей рекомендаций
```http
GET /api/vehicles/{id}
```

#### Обновить информацию о ТС
```http
PUT /api/vehicles/{id}
Content-Type: application/json

{
  "joriy_lokatsiya": "Самарканд",
  "latitude": 39.6548,
  "longitude": 66.9597
}
```

#### Удалить ТС
```http
DELETE /api/vehicles/{id}
```

#### Статистика по ТС
```http
GET /api/vehicles/{id}/statistics
```

## AI Agent Логика Подбора

### Алгоритм Matching

1. **Определение координат места погрузки**
   - Поиск в базе координат известных локаций
   - Парсинг GPS координат из текста (если есть)
   - Использование координат Ташкента по умолчанию

2. **Поиск ближайших ТС**
   - Вычисление расстояния до всех доступных ТС
   - Сортировка по расстоянию (формула Хаверсина)
   - Выбор топ-10 ближайших

3. **Расчет оценки совпадения (0-100)**
   - Базовая оценка: 100
   - Штраф за расстояние: -0.5% за км
   - Бонус за доступность времени: +10%
   - Финальная оценка: max(0, score)

4. **Логирование результатов**
   - Сохранение в `agent_takliflari`
   - Отслеживание latency (время обработки)
   - Сохранение оценки совпадения

### Мониторинг Производительности

Система отслеживает:
- **Количество запросов**: 400+ в день
- **Время обработки (latency)**: в миллисекундах
- **Оценка совпадения**: 0-100
- **Процент обработанных запросов**: % запросов с рекомендациями

## Примеры Использования

### Python Script для массового создания запросов

```python
import requests
import json
from datetime import datetime, timedelta
import random

API_BASE = "http://localhost:8000/api"
LOCATIONS = [
    "Ташкент", "Бухара", "Самарканд", "Фергона", 
    "Андижан", "Наманган", "Навои", "Хорезм"
]

def create_request():
    data = {
        "yuk_ortish_joyi": random.choice(LOCATIONS),
        "yuk_tushirish_joyi": random.choice(LOCATIONS),
        "yuklash_sanasi": (datetime.now() + timedelta(minutes=random.randint(5, 480))).isoformat()
    }
    
    response = requests.post(f"{API_BASE}/delivery-requests", json=data)
    return response.json()

# Создать 10 запросов
for i in range(10):
    result = create_request()
    print(f"Request #{result['zapros']['id']} created with suggestion score: {result['suggestion']['matching_score']}")
```

### Получение статистики

```bash
curl http://localhost:8000/api/delivery-requests/statistics/overview
```

```bash
curl http://localhost:8000/api/delivery-requests/statistics/daily?days=7
```

## Структура Проекта

```
app/
├── Console/
│   └── Commands/
│       ├── GenerateDeliveryRequests.php
│       └── ScheduleDeliveryRequestsGenerator.php
├── Http/
│   └── Controllers/
│       ├── DeliveryRequestController.php
│       └── VehicleController.php
├── Models/
│   ├── Zaproslar.php
│   ├── Malumotlar.php
│   └── AgentTakliflari.php
└── Services/
    └── VehicleMatchingAgent.php

database/
├── migrations/
│   ├── 2026_06_16_000001_create_zaproslar_table.php
│   ├── 2026_06_16_000002_create_malumotlar_table.php
│   └── 2026_06_16_000003_create_agent_takliflari_table.php
└── seeders/
    ├── VehicleSeeder.php
    └── DatabaseSeeder.php

routes/
└── api.php
```

## Интеграция с Планировщиком

Для автоматического создания 400+ запросов в день, добавьте в `app/Console/Kernel.php`:

```php
protected function schedule(Schedule $schedule)
{
    // Генерировать 17 запросов каждый час
    $schedule->command('delivery:schedule-generator')->hourly();
}
```

## Планы Развития

- [x] Базовая структура БД
- [x] AI агент для подбора ТС
- [x] API endpoints
- [x] Логирование рекомендаций
- [x] Расчет latency
- [ ] Машинное обучение для оптимизации подбора
- [ ] Web UI для мониторинга
- [ ] WebSocket для real-time обновлений
- [ ] Интеграция с GPS трекингом
- [ ] Push уведомления водителям
- [ ] Кэширование часто запрашиваемых данных


