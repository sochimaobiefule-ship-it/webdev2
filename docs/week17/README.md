## Week 17 Release & Documentation

- **Author:** OBIEFULE DECLAN (`2510223`)
- **Repository:** https://github.com/sochimaobiefule-ship-it/webdev2
- **Release Branch:** `week17` (Submitted: `02/12/2026`)

- **Setup & Deployment:** [docs/week17/setup.md](docs/week17/setup.md)
- **User Guide:** [docs/week17/user_guide.md](docs/week17/user_guide.md)
- **UAT & Verification Report:** [docs/week17/uat.md](docs/week17/uat.md)
- **Architecture & Release Notes:** [docs/week17/lecture.md](docs/week17/lecture.md)
- **Release Checkpoint:** [docs/week17/checkpoint.md](docs/week17/checkpoint.md)

## REST API Reference (v0.0.1-SNAPSHOT)

All `/api/**` endpoints (except `/api/auth/csrf` and `/api/auth/login`) require an authenticated HTTP session (`JSESSIONID`). State-changing requests (`POST`, `PUT`, `DELETE`) also require the `XSRF-TOKEN` cookie value sent in the `X-XSRF-TOKEN` request header.

### Authentication & Session
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/auth/csrf` | Public | Returns CSRF token and sets `XSRF-TOKEN` cookie |
| `POST` | `/api/auth/login` | Public (+ CSRF) | Authenticates `username` and `password`, establishes session |
| `GET` | `/api/auth/me` | Authenticated | Returns current logged-in username and role (`MANAGER` or `READER`) |
| `POST` | `/api/auth/logout` | Authenticated (+ CSRF) | Invalidates the active session |

### Products
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | `READER`, `MANAGER` | Lists products with optional `?category=...&page=0&size=5&sort=id,asc` |
| `GET` | `/api/products/{id}` | `READER`, `MANAGER` | Fetches a single product by ID (`404` if not found) |
| `POST` | `/api/products` | `MANAGER` (+ CSRF) | Creates a new product (`201 Created`, `409` on duplicate SKU) |
| `PUT` | `/api/products/{id}` | `MANAGER` (+ CSRF) | Updates an existing product (`200 OK`) |
| `DELETE` | `/api/products/{id}` | `MANAGER` (+ CSRF) | Deletes a product (`204 No Content`) |

### Customer Orders (Atomic Workflow)
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/orders` | `READER`, `MANAGER` | Lists confirmed customer orders with server-calculated totals |
| `POST` | `/api/orders` | `MANAGER` (+ CSRF) | Locks product stock (`FOR UPDATE`), deducts quantity, and inserts order + item in one `@Transactional` operation (`201 Created`, `400` if stock is insufficient) |

### Users
| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/users` | `READER`, `MANAGER` | Lists users without exposing password hashes |
| `POST` | `/api/users` | `MANAGER` (+ CSRF) | Creates a new user record (`201 Created`) |