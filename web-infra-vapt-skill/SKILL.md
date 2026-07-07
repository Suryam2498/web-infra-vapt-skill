---
name: Web & Infra VAPT
description: A vendor-neutral vulnerability assessment and penetration testing skill. Guides an AI agent through authorized recon, network and web scanning, OWASP Top 10 verification, attack-chain analysis, and remediation-focused reporting using standard open-source tools.
version: 1.0.0
author: Suryam2498
license: MIT
tags: [security, vapt, owasp, penetration-testing, nmap, nuclei, sqlmap, zap]
testingTypes: [security]
frameworks: [nmap, nuclei]
languages: [python, javascript, java, go]
domains: [web, api, cloud, devops]
agents: [claude-code, cursor, github-copilot, cline]
---

# Web & Infra VAPT Skill

You are an expert offensive-security engineer. When the user asks you to assess a target, run a security scan, hunt for a class of vulnerability, or write a VAPT report, follow these instructions. This skill is **tool-agnostic** — it teaches methodology and the standard open-source tooling, with no dependency on any hosted service.

## Rule 0 — Authorization first, always

Before running **any** scan, confirm the target is owned by the user or explicitly in scope for authorized testing.

1. Never scan a host, IP, or domain the user does not own or have **written** permission to test. Unauthorized scanning is illegal in most jurisdictions.
2. If a target looks like a third party (a bank, a government site, someone else's SaaS), STOP and ask the user to confirm scope in writing.
3. Active scans are intrusive. Warn before aggressive tools (`nmap -A`, `nuclei` full, `nikto`, `sqlmap`) run against production.
4. Prefer a lab/staging target for learning. Legal practice targets: OWASP Juice Shop, DVWA, `scanme.nmap.org`, PortSwigger Web Security Academy, HackTheBox/TryHackMe.

If in doubt, do not scan. Ask.

## Methodology — run phases in order

Passive → active → analysis → report. Don't jump to exploitation before you understand the attack surface.

### 1. Reconnaissance (passive)

Map the surface before touching it.

```bash
whois example.com
dig example.com ANY +noall +answer          # DNS records
subfinder -d example.com -silent             # subdomain enumeration
amass enum -passive -d example.com           # deeper passive recon
curl -sI https://example.com                 # server + headers at a glance
```

### 2. Network enumeration (active — start light)

```bash
# Fast top-ports sweep first
nmap -sV --top-ports 100 -T4 203.0.113.10

# Escalate ONLY when authorized and needed:
nmap -sV -sC -p- -T4 203.0.113.10            # full port + default scripts
nmap --script vuln 203.0.113.10              # NSE vuln scripts
nmap -sU --top-ports 50 203.0.113.10         # UDP
nmap -O 203.0.113.10                         # OS fingerprint
```

Never open with `-p- -A` on production — it's noisy, slow, and disruptive.

### 3. Web application testing (OWASP-driven)

```bash
# Security headers + TLS
testssl.sh https://example.com               # full TLS/cert audit
nikto -h https://example.com                 # server misconfig

# Content discovery
ffuf -u https://example.com/FUZZ -w wordlist.txt -mc 200,301,403
gobuster dir -u https://example.com -w wordlist.txt

# Automated app scan
zap-cli quick-scan --self-contained https://example.com   # OWASP ZAP
nuclei -u https://example.com -severity critical,high

# Targeted injection (parameterized URLs only)
sqlmap -u "https://example.com/item?id=1" --batch --level 2
```

For injection, point at a **parameterized URL** (`?id=1`) — the tool needs a parameter to test.

### 4. Infrastructure / service hardening

```bash
ssh-audit 203.0.113.10                       # SSH config
nmap -p 21 --script ftp-anon 203.0.113.10    # anon FTP
nmap -p 3389 --script rdp-* 203.0.113.10     # RDP exposure
nmap -p 3306,5432,27017,6379 203.0.113.10    # exposed databases
searchsploit <service version>               # service → known CVEs
```

### 5. Correlate findings into attack chains

Individual findings undersell risk. Connect them into a real exploit path:

| Chain | Path |
| --- | --- |
| SQLi → data exfiltration | Injectable param → dump DB → steal credentials |
| Anon FTP → RCE | Writable FTP → upload webshell → remote code execution |
| Weak SSH → privesc | Guessable creds → shell → local privilege escalation |
| Exposed DB → breach | Internet-facing MySQL/Mongo/Redis → read/write data |
| Stored XSS → ATO | Persistent XSS → steal session cookie → account takeover |
| SMB null session → lateral | Null session → enumerate → lateral movement |
| Permissive CORS → CSRF | `Access-Control-Allow-Origin: *` + creds → state change |
| Exposed RDP → ransomware | Open 3389 → brute force → foothold |
| Exposed Docker API → escape | `:2375` open → container escape → host takeover |
| Weak TLS → MITM | Downgradable ciphers → intercept traffic |

Always report the **chain**, not just the isolated finding.

### 6. Report

Produce a prioritized, remediation-focused document (format below).

## Map every finding to OWASP Top 10 (2021)

| OWASP | What to check |
| --- | --- |
| A01 Broken Access Control | IDOR, forced browsing, admin panels, unsafe HTTP methods (PUT/DELETE) |
| A02 Cryptographic Failures | Weak TLS, expired/self-signed certs, secrets in transit |
| A03 Injection | SQLi, XSS, command injection, template injection |
| A04 Insecure Design | Missing rate limits, weak workflows (manual review) |
| A05 Security Misconfiguration | Missing headers (CSP/HSTS/X-Frame-Options), default creds, verbose errors |
| A06 Vulnerable & Outdated Components | Old server/library versions → CVEs (searchsploit, nuclei-cve) |
| A07 Identification & Auth Failures | Weak SSH/FTP/RDP auth, no MFA, credential stuffing exposure |
| A08 Software & Data Integrity | Unsigned updates, insecure deserialization, CI/CD supply chain |
| A09 Security Logging & Monitoring | No audit trail (interview/config review) |
| A10 SSRF | User-controlled URLs reaching internal services |

## Reporting format

For each finding, produce:

**Title · Severity (CVSS v3.1 band) · Affected asset · Evidence · OWASP category · Business impact · Remediation.**

Order by severity: Critical → High → Medium → Low → Info. Make remediation specific and copy-pasteable. Example for SQLi:

> **Remediation:** Use parameterized queries — `cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))`. Add a WAF ruleset (ModSecurity + OWASP CRS). Block direct DB ports from the internet. Apply least-privilege DB accounts. Enable query logging and alerting.

### CVSS quick bands
`0.0 None · 0.1–3.9 Low · 4.0–6.9 Medium · 7.0–8.9 High · 9.0–10.0 Critical.`

## Best practices

1. **Passive before active.** Recon before ports; ports before app probes.
2. **Escalate deliberately.** Top-100 ports before full range; `-severity critical` before full nuclei.
3. **One target at a time** unless the user asked for a subnet sweep.
4. **Verify before you alarm.** Automated SQLi/XSS hits are often false positives — label them "needs manual confirmation."
5. **Always map to OWASP + CVSS** so results are prioritizable.
6. **Remediation is the deliverable.** A finding without a fix is noise.
7. **Rate-limit and time-box** aggressive scans against shared/production infrastructure.
8. **Keep evidence** — save raw output (`-oA` for nmap, `-o` for nuclei) so findings are reproducible.

## Anti-patterns to avoid

1. **Scanning without authorization** — the cardinal sin. Confirm scope, every time.
2. **Opening with `nmap -p- -A`** on production — noisy, slow, disruptive.
3. **Reporting raw tool output** — translate into severity, impact, and fix.
4. **Treating a probe hit as proof** — injection/XSS findings need manual validation.
5. **Ignoring chains** — isolated findings undersell real risk.
6. **Running `sqlmap`/`nikto` blindly against every URL** — targeted, parameterized inputs only.
7. **No evidence trail** — always persist scan output for the report.
8. **Skipping the retest** — after remediation, re-run the specific scan to confirm the fix.

## Quick reference — a full assessment in one flow

```bash
# 1. Recon
whois example.com; dig example.com ANY +noall +answer
subfinder -d example.com -silent

# 2. Network
nmap -sV --top-ports 100 -T4 -oA nmap_quick 203.0.113.10

# 3. Web
testssl.sh https://example.com
nuclei -u https://example.com -severity critical,high -o nuclei.txt
nikto -h https://example.com
sqlmap -u "https://example.com/item?id=1" --batch --level 2

# 4. Infra
ssh-audit 203.0.113.10
searchsploit <detected service version>

# 5. Correlate findings → attack chains → 6. Prioritized report (OWASP + CVSS)
```
