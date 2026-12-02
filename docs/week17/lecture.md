# Week 17 Release Engineering & Architecture Notes

## 1. Deployment Topology
The release is packaged as a single self-contained Spring Boot fat JAR (`target/webdev2-0.0.1-SNAPSHOT.jar`) that bundles both the vanilla HTML/CSS/JavaScript frontend (`src/main/resources/static/`) and the embedded Apache Tomcat server (`port 8080`). Serving the static frontend from the same origin as the `/api/**` REST endpoints keeps deployment simple—only a Java 21 runtime and a reachable MySQL 8.0 instance (`localhost:3307`) are needed, with no separate Node or Nginx reverse-proxy server required for local rehearsal.

## 2. Configuration, Cookie, and Origin Decisions
- **Externalized Configuration:** All database credentials and demo seed passwords are read from environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, `APP_SEED_MANAGER_PASSWORD`, `APP_SEED_READER_PASSWORD`) in `application.properties` so no secrets are stored in Git.
- **Session Cookie Hardening:** Authentication uses stateful server sessions with `JSESSIONID` configured as `HttpOnly=true` and `SameSite=Lax` so browser JavaScript cannot read the session identifier while normal same-site navigation continues working.
- **CSRF & Same-Origin Policy:** Because the frontend and API share the same origin (`http://localhost:8080`), CORS exposure is minimized. State-changing requests (`POST`, `PUT`, `DELETE`) require Spring Security's `CookieCsrfTokenRepository` (`XSRF-TOKEN` cookie sent back via the `X-XSRF-TOKEN` header), blocking cross-site request forgery even when a user is logged in.

## 3. Schema Release Strategy
Schema ownership is separated from runtime application execution:
- Structural DDL scripts (`db/01_schema.sql`, `db/02_views.sql`, `db/03_access_control.sql`) are version-controlled in the repository and executed once by an administrator (`root`).
- At runtime, the Spring Boot application connects as `'webdev2_app'@'localhost'`, which only holds `SELECT`, `INSERT`, `UPDATE`, and `DELETE` privileges on `webdev2_week8`.
- `spring.jpa.hibernate.ddl-auto` is set to `validate` so Hibernate verifies that every JPA entity and column matches the live MySQL schema on startup and fails fast if a migration was missed, without ever attempting schema changes in production.

## 4. UAT Finding During Release Rehearsal
During release verification, starting `java -jar target\webdev2-0.0.1-SNAPSHOT.jar` in a new PowerShell window immediately failed HikariCP pool initialization with `Access denied for user 'webdev2_app'@'localhost' (using password: NO)`. This happened because PowerShell `$env:` variables are scoped to the current terminal session. While not a code bug, it confirmed two important behaviors: (1) no fallback password is hardcoded in `application.properties`, and (2) `setup.md` needed an explicit reminder to export environment variables in the active shell (or load them from a local `.env` script) before launching the `.jar`.

## 5. Recovery & Operational Limitations
- **Database Backup / Point-in-Time Recovery:** Although individual customer orders are protected by `@Transactional` atomicity and `PESSIMISTIC_WRITE` row locks (`SELECT ... FOR UPDATE`), this release does not include automated scheduled `mysqldump` backups or binary-log point-in-time recovery.
- **Single-Instance In-Memory Sessions:** HTTP sessions are stored in Tomcat's local memory rather than an external store like Redis, meaning restarting the `.jar` logs active users out (though all committed MySQL data persists, as verified in UAT-06).
- **Local HTTP Only:** The local rehearsal runs over plain HTTP (`localhost:8080`); a public internet deployment would require terminating HTTPS/TLS in front of Tomcat and setting `server.servlet.session.cookie.secure=true`.