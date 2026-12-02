# Week 17 Release Checkpoint

- **Student Name:** OBIEFULE DECLAN
- **Student ID:** 2510223
- **Date Submitted:** 02/12/2026
- **Repository:** https://github.com/sochimaobiefule-ship-it/webdev2
- **Target Branch:** `week17`

## 1. Release Notes (`v0.0.1-SNAPSHOT`)
- Packaged the cumulative full-stack Inventory & Order Management system (vanilla JS frontend + Spring Boot 3.2.3 REST API + MySQL 8.0 persistence) into `target/webdev2-0.0.1-SNAPSHOT.jar`.
- Removed hardcoded credentials from `application.properties` and added `.env.example` for safe environment configuration.
- Consolidated MySQL setup, reporting views, and least-privilege DML grants into `db/01_schema.sql`, `db/02_views.sql`, and `db/03_access_control.sql`.
- Fixed UTF-8 BOM encoding issues in `UserResponseDTO.java` and `UserService.java` so clean builds pass reproducibly (`13/13` tests passing).
- Completed full 6-scenario release UAT against the packaged `.jar`, including atomic order commit/rollback and restart persistence.

## 2. Branch & Source Location
- **Git Branch:** `week17`
- **Repository Root:** `webdev2` (`com.zilpher:webdev2`)
- **Packaged Artifact:** `target/webdev2-0.0.1-SNAPSHOT.jar` (built via `.\mvnw.cmd clean verify`)
- **Documentation & Evidence:** `docs/week17/` (`setup.md`, `user_guide.md`, `uat.md`, `lecture.md`, `checkpoint.md`, and `docs/week17/evidence/`)

## 3. Schema Version & Database Reference
- **Target Schema:** `webdev2_week8` (MySQL 8.0 on `localhost:3307`, synchronized with `INFOMAN1` relational schema and views)
- **DDL & Access Scripts:** `db/01_schema.sql`, `db/02_views.sql`, `db/03_access_control.sql`
- **Runtime DB Account:** `'webdev2_app'@'localhost'` (DML-only: `SELECT`, `INSERT`, `UPDATE`, `DELETE`) with `spring.jpa.hibernate.ddl-auto=validate`

## 4. Local Rehearsal Location
- **Runtime Host:** Local Windows workstation (`http://localhost:8080`)
- **Database Host:** Local MySQL 8.0 server (`jdbc:mysql://localhost:3307/webdev2_week8`)
- **Execution Mode:** Standalone packaged JAR (`java -jar target\webdev2-0.0.1-SNAPSHOT.jar`)

## 5. Known Limitations
- **Session Persistence on Restart:** Sessions are stored in-memory on the single Tomcat instance; restarting the `.jar` requires users to log in again.
- **No Automated Backup Job:** Database recovery relies on manual SQL exports rather than an automated backup schedule.
- **Local HTTP Rehearsal:** TLS/HTTPS termination and `Secure` cookie flags are deferred until deployment behind an HTTPS reverse proxy.
- **UI Header Label:** The static page banner still displays `(Week 15)` in its title text from the UI security milestone, though all Week 16–17 transactional and release features are active.

## 6. Final Demo / Recording Outline (3–5 Minutes)
1. **Repository & Build Reproducibility (0:00–0:45):** Show `db/` SQL scripts, `.env.example`, `docs/week17/`, and `.\mvnw.cmd clean verify` (`BUILD SUCCESS`, 13/13 tests).
2. **Packaged JAR Startup & Auth Protection (0:45–1:30):** Launch `java -jar target\webdev2-0.0.1-SNAPSHOT.jar`, show `Authentication Required` on `http://localhost:8080`, and sign in as `manager_demo`.
3. **CRUD, Filtering & Pagination (1:30–2:15):** Create/update a product, filter by `Electronics`, and step through pagination.
4. **Atomic Transaction Commit & Rollback (2:15–3:00):** Place a confirmed order showing live stock deduction, then trigger *Simulate post-write failure* to demonstrate rollback with unchanged stock.
5. **RBAC Read-Only & Restart Persistence (3:00–4:00):** Log out, verify `reader_demo` read-only restrictions, restart the `.jar` with `Ctrl + C` + `java -jar`, and confirm records persist across the restart.