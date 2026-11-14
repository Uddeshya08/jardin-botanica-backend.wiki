# Backend deployment and operations

## Deployment path

- Step 1: An approved push to main triggers GitHub Actions.
- Step 2: CI installs with Yarn's immutable lockfile and runs TypeScript checks.
- Step 3: CI builds a Docker image and pushes latest plus a commit-SHA tag to Docker Hub.
- Step 4: Stack deploy uses the commit tag and stack name jd-backend.
- Step 5: Swarm runs the api service; Traefik routes app.jardinbotanica.com to port 9000.
- Step 6: Health checks request /health. The checked-in stack has one replica.

```mermaid
flowchart LR
    Main[Approved main push] --> CI[Typecheck]
    CI --> Build[Docker image]
    Build --> Registry[Docker Hub]
    Registry --> Swarm[Swarm stack]
    Swarm --> API[Medusa API]
    Traefik[Traefik HTTPS] --> API
```

## Configuration groups

| Group | Main names | Setup location |
| --- | --- | --- |
| Core | DATABASE_URL, JWT_SECRET, COOKIE_SECRET, STORE_CORS, ADMIN_CORS, AUTH_CORS | Backend Swarm secrets/configuration |
| Razorpay | RAZORPAY_ID, RAZORPAY_SECRET, RAZORPAY_ACCOUNT, RAZORPAY_WEBHOOK_SECRET | Backend secrets |
| Delhivery | DELHIVERY_API_TOKEN, DELHIVERY_BASE_URL, DELHIVERY_WAREHOUSE_CODE, DELHIVERY_CLIENT_NAME, WAREHOUSE_PINCODE | Backend secrets |
| Tracking | DELHIVERY_TRACKING_SYNC_ENABLED | Backend service environment |
| Storage | R2_ENDPOINT or R2_ACCOUNT_ID, R2_BUCKET, R2_FILE_URL, R2_ACCESS_KEY_ID, R2_SECRET_ACCESS_KEY | Backend storage configuration |
| Contentful | CONTENTFUL_SPACE_ID, CONTENTFUL_ACCESS_TOKEN, CONTENTFUL_ENV, CONTENTFUL_WEBHOOK_SECRET | Backend secrets |
| Auth and email | GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRET, GOOGLE_CALLBACK_URL, MSG91_AUTH_KEY, MSG91_OTP_TEMPLATE_ID, RESEND_API_KEY, RESEND_FROM_EMAIL, FRONTEND_URL | Backend secrets |
| Meta | META_PIXEL_ID, META_CAPI_ACCESS_TOKEN, META_CAPI_RELAY_SECRET | Backend secrets |
| Meta switches | META_CAPI_ENABLED, META_CAPI_BROWSER_EVENTS_ENABLED, META_CAPI_COD_PURCHASE, META_TEST_EVENT_CODE | Backend service environment |

- entrypoint.sh loads files from /run/secrets into environment variables before starting Medusa.
- A mounted secret with the same name can override an environment value.
- Keep secrets out of Git, public frontend variables and exported logs.
- R2 storage is enabled in production, or locally with USE_R2_FILE_STORAGE=true.
- Shipping is complimentary by default unless FREE_SHIPPING_ENABLED=false; the current COD handling fee constant is 100. Confirm displayed totals in the configured currency.

## Enable hourly tracking on the server

- Step 1: Confirm the service name with docker service ls.
- Step 2: Apply the flag to the backend service.
- Step 3: Check service convergence and health.
- Step 4: Check a valid active Delhivery fulfillment after the next scheduled batch.

```sh
docker service update --env-add DELHIVERY_TRACKING_SYNC_ENABLED=true jd-backend_api
docker service ps jd-backend_api
docker service logs --since 1h jd-backend_api
```

- This rolls the service. It does not immediately run a tracking batch.
- Persist the flag in the deployment configuration during an approved configuration change; it is not present in the reviewed docker-stack.yml.
- Do not assume a manual service update will remain aligned with future stack deployments.

## Database migrations

- The Docker build calls medusa build directly.
- The entrypoint calls the Medusa CLI start directly.
- Neither path runs db:migrate; the migration job in CI is commented out.
- Plan migrations explicitly when deploying custom model changes.
- After confirming the target database and backup/maintenance plan, run through the container wrapper so mounted secrets are loaded:

```sh
docker ps --filter label=com.docker.swarm.service.name=jd-backend_api --format '{{.ID}} {{.Image}}'
docker exec BACKEND_CONTAINER ./entrypoint.sh node node_modules/@medusajs/cli/cli.js db:migrate
```

- Replace BACKEND_CONTAINER with the verified running container ID.
- A healthy HTTP endpoint does not prove every new module table exists.

## Logs and troubleshooting

- Current logs: docker service logs for jd-backend_api.
- Persistent archive: separate Alloy → Loki deployment, configured for 192 hours/eight days.
- Logging setup and daily IST export instructions live in ops/logging/README.md.
- Backend logging does not automatically include Vercel or Traefik logs.
- Track a problem with order ID, fulfillment ID and time; redact customer data before sharing.
- Avoid exposing Loki publicly or deleting logging volumes when recreating containers.

| Symptom | First checks |
| --- | --- |
| API unavailable | Service task state, /health, Traefik route, database connectivity |
| Checkout blocked | Cart/address, inventory, shipping option, payment provider, COD OTP |
| Missing new table | Deployment image and migration history |
| Missing media | R2 configuration, public media URL, frontend image allowlist |
| Stale tracking | Flag/token, valid waybill, job logs, batch backlog |
| Missing email | Fulfillment success, Resend configuration and delivery response |
| Missing Meta event | Dataset, switches, queue status, refusal/payment eligibility and relay configuration |

## Code references

- [CI workflow](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/.github/workflows/ci.yml)
- [Dockerfile](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/Dockerfile)
- [Entrypoint](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/entrypoint.sh)
- [Stack configuration](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/docker-stack.yml)
- [Logging guide](https://github.com/Uddeshya08/jardin-botanica-backend/blob/17a1a4a/ops/logging/README.md)
