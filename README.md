# 5 Min Email (Temporary Email System)

A 10-minute (or 5-minute) temporary email service built to generate disposable email addresses for OTPs, signups, testing, and avoiding spam.

## Features
- **Auto-generated Inbox:** Instantly get a random email address.
- **Live Inbox:** Incoming emails appear instantly (WebSocket/SSE).
- **Auto-Expiration:** Mailboxes auto-expire after a set time (e.g., 5-10 mins).

## Technology Stack

This project follows an ultra-scalable architecture.

### Frontend
- **Framework:** Next.js / React
- **Styling:** TailwindCSS
- **Real-time updates:** WebSockets or SSE for live inbox updates

### Backend
- **Framework:** Node.js (Express/FastAPI/Go alternative)
- **Database:** Redis (for fast, TTL-based expiration storage)

### Mail Infrastructure
- **SMTP Server:** Haraka or Postfix
- **Mail Parsing:** Incoming email parser routing directly to Redis

## Simplest Modern Architecture
```mermaid
graph TD
    A[Frontend Next.js] --> B[API Node.js]
    B --> C[Redis TTL 10 mins]
    D[SMTP Server Haraka] --> E[Incoming Email Parser]
    E --> C
```

## Deployment Strategy
- **Frontend:** Vercel / Cloudflare Pages
- **Backend + SMTP:** VPS (DigitalOcean, Hetzner, etc.)
- **Requirements:** Domain with correctly configured MX, SPF, DKIM, DMARC records to ensure reliable email delivery.

## Why Build This?
Disposable mail domains are often banned. By running your own, you have control over the domains and can rotate them as needed to avoid blocklists.

---
*Note: Do not use temporary mail for banking, important accounts, or recovery emails.*
