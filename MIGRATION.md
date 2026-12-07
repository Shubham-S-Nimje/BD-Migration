# MariaDB to Amazon RDS Migration

## 1. Overview

| | |
|---|---|
| **Project** | BD-Migration |
| **From** | MariaDB 11.4.14 on Amazon EC2 |
| **To** | Amazon RDS for MariaDB 11.8.9 |
| **Method** | Export with `mariadb-dump`, then import |
| **Region** | ap-south-1 (Mumbai) |

**Goal:** Move the `it_roots` database from an EC2 server to Amazon RDS.

**Steps:** Export the database, import it into RDS, and check that the data is there.

## 2. Check the Source Database

The database `it_roots` runs on the EC2 instance. It has one table, `employees`, with 3 records.

![Source Database](screenshots/01-source-database.png)

## 3. Export the Database

On the EC2 instance, export the database to a SQL file:

```bash
sudo mariadb-dump --single-transaction --routines --triggers it_roots > it_roots_backup.sql
```

This creates the file `it_roots_backup.sql`.

![Database Export](screenshots/02-database-export.png)

## 4. Get the RDS Connection Details

The target RDS database is set up with these details (found in the AWS Console under **Connectivity & security**):

- **Instance:** it-roots-target
- **Endpoint:** it-roots-target.crsuga20gc40.ap-south-1.rds.amazonaws.com
- **Port:** 3306
- **Username:** admin

![Amazon RDS Connectivity Configuration](screenshots/03-rds-connectivity.png)

## 5. Import into RDS

Load the SQL file into the RDS database:

```bash
mariadb -h it-roots-target.crsuga20gc40.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p it_roots < it_roots_backup.sql
```

The import finished with no errors.

## 6. Check the Data on RDS

Connect to RDS and run:

```sql
USE it_roots;
SHOW TABLES;
SELECT * FROM employees;
```

The `employees` table and all 3 records are on RDS.

![RDS Data Verification](screenshots/04-rds-data-verification.png)

## 7. Result

| | |
|---|---|
| Database | `it_roots` |
| Table | `employees` |
| Records moved | 3 |
| Status | ✅ Successful |
