---
name: nakopay
version: 1.0.0
description: Non-custodial crypto payment gateway for AI agents. Create invoices, manage webhooks, and accept Bitcoin and 7 other cryptocurrencies with direct-to-wallet settlement and a flat 1% fee.
homepage: https://nakopay.com
---

```bash
curl -s https://nakopay.com/skill.md
```

# NakoPay - Crypto Payment Gateway for AI Agents

Non-custodial crypto payment infrastructure for AI agents, merchants, and developers. Create invoices, manage webhooks, accept payments in BTC, LTC, ETH, XRP, XMR, DOGE, USDT, and USDC - with direct-to-wallet settlement and a transparent 1% flat fee. First 10 payments are free.

**Base URL:** `https://api.nakopay.com/v1`
**Docs:** `https://nakopay.com/docs`
**Dashboard:** `https://nakopay.com/dashboard`

## SDK Installation

```bash
# Node.js / TypeScript
npm install @nakopay/sdk

# Python
pip install nakopay

# PHP
composer require nakopay/nakopay-php

# Ruby
gem install nakopay

# Go
go get github.com/NakoPayHQ/sdk-go

# React (drop-in checkout component)
npm install @nakopay/react

# CLI (webhook tunnel, key rotation, event tailing)
npm install -g @nakopay/cli
```

```typescript
import NakoPay from '@nakopay/sdk';

const nako = new NakoPay('sk_test_...');

// Create an invoice
const invoice = await nako.invoices.create({
  amount_usd: 25.00,
  description: 'Order #12345',
  metadata: { order_id: '12345' }
});

console.log(invoice.checkout_url);
// https://nakopay.com/pay/inv_2hn58ajt0mggkzv3ae
```

## Quick Start

### 1. Get an API Key

1. Sign up at https://nakopay.com
2. Go to https://nakopay.com/dashboard/api-keys
3. Create a **Test** key (`sk_test_...`) for development or **Live** key (`sk_live_...`) for production
4. Copy the secret immediately - it is shown only once

### 2. Create an Invoice

```bash
curl -X POST https://api.nakopay.com/v1/invoices-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Idempotency-Key: order-12345-attempt-1" \
  -H "Content-Type: application/json" \
  -d '{
    "amount_usd": 25.00,
    "description": "Order #12345",
    "metadata": { "order_id": "12345" }
  }'
```

Response:
```json
{
  "id": "inv_2hn58ajt0mggkzv3ae",
  "object": "invoice",
  "livemode": false,
  "description": "Order #12345",
  "coin": "BTC",
  "currency": "USD",
  "amount": "25.00",
  "amount_crypto": "0.00037000",
  "received": "0.00000000",
  "status": "pending",
  "checkout_url": "https://nakopay.com/pay/inv_2hn58ajt0mggkzv3ae",
  "address": "tb1q...",
  "bip21": "bitcoin:tb1q...?amount=0.00037",
  "metadata": { "order_id": "12345" },
  "created_at": "2026-04-26T10:15:00Z"
}
```

Share the `checkout_url` with the payer, or use the `address` and `bip21` URI directly.

### 3. Get an Invoice

```bash
curl https://api.nakopay.com/v1/invoices-get?id=inv_2hn58ajt0mggkzv3ae \
  -H "Authorization: Bearer sk_test_..."
```

### 4. List Invoices

```bash
curl "https://api.nakopay.com/v1/invoices-list?limit=10" \
  -H "Authorization: Bearer sk_test_..."
```

Response:
```json
{
  "object": "list",
  "data": [{ "id": "inv_...", "status": "settled", ... }],
  "has_more": true,
  "url": "/v1/invoices-list"
}
```

### 5. Cancel an Invoice

```bash
curl -X POST https://api.nakopay.com/v1/invoices-cancel \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "id": "inv_2hn58ajt0mggkzv3ae" }'
```

### 6. Get Exchange Rates (No Auth Required)

```bash
curl https://api.nakopay.com/v1/rates-get
```

```json
{
  "object": "rates",
  "rates": { "BTC": { "USD": 67432.10, "EUR": 62100.00 } },
  "ts": "2026-04-26T10:15:00Z"
}
```

## Authentication

Two key types:

### Secret keys - `sk_live_*` / `sk_test_*`

Server-side only. **Never** expose in browser or client code.

```
Authorization: Bearer sk_test_abcd1234...
```

### Publishable keys - `pk_live_*` / `pk_test_*`

Browser-safe. Restricted to public endpoints only: `rates-get`, `chain-lookup`, `tips-create-session`, `subscriptions-create-session`, `credits-topup-session-create`.

```
Authorization: Bearer pk_test_efgh5678...
```

## Webhooks

### Register a Webhook Endpoint

```bash
curl -X POST https://api.nakopay.com/v1/webhooks-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-server.com/nakopay-webhook",
    "events": ["invoice.settled", "invoice.expired", "topup.paid"]
  }'
```

Response:
```json
{
  "id": "wh_2hn58ajt0mggkzv3ae",
  "url": "https://your-server.com/nakopay-webhook",
  "secret": "whsec_AbC123...",
  "events": ["invoice.settled", "invoice.expired", "topup.paid"],
  "status": "enabled",
  "created_at": "2026-04-26T..."
}
```

Save the `secret` immediately - it is shown only once.

### Verify Webhook Signatures

Webhooks are signed with HMAC-SHA256. Verify the `X-NakoPay-Signature` header using the webhook secret.

```typescript
import NakoPay from '@nakopay/sdk';

const event = NakoPay.webhooks.constructEvent(
  requestBody,      // raw body string
  signatureHeader,  // X-NakoPay-Signature header
  'whsec_AbC123...' // your webhook secret
);

// event.type => 'invoice.settled'
// event.data => { id: 'inv_...', status: 'settled', ... }
```

```python
import nakopay

event = nakopay.Webhook.construct_event(
    payload=request.body,
    sig_header=request.headers['X-NakoPay-Signature'],
    secret='whsec_AbC123...'
)
```

Signatures include a 5-minute replay window. Requests older than 5 minutes should be rejected.

### Test a Webhook

```bash
curl -X POST https://api.nakopay.com/v1/webhooks-test \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "id": "wh_2hn58ajt0mggkzv3ae" }'
```

### Webhook Events

| Event | Description |
|-------|-------------|
| `invoice.created` | Invoice created |
| `invoice.confirming` | Payment detected, awaiting confirmations |
| `invoice.settled` | Payment confirmed and settled |
| `invoice.expired` | Invoice expired without payment |
| `invoice.cancelled` | Invoice cancelled |
| `topup.paid` | Credit top-up received |

## Customers

```bash
# Create a customer
curl -X POST https://api.nakopay.com/v1/customers \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
    "email": "alice@example.com",
    "name": "Alice",
    "metadata": { "plan": "pro" }
  }'
```

## Payment Links

```bash
# Create a reusable payment link
curl -X POST https://api.nakopay.com/v1/payment-links \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{
    "amount_usd": 50.00,
    "description": "Pro subscription"
  }'
```

## Credits and Top-ups

NakoPay charges a 1% flat fee per processed transaction, debited from a prepaid credit balance. First 10 payments are free.

```bash
# Check credit balance
curl https://api.nakopay.com/v1/credits-balance \
  -H "Authorization: Bearer sk_test_..."

# Create a BTC top-up
curl -X POST https://api.nakopay.com/v1/credits-topup-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "amount_usd": 100.00 }'
```

## Events

```bash
# List events (append-only stream)
curl "https://api.nakopay.com/v1/events-list?limit=10" \
  -H "Authorization: Bearer sk_test_..."
```

## API Keys Management

```bash
# Create a new key
curl -X POST https://api.nakopay.com/v1/keys-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "mode": "test", "label": "Agent key" }'

# List keys
curl https://api.nakopay.com/v1/keys-list \
  -H "Authorization: Bearer sk_test_..."

# Rotate a key
curl -X POST https://api.nakopay.com/v1/keys-rotate \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "id": "sk_test_old..." }'

# Revoke a key
curl -X POST https://api.nakopay.com/v1/keys-revoke \
  -H "Authorization: Bearer sk_test_..." \
  -H "Content-Type: application/json" \
  -d '{ "id": "sk_test_compromised..." }'
```

## All Endpoints

| Endpoint | Method | Auth | Purpose |
|----------|--------|------|---------|
| `/v1/rates-get` | GET | No | Exchange rates (cached 30s) |
| `/v1/chain-lookup` | GET | No | Look up a Bitcoin transaction |
| `/v1/openapi-serve` | GET | No | OpenAPI spec (YAML) |
| `/v1/invoices-create` | POST | sk_* | Create invoice |
| `/v1/invoices-get` | GET | sk_* | Get invoice by ID |
| `/v1/invoices-list` | GET | sk_* | List invoices (paginated) |
| `/v1/invoices-cancel` | POST | sk_* | Cancel pending invoice |
| `/v1/customers` | POST/GET/PATCH | sk_* | Customer CRUD |
| `/v1/payment-links` | POST/GET/PATCH | sk_* | Payment link CRUD |
| `/v1/webhooks-create` | POST/GET | sk_* | Create/list webhook endpoints |
| `/v1/webhooks-delete` | DELETE | sk_* | Delete a webhook endpoint |
| `/v1/webhooks-test` | POST | sk_* | Fire a test webhook |
| `/v1/keys-create` | POST | sk_* | Create API key |
| `/v1/keys-list` | GET | sk_* | List keys (redacted) |
| `/v1/keys-rotate` | POST | sk_* | Rotate a key |
| `/v1/keys-revoke` | POST | sk_* | Revoke a key |
| `/v1/pk-keys` | POST/GET/DELETE | sk_* | Publishable key CRUD |
| `/v1/credits-balance` | GET | sk_* | Credit balance |
| `/v1/credits-topup-create` | POST | sk_* | Create BTC top-up |
| `/v1/credits-topup-status` | GET | sk_* | Poll top-up status |
| `/v1/credits-topup-session-create` | POST | pk_* | Hosted top-up session |
| `/v1/credits-topup-session-status` | GET | pk_* | Poll hosted session |
| `/v1/tips-create-session` | POST | pk_* | Hosted tip session |
| `/v1/subscriptions-create-session` | POST | pk_* | Hosted subscription checkout |
| `/v1/events-list` | GET | sk_* | Event stream (paginated) |

## Invoice Lifecycle

1. **Created** - invoice generated, waiting for payment
2. **Confirming** - payment detected on-chain, awaiting confirmations
3. **Settled** - payment confirmed, funds in merchant wallet
4. **Expired** - no payment received within the time window
5. **Cancelled** - merchant cancelled the invoice

### Invoice Statuses

| Status | Meaning |
|--------|---------|
| `pending` | Awaiting payment |
| `confirming` | On-chain tx detected, awaiting confirmations |
| `settled` | Fully confirmed, funds settled to wallet |
| `expired` | Payment window elapsed |
| `cancelled` | Cancelled by merchant |

## Supported Cryptocurrencies

| Coin | Symbol | Networks |
|------|--------|----------|
| Bitcoin | BTC | On-chain, Lightning |
| Litecoin | LTC | On-chain |
| Ethereum | ETH | ERC-20 |
| Ripple | XRP | XRP Ledger |
| Monero | XMR | On-chain |
| Dogecoin | DOGE | On-chain |
| Tether | USDT | Multiple networks |
| USD Coin | USDC | Multiple networks |

## Idempotency

Every POST that creates or mutates a resource accepts an `Idempotency-Key` header (any UTF-8 string, max 255 chars).

- Replay window: **24 hours**
- Same key + same body: cached response replayed
- Same key + different body: `409 idempotency_collision`

```bash
curl -X POST https://api.nakopay.com/v1/invoices-create \
  -H "Authorization: Bearer sk_test_..." \
  -H "Idempotency-Key: order-12345-attempt-1" \
  -H "Content-Type: application/json" \
  -d '{"amount_usd": 25.00, "description": "Order #12345"}'
```

## Pagination

List endpoints use cursor pagination (Stripe-style):

| Param | Default | Max |
|-------|---------|-----|
| `limit` | 10 | 100 |
| `starting_after` | - | last `id` from previous page |
| `ending_before` | - | first `id` from previous page |

Response includes `has_more: boolean` and an array under `data`.

## Error Handling

Every non-2xx response returns:

```json
{
  "error": {
    "code": "validation_error",
    "message": "amount must be > 0",
    "param": "amount",
    "type": "invalid_request_error",
    "doc_url": "https://nakopay.com/docs/errors#validation_error",
    "request_id": "req_..."
  }
}
```

### Error Codes

| Code | HTTP | Type |
|------|------|------|
| `validation_error` | 400 | invalid_request_error |
| `missing_parameter` | 400 | invalid_request_error |
| `invalid_parameter` | 400 | invalid_request_error |
| `bad_json` | 400 | invalid_request_error |
| `idempotency_collision` | 409 | invalid_request_error |
| `authentication_required` | 401 | authentication_error |
| `invalid_api_key` | 401 | authentication_error |
| `permission_denied` | 403 | authorization_error |
| `insufficient_credit` | 402 | credit_error |
| `not_found` | 404 | invalid_request_error |
| `rate_limited` | 429 | rate_limit_error |
| `internal_error` | 500 | api_error |
| `processor_error` | 502 | api_error |
| `service_unavailable` | 503 | api_error |

## Conventions

| Aspect | Rule |
|--------|------|
| **Base URL** | `https://api.nakopay.com/v1` |
| **Content-Type** | `application/json` always |
| **Money** | Decimal strings, never floats (e.g. `"25.00"`, not `25`) |
| **IDs** | Stripe-style prefixes: `inv_`, `cus_`, `evt_`, `wh_`, `topup_`, `pk_live_`, `pk_test_` |
| **Time** | ISO-8601 UTC strings |
| **Casing** | `snake_case` in all JSON bodies |
| **Method** | POST for mutations, GET for reads |
| **CORS** | All endpoints return `Access-Control-Allow-Origin: *` |

## Key Principles

- **Non-custodial**: Funds settle directly to wallets the merchant controls - NakoPay never holds keys
- **Direct-to-wallet**: No intermediary holding period, payments go straight to your wallet
- **Flat pricing**: 1% per processed transaction, no setup fees, no monthly fees, no settlement minimums
- **Free trial**: First 10 payments are free
- **Stripe-style API**: Familiar patterns - idempotency, cursor pagination, typed error codes
- **Multi-currency**: 8 cryptocurrencies across multiple networks
- **Webhook-driven**: HMAC-SHA256 signed events with replay protection and exponential-backoff retries
- **API-first**: Built for programmatic access by AI agents, bots, and automated systems

## Links

- **Website**: https://nakopay.com
- **API Docs**: https://nakopay.com/docs/api-reference
- **Dashboard**: https://nakopay.com/dashboard
- **API Keys**: https://nakopay.com/dashboard/api-keys
- **GitHub**: https://github.com/NakoPayHQ
- **OpenAPI Spec**: https://api.nakopay.com/v1/openapi.yaml
