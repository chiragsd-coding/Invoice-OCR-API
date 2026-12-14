# Invoice OCR API

A production-ready OCR API for extracting text from invoices (PDF, images) with built-in subscription billing, multi-gateway support (Stripe, Razorpay, Cashfree), API key auth, rate limiting, and webhook handling.

Built with **FastAPI**, **SQLAlchemy**, **Pytesseract**, and **Python**.

---

## 🚀 Features

- **Invoice OCR Extraction** - Extract text from invoices (PDF & image formats)
- **Subscription Billing** - Plan-based pricing (Free / Starter / Pro)
- **Multi-Gateway Support** - Switch between Stripe, Razorpay, or Cashfree
- **API Key Authentication** - Secure API access with rotating keys
- **Usage Limiting** - Monthly OCR call limits per subscription plan
- **Webhook Handling** - Automatic subscription status sync (payment success, failure, renewal)
- **PostgreSQL/SQLite** - Production-ready database support
- **Docker Ready** - Containerized deployment with docker-compose
- **Auto-generated API Docs** - OpenAPI/Swagger at `/docs`

---

## 💰 Plan Limits

| Plan | Price | OCR Calls/Month | Features |
|------|-------|-----------------|----------|
| Free | $0 | 50 | Basic OCR, 1 API key |
| Starter | $19/mo | 500 | Priority support |
| Pro | $49/mo | 5000 | Everything in Starter |

---

## 🔌 Payment Gateways

| Gateway | Setup | Webhook Support |
|---------|-------|-----------------|
| **Stripe** | Dashboard → Products & Prices | ✅ Full |
| **Razorpay** | Dashboard → Products & Plans | ✅ Full |
| **Cashfree** | Dashboard → API Keys | ✅ Full |

Switch gateways by changing `ACTIVE_GATEWAY` in `.env`.

---

## 🛠️ API Endpoints

### Auth
- `POST /auth/register` - Create account (free plan, API key)
- `POST /auth/login` - JWT + API key
- `GET /auth/me` - Current user profile
- `POST /auth/api-keys` - Generate new API key
- `GET /auth/api-keys` - List API keys
- `DELETE /auth/api-keys/{id}` - Revoke API key

### Billing
- `POST /billing/create-order` - Create payment (Stripe/Razorpay/Cashfree)
- `POST /billing/verify` - Verify Razorpay callback
- `GET /billing/status` - Current plan & usage
- `GET /billing/success` - Success redirect
- `GET /billing/cancel` - Cancel redirect

### OCR
- `POST /ocr/upload` - Upload invoice for OCR
- `GET /ocr/results` - List results (paginated)
- `GET /ocr/results/{id}` - Get single result
- `DELETE /ocr/results/{id}` - Delete result

### Webhooks
- `POST /webhooks/stripe`
- `POST /webhooks/razorpay`
- `POST /webhooks/cashfree`

---

## 📦 Installation

### Local

```bash
# Clone
git clone https://github.com/your/repo.git
cd Invoice-OCR-API

# Create virtualenv
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\activate     # Windows

# Install
pip install -r requirements.txt

# Copy env template
cp .env.example .env
# Edit .env with your credentials

# Run
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Docker

```bash
# Build & run
docker-compose up --build

# Or run with existing image
docker run -p 8000:8000 invoice-ocr-api
```

---

## ⚙️ Configuration

Create `.env`:

```env
# App
APP_BASE_URL=http://localhost:8000
JWT_SECRET=generate_with_openssl_rand_hex_32

# Active gateway
ACTIVE_GATEWAY=razorpay

# Razorpay (primary)
RAZORPAY_KEY_ID=rzp_test_T1w7yaAecz6ChcR
RAZORPAY_KEY_SECRET=sN6GdDR1OVEhDLBWWzOY5q3D
RAZORPAY_WEBHOOK_SECRET=

# Stripe (optional fallback)
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Database (SQLite default, change for prod)
DATABASE_URL=sqlite:///./ocr.db
```

---

## 🎯 Payment Flow (Razorpay Example)

```mermaid
sequenceDiagram
    Client->>+Backend: POST /billing/create-order
    Backend->>+Razorpay: Create order
    Razorpay-->>-Backend: order_id, key_id
    Backend-->>-Client: order_id, key_id
    Client->>+Razorpay Checkout: Open widget
    User->>+Razorpay: Enter card/test details
    Razorpay-->>-Client: Redirect to success URL
    Client->>+Backend: POST /billing/verify
    Backend->>+Razorpay: Verify signature
    Razorpay-->>-Backend: 200 OK
    Backend->>+Database: Activate subscription
    Backend-->>-Client: 200 OK
    Razorpay->>+Backend: Webhook (payment.captured)
    Backend->>+Database: Update subscription
```

---

## 🧪 Testing with Test Cards

### Razorpay (Test Mode)

| Card | Details |
|------|---------|
| Card | 4111 1111 1111 1111 |
| CVV | 123 |
| Expiry | 12/26 |
| UPI | `test@razorpay` |

### Stripe (Test Mode)

| Card | Details |
|------|---------|
| Card | 4242 4242 4242 4242 |
| CVV | 123 |
| Expiry | 12/26 |

---

## 📊 Database Schema

```
users              api_keys           subscriptions
├─ id              ├─ id              ├─ id
├─ email           ├─ key             ├─ user_id (FK)
├─ hashed_password ├─ user_id (FK)    ├─ gateway
└─ created_at      └─ is_active       ├─ gateway_subscription_id
                                    ├─ plan (free/starter/pro)
                                    ├─ status
                                    ├─ usage_count
                                    ├─ period_start
                                    └─ period_end

ocr_results
├─ id
├─ filename
├─ text
├─ user_id (FK)
└─ created_at
```

---

## 📁 Project Structure

```
Invoice-OCR-API/
├── app/
│   ├── auth.py              # JWT + API key auth
│   ├── config.py            # Environment variables
│   ├── gateway/             # Abstract gateway interface
│   │   ├── __init__.py
│   │   └── base.py
│   ├── models/
│   │   ├── __init__.py
│   │   └── base.py          # SQLAlchemy models
│   ├── payment/             # Gateway implementations
│   │   ├── __init__.py
│   │   ├── base.py          # PaymentGateway interface
│   │   ├── factory.py       # get_gateway() singleton
│   │   ├── razorpay_gateway.py
│   │   ├── stripe_gateway.py
│   │   └── cashfree_gateway.py
│   ├── rate_limit.py        # Usage limit enforcement
│   ├── routes/
│   │   ├── __init__.py
│   │   ├── api.py           # OCR endpoints
│   │   ├── auth.py          # Auth endpoints
│   │   └── billing.py       # Billing endpoints
│   ├── main.py              # FastAPI app
│   └── __init__.py
├── tests/
│   └── test_api.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## 🔐 Security Notes

- Never commit `.env` with real credentials
- Rotate API keys regularly
- Use HTTPS in production (webhooks verify signatures)
- Rate limiting is per-API-key (in-memory)
- Consider Redis for distributed deployments

---

## 🚢 Deploy to Production

1. Generate production keys in Stripe/Razorpay dashboard
2. Update `.env` with production values
3. Set `ACTIVE_GATEWAY=razorpay` (or stripe/cashfree)
4. Run migrations: `alembic upgrade head`
5. Deploy with Docker or your PaaS

---

## 📝 License

MIT License - see `LICENSE` file.

---

## 🤝 Contributing

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
