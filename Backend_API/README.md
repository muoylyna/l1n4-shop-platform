# L1N4 Shop Backend API

FastAPI + SQLite backend for the multi-shop e-commerce platform.

## Quick start (Windows)

```
start.bat
```

Or manually:

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python generate_demo_images.py   # generates demo shop placeholder images
Copy-Item .env.example .env
# Set unique DEFAULT_ADMIN_PASSWORD and DEFAULT_DEMO_OWNER_PASSWORD values in .env
uvicorn main:app --reload --port 8000
```

## Initial accounts

On a fresh database, set unique `DEFAULT_ADMIN_PASSWORD` and `DEFAULT_DEMO_OWNER_PASSWORD` values in the local `.env` file before starting the backend. No account passwords are included in the repository.

## API docs

- Swagger UI: http://localhost:8000/docs
- Health check: http://localhost:8000/api/health

## Key endpoints

- `POST /api/auth/login` — login (admin / shop owner / staff)
- `POST /api/auth/register` — admin only, create accounts
- `GET /api/shops/{username}` — public shop page data
- `GET/POST/PUT/DELETE /api/products` — product CRUD (dynamic attributes + variations)
- `POST /api/orders` — public order creation (checkout)
- `POST /api/payments/aba/create` — ABA Pay checkout URL + QR
- `POST /api/payments/aba/verify` — verify payment (sandbox auto-passes)
- `POST /api/backup/shop/{id}/create|import` — shop backups
- `POST /api/backup/admin/create|import` — system backups
- `GET /api/reports/sales`, `/api/reports/products`, `/api/reports/overview`

## Rate limiting

Default 60 requests/minute per IP (configurable in `config.py`).

## Note on ABA Pay

When a shop has not configured real ABA `profile_id`/`secret_key` (or has
`test_mode: true`), payments run in **sandbox mode** — a sandbox checkout URL
and QR code are generated and verification always succeeds. Configure real
credentials under Shop Settings → Payment to enable live mode. The hash format
follows the spec: `sha1(secret + transaction_id + amount + success_url + remark)`.
