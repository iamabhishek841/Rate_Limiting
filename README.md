# CS335 Microsoft Project 3: API Gateway
## Rate Limiting and Abuse Detection

This project implements a robust **API Gateway** designed to protect backend services from excessive traffic and malicious abuse. It acts as the single entry point for clients, handling authentication (API Keys), rate limiting, and sophisticated abuse detection.

---

## 🚀 Deployment to Render

You can deploy this entire stack (Gateway + Backend + Redis) to Render using the provided `render.yaml` Blueprint.

### Steps:
1. **Push to GitHub:** Ensure your code is in a GitHub repository.
2. **Create Blueprint:** 
   - Log in to [Render](https://render.com/).
   - Click **New +** and select **Blueprint**.
   - Connect your repository.
3. **Deploy:** Render will automatically detect `render.yaml` and provision:
   - **Redis Instance:** For distributed rate limiting.
   - **Backend Service:** Your internal "notes" API.
   - **API Gateway:** The public-facing entry point.

### Environment Variables Used:
- `BACKEND_URL`: Automatically linked to the internal backend service URL.
- `REDIS_HOST` / `REDIS_PORT`: Linked to the managed Redis instance.
- `PORT`: Dynamically assigned by Render.

---

## 🏗️ Architecture

```text
[ Client ] ──► [ API Gateway :8080 ] ──► [ Backend Service :8081 ]
                     │
               [ Redis Cache ]
```

The Gateway enforces a filter chain for every request:
1. **ApiKeyFilter**: Rejects missing/invalid `X-API-Key` (401).
2. **RateLimitFilter**: Limits frequency based on key (429).
3. **AbuseFilter**: Detects spikes/failure patterns and blocks IPs (403).
4. **LoggingFilter**: Captures metrics and request logs.
5. **GatewayController**: Proxies valid requests to the Backend.

---

## 🛠️ Key Features

- **Multiple Rate Limiting Algorithms**: Supports Token Bucket, Fixed Window, and Sliding Window.
- **Tenant-Based Scaling**: Configure different limits for different API keys.
- **Abuse Detection**: Automatically bans IPs exhibiting "bot-like" behavior or high failure rates.
- **Live Metrics Dashboard**: JSON/CSV exports and real-time request tracking.
- **Persistence**: Uses Redis for state management (enabling multi-instance scaling).

---

## 💻 Local Development

### Prerequisites
- **Java 21**
- **Maven**
- **Redis** (optional, defaults to local if not found)

### Start Services
Always start the Backend first.

**Terminal 1 (Backend):**
```bash
cd backend-service
./mvnw spring-boot:run
```

**Terminal 2 (Gateway):**
```bash
cd api-gateway
./mvnw spring-boot:run
```

---

## 🧪 Testing the API

All requests must include the `X-API-Key` header.

| Key | Algorithm | Purpose |
|-----|-----------|---------|
| `dev-key-token` | Token Bucket | Standard testing |
| `dev-key-business` | Token Bucket | High-tier testing |
| `dev-key-fixed` | Fixed Window | Algorithm testing |
| `dev-key-sliding`| Sliding Window | Algorithm testing |

### Example Request
```bash
curl http://localhost:8080/api/my-user/notes \
  -H "X-API-Key: dev-key-token"
```

---

## 📊 Metrics & Monitoring

Access these endpoints on the Gateway to monitor system health:

| Endpoint | Description |
|----------|-------------|
| `GET /metrics` | Real-time stats (Total, Blocked, Per-Key) |
| `GET /metrics/logs` | View the last 100 request events |
| `GET /metrics/suspicious` | List of IPs flagged for abuse |
| `GET /metrics/logs/export/json` | Download full log history as JSON |

---

## 📁 Documentation
- [Architecture Decisions (ADRs)](./docs/01-architecture/decisions.md)
- [API Specification](./docs/01-architecture/endpoints.md)
- [Algorithm Logic](./docs/02-algorithms)
