# Testing Guide - Vehicle Matching Agent

## Running Tests

### Using PHPUnit

```bash
./vendor/bin/phpunit
```

### Running Specific Test Suite

```bash
./vendor/bin/phpunit tests/Feature/VehicleMatchingTest.php
```

## Manual Testing

### 1. Create Test Requests

```bash
php artisan delivery:generate-requests --count=10
```

### 2. Verify Database

```bash
php artisan tinker
> DB::table('zaproslar')->count()
> DB::table('malumotlar')->count()
> DB::table('agent_takliflari')->count()
```

### 3. Check Statistics

```bash
curl http://localhost:8000/api/delivery-requests/statistics/overview
```

### 4. Verify Vehicle Matching

```bash
curl -X POST http://localhost:8000/api/delivery-requests \
  -H "Content-Type: application/json" \
  -d '{
    "yuk_ortish_joyi": "Ташкент",
    "yuk_tushirish_joyi": "Самарканд",
    "yuklash_sanasi": "2026-06-16T14:00:00"
  }' | jq
```

### 5. Check Logs

```bash
tail -f storage/logs/laravel.log
```

## Performance Testing

### Load Testing with Apache Bench

```bash
# Test creating requests
ab -n 100 -c 10 -m POST \
  -H "Content-Type: application/json" \
  -d '{"yuk_ortish_joyi":"Ташкент","yuk_tushirish_joyi":"Самарканд","yuklash_sanasi":"2026-06-16T14:00:00"}' \
  http://localhost:8000/api/delivery-requests
```

### Load Testing with Apache Bench (GET)

```bash
ab -n 1000 -c 50 http://localhost:8000/api/delivery-requests
```

## Integration Testing

### Test Full Workflow

1. Create requests
2. Verify they were processed by agent
3. Check matching scores
4. Verify latency values
5. Review statistics

### Example Test Script

```bash
#!/bin/bash

# Create 100 requests
echo "Creating 100 requests..."
php artisan delivery:generate-requests --count=100

# Wait for processing
sleep 2

# Get statistics
echo "Final Statistics:"
curl -s http://localhost:8000/api/delivery-requests/statistics/overview | jq

# Check database records
echo "Database Records:"
php artisan tinker << EOF
echo "Total Requests: " . DB::table('zaproslar')->count() . "\n";
echo "Processed Requests: " . DB::table('agent_takliflari')->count() . "\n";
echo "Average Latency: " . DB::table('agent_takliflari')->avg('agent_taklif_bergan_vaqti') . "ms\n";
echo "Average Score: " . DB::table('agent_takliflari')->avg('matching_score') . "/100\n";
EOF
```

## Debugging

### Enable Query Logging

```php
DB::enableQueryLog();
// ... your code
dd(DB::getQueryLog());
```

### Check Agent Performance

```bash
php artisan tinker
> AgentTakliflari::with('zapros', 'mashina')->latest()->limit(10)->get();
```

### Monitor Latency

```bash
php artisan tinker
> AgentTakliflari::all()->map(fn($s) => ['id' => $s->id, 'latency' => $s->getLatency()])->all();
```

## Expected Results

### Successful Request Creation
- Total requests increase
- Processing rate > 90%
- Average latency < 500ms
- Average score > 70/100

### Daily Performance
- 400+ requests per day
- Consistent processing rate
- Stable latency
- Improving scores over time

## Troubleshooting

### No matching vehicles found
- Check vehicles are seeded: `php artisan db:seed`
- Verify vehicle locations are defined
- Check GPS coordinates are valid

### High latency
- Check database performance
- Review logs for errors
- Reduce number of vehicles to search

### Low matching scores
- Adjust matching algorithm weights
- Update location coordinate database
- Add more vehicles to pool

## CI/CD Testing

### GitHub Actions Example

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v2
    
    - name: Setup PHP
      uses: shivammathur/setup-php@v2
      with:
        php-version: 8.1
    
    - name: Install dependencies
      run: composer install
    
    - name: Setup .env
      run: cp .env.example .env && php artisan key:generate
    
    - name: Create database
      run: touch database/database.sqlite
    
    - name: Run migrations
      run: php artisan migrate --force
    
    - name: Run tests
      run: ./vendor/bin/phpunit
```
