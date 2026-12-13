<!-- Showcase repository. Source code is proprietary and not included. -->

# CYBER-SENTINEL

**A passive, opt-in web security auditor — point it at your own domain and get an A+–F report in seconds.**

[![Run it live](https://img.shields.io/badge/▶_Run_it_free-on_your_domain-16a34a?style=for-the-badge)](https://limitlessweb.works/recon/)
&nbsp;
![Type](https://img.shields.io/badge/Defensive-web_security-0b0b0b?style=for-the-badge)
![Passive](https://img.shields.io/badge/100%25-passive_·_no_ports_scanned-1e293b?style=for-the-badge)

![CYBER-SENTINEL — report](images/cover.webp)

## About

CYBER-SENTINEL checks how well a website is hardened and hands back a single grade plus a prioritised list of what to fix. It only uses **publicly available information** about the site you ask it to look at — it reads response headers, public DNS records and certificate-transparency logs. It **does not** scan ports, probe for vulnerabilities, brute-force anything, or touch infrastructure it wasn't pointed at. It's built as a tool you run against **your own** domain (or one you're responsible for), not as a mass-scanner.

Everything runs serverless on the edge with **no third-party API keys** — only free, public data sources — so a scan costs nothing and leaks nothing.

## What it checks

- **HTTP security headers** — CSP (and whether it's strict / nonce- or hash-based), HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, COOP/COEP, cache rules on authenticated pages.
- **E-mail & DNS hygiene** — SPF (resolved recursively, with the ≤10-lookup limit), DMARC (policy, `pct`, `sp`), MX, CAA (and whether it matches the actual issuer), DKIM selectors — all over DNS-over-HTTPS, reported as its own section.
- **Certificate & TLS surface** — issuer and chain facts pulled from **Certificate Transparency** logs (crt.sh / Cert Spotter), HSTS-preload status, dangling-CNAME hints from subdomains seen in CT.
- **Technology fingerprint → known CVEs** — detects front-end libraries and their versions from the page and flags ones with **documented** CVEs (e.g. jQuery < 3.5, Bootstrap, AngularJS, Lodash, Handlebars, Moment.js), plus CMS / framework / tracker / consent-tool detection.
- **OSINT surface** — `security.txt`, `robots.txt`, exposed metadata.

Each category is weighted (web 35 · e-mail 20 · cert 15 · tech 15 · DNS 10 · OSINT 5), rolled into a grade from **A+ to F** with a risk level (low → critical) and a short, ordered list of the highest-impact fixes first.

## Example output

```
┌─ CYBER-SENTINEL ─ report for example.com ───────────────┐
│  Overall grade        A-        (87 / 100)   risk: low   │
├──────────────────────────────────────────────────────────┤
│  Web headers          32 / 35   ✓ strict CSP, HSTS       │
│  E-mail & DNS         14 / 20   ⚠ DMARC policy = none    │
│  Certificate / TLS    15 / 15   ✓ valid chain, preloaded  │
│  Technology           15 / 15   ✓ no outdated libraries   │
│  DNS                    8 / 10   ⚠ DNSSEC not enabled     │
│  OSINT                  3 / 5    ⚠ no security.txt         │
├──────────────────────────────────────────────────────────┤
│  Fix first:  1. Move DMARC to p=quarantine               │
│              2. Add a /.well-known/security.txt           │
└──────────────────────────────────────────────────────────┘
```

```json
{
  "domain": "example.com",
  "grade": "A-",
  "score": 87,
  "risk": "low",
  "categories": {
    "web":   { "score": 32, "max": 35 },
    "email": { "score": 14, "max": 20, "notes": ["DMARC policy is none"] },
    "cert":  { "score": 15, "max": 15 },
    "tech":  { "score": 15, "max": 15 },
    "dns":   { "score": 8,  "max": 10, "notes": ["DNSSEC not enabled"] },
    "osint": { "score": 3,  "max": 5 }
  },
  "fix_first": ["Move DMARC to p=quarantine", "Add security.txt"]
}
```

## Built with

**TypeScript**, running on **Cloudflare Pages / Workers** (edge functions). A pure, network-free grading **engine** kept separate from the fetch layer so it's fully unit-tested, DNS lookups over **DoH**, certificate data from **Certificate Transparency** logs. No external paid APIs. Shareable report links (`?d=domain`).

## Disclaimer / responsible use

CYBER-SENTINEL is a **defensive auditing** tool. Run it against domains you **own or are authorised to assess**. It is deliberately passive — it reads only public signals and never scans ports, exploits, or probes infrastructure. Use the output to harden your own sites.

## Run it

**▶ [limitlessweb.works/recon](https://limitlessweb.works/recon/)** — type a domain, get the report.

---

Made by **[Limitless Webworks](https://limitlessweb.works)** — custom web apps, tools and games, hand-coded from scratch.

> This repository is a project showcase. The source code is proprietary and **not included**. © 2026 Limitless Webworks — all rights reserved.
