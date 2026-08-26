---
name: FG VAPT Security Scanner
description: FG VAPT gives your AI agent 110 security scan tools — OWASP Top 10, XSS, SQLi, NoSQLi, LFI, IDOR, 403 Bypass, 3-role Auth Matrix, Gemini AI scan, security header scoring, 2FA bypass, and more. One POST request. Structured JSON threats back.
version: 1.0.0
author: Suryam2498
license: MIT
tags: [vapt, security, owasp, penetration-testing, vulnerability-scanning, xss, sqli, lfi, nosql, auth-matrix, idor, gemini-ai, security-headers, api-security, flask]
testingTypes: [security, api, performance]
frameworks: [pytest, requests, flask, owasp-zap]
languages: [python, javascript]
domains: [web, api, mobile]
agents: [claude-code, cursor, github-copilot, windsurf, cline, continue, aider, zed, codex-cli, bolt, lovable, v0, devin, cody, tabnine, replit, amazon-q, jetbrains-ai, gemini-code-assist, supermaven, amp, gitpod, void, pear, melty]
---

# FG VAPT Security Scanner Skill

## Overview

FG VAPT is a Flask-based web application security scanner running locally on **port 3337**. It exposes a single REST endpoint (`POST /scan`) that accepts a target URL and a tool type, executes the scan, and returns structured JSON containing the raw output, detected threats, and open ports.

This skill teaches AI agents how to:
- Trigger any of the **110 built-in security scan tools**
- Parse scan results (threats, ports, AI findings)
- Run multi-tool security assessments programmatically
- Use the subagent pattern to run scans in parallel
- Export findings to PDF or DOCX reports

---

## Core API

### Start a scan

```
POST http://localhost:3337/scan
Content-Type: application/json

{
  "target": "http://target.example.com",
  "tool_type": "<tool_name>"
}
```

### Response schema

```json
{
  "output": "raw text output from the scan tool",
  "ports": ["80", "443"],
  "threats": [
    {
      "name": "SQL Injection",
      "severity": "HIGH",
      "description": "Possible SQLi detected at /login",
      "endpoint": "/login"
    }
  ],
  "has_voice": false,
  "timestamp": "2026-08-26T06:00:00Z"
}
```

### Check scan status

```
GET http://localhost:3337/scan_status
```

### Get all saved reports

```
GET http://localhost:3337/api/reports
```

### Download report as PDF

```
GET http://localhost:3337/api/report/<report_id>/pdf
```

### Download report as DOCX

```
GET http://localhost:3337/api/report/<report_id>/docx
```

### Business Logic checklist items

```
GET http://localhost:3337/api/biz_logic/items
```

---

## All 110 Scan Tools

### Network & Infrastructure

| Tool | Description |
|------|-------------|
| `nmap_fast` | Fast port scan (-F flag, top 100 ports) |
| `nmap_full` | Full port scan (all 65535 ports) |
| `nmap_vuln` | NSE vulnerability scripts |
| `nmap_os` | OS fingerprinting |
| `nmap_service` | Service version detection |
| `arp_scan` | ARP network discovery |
| `smb_enum` | SMB/Samba enumeration |
| `snmp_enum` | SNMP community string enumeration |
| `dns_zone` | DNS zone transfer attempt |
| `infra_firewall` | Firewall rule detection |
| `infra_ssl` | SSL/TLS configuration audit |

### Web Application — OWASP Top 10

| Tool | Description |
|------|-------------|
| `owasp_a01_access` | Broken access control checks |
| `owasp_a02_crypto` | Cryptographic failures |
| `owasp_a03_injection` | Injection flaws (SQL, LDAP, OS) |
| `owasp_a04_design` | Insecure design patterns |
| `owasp_a05_config` | Security misconfiguration |
| `owasp_a06_components` | Vulnerable/outdated components |
| `owasp_a07_auth` | Identification & authentication failures |
| `owasp_a08_integrity` | Software & data integrity failures |
| `owasp_a09_logging` | Security logging & monitoring failures |
| `owasp_a10_ssrf` | Server-side request forgery |

### Web Attacks

| Tool | Description |
|------|-------------|
| `web_xss` | Reflected & stored XSS detection |
| `web_sql` | SQL injection (GET/POST params) |
| `web_csrf` | CSRF token validation check |
| `web_traversal` | Path/directory traversal |
| `web_ssti` | Server-side template injection |
| `web_redirect` | Open redirect detection |
| `web_errordisclosure` | Error message information leakage |
| `web_hostheader` | Host header injection |
| `web_session_audit` | Session management audit |
| `web_js_analysis` | JavaScript secret/key detection |
| `web_api_shadow` | Shadow API endpoint discovery |
| `web_clickjacking` | Clickjacking X-Frame-Options check |

### AI & Advanced Scans (NEW — Sprint 2026)

| Tool | Description |
|------|-------------|
| `gemini_ai_scan` | 108-pattern AI-driven vulnerability scan (Gemini API or heuristic fallback) |
| `auth_matrix` | 3-role authorization matrix (Admin / User / Anonymous) across 18 endpoints |
| `auto_idor` | Auto-crawl numeric URL params, probe ±5 adjacent IDs |
| `bypass_403` | 12 bypass techniques: X-Original-URL, X-Forwarded-For, path tricks |
| `source_disclosure` | 29 paths: .git, .env, .DS_Store, backup.sql, etc. |
| `api_rate_limit` | 20 rapid requests to 5 auth endpoints, detect missing 429 |
| `header_score` | 10 security headers graded A+ to F |
| `twofa_bypass` | OTP no-session, OTP in response, step-skip patterns |
| `nosqli_test` | MongoDB operator bypass: $gt, $ne, $regex, $where |
| `lfi_scan` | 15 params × 12 payloads, checks /etc/passwd indicators |

### Specialized Security

| Tool | Description |
|------|-------------|
| `jwt_analyzer` | JWT alg:none, weak secret, expiry bypass |
| `xxe_injection` | XML External Entity injection |
| `ssrf_advanced` | Advanced SSRF with cloud metadata targets |
| `open_redirect_scan` | Open redirect parameter fuzzing |
| `clickjacking_poc` | Generate PoC HTML for clickjacking |
| `log4shell_check` | Log4Shell / Log4j JNDI injection |
| `graphql_probe` | GraphQL introspection & injection |
| `cookie_audit` | Cookie flags: HttpOnly, Secure, SameSite |
| `email_security` | SPF, DKIM, DMARC validation |
| `http_smuggling` | HTTP request smuggling (CL.TE / TE.CL) |
| `session_fixation` | Session fixation vulnerability |
| `subdomain_takeover` | Subdomain CNAME dangling detection |
| `file_upload_security` | Unrestricted file upload bypass |
| `mass_assignment` | Mass assignment / parameter pollution |
| `http_param_pollution` | HTTP parameter pollution |
| `oauth_audit` | OAuth 2.0 flow misconfiguration |
| `websocket_security` | WebSocket authentication & injection |
| `cache_poisoning` | Web cache poisoning via headers |
| `cert_transparency` | Certificate Transparency log enumeration |
| `pii_scan` | Personally Identifiable Information exposure |
| `secret_leak_scan` | API keys, tokens, credentials in responses |
| `crossdomain_scan` | crossdomain.xml / CORS misconfiguration |
| `default_files` | Default/backup file exposure |
| `robots_analyzer` | robots.txt sensitive path disclosure |
| `cloud_metadata` | AWS/GCP/Azure metadata endpoint exposure |
| `superset_probe` | Apache Superset API probe |

---

## Quick Start Examples

### Run a single scan with Python

```python
import requests

def run_scan(target: str, tool_type: str) -> dict:
    r = requests.post(
        "http://localhost:3337/scan",
        json={"target": target, "tool_type": tool_type},
        timeout=60
    )
    r.raise_for_status()
    return r.json()

result = run_scan("https://example.com", "header_score")
print(result["output"])
for threat in result.get("threats", []):
    print(f"[{threat['severity']}] {threat['name']} — {threat['description']}")
```

### Run multiple scans in parallel

```python
import requests
from concurrent.futures import ThreadPoolExecutor, as_completed

TARGET = "https://example.com"
TOOLS  = ["header_score", "web_xss", "web_sql", "nosqli_test", "lfi_scan",
          "bypass_403", "source_disclosure", "cookie_audit", "jwt_analyzer"]

def scan(tool):
    r = requests.post("http://localhost:3337/scan",
                      json={"target": TARGET, "tool_type": tool},
                      timeout=60)
    d = r.json()
    return tool, d.get("output", ""), d.get("threats", [])

all_threats = []
with ThreadPoolExecutor(max_workers=5) as pool:
    futures = {pool.submit(scan, t): t for t in TOOLS}
    for f in as_completed(futures):
        tool, output, threats = f.result()
        print(f"\n=== {tool} ===")
        print(output[:300])
        all_threats.extend(threats)

print(f"\nTotal threats found: {len(all_threats)}")
for t in sorted(all_threats, key=lambda x: x.get("severity",""), reverse=True):
    print(f"  [{t.get('severity','?')}] {t.get('name','?')}")
```

### OWASP Top 10 full sweep

```python
import requests

OWASP_TOOLS = [
    "owasp_a01_access", "owasp_a02_crypto", "owasp_a03_injection",
    "owasp_a04_design", "owasp_a05_config", "owasp_a06_components",
    "owasp_a07_auth", "owasp_a08_integrity", "owasp_a09_logging",
    "owasp_a10_ssrf"
]

TARGET = "https://example.com"

for tool in OWASP_TOOLS:
    r = requests.post("http://localhost:3337/scan",
                      json={"target": TARGET, "tool_type": tool},
                      timeout=60)
    d = r.json()
    threats = d.get("threats", [])
    category = tool.replace("owasp_", "").upper()
    status = "VULNERABLE" if threats else "CLEAN"
    print(f"[{category}] {status} ({len(threats)} findings)")
```

### Authorization Matrix scan (3-role)

```python
import requests

# Test a target with 3 roles: Admin, User, Anonymous
r = requests.post("http://localhost:3337/scan",
    json={
        "target": "https://example.com",
        "tool_type": "auth_matrix"
    },
    timeout=60
)
d = r.json()
print(d["output"])

# The output contains a table showing which endpoints
# each role (Admin/User/Anonymous) can access.
# Threats are raised when a lower-privilege role
# can access an admin-only endpoint.
```

### Configure Gemini AI key

```python
import requests

requests.post("http://localhost:3337/api/set_gemini_key",
              json={"key": "YOUR_GEMINI_API_KEY"}, timeout=5)

# Now gemini_ai_scan uses real Gemini API instead of heuristic fallback
r = requests.post("http://localhost:3337/scan",
    json={"target": "https://example.com", "tool_type": "gemini_ai_scan"},
    timeout=120
)
print(r.json()["output"])
```

### Download findings as PDF

```python
import requests

# Run a scan first to get a report ID
r = requests.post("http://localhost:3337/scan",
    json={"target": "https://example.com", "tool_type": "web_xss"},
    timeout=60)

# List reports to find the ID
reports = requests.get("http://localhost:3337/api/reports", timeout=10).json()
if reports:
    report_id = reports[0]["id"]
    pdf = requests.get(f"http://localhost:3337/api/report/{report_id}/pdf",
                       timeout=30)
    with open("scan_report.pdf", "wb") as f:
        f.write(pdf.content)
    print("Saved scan_report.pdf")
```

### Business Logic Checklist

```python
import requests

# Get 20-item business logic checklist
items = requests.get("http://localhost:3337/api/biz_logic/items",
                     timeout=5).json()
for item in items:
    print(f"☐ [{item.get('severity','?')}] {item.get('name','?')}")
    print(f"   {item.get('description','')}\n")
```

---

## Subagent Pattern for Full Platform Testing

Use this pattern to test all 8 FGQAI modules in parallel with independent agents:

```python
import importlib.util, os
from concurrent.futures import ThreadPoolExecutor, as_completed

AGENTS_DIR = "subagents/agents"
AGENT_FILES = [
    "hub_test_agent", "api_test_agent", "perf_test_agent",
    "security_test_agent", "governance_test_agent", "ai_test_agent",
    "defects_test_agent", "data_test_agent"
]

def run_agent(name):
    path = os.path.join(AGENTS_DIR, name + ".py")
    spec = importlib.util.spec_from_file_location(name, path)
    mod  = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(mod)
    return mod.main()

with ThreadPoolExecutor(max_workers=8) as pool:
    futures = {pool.submit(run_agent, a): a for a in AGENT_FILES}
    for f in as_completed(futures):
        result = f.result()
        print(f"{result['module']}: {result['pass_rate']}% — {result['health']}")
```

---

## Interpreting Threat Severity

| Severity | Meaning | Action |
|----------|---------|--------|
| `CRITICAL` | Remote code execution, auth bypass | Fix immediately, block release |
| `HIGH` | SQLi, XSS, IDOR, sensitive data exposure | Fix before next release |
| `MEDIUM` | Missing security headers, CSRF, open redirect | Fix within sprint |
| `LOW` | Information disclosure, verbose errors | Fix in backlog |
| `INFO` | Informational finding, no direct risk | Log and review |

---

## Security Header Score Interpretation

The `header_score` tool checks 10 headers and assigns an overall grade:

| Grade | Score | Status |
|-------|-------|--------|
| A+ | 100% | All headers present and correctly configured |
| A | 90%+ | Minor gaps |
| B | 75%+ | Several missing headers |
| C | 50%+ | Significant gaps |
| F | < 50% | Critical headers missing |

Headers checked: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `X-XSS-Protection`, `Cache-Control`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Resource-Policy`.

---

## Common Mistakes and Edge Cases

### Wrong endpoint

The scan route is `/scan`, not `/api/scan`:
```python
# ✅ Correct
requests.post("http://localhost:3337/scan", ...)

# ❌ Wrong — returns 404
requests.post("http://localhost:3337/api/scan", ...)
```

### Scan timeout — increase for heavy tools

Tools like `nmap_full`, `gemini_ai_scan`, and `auth_matrix` can take 30–120 seconds:
```python
# Always use timeout ≥ 60 for security scans
r = requests.post("http://localhost:3337/scan",
    json={"target": TARGET, "tool_type": "nmap_full"},
    timeout=120  # ← minimum 60 for network scans
)
```

### Target must include scheme

```python
# ✅ Correct
"target": "https://example.com"

# ❌ Missing scheme — scan will return an error
"target": "example.com"
```

### Consolidated PDF requires prior scan sessions

`GET /api/report/consolidated/pdf` returns 500 if no scans have been run yet. Always run at least one scan first.

### Gemini AI falls back to heuristic automatically

If no Gemini API key is set, `gemini_ai_scan` uses a local heuristic engine (header analysis + HTML pattern matching). The output is still valid — set the key only for deeper AI analysis.

### Rate limiting — stagger parallel scans

Running 20+ scans simultaneously against the same target may trigger its rate limiter. Use `max_workers=5` maximum and add a small delay:
```python
import time
time.sleep(0.5)  # between heavy scan batches
```

---

## Starting the Security Scanner

```bash
# From the project root (Windows PowerShell)
cd D:\NexusQA\NexusQA
python security\fg_vapt.py

# From WSL
cd /mnt/d/NexusQA/NexusQA
python3 security/fg_vapt.py

# Or start all FGQAI modules together
npm start
```

The scanner starts at `http://localhost:3337`. Wait for the Flask startup message before sending requests.

---

## Prerequisites

```bash
pip install flask requests psutil gtts reportlab python-docx
```

For Gemini AI scan:
```bash
# Set your key via API (persists for the session)
curl -X POST http://localhost:3337/api/set_gemini_key \
     -H "Content-Type: application/json" \
     -d '{"key": "YOUR_GEMINI_API_KEY"}'
```
