# Supabase PostgreSQL Setup Guide

## Step 1: Get Supabase Credentials

1. Go to [https://supabase.com/dashboard](https://supabase.com/dashboard)
2. Select your project or create a new one
3. Go to **Settings** → **Database**
4. Find the **Connection String** section
5. Copy these values:
   - **Host**: `db.xxxxxxxxxxxxx.supabase.co`
   - **Database**: `postgres`
   - **Port**: `5432`
   - **User**: `postgres`
   - **Password**: Your database password

## Step 2: Enable PostgreSQL Extension in XAMPP (Windows)

1. Open `C:\xampp\php\php.ini` in a text editor
2. Find and uncomment these lines (remove the `;`):
   ```ini
   extension=pdo_pgsql
   extension=pgsql
   ```
3. Save and restart Apache in XAMPP Control Panel

## Step 3: Update .env File

Your `.env` file has been updated with these values. **Replace with your actual Supabase credentials:**

```bash
DB_CONNECTION=pgsql
DB_HOST=your-project.supabase.co
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=your-supabase-password
DB_SSLMODE=require
```

**Example with real values:**
```bash
DB_CONNECTION=pgsql
DB_HOST=db.abcdefghijklmnop.supabase.co
DB_PORT=5432
DB_DATABASE=postgres
DB_USERNAME=postgres
DB_PASSWORD=YourSup3rS3cr3tP@ssw0rd
DB_SSLMODE=require
```

## Step 4: Import PostgreSQL Schema to Supabase

### Option A: Using Supabase SQL Editor (Recommended)

1. Go to your Supabase Dashboard
2. Click **SQL Editor** in the left sidebar
3. Click **New query**
4. Open `database/schema_postgres.sql` in a text editor
5. Copy the entire content
6. Paste into Supabase SQL Editor
7. Click **Run** or press `Ctrl+Enter`

### Option B: Using psql Command Line

```powershell
# Install PostgreSQL client if not already installed
# Download from: https://www.postgresql.org/download/windows/

# Connect and import
psql "postgresql://postgres:YOUR_PASSWORD@db.xxxxx.supabase.co:5432/postgres?sslmode=require" < database\schema_postgres.sql
```

### Option C: Using pgAdmin

1. Download and install [pgAdmin](https://www.pgadmin.org/download/)
2. Add new server with your Supabase credentials
3. Right-click on your database → **Query Tool**
4. Open and execute `database/schema_postgres.sql`

## Step 5: Clear Laravel Cache and Test Connection

```powershell
# Clear all caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear

# Test database connection
php artisan tinker
```

In Tinker, run:
```php
DB::connection()->getPdo();
// Should return PDO object without errors

DB::table('tusers')->count();
// Should return 0 (or number of users)

exit
```

## Step 6: Restart Laravel Server

```powershell
# Stop current server (Ctrl+C)
# Start again
php artisan serve
```

Visit: http://127.0.0.1:8000

## Key Differences: MySQL vs PostgreSQL

| Feature | MySQL | PostgreSQL |
|---------|-------|------------|
| Auto Increment | `AUTO_INCREMENT` | `SERIAL` |
| ENUM Types | `ENUM('A','B')` | `CREATE TYPE` |
| Backticks | Uses backticks | No backticks |
| String Concat | `CONCAT()` | `||` operator |
| UPDATE Trigger | `ON UPDATE CURRENT_TIMESTAMP` | Trigger function |
| Case Sensitive | No | Yes (for names) |

## Troubleshooting

### Error: "could not find driver"
- Enable `pdo_pgsql` and `pgsql` extensions in `php.ini`
- Restart Apache

### Error: "SSL connection required"
- Add `DB_SSLMODE=require` to `.env`

### Error: "Connection refused"
- Check Supabase host and credentials
- Verify your IP is not blocked by Supabase firewall
- Check if port 5432 is open

### Error: "FATAL: password authentication failed"
- Double-check your password in `.env`
- Reset password in Supabase Dashboard if needed

### Error: "relation does not exist"
- Schema not imported yet
- Run `schema_postgres.sql` in Supabase SQL Editor

## Verify Setup

Run this command to test:
```powershell
php artisan migrate:status
```

If you see migration table errors, that's OK - you're using direct SQL schema instead of migrations.

Test database queries:
```powershell
php artisan tinker

# Test queries
DB::table('tcertificate_types')->get();
DB::table('tusers')->count();
```

## Next Steps

1. ✅ Update `.env` with real Supabase credentials
2. ✅ Enable PostgreSQL extensions in `php.ini`
3. ✅ Import `schema_postgres.sql` to Supabase
4. ✅ Clear Laravel cache
5. ✅ Test connection
6. ✅ Restart server

Your app should now be connected to Supabase!
