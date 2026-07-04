# Udemy.com — Reconnaissance Summary

**Date:** 2026-07-04  
**Scope:** udemy.com & subdomains

## Findings

### 1. Subdomain Enumeration
- **Tool:** Subfinder
- **Subdomains discovered:** 21,139
- **File:** `subdomains.txt`

### 2. Live Hosts
- **Method:** HTTP(s) probe via curl (first 2,000 subdomains sampled)
- **Live hosts found:** 1,761 (of 2,000 sampled)
- **File:** `live-hosts.txt`

### 3. CORS Misconfiguration
- **Main domain (udemy.com):** No `Access-Control-Allow-Origin` header. Not vulnerable.
- **Sampled subdomains (top 20):** No `Access-Control-Allow-Origin` header reflecting arbitrary origins. Some subdomains return `access-control-allow-credentials: true`, but this alone is not exploitable without a permissive `Access-Control-Allow-Origin`.
- **File:** `cors-check.txt`
- **Verdict:** No exploitable CORS misconfiguration detected in the sample.

### 4. Exposed Endpoints (Main Domain)
| Endpoint       | HTTP Status | Notes                |
|----------------|-------------|----------------------|
| `/.git/config` | 403         | Forbidden — not exposed |
| `/.env`        | 403         | Forbidden — not exposed |
| `/robots.txt`  | 301         | Redirect (downloaded) |
| `/sitemap.xml` | 301         | Redirect (downloaded) |

- **Verdict:** No exposed sensitive endpoints found on the main domain.

### 5. Files Collected
| File                | Description                    |
|---------------------|--------------------------------|
| `subdomains.txt`    | All discovered subdomains      |
| `live-hosts.txt`    | Live hosts with HTTP status    |
| `cors-check.txt`    | CORS test results              |
| `robots.txt`        | robots.txt content             |
| `sitemap.xml`       | sitemap.xml content            |
| `README.md`         | This file                      |
