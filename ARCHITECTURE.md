# Architecture & System Overview

## System Components

### 1. **Database Layer** (3 Tables)

**zaproslar (Delivery Requests)**
```sql
- id: Primary key
- yuk_ortish_joyi: Pickup location
- yuk_tushirish_joyi: Dropoff location
- yuklash_sanasi: Loading date/time
- created_at, updated_at: Timestamps
```

**malumotlar (Vehicle Data)**
```sql
- id: Primary key
- mashina_raqami: Vehicle registration number
- joriy_lokatsiya: Current location
- latitude, longitude: GPS coordinates
- created_at, updated_at: Timestamps
```

**agent_takliflari (Agent Suggestions)**
```sql
- id: Primary key
- zapros_id: Foreign key to zaproslar
- mashina_id: Foreign key to malumotlar
- zapros_yaratilgan_vaqti: Request creation time
- agent_taklif_bergan_vaqti: Recommendation time
- matching_score: 0-100 score
- created_at, updated_at: Timestamps
```

### 2. **Business Logic Layer**

#### VehicleMatchingAgent Service
The core AI engine that:
1. **Resolves Locations** - Converts location names to GPS coordinates
2. **Calculates Distances** - Uses Haversine formula for accurate distance
3. **Finds Nearest Vehicles** - Searches and sorts vehicles by distance
4. **Calculates Matching Score** - Determines match quality (0-100)
5. **Logs Recommendations** - Saves results with latency tracking

#### Matching Algorithm
```
Score = 100
Score -= (distance_km * 0.5)  // Penalty for distance
Score += 10 if loading_time is future
Result = max(0, Score)
```

### 3. **API Layer**

**DeliveryRequestController**
- GET `/api/delivery-requests` - List all requests
- POST `/api/delivery-requests` - Create and process request
- GET `/api/delivery-requests/{id}` - Get single request
- GET `/api/delivery-requests/statistics/overview` - Overall stats
- GET `/api/delivery-requests/statistics/daily` - Daily breakdown

**VehicleController**
- GET `/api/vehicles` - List all vehicles
- POST `/api/vehicles` - Add new vehicle
- GET `/api/vehicles/{id}` - Get vehicle details
- PUT `/api/vehicles/{id}` - Update vehicle info
- DELETE `/api/vehicles/{id}` - Remove vehicle
- GET `/api/vehicles/{id}/statistics` - Vehicle performance

### 4. **Request Generation**

**GenerateDeliveryRequests Command**
- Creates random requests from available locations
- Automatically processes each request through agent
- Logs recommendation results

**ScheduleDeliveryRequestsGenerator Command**
- Generates 17 requests/hour = 408/day
- Scheduled via Laravel scheduler
- Runs hourly without overlapping

### 5. **Web Interface**

Interactive dashboard at `/public/dashboard.html`:
- Real-time statistics
- Request creation form
- Bulk generation tool
- Performance metrics
- Responsive design

### 6. **Monitoring & Logging**

Tracks:
- **Latency** - Time from request creation to recommendation (ms)
- **Processing Rate** - % of requests with recommendations
- **Matching Scores** - Distribution of quality scores
- **Daily Metrics** - Trends over time

## Request Flow Diagram

```
User/System
    ↓
Create Request → zaproslar table
    ↓
VehicleMatchingAgent triggered
    ↓
1. Get location coordinates
2. Find nearest vehicles
3. Calculate matching score
4. Save recommendation
    ↓
agent_takliflari table (with latency)
    ↓
API Response to Client
    ↓
Dashboard Updates in Real-time
```

## Data Flow Example

### Request Creation
```json
POST /api/delivery-requests
{
  "yuk_ortish_joyi": "Ташкент",
  "yuk_tushirish_joyi": "Самарканд",
  "yuklash_sanasi": "2026-06-16T14:00:00"
}
```

### Agent Processing
1. Resolves "Ташкент" → {lat: 41.2995, lon: 69.2401}
2. Finds all vehicles
3. Calculates distances for each
4. Sorts by distance
5. Calculates matching scores
6. Saves recommendation with latency

### Response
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
    "agent_taklif_bergan_vaqti": "2026-06-16T10:00:00.125",
    "latency_ms": 125
  },
  "message": "Запрос обработан. Рекомендуется машина #3"
}
```

## Performance Characteristics

### Expected Metrics
- **Requests/Day**: 400+
- **Processing Latency**: 50-200ms
- **Matching Score Range**: 0-100
- **Average Score**: 75-85
- **Success Rate**: 95%+

### Scalability
- SQLite: up to 10,000 requests/day
- MySQL: 100,000+ requests/day
- PostgreSQL: 1,000,000+ requests/day

## Location Coordinate Database

21 Uzbek regions with pre-configured GPS coordinates:
- Ташкент (41.2995, 69.2401)
- Бухара (39.7746, 64.4161)
- Самарканд (39.6548, 66.9597)
- Фергона (40.3821, 71.7869)
- Андижан (40.7328, 72.6447)
- ... and 16 more regions

## Configuration Files

### Environment (.env)
```
APP_NAME="Vehicle Matching Agent"
APP_ENV=local
APP_DEBUG=true
DB_CONNECTION=sqlite
DB_DATABASE=database/database.sqlite
```

### Database (config/database.php)
- SQLite for development/testing
- MySQL/PostgreSQL for production

### App (config/app.php)
- Service providers
- Aliases
- Timezone: UTC
- Locale: en

## Deployment Options

### Option 1: Traditional Hosting
```bash
composer install
php artisan migrate
php artisan db:seed
php artisan serve
```

### Option 2: Docker
```bash
docker-compose up -d
# Service runs at http://localhost:8000
```

### Option 3: Cloud Platforms
- AWS Lambda + RDS
- Google Cloud Functions + Cloud SQL
- Azure Functions + Azure SQL
- Heroku

## Security Considerations

- CSRF protection on forms
- Input validation on all endpoints
- SQL injection prevention (Eloquent)
- Rate limiting on API
- CORS configuration
- Environment variables for secrets

## Future Enhancements

Phase 2:
- [ ] Real-time GPS tracking
- [ ] WebSocket notifications
- [ ] Machine learning optimization
- [ ] Route optimization
- [ ] Dynamic pricing
- [ ] Customer ratings
- [ ] Analytics dashboard
- [ ] Mobile app API

Phase 3:
- [ ] Multi-language support
- [ ] Payment integration
- [ ] Insurance support
- [ ] Compliance reporting
- [ ] Advanced analytics
- [ ] Custom matching rules

## Maintenance Tasks

Daily:
- Monitor logs
- Check latency trends
- Verify request generation

Weekly:
- Database optimization
- Performance analysis
- Update vehicle list

Monthly:
- Backup database
- Update location coordinates
- Review matching scores
- Optimize queries
