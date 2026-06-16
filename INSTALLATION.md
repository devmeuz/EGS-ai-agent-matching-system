# Installation & Setup Guide

## Prerequisites

### System Requirements
- **OS**: Windows, macOS, or Linux
- **PHP**: 8.1 or higher
- **Composer**: Latest version
- **SQLite**: (included with PHP) or MySQL/PostgreSQL

### Software to Install
1. [PHP 8.1+](https://www.php.net/downloads)
2. [Composer](https://getcomposer.org/download/)
3. [Git](https://git-scm.com/) (optional, for version control)

## Installation Methods

### Method 1: Manual Setup (Recommended for Development)

#### Step 1: Navigate to Project Directory
```bash
cd c:\Users\user\Desktop\app
```

#### Step 2: Install Dependencies
```bash
composer install
```

This installs all PHP packages defined in `composer.json`

#### Step 3: Configure Environment
```bash
cp .env.example .env
```

Edit `.env` if needed (defaults are fine for local development)

#### Step 4: Generate Application Key
```bash
php artisan key:generate
```

This creates a unique encryption key for the application

#### Step 5: Create Database
```bash
touch database/database.sqlite
```

Or on Windows PowerShell:
```powershell
New-Item -Path database -Name database.sqlite -ItemType File
```

#### Step 6: Run Migrations
```bash
php artisan migrate
```

This creates the three database tables (zaproslar, malumotlar, agent_takliflari)

#### Step 7: Seed Sample Data
```bash
php artisan db:seed
```

This adds 20 test vehicles to the database

#### Step 8: Start Development Server
```bash
php artisan serve
```

The application is now available at: **http://localhost:8000**

### Method 2: Docker Setup (Easiest)

#### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

#### Steps
```bash
# Navigate to project
cd c:\Users\user\Desktop\app

# Build and start containers
docker-compose up -d

# Wait 30 seconds for setup
# Access at: http://localhost:8000
```

#### Verify Installation
```bash
# Check container status
docker-compose ps

# View logs
docker-compose logs app

# Stop services
docker-compose down
```

### Method 3: Using WSL2 on Windows

If you're on Windows 10/11 with WSL2:

```bash
# Inside WSL2 terminal
cd /mnt/c/Users/user/Desktop/app
composer install
php artisan migrate
php artisan db:seed
php artisan serve --host=0.0.0.0
```

Access at: http://localhost:8000

## Verification Steps

### 1. Check Installation
```bash
php -v                          # Verify PHP version
composer --version              # Verify Composer
php artisan --version           # Verify Laravel
```

### 2. Test Database Connection
```bash
php artisan tinker
> DB::connection()->getPdo();   # Should not error
> exit
```

### 3. Create Test Request
```bash
php artisan delivery:generate-requests --count=1
```

### 4. Check Web Interface
Visit: http://localhost:8000/public/dashboard.html

You should see:
- Statistics cards
- Request creation form
- Bulk generation button

### 5. Test API
```bash
curl http://localhost:8000/api/delivery-requests
```

Should return JSON with request data

## Troubleshooting

### Issue: "composer not found"
**Solution**: Install Composer or add to PATH
```bash
# On Windows, download from https://getcomposer.org/Composer-Setup.exe
# Or use PHP to run installer
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
```

### Issue: "php not found" or "wrong version"
**Solution**: Verify PHP installation
```bash
# Check PHP installations
where php              # Windows
which php             # Mac/Linux

# Update PATH if needed
setx PATH "%PATH%;C:\php81"  # Windows
```

### Issue: "database.sqlite: permission denied"
**Solution**: Fix file permissions
```bash
# On Windows (run as admin)
icacls "database\database.sqlite" /grant Everyone:F

# On Mac/Linux
chmod 666 database/database.sqlite
chmod 777 database
```

### Issue: "CORS error" when accessing from different port
**Solution**: Update your request headers
```javascript
fetch('http://localhost:8000/api/delivery-requests', {
  headers: {
    'Accept': 'application/json',
    'Content-Type': 'application/json'
  }
})
```

### Issue: "Port 8000 already in use"
**Solution**: Use different port
```bash
php artisan serve --port=8001
```

### Issue: Database migration fails
**Solution**: Reset and re-run
```bash
php artisan migrate:reset
php artisan migrate
php artisan db:seed
```

## Post-Installation

### 1. Access Web Dashboard
```
http://localhost:8000/public/dashboard.html
```

### 2. Generate Sample Requests
```bash
php artisan delivery:generate-requests --count=100
```

### 3. Monitor the System
```bash
# Watch logs in real-time
tail -f storage/logs/laravel.log
```

### 4. Configure Scheduler (Optional)
For automatic 400+ daily requests:

**Option A: Windows Task Scheduler**
```batch
@echo off
cd C:\Users\user\Desktop\app
php artisan schedule:run >> nul 2>&1
```
Schedule this script to run every minute

**Option B: Linux Cron**
```bash
* * * * * cd /path/to/app && php artisan schedule:run >> /dev/null 2>&1
```

**Option C: Manual**
```bash
# Run whenever needed
php artisan delivery:schedule-generator
```

## Project Structure

```
app/
├── Console/Commands/          # CLI commands
├── Exceptions/                # Error handling
├── Http/
│   ├── Controllers/           # API controllers
│   └── Middleware/            # HTTP middleware
├── Models/                    # Database models
└── Services/                  # Business logic (AI agent)

database/
├── database.sqlite           # SQLite database (auto-created)
├── migrations/               # Schema definitions
└── seeders/                  # Sample data

public/
├── index.php                 # Entry point
└── dashboard.html            # Web interface

routes/
├── api.php                   # API routes
└── console.php               # CLI routes

config/
├── app.php                   # Application config
└── database.php              # Database config

storage/
└── logs/                     # Application logs
```

## Common Commands

```bash
# Development
php artisan serve                               # Start server
php artisan tinker                              # Interactive shell

# Database
php artisan migrate                             # Run migrations
php artisan migrate:rollback                    # Undo migrations
php artisan db:seed                             # Seed data
php artisan migrate:fresh --seed                # Reset all

# Requests
php artisan delivery:generate-requests --count=1     # Create 1 request
php artisan delivery:generate-requests --count=400   # Create 400 requests
php artisan delivery:schedule-generator              # Run scheduler

# Utilities
php artisan clear-compiled                      # Clear cache
php artisan config:cache                        # Cache config
php artisan config:clear                        # Clear config cache
php artisan logs:clear                          # Clear logs

# Testing
./vendor/bin/phpunit                            # Run tests
./vendor/bin/phpunit --filter VehicleMatching   # Run specific test
```

## Next Steps

1. ✅ **Installation Complete** - System is ready
2. 📊 **Create Test Requests** - Use dashboard or CLI
3. 🔍 **Monitor Performance** - Check statistics and latency
4. 📝 **Review Documentation** - Read README.md and ARCHITECTURE.md
5. 🚀 **Deploy** - Use Docker or cloud platform
6. 📈 **Scale** - Add more vehicles, optimize queries
7. 🔧 **Customize** - Modify matching algorithm, add features

## Getting Help

### Documentation Files
- `README.md` - Complete system documentation
- `QUICKSTART.md` - Quick setup guide
- `ARCHITECTURE.md` - System design and architecture
- `TESTING.md` - Testing procedures
- `.github/copilot-instructions.md` - Development guidelines

### API Reference
- `Vehicle_Matching_Agent.postman_collection.json` - Import into Postman

### Logs & Debugging
- `storage/logs/laravel.log` - Application logs
- Web dashboard - Real-time statistics
- CLI tinker - Direct database access

## Performance Tips

1. **Optimize Queries**
   ```bash
   php artisan config:cache
   ```

2. **Monitor Database**
   ```bash
   php artisan tinker
   > DB::enableQueryLog()
   > // ... run code
   > dd(DB::getQueryLog())
   ```

3. **Clear Cache**
   ```bash
   php artisan cache:clear
   php artisan config:clear
   ```

4. **Use Indexing**
   - Database already has optimized schema
   - Consider adding indexes for custom queries

## System Requirements Summary

| Component | Requirement |
|-----------|------------|
| PHP | 8.1+ |
| Composer | Latest |
| Database | SQLite (included) or MySQL/PostgreSQL |
| RAM | 512 MB minimum |
| Disk | 500 MB for app + 500 MB for database |
| OS | Windows 10+, macOS 10.14+, Ubuntu 18.04+ |

## Support & Updates

- Check GitHub for latest code
- Review logs for errors
- Monitor performance metrics
- Test regularly with sample data
- Keep PHP and Composer updated

---

**Installation complete! Your Vehicle Matching Agent system is ready to use.**
