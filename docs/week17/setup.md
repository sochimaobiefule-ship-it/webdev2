# Setup & Local Deployment Guide

This guide explains how to set up the database, configure environment variables, build the packaged `.jar` file, and run the Inventory & Order Management app locally.

## 1. Requirements
Before running the project, make sure you have:
- **Java 21** (tested with JDK 21.0.8)
- **Maven Wrapper** (`.\mvnw.cmd` on Windows or `./mvnw` on Linux/macOS — already included in the repo)
- **MySQL 8.0** running locally on port **`3307`**
- **Port `8080`** free for the Spring Boot server

## 2. Database Setup (MySQL)
Log into MySQL as `root` (or an admin account) and run the three SQL scripts inside the `db/` folder in order:

1. `db/01_schema.sql` — creates the database (`webdev2_week8`) and all required tables (`users`, `user_profiles`, `products`, `customer_orders`, `order_items`, etc.).
2. `db/02_views.sql` — sets up the reporting views shared with INFOMAN1.
3. `db/03_access_control.sql` — creates the app user `'webdev2_app'@'localhost'` and grants only `SELECT`, `INSERT`, `UPDATE`, and `DELETE` (no `CREATE`, `ALTER`, or `DROP` privileges).

> **Note:** `src/main/resources/application.properties` uses `spring.jpa.hibernate.ddl-auto=validate`, so the app checks that the tables match the JPA entities on startup instead of modifying the schema.

## 3. Environment Variables
Do not hardcode passwords in `application.properties`. Check `.env.example` in the root folder to see the required variables:

| Variable | Example / Default | Purpose |
| :--- | :--- | :--- |
| `DB_URL` | `jdbc:mysql://localhost:3307/webdev2_week8?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true` | MySQL connection URL |
| `DB_USERNAME` | `webdev2_app` | Restricted MySQL user for runtime |
| `DB_PASSWORD` | *(your MySQL password)* | Password for `webdev2_app` |
| `APP_SEED_MANAGER_PASSWORD` | `DemoManager123!` | Password seeded for `manager_demo` |
| `APP_SEED_READER_PASSWORD` | `DemoReader123!` | Password seeded for `reader_demo` |
| `SERVER_PORT` | `8080` *(optional)* | Port where Tomcat runs |

In PowerShell, set these in your current terminal session before building or running the `.jar`:

```powershell
$env:DB_URL="jdbc:mysql://localhost:3307/webdev2_week8?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true"
$env:DB_USERNAME="webdev2_app"
$env:DB_PASSWORD="your_mysql_password"
$env:APP_SEED_MANAGER_PASSWORD="DemoManager123!"
$env:APP_SEED_READER_PASSWORD="DemoReader123!"
```
(If you open a new terminal window, remember to set these variables again or the app will fail to connect to MySQL.)

## 4. Building & Running the Packaged JAR
1. Run a clean build and execute all tests:

```powershell
.\mvnw.cmd clean verify
```
Once tests pass, Maven packages the executable file at target\webdev2-0.0.1-SNAPSHOT.jar.

2. Start the packaged application directly with java -jar:

```powershell
java -jar target\webdev2-0.0.1-SNAPSHOT.jar
```

3. Open http://localhost:8080 in your browser and sign in with manager_demo or reader_demo to verify the app is running.