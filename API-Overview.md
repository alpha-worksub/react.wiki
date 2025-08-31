# API Overview

## Table of Contents
- [Base URL](#base-url)
- [Authentication](#authentication)
- [Versioning](#versioning)
- [Rate Limits](#rate-limits)
- [Error Model](#error-model)
- [Pagination](#pagination)
- [Resources](#resources)
  - [Users](#users)
  - [Sessions](#sessions)
- [Webhooks (Optional)](#webhooks-optional)
- [SDKs & Tools](#sdks--tools)
- [Change Log](#change-log)

---

## Base URL
- **Production:** `https://api.example.com/v1`
- **Staging:** `https://staging-api.example.com/v1`

---

## Authentication
- Scheme: `Bearer <token>`
- Obtain a token via `<auth endpoint or provider>`
- Include it in the `Authorization` header for every request.

```http
Authorization: Bearer <YOUR_TOKEN>
