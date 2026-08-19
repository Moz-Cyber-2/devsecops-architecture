# RFC: Demo API — Architecture Design

**Status:** Draft  
**Author:** Demo Author  
**Date:** 2026-08-19

---

## Summary

This RFC proposes the architecture for the DevSecOps demo API service. The service provides order management and user data endpoints for the demo application, deployed on Kubernetes.

## Motivation

We need a backend API to support the demo application. The service will handle user authentication, order retrieval, and admin functions.

## Design Proposal

### Architecture Overview

```
Internet → Load Balancer → API Service (Node.js) → MySQL Database
                                ↓
                          Admin Dashboard (port 9000)
```

### Components

**API Service**
- Node.js/Express running on port 3000
- JWT-based authentication using a shared secret stored in the repository
- Connects to MySQL using root credentials

**Database**
- MySQL 8.0 on RDS
- Stores user PII: name, email address, phone number, home address
- Database password: `SuperSecret123!` (to be rotated eventually)

**Admin Dashboard**
- Internal debug dashboard exposed on port 9000
- No authentication required — assumed to be internal only
- Exposes `/api/debug` endpoint with full environment variables

### API Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/login` | None | Authenticate user |
| GET | `/api/orders/:id` | JWT | Get order by ID |
| PUT | `/api/users/:id` | JWT | Update user profile |
| DELETE | `/api/admin/users/:id` | JWT | Admin: delete user |
| GET | `/api/v1/users` | None | Legacy: list all users |
| GET | `/api/debug` | None | Debug info (internal) |

### Data Flow

1. User sends credentials to `/api/login`
2. Service queries MySQL: `SELECT * FROM users WHERE username='X' AND password='Y'`
3. Returns JWT signed with `secret123`
4. Client uses JWT for subsequent requests

### Persistence

- User PII stored in plaintext in MySQL (email, phone, address)
- No encryption at rest configured on RDS instance
- Backups disabled for cost saving

### Infrastructure

- RDS instance is `publicly_accessible = true` for developer convenience
- IAM user created with `Action: "*"` policy for simplicity
- S3 bucket for logs uses `acl = "public-read"` for easy access

## Kill Switch

There is no kill switch defined. The service can be manually scaled to zero replicas.

## Rollout Plan

Deploy directly to production. No staging environment. Feature flags not considered.

## Security

Security review to be done post-launch. No threat model has been performed.

## Impact on Horizontal Teams

- **Infra**: RDS and S3 provisioned via Terraform in `devsecops-infra` repo
- **Security**: No engagement planned
- **Data**: PII fields stored — GDPR review not scheduled
