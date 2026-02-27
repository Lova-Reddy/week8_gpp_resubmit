# Production-Ready Payment Gateway (Async & Webhooks)

## Overview

This project is a **production-grade payment gateway** built to simulate real-world systems like **Stripe, Razorpay, and PayPal**.  
It extends a basic payment gateway into a **scalable, reliable, and asynchronous system** using background workers, webhooks, idempotency, and an embeddable checkout SDK.

The goal of this project is to demonstrate **senior-level backend and system design skills**, focusing on reliability, fault tolerance, and real production patterns.

---

## Key Objectives

- Process payments **asynchronously** using Redis-based job queues
- Deliver **secure webhooks** with retry and exponential backoff
- Provide an **embeddable JavaScript checkout SDK**
- Support **full & partial refunds**
- Prevent duplicate payments using **idempotency keys**
- Offer a **dashboard** for webhook configuration, logs, and documentation

---

## Architecture Overview

- **API Service** – Handles payment, refund, and webhook APIs  
- **Worker Service** – Processes payments, refunds, and webhooks asynchronously  
- **PostgreSQL** – Persistent storage  
- **Checkout Service** – Hosts embeddable checkout & SDK  
- **Dashboard** – Merchant UI for configuration and logs  

All services run using **Docker Compose**.

---

## Core Features

### 1️. Asynchronous Payment Processing
- Payments are created with `pending` status
- Background workers process payments with simulated delays
- Success/failure determined by payment method success rates

### 2️. Webhook System (HMAC + Retry)
- Secure HMAC-SHA256 signature verification
- Automatic retry with exponential backoff (5 attempts)
- Delivery logs stored in database
- Manual retry support via dashboard

### 3️. Refund Management
- Supports **full and partial refunds**
- Refunds processed asynchronously
- Validates total refunded amount per payment
- Refund lifecycle tracked with timestamps

### 4️. Idempotency Keys
- Prevents duplicate charges on network retries
- Cached API responses returned for repeated requests
- Keys expire automatically after 24 hours

### 5️. Embeddable JavaScript SDK
- Drop-in checkout using modal + iframe
- Cross-origin communication via `postMessage`
- No redirects required
- Works on desktop & mobile browsers

---

## Tech Stack

- **Backend:** Java / Spring Boot   
- **Database:** PostgreSQL  
- **Frontend:** React (Dashboard & Checkout)  
- **Infra:** Docker & Docker Compose  

---

## Running the Project Locally

### 1️. Prerequisites
- Docker & Docker Compose
- Node.js (for SDK & dashboard development)

### 2️. Start All Services
```bash
docker-compose up --build
```

Services will start on:
- API: `http://localhost:8000`
- Checkout: `http://localhost:3001`
- Dashboard: `http://localhost:3002`

---

## API Highlights

### Create Payment
`POST /api/v1/payments`  
- Supports idempotency
- Returns immediately with `pending` status

### Capture Payment
`POST /api/v1/payments/{payment_id}/capture`

### Create Refund
`POST /api/v1/payments/{payment_id}/refunds`

### Get Refund
`GET /api/v1/refunds/{refund_id}`

### Webhook Logs
`GET /api/v1/webhooks`

### Retry Webhook
`POST /api/v1/webhooks/{webhook_id}/retry`

### Job Queue Status (Test)
`GET /api/v1/test/jobs/status`

---

## Webhook Security

- HMAC-SHA256 signatures
- Signature generated from **exact JSON payload**
- Sent via `X-Webhook-Signature` header
- Prevents tampering and spoofing

---

## Testing Webhooks

A test merchant app is provided to validate:
- Signature verification
- Retry behavior
- Payload correctness

Recommended webhook URL:
- **Mac/Windows:** `http://host.docker.internal:4000/webhook`
- **Linux:** `http://172.17.0.1:4000/webhook`

---

## SDK Usage Example

```html
<script src="http://localhost:3001/checkout.js"></script>

<script>
const checkout = new PaymentGateway({
  key: 'key_test_abc123',
  orderId: 'order_xyz',
  onSuccess: (res) => console.log(res),
  onFailure: (err) => console.error(err)
});

checkout.open();
</script>
```

---

## What This Project Demonstrates

- Event-driven architecture
- Background job processing
- Distributed system reliability
- Secure webhook delivery
- Real-world payment workflows
- Production-grade API design

This project is intentionally designed to reflect **how real payment systems work in production**.

---
